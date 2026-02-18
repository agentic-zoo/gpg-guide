---
title: "Configuring GPG: gpg.conf and gpg-agent.conf"
description: "Annotated starter configs, passphrase caching TTLs, pinentry programs, SSH agent emulation, and applying changes."
part: 6
slug: configuring-gpg
---

Every time you run `gpg`, it reads a config file. Every time `gpg-agent` starts, it
reads a different config file. Neither file exists by default — GPG just uses built-in
defaults until you create them. But once you know what goes where, a few lines of
configuration can save you from typing the same flags over and over.

---

## `gpg.conf` — Defaults for the `gpg` command

**Location:** `~/.gnupg/gpg.conf` (or `$GNUPGHOME/gpg.conf` if you've set that)

This file sets default options for the `gpg` binary. Anything you can pass as a
command-line flag, you can put here instead (minus the leading `--`).

### Creating it

```bash
touch ~/.gnupg/gpg.conf
chmod 600 ~/.gnupg/gpg.conf
```

The `chmod 600` isn't strictly required for `gpg.conf` (unlike some other files in
`~/.gnupg/`), but it's good practice — no reason for other users to read your GPG
preferences.

### A practical starter config

```ini
# ~/.gnupg/gpg.conf

# ---------- Key display ----------

# Always show long key IDs (16 hex chars instead of 8)
# Short IDs are trivially spoofable
keyid-format long

# Show full fingerprint when listing keys
with-fingerprint

# Show the keygrip (maps to filename in private-keys-v1.d/)
with-keygrip

# ---------- Keyserver ----------

# Default keyserver for --send-keys and --recv-keys
keyserver hkps://keys.openpgp.org

# Auto-fetch keys from a keyserver when verifying a signature
# from an unknown key (comment out if you want manual control)
#auto-key-retrieve

# ---------- Default key ----------

# If you have multiple secret keys, which one to sign with by default
# Use your key ID or full fingerprint
default-key 176861FD7C8280BF

# ---------- Algorithm preferences ----------

# When creating new keys, prefer these ciphers/hashes/compression
# (these are already sensible defaults in modern GPG, but explicit is nice)
personal-cipher-preferences AES256 AES192 AES
personal-digest-preferences SHA512 SHA384 SHA256
personal-compress-preferences ZLIB BZIP2 ZIP Uncompressed

# Use SHA-512 for key signatures (certifying other keys, self-signatures)
cert-digest-algo SHA512

# Default cipher for symmetric encryption (--symmetric)
s2k-cipher-algo AES256

# Default digest for passphrase-to-key derivation
s2k-digest-algo SHA512

# ---------- Behavior ----------

# Use ASCII armor by default (output base64 instead of binary)
# Uncomment if you almost always want .asc output
#armor

# Require explicit confirmation before overwriting files
# (this is the default, but worth documenting)
no-symkey-cache

# Include the key fingerprint in signatures
# Helps recipients identify which key signed a message
sig-notation issuer-fpr@notations.openpgp.fifthhorseman.net=%g

# ---------- Trust model ----------

# Standard Web of Trust (the default)
trust-model pgp

# How many marginally-trusted introductions needed to consider a key valid
# (3 is the default; increase for stricter trust requirements)
marginals-needed 3

# How many fully-trusted introductions needed
completes-needed 1
```

### What each section does

**Key display.** By default `gpg --list-keys` shows short key IDs and no fingerprints.
These options make the output more useful without having to remember extra flags every
time.

Before:
```
pub   ed25519 2026-02-18 [SC]
uid           [ultimate] Venus Linux (testing keys) <venus@example.com>
```

After:
```
pub   ed25519/176861FD7C8280BF 2026-02-18 [SC]
      1FCEDF7DF5D53497371F6A53176861FD7C8280BF
      Keygrip = E49BD54DD960C735D2904F1C1C43BCEFBF5E4762
uid                 [ultimate] Venus Linux (testing keys) <venus@example.com>
```

