---
title: "Bulk GPG Operations: Encrypting and Decrypting at Scale"
description: "Batch processing, shell pipelines, scripting flags, and a backup rotation example."
part: 4
slug: bulk-operations
---

One file at a time is fine for sending your friend a secret recipe. But what about
encrypting a whole directory? Decrypting 500 files from a backup? Piping data through
GPG in a shell pipeline?

GPG is a CLI tool at heart, which means it plays nicely with all the usual Unix
patterns.

---

## Batch decryption

### Decrypt every `.gpg` file in a directory

```bash
for f in /path/to/encrypted/*.gpg; do
    gpg --batch --yes --decrypt --output "${f%.gpg}" "$f"
done
```

Breaking that down:

- `--batch` — Non-interactive mode. Don't prompt for anything. Essential for scripts.
- `--yes` — Auto-answer "yes" to overwrite prompts.
- `--output "${f%.gpg}"` — Strip the `.gpg` extension for the output filename.
  So `secret.txt.gpg` decrypts to `secret.txt`.
- If your files end in `.asc` (ASCII-armored), same pattern — just change the glob and
  the extension stripping: `"${f%.asc}"`.

### Decrypt in parallel (for large batches)

```bash
find /path/to/encrypted -name "*.gpg" | \
    xargs -P 4 -I{} gpg --batch --yes --decrypt --output "{}.decrypted" "{}"
```

`-P 4` runs 4 parallel GPG processes. Adjust to taste. The `gpg-agent` handles
passphrase caching across all of them, so you only unlock once.

### Decrypt everything and write to a different directory

```bash
mkdir -p /path/to/decrypted
for f in /path/to/encrypted/*.gpg; do
    outfile="/path/to/decrypted/$(basename "${f%.gpg}")"
    gpg --batch --yes --decrypt --output "$outfile" "$f"
done
```

---

## Batch encryption

### Encrypt every file in a directory

```bash
for f in /path/to/plaintext/*; do
    gpg --batch --yes --armor --encrypt --recipient venus@example.com --output "$f.asc" "$f"
done
```

### Encrypt a directory (tar + gpg)

GPG operates on files, not directories. The standard trick: `tar` it first.

```bash
# Encrypt
tar czf - /path/to/directory | gpg --armor --encrypt --recipient venus@example.com > backup.tar.gz.asc

# Decrypt
gpg --decrypt backup.tar.gz.asc | tar xzf -
```

This streams — the data is never fully decompressed/decrypted on disk as an intermediate
file. Memory-efficient for large backups.

### Encrypt with a passphrase (symmetric, for backups)

```bash
tar czf - /path/to/secrets | gpg --batch --passphrase-fd 0 --symmetric --cipher-algo AES256 > backup.tar.gz.gpg <<< "your-passphrase"
```

Or more securely, read the passphrase from a file:

```bash
tar czf - /path/to/secrets | gpg --batch --passphrase-file /path/to/passphrase.txt --symmetric --cipher-algo AES256 > backup.tar.gz.gpg
```

- `--passphrase-fd 0` — Read passphrase from stdin.
- `--passphrase-file` — Read passphrase from a file. Avoids the passphrase showing up
  in shell history.
- `--cipher-algo AES256` — Explicitly choose the symmetric cipher. AES-256 is the
  standard choice.

---

## Pipe-friendly patterns

GPG reads from stdin and writes to stdout naturally:

```bash
# Encrypt stdin, write to stdout
echo "secret data" | gpg --armor --encrypt --recipient venus@example.com

# Decrypt stdin
cat encrypted.asc | gpg --decrypt

# Use in a pipeline
mysqldump mydb | gpg --encrypt --recipient venus@example.com > db-backup.sql.gpg

# Decrypt and restore
gpg --decrypt db-backup.sql.gpg | mysql mydb
```

### Useful flags for scripting

| Flag | What it does |
|---|---|
| `--batch` | Non-interactive mode. Mandatory for scripts. |
| `--yes` | Auto-confirm overwrite prompts. |
| `--quiet` or `-q` | Suppress informational messages. |
| `--status-fd 2` | Write machine-readable status to stderr. |
| `--with-colons` | Machine-parseable output for key listings. |
| `--passphrase-fd N` | Read passphrase from file descriptor N. |
| `--passphrase-file F` | Read passphrase from file F. |
| `--pinentry-mode loopback` | Allow passphrase via fd/file (needed on some setups). |
| `--no-tty` | Don't try to use the terminal. Needed in cron/systemd. |

### Note about `--pinentry-mode loopback`

Modern GPG (2.1+) uses `gpg-agent` for passphrase entry, which by default pops up a
dialog (via `pinentry`). In scripts, there's no terminal for that. You need:

1. Add to `~/.gnupg/gpg-agent.conf`:
   ```
   allow-loopback-pinentry
   ```
2. Restart the agent: `gpgconf --kill gpg-agent`
3. Pass `--pinentry-mode loopback` to GPG along with `--passphrase-fd` or
   `--passphrase-file`.

---

## Real-world scripting example: encrypted backup rotation

```bash
#!/usr/bin/env bash
set -euo pipefail

BACKUP_DIR="/backups/encrypted"
SOURCE_DIR="/data/important"
RECIPIENT="venus@example.com"
KEEP_DAYS=30

# Create today's backup
backup_name="backup-$(date +%Y%m%d).tar.gz.gpg"
tar czf - "$SOURCE_DIR" | \
    gpg --batch --encrypt --recipient "$RECIPIENT" \
    > "$BACKUP_DIR/$backup_name"

echo "Created $backup_name"

# Prune old backups
find "$BACKUP_DIR" -name "backup-*.tar.gz.gpg" -mtime +$KEEP_DAYS -delete
echo "Pruned backups older than $KEEP_DAYS days"
```

No passphrase needed here — we're encrypting to a public key. Decryption (which needs
the private key) happens on a different machine when you actually need to restore.
