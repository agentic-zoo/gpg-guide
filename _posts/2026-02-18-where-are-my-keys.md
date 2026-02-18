---
title: "Where Are My GPG Keys, Actually?"
description: "What lives in ~/.gnupg/, how it compares to SSH, GNUPGHOME, and how to move keys between machines."
part: 2
slug: where-are-my-keys
---

If you've used SSH, you know the drill: your keys live at `~/.ssh/id_ed25519` and
`~/.ssh/id_ed25519.pub`. Two files. One private, one public. Simple.

GPG is... not like that.

---

## The SSH mental model (and why it doesn't apply)

With SSH:

```
~/.ssh/
├── id_ed25519        ← private key, one file
└── id_ed25519.pub    ← public key, one file
```

You can `cat` either of them. You can `scp` them to another machine. They're just files
with PEM-encoded key material. What you see is what you get.

GPG takes a different approach. Your keys aren't stored as standalone files you can just
read. They live inside databases and structured directories managed by GPG itself.

## The actual layout

Here's what a real `~/.gnupg/` directory looks like after generating one key:

```
~/.gnupg/
├── pubring.kbx                  ← public keyring (keybox database)
├── pubring.kbx~                 ← backup of above
├── trustdb.gpg                  ← who you trust and how much
├── private-keys-v1.d/           ← private key storage
│   ├── E49BD54D...5E4762.key    ← primary key (sign/certify)
│   └── 1042E793...5C1390.key    ← subkey (encrypt)
└── openpgp-revocs.d/
    └── 1FCEDF7D...8280BF.rev   ← revocation certificate
```

Let's break each one down.

### `pubring.kbx` — The public keyring

This is a binary database (GPG calls it a "keybox") that holds all your public keys —
yours and anyone else's you've imported. You cannot just `cat` this file; it's not
human-readable.

```bash
$ file ~/.gnupg/pubring.kbx
GPG keybox database version 1, created-at Wed Feb 18 ...
```

To see what's in it, you always go through GPG:

```bash
gpg --list-keys
```

In older GPG versions (< 2.1), this was `pubring.gpg` — a different format. If you see
both files, GPG migrated from the old format but kept the original around.

### `private-keys-v1.d/` — Private keys

This is where the secret key material actually lives. Each key and subkey gets its own
file, named by its **keygrip** — a hash of the key's mathematical parameters.

```bash
$ ls ~/.gnupg/private-keys-v1.d/
E49BD54DD960C735D2904F1C1C43BCEFBF5E4762.key
1042E793E20F6194900444F87AF204F97B5C1390.key
```

Those filenames look random, but they map directly to your keys. You can see the mapping
with:

```bash
$ gpg --list-keys --with-keygrip
pub   ed25519 2026-02-18 [SC]
      1FCEDF7DF5D53497371F6A53176861FD7C8280BF
      Keygrip = E49BD54DD960C735D2904F1C1C43BCEFBF5E4762    ← primary key file
uid           [ultimate] Venus Linux (testing keys) <venus@example.com>
sub   cv25519 2026-02-18 [E]
      Keygrip = 1042E793E20F6194900444F87AF204F97B5C1390    ← subkey file
```

These `.key` files are managed by `gpg-agent`, not by `gpg` directly. They're encrypted
with your passphrase (if you set one). You should **never** manually edit, move, or
delete files in this directory. Always use `gpg` commands.

### `openpgp-revocs.d/` — Revocation certificates

When you generate a key, GPG automatically creates a revocation certificate here. The
filename is your full fingerprint with a `.rev` extension.

```
1FCEDF7DF5D53497371F6A53176861FD7C8280BF.rev
```

This file is your emergency brake. If your private key is ever compromised, you publish
this revocation certificate to tell the world "don't trust this key anymore." It works
even if you've lost access to the private key — that's the whole point.

**Back this up somewhere separate from your main machine.** Encrypted USB drive, safe
deposit box, printed on paper — whatever your threat model calls for.

### `trustdb.gpg` — The trust database

Tracks your trust decisions: which keys you've verified, how much you trust their owners
to verify *other* keys, etc. This is the machinery behind the Web of Trust.

Not something you'd ever edit manually. GPG manages it through `--edit-key` and
`--sign-key`.

---

## `GNUPGHOME`: Pointing GPG somewhere else

By default, GPG looks for everything in `~/.gnupg/`. But that's just a default — you
can override it with the `GNUPGHOME` environment variable.

```bash
export GNUPGHOME=/path/to/other/gnupg-dir
```

After this, every `gpg` command in that shell session uses `/path/to/other/gnupg-dir`
instead of `~/.gnupg/`. Different keyring, different keys, different trust database —
a completely separate GPG identity.