Much more informative at a glance.

**Keyserver.** Sets the default so you don't have to type
`--keyserver hkps://keys.openpgp.org` every time. The `auto-key-retrieve` option is
powerful but has privacy implications — it makes a network request to the keyserver
every time you verify a signature from an unknown key, which leaks information about
what messages you're receiving.

**Algorithm preferences.** Modern GPG already defaults to strong algorithms, but setting
these explicitly ensures you get AES-256 and SHA-512 even if some future update changes
the defaults. It also advertises your preferences to people encrypting to you — GPG
negotiates the strongest algorithm both parties support.

**`default-key`.** If you have multiple secret keys (work + personal, for example),
this tells GPG which one to sign with when you don't specify `--local-user`. Without
this, GPG picks the first secret key it finds.

### Options you probably shouldn't set

```ini
# DON'T do this unless you understand the implications:

# trust-model always    ← trusts every key unconditionally, defeats the purpose
# no-auto-check-trustdb ← stops GPG from updating trust calculations
# batch                 ← non-interactive mode, dangerous as a default
```

### Testing your config

After editing `gpg.conf`, there's no daemon to restart — the file is read fresh every
time you run `gpg`. Just run a command and see if it works:

```bash
gpg --list-keys
# Should now show long IDs, fingerprints, and keygrips by default
```

If you made a syntax error, GPG will tell you:

```
gpg: /home/venus/.gnupg/gpg.conf:12: invalid option "nope"
```

---

## `gpg-agent.conf` — Defaults for the passphrase agent

**Location:** `~/.gnupg/gpg-agent.conf` (or `$GNUPGHOME/gpg-agent.conf`)

The `gpg-agent` is a background daemon that:

1. Caches your passphrase so you don't re-enter it for every operation
2. Handles passphrase prompts via `pinentry` (a separate dialog program)
3. Manages private key access (in GPG 2.1+, `gpg` never touches private keys directly)

The agent starts automatically when needed. You configure it through
`gpg-agent.conf`.

### Creating it

```bash
touch ~/.gnupg/gpg-agent.conf
chmod 600 ~/.gnupg/gpg-agent.conf
```

### A practical starter config

```ini
# ~/.gnupg/gpg-agent.conf

# ---------- Passphrase caching ----------

# How long (in seconds) to cache a passphrase after it's last used
# 600 = 10 minutes (default is 600)
default-cache-ttl 1800

# Maximum time (in seconds) a passphrase stays cached, regardless of use
# 7200 = 2 hours (default is 7200)
max-cache-ttl 7200

# Same settings, but specifically for SSH keys (if using gpg-agent for SSH)
default-cache-ttl-ssh 1800
max-cache-ttl-ssh 7200

# ---------- Pinentry (passphrase prompt) ----------

# Which pinentry program to use for passphrase dialogs
# Common options:
#   pinentry-curses   — terminal-based (works over SSH)
#   pinentry-tty      — simple terminal prompt
#   pinentry-gtk-2    — GTK dialog
#   pinentry-qt       — Qt dialog
#   pinentry-gnome3   — GNOME dialog
#   pinentry-mac      — macOS native dialog (from Homebrew gpg-suite)
#
# Uncomment ONE of these (or let GPG auto-detect):
#pinentry-program /usr/bin/pinentry-curses
#pinentry-program /usr/bin/pinentry-gtk-2
#pinentry-program /usr/bin/pinentry-gnome3

# ---------- SSH agent emulation ----------

# Let gpg-agent act as an SSH agent (replaces ssh-agent)
# Your GPG authentication subkey can then be used for SSH
# Uncomment to enable:
#enable-ssh-support

# ---------- Scripting / automation ----------

# Allow loopback pinentry (required for --passphrase-fd / --passphrase-file)
# Without this, batch decryption scripts can't provide passphrases programmatically
allow-loopback-pinentry

# ---------- Logging ----------

# Uncomment to debug agent issues
#log-file /home/venus/.gnupg/gpg-agent.log
#verbose
```

