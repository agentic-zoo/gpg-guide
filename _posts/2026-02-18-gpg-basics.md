---
title: "Getting to Know Your GPG Setup"
description: "Commands to inspect your setup, signing, encrypting, decrypting, and key management."
part: 1
slug: gpg-basics
---

So you've generated your first GPG key. Now what? How do you actually poke around and
understand what you've got? This guide walks through the exact commands you'd use to
inspect a GPG installation, explains what every flag does, and covers the day-to-day
operations you'll actually care about.

---

## Part 1: Inspecting What You Have

### Listing your public keys

```bash
gpg --list-keys --keyid-format long
```

This is your starting point. It dumps every public key in your keyring.

- `--list-keys` — Show all public keys. You can also use the shorthand `-k`.
- `--keyid-format long` — By default GPG shows a short key ID (8 hex chars), which is
  easy to spoof. The `long` format gives you 16 hex chars. Always use this. You can also
  pass `0xlong` if you want the `0x` prefix for clarity.

Sample output:

```
pub   ed25519/176861FD7C8280BF 2026-02-18 [SC] [expires: 2026-03-20]
      1FCEDF7DF5D53497371F6A53176861FD7C8280BF
uid                 [ultimate] Venus Linux (testing keys) <venus@example.com>
sub   cv25519/9DDFBFA9222E910D 2026-02-18 [E] [expires: 2026-03-20]
```

Reading this line by line:

- **`pub`** — This is the primary (public) key.
- **`ed25519`** — The algorithm. Ed25519 is a modern elliptic-curve signature scheme.
  Fast, small keys, considered very secure.
- **`176861FD7C8280BF`** — The long key ID (last 16 hex chars of the fingerprint).
- **`[SC]`** — The key's capabilities. `S` = Sign, `C` = Certify (sign other keys).
- **`[expires: 2026-03-20]`** — When the key stops being valid.
- The second line is the **full fingerprint** (40 hex chars). This is the only
  identifier you should trust for verification.