### Why would you do this?

**Testing without touching your real keys.** You want to experiment with GPG — generate
throwaway keys, test encryption workflows — without polluting your main keyring.

```bash
export GNUPGHOME=$(mktemp -d)
gpg --quick-gen-key "Test User <test@example.com>"
# experiment freely...
rm -rf "$GNUPGHOME"   # clean up, no trace left
```

**Multiple identities.** Maybe you have a work GPG setup and a personal one, with
different keys and different trust policies. Instead of cramming everything into one
keyring:

```bash
# In your shell config
alias gpg-work='GNUPGHOME=~/.gnupg-work gpg'
alias gpg-personal='GNUPGHOME=~/.gnupg gpg'
```

Now `gpg-work --list-keys` and `gpg-personal --list-keys` show completely different
keyrings.

**Shared/service accounts.** A CI/CD pipeline or a system service might need its own
GPG keyring that isn't tied to any user's home directory:

```bash
# In a systemd unit or CI config
Environment=GNUPGHOME=/opt/myapp/gpg
```

**Portable keyrings.** Put your GPG home on an encrypted USB stick:

```bash
export GNUPGHOME=/media/usb/gnupg
gpg --list-secret-keys   # uses keys from the USB drive
```

Unplug the drive and the keys are physically gone from the machine.

**Containers and sandboxing.** When running GPG in Docker, you typically mount a
volume and point `GNUPGHOME` at it rather than assuming anything about the container's
home directory:

```dockerfile
ENV GNUPGHOME=/gpg
VOLUME /gpg
```

### How to check what GPG is currently using

```bash
gpgconf --list-dirs homedir
```

This prints the active home directory, accounting for `GNUPGHOME`. Useful in scripts
to confirm you're pointing at the right place.

### Gotcha: `gpg-agent` and `GNUPGHOME`

The `gpg-agent` daemon also respects `GNUPGHOME`. But if you have a system-level agent
already running (pointing at `~/.gnupg`), and you set `GNUPGHOME` to somewhere else,
you might end up talking to the wrong agent. If things get weird:

```bash
# Kill the current agent
gpgconf --kill gpg-agent

# Restart it (it'll pick up the current GNUPGHOME)
gpg-agent --daemon
```

Or set it explicitly per-session:

```bash
GNUPGHOME=/my/other/dir gpgconf --kill gpg-agent
GNUPGHOME=/my/other/dir gpg --list-keys    # agent restarts with new home
```

### One-off commands without exporting

You don't have to `export` the variable. You can prefix a single command:

```bash
GNUPGHOME=/tmp/test-gpg gpg --list-keys
```

This affects only that one invocation. Your shell's environment stays untouched.

### The `--homedir` flag (alternative to the env var)

GPG also accepts the home directory as a command-line flag:

```bash
gpg --homedir /path/to/other/gnupg-dir --list-keys
```

Same effect as `GNUPGHOME`, but per-command. The env var is usually more convenient when
you want to affect multiple commands.

Precedence: `--homedir` beats `GNUPGHOME` beats the compiled-in default (`~/.gnupg`).

---

## So how do I move my keys?

Since the keys aren't simple files you can copy, GPG gives you export commands:

```bash
# Export public key (safe to share with anyone)
gpg --armor --export venus@example.com > my-key.pub.asc

# Export private key (guard with your life)
gpg --armor --export-secret-keys venus@example.com > my-key.secret.asc
```

On the other machine:

```bash
gpg --import my-key.pub.asc
gpg --import my-key.secret.asc
```

The `--armor` flag outputs ASCII (base64-encoded). Without it you get raw binary, which
also works but is harder to paste or email.

### What about just copying `~/.gnupg/`?

You *can* copy the entire `~/.gnupg/` directory to another machine and it'll mostly
work, assuming both machines run the same (or similar) GPG versions. But it's brittle —
different GPG versions use different internal formats. The export/import path is the
supported way.

---

## Quick comparison

| | SSH | GPG |
|---|---|---|
| Key location | `~/.ssh/id_*` | `~/.gnupg/private-keys-v1.d/*.key` |
| Public key | `~/.ssh/id_*.pub` | Inside `~/.gnupg/pubring.kbx` |
| File format | PEM text (human-readable) | Binary databases (not human-readable) |
| How to view | `cat ~/.ssh/id_ed25519.pub` | `gpg --list-keys` |
| How to export | `cat` the file | `gpg --armor --export` |
| How to transfer | `scp` the file | `gpg --export` → `gpg --import` |
| Key management | Manual (just files) | Managed by GPG (keyring + agent) |

The key takeaway: with SSH, *you* manage the files. With GPG, *GPG* manages the files
and you interact through commands.