### Understanding passphrase caching

The two TTL values interact like this:

```
You type your passphrase at 10:00 AM
├── default-cache-ttl: 1800 (30 min)
│   → Passphrase expires at 10:30 if not used
│   → But resets every time you use it
│       (use it at 10:25 → now expires at 10:55)
│
└── max-cache-ttl: 7200 (2 hours)
    → Hard ceiling. No matter how often you use it,
      the passphrase expires at 12:00 PM no matter what.
      You WILL be prompted again after 2 hours.
```

**For a workstation** where you're actively using GPG throughout the day:
```ini
default-cache-ttl 3600     # 1 hour idle timeout
max-cache-ttl 28800        # 8 hours hard limit (a work day)
```

**For a server** where you want tighter control:
```ini
default-cache-ttl 300      # 5 minutes
max-cache-ttl 600          # 10 minutes
```

**For a paranoid setup** (hardware token users, etc.):
```ini
default-cache-ttl 0        # never cache
max-cache-ttl 0
```

### Choosing a pinentry program

The `pinentry` is the dialog that asks for your passphrase. GPG ships with several:

```bash
# See what's installed on your system
ls /usr/bin/pinentry*
```

| Program | Where it works | Notes |
|---|---|---|
| `pinentry-curses` | Any terminal | Works over SSH. Good default for servers. |
| `pinentry-tty` | Any terminal | Simpler than curses, no arrow key support. |
| `pinentry-gtk-2` | GTK desktops | Graphical dialog. |
| `pinentry-gnome3` | GNOME | Integrates with GNOME keyring. |
| `pinentry-qt` | KDE/Qt desktops | Qt-native dialog. |
| `pinentry-mac` | macOS | Native macOS dialog (install via Homebrew). |

If you SSH into a machine and GPG tries to pop up a GTK dialog, it'll fail. Set
`pinentry-curses` on servers. On a desktop, the distro default is usually fine.

You can test which pinentry is active:

```bash
gpgconf --list-options gpg-agent | grep pinentry
```

### Using `gpg-agent` as your SSH agent

This is a neat trick. Instead of running `ssh-agent`, you can have `gpg-agent` handle
SSH keys too. Why? Because you can store SSH keys on a hardware token (YubiKey) via GPG
and use them for SSH auth.

1. Add to `gpg-agent.conf`:
   ```ini
   enable-ssh-support
   ```

2. Add to your shell's rc file (`~/.bashrc`, `~/.zshrc`):
   ```bash
   export SSH_AUTH_SOCK=$(gpgconf --list-dirs agent-ssh-socket)
   ```

3. Restart the agent:
   ```bash
   gpgconf --kill gpg-agent
   ```

4. Add your SSH key:
   ```bash
   ssh-add ~/.ssh/id_ed25519
   ```

Now `gpg-agent` manages both GPG passphrases and SSH keys, with the same caching rules.

### Applying changes

Unlike `gpg.conf`, the agent is a long-running daemon. After editing
`gpg-agent.conf`, you need to tell it to reload:

```bash
# Graceful reload (re-reads config)
gpg-connect-agent reloadagent /bye

# Nuclear option (kill it; it'll restart on next gpg use)
gpgconf --kill gpg-agent
```

### Clearing the passphrase cache manually

Sometimes you want to force a re-prompt (stepping away from your desk, etc.):

```bash
# Flush all cached passphrases
gpg-connect-agent reloadagent /bye
```

Or just lock your screen, which is probably the right answer.

---

## Where to go from here

Both files support many more options than what's listed here. The full documentation:

```bash
# All gpg options
man gpg

# All gpg-agent options
man gpg-agent

# Or the built-in option dump
gpg --dump-options
gpgconf --list-options gpg-agent
```

Start minimal. Add options only when you find yourself repeatedly typing the same flags
or hitting the same annoyance. A five-line config that you understand is better than a
fifty-line config you copied from a blog.