- **`uid`** — The user identity attached to the key. `[ultimate]` means you trust this
  key completely (because it's yours).
- **`sub`** — A subkey. `cv25519` is Curve25519, used for encryption. `[E]` = Encrypt.

### Listing your secret (private) keys

```bash
gpg --list-secret-keys --keyid-format long
```

Same idea, but for private keys. The shorthand is `-K` (capital K).

The output looks almost identical, but the labels change:

- **`sec`** instead of `pub` — your secret primary key
- **`ssb`** instead of `sub` — your secret subkey

If you see `sec#` (with a hash), it means the secret key material isn't on this machine
— just a reference to it. That's the setup you'd see if you moved your primary key to
an air-gapped system or a hardware token.

### Machine-readable output

```bash
gpg --list-keys --with-colons
```

This spits out colon-delimited fields, which is useful for scripting. Each line starts
with a record type (`pub`, `uid`, `fpr`, `sub`, etc.) followed by fields for validity,
key length, algorithm number, creation date, expiry, and more.

You probably won't use this day-to-day, but it's invaluable when you need to parse GPG
output in a script. The format is documented in the GnuPG source under `doc/DETAILS`.

### Checking the version

```bash
gpg --version
```

Shows the GPG version, the libgcrypt version it's linked against, and the list of
supported algorithms. Worth running once to know what you're working with. If you're on
anything older than 2.2.x, it's time to upgrade.

### Looking at the GnuPG directory

```bash
ls -la ~/.gnupg/
```

Your GPG home directory. Here's what lives there:

| Path | What it is |
|---|---|
| `pubring.kbx` | Your public keyring (the new keybox format). |
| `pubring.kbx~` | Backup of the keyring before last modification. |
| `trustdb.gpg` | The trust database — tracks how much you trust each key. |
| `private-keys-v1.d/` | Directory containing your actual private key files. Each key gets its own file, named by keygrip. |
| `openpgp-revocs.d/` | Auto-generated revocation certificates. Created at key generation time. **Keep these safe.** If your key is ever compromised, this is how you revoke it. |

---

## Part 2: Actually Using GPG

### Signing a file

```bash
# Produce a detached signature (leaves the original file intact)
gpg --armor --detach-sign file.txt
# Creates file.txt.asc

# Verify it
gpg --verify file.txt.asc file.txt
```

- `--armor` (`-a`) — Output ASCII instead of binary. Easier to paste into emails or
  commit messages.
- `--detach-sign` — Create a signature file separate from the original. Without this,
  GPG wraps the signature around the content.

### Clearsigning (inline signature)

```bash
gpg --clearsign message.txt
# Creates message.txt.asc with the signature wrapped around the text
```

This is what you see in signed emails or signed git tags — the original text is readable,
with the signature block appended. Anyone can read it, and anyone with your public key
can verify it.

### Encrypting a file

```bash
# Encrypt for a specific recipient
gpg --armor --encrypt --recipient venus@example.com secret.txt
# Creates secret.txt.asc

# Decrypt it
gpg --decrypt secret.txt.asc
```

- `--recipient` (`-r`) — Who can decrypt this. You can specify multiple `-r` flags for
  multiple recipients.
- GPG uses hybrid encryption under the hood: it generates a random session key, encrypts
  the file with that (symmetric, fast), then encrypts the session key with each
  recipient's public key.

### Encrypt + sign (the combo you usually want)

```bash
gpg --armor --encrypt --sign --recipient venus@example.com secret.txt
```

This encrypts the file *and* signs it, so the recipient knows both that only they can
read it and that it definitely came from you.

### Symmetric encryption (password-based, no keys involved)

```bash
gpg --armor --symmetric secret.txt
# Prompts for a passphrase

gpg --decrypt secret.txt.asc
# Prompts for the same passphrase
```

Useful for quick one-off encryption when you don't need public-key infrastructure. The
file is encrypted with a passphrase — anyone with the passphrase can decrypt it.

---

## Part 3: Key Management

### Exporting your public key

```bash
# To a file
gpg --armor --export venus@example.com > my-public-key.asc

# Or by key ID
gpg --armor --export 176861FD7C8280BF > my-public-key.asc
```

This is what you give to other people, upload to a keyserver, or paste into GitHub
settings.

### Exporting your private key (be careful)

```bash
gpg --armor --export-secret-keys venus@example.com > my-private-key.asc
```

You'd do this to back up your key or transfer it to another machine. **Treat this file
like a password.** Encrypt it, put it on an encrypted drive, or store it somewhere
physically secure. Delete it from disk once you're done.

### Importing someone else's key

```bash
gpg --import their-public-key.asc
```

After importing, you should verify the fingerprint through a trusted channel (in person,
over a verified phone call, etc.), then sign it to mark it as trusted:

```bash
gpg --sign-key their@email.com
```

### Editing a key (changing expiry, adding UIDs, etc.)

```bash
gpg --edit-key venus@example.com
```

This drops you into an interactive session. Useful commands inside:

- `expire` — Change the expiration date
- `adduid` — Add another name/email
- `passwd` — Change the passphrase
- `trust` — Set the trust level
- `save` — Save and exit

### Extending expiry on a key that's about to expire

```bash
gpg --edit-key venus@example.com
# At the gpg> prompt:
#   expire
#   (enter new expiry, e.g., "1y" for one year)
#   save
```

Then re-export and redistribute your public key so others get the updated expiry.

### Deleting keys

```bash
# Delete a public key
gpg --delete-key venus@example.com

# Delete a secret key (you'll be prompted to confirm)
gpg --delete-secret-key venus@example.com

# Delete both at once
gpg --delete-secret-and-public-key venus@example.com
```

---

## Part 4: Tips and Gotchas

**1. Always use the full fingerprint for verification.**
Short key IDs (8 chars) can be trivially collided. Long IDs (16 chars) are better but
still not bulletproof. The full 40-character fingerprint is what you should compare when
verifying someone's identity.

**2. Set a default key if you have multiple.**
Add this to `~/.gnupg/gpg.conf`:
```
default-key 176861FD7C8280BF
```

**3. Use `gpg-agent` and don't type your passphrase constantly.**
Modern GPG (2.1+) uses `gpg-agent` automatically. It caches your passphrase for a
configurable duration. Tweak the timeout in `~/.gnupg/gpg-agent.conf`:
```
default-cache-ttl 3600
max-cache-ttl 86400
```
That's 1 hour default, 24 hour max. Reload with `gpgconf --kill gpg-agent`.

**4. Git integration.**
To sign commits and tags:
```bash
git config --global user.signingkey 176861FD7C8280BF
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```
Now every commit gets signed automatically. GitHub shows a green "Verified" badge if you
upload your public key to your account settings.

**5. Back up your revocation certificate.**
GPG auto-generates one at `~/.gnupg/openpgp-revocs.d/<FINGERPRINT>.rev`. Copy it
somewhere safe — an encrypted USB drive, a printed QR code in a safe, whatever works.
If your key is compromised and you've lost this, you can't revoke it.

**6. Prefer subkeys for daily use.**
Your primary key (the `[SC]` one) is your identity. Your subkey (the `[E]` one) does
the actual encryption. You can create additional subkeys for signing, rotate them
independently, and even remove the primary key from your daily machine. If a subkey
is compromised, you revoke just that subkey and create a new one — your identity
(and everyone's trust in it) stays intact.

**7. Test your setup.**

Quick sanity check — encrypt something to yourself and decrypt it:
```bash
echo "hello gpg" | gpg --armor --encrypt --recipient venus@example.com | gpg --decrypt
```
If you see `hello gpg` at the end, everything works.

---

## Quick Reference

| Task | Command |
|---|---|
| List public keys | `gpg -k --keyid-format long` |
| List secret keys | `gpg -K --keyid-format long` |
| Sign a file | `gpg -a --detach-sign file.txt` |
| Verify a signature | `gpg --verify file.txt.asc file.txt` |
| Encrypt for someone | `gpg -a -e -r them@email.com file.txt` |
| Decrypt | `gpg -d file.txt.asc` |
| Export public key | `gpg -a --export you@email.com` |
| Import a key | `gpg --import key.asc` |
| Edit a key | `gpg --edit-key you@email.com` |
| Encrypt with password | `gpg -a -c file.txt` |
