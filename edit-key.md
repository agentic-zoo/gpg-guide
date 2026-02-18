# `gpg --edit-key`: The Interactive Key Surgery Tool

Most GPG commands are one-shot — you run them, they do a thing, done. `--edit-key` is
different. It drops you into an interactive shell where you can modify every aspect of a
key: change the expiry, add emails, add subkeys, revoke subkeys, change your passphrase,
set trust levels, and more.

It's powerful, a little intimidating the first time, and worth understanding.

---

## Getting in

```bash
gpg --edit-key venus@example.com
```

You can also use a key ID or fingerprint:

```bash
gpg --edit-key 176861FD7C8280BF
gpg --edit-key 1FCEDF7DF5D53497371F6A53176861FD7C8280BF
```

You'll see something like this:

```
sec  ed25519/176861FD7C8280BF
     created: 2026-02-18  expires: 2026-03-20  usage: SC
     trust: ultimate      validity: ultimate
ssb  cv25519/9DDFBFA9222E910D
     created: 2026-02-18  expires: 2026-03-20  usage: E
[ultimate] (1). Venus Linux (testing keys) <venus@example.com>

gpg>
```

That `gpg>` prompt is where you type commands. Let's go through what you can do.

---

## The commands

### Getting help

```
gpg> help
```

Prints every available command. There are a lot. Here are the ones you'll actually use:

---

### `list` — Show the key again

```
gpg> list
```

Re-displays the key with all UIDs and subkeys. Useful after making changes to see the
current state.

---

### `expire` — Change the expiration date

This is the most common operation. Your key is about to expire? Extend it.

```
gpg> expire
Changing expiration time for the primary key.
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0) 1y
Key expires at Thu 18 Feb 2027 05:03:37 PM UTC
Is this correct? (y/N) y
```

This changes the expiry **on the currently selected key**. By default that's the
primary key. To change a subkey's expiry, select it first (see below).

**Important:** changing expiry does NOT change the key itself. Your fingerprint stays
the same, existing signatures remain valid, and anyone who imports your updated key
will see the new expiry. You don't need to re-establish trust.

---

### `key N` — Select a subkey

```
gpg> key 1
```

Selects subkey number 1 (the numbering starts at 1 for subkeys, shown in the `list`
output). A selected subkey shows an asterisk:

```
ssb* cv25519/9DDFBFA9222E910D
     created: 2026-02-18  expires: 2026-03-20  usage: E
```

Now commands like `expire` apply to that subkey instead of the primary key.

```
gpg> key 0
```

Deselects all subkeys (back to operating on the primary key). You can also toggle
selection — running `key 1` again deselects it.

---

### `adduid` — Add another identity (name/email)

```
gpg> adduid
Real name: Venus Linux
Email address: venus@work.example.com
Comment: work email
You selected this USER-ID:
    "Venus Linux (work email) <venus@work.example.com>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? O
```

Now your key has two UIDs. People can encrypt to either email address and it'll work
with the same key. Useful when you have multiple email addresses (personal, work,
project-specific) and don't want separate keys for each.

---

### `uid N` — Select a UID

```
gpg> uid 2
```

Selects UID number 2 (shown in the `list` output). Selected UIDs get an asterisk.
This matters for commands like `deluid` and `primary`.

---

### `deluid` — Delete a UID

First select it, then delete it:

```
gpg> uid 2
gpg> deluid
Really remove this user ID? (y/N) y
```

Note: you can't delete the last UID. A key must have at least one.

---

### `primary` — Set the primary UID

If you have multiple UIDs, this controls which one shows up first and is considered
the "default" identity:

```
gpg> uid 2
gpg> primary
```

Now UID 2 is listed first and is the primary identity.

---

### `addkey` — Add a new subkey

This is how you add subkeys for signing, encryption, or authentication.

```
gpg> addkey
Please select what kind of key you want:
   (3) DSA (sign only)
   (4) RSA (sign only)
   (5) Elgamal (encrypt only)
   (6) RSA (encrypt only)
  (10) ECC (sign only)
  (12) ECC (encrypt only)
  (14) Existing key from card
Your selection? 10
```

If you pick ECC, it'll ask for the curve:

```
Please select which elliptic curve you want:
   (1) Curve 25519 *default*
   (4) NIST P-384
   (6) Brainpool P-256
Your selection? 1
```

Then the expiry, and you're done. The new subkey appears in the `list` output.

**Why add subkeys?** The common pattern is:

| Key | Capability | Usage |
|---|---|---|
| Primary key | Certify (C) | Sign other keys, manage UIDs. Keep offline. |
| Subkey 1 | Sign (S) | Sign files, commits, emails. |
| Subkey 2 | Encrypt (E) | Decrypt messages. |
| Subkey 3 | Authenticate (A) | SSH authentication. |

You can revoke and replace subkeys independently. If a signing subkey is compromised,
you revoke just that one and create a new one. Your primary key — and all the trust
people have placed in it — stays intact.

To create an authentication subkey (for SSH), you need expert mode:

```bash
gpg --expert --edit-key venus@example.com
```

```
gpg> addkey
   ...
   (11) ECC (set your own capabilities)
Your selection? 11

Possible actions for this ECC key: Sign Authenticate
Current allowed actions: Sign

   (S) Toggle the sign capability
   (A) Toggle the authenticate capability
   (Q) Finished

Your selection? S       ← turn off Sign
Your selection? A       ← turn on Authenticate
Your selection? Q       ← done

```

---

### `revkey` — Revoke a subkey

Select the subkey first, then revoke:

```
gpg> key 1
gpg> revkey
Do you really want to revoke this subkey? (y/N) y
Please select the reason for revocation:
  0 = No reason specified
  1 = Key has been compromised
  2 = Key is superseded
  3 = Key is no longer used
Your selection? 2
```

The subkey is now marked as revoked. It stays in the key (for audit purposes) but GPG
won't use it for any new operations. After saving, distribute your updated public key
so others see the revocation.

---

### `passwd` — Change the passphrase

```
gpg> passwd
```

Prompts for the old passphrase, then asks for the new one twice. This changes the
passphrase that protects your private key on disk. The key material itself doesn't
change — just the encryption wrapper around it.

---

### `trust` — Set the owner trust level

```
gpg> trust
Please decide how far you trust this user to correctly verify other users' keys
(by looking at passports, checking fingerprints from different sources, etc.)

  1 = I don't know or won't say
  2 = I do NOT trust
  3 = I trust marginally
  4 = I trust fully
  5 = I trust ultimately
  m = back to the main menu

Your decision? 5
```

This is about the **Web of Trust**. You're not saying "I trust this key is real" — you're
saying "I trust this person to carefully verify *other* people's keys before signing
them."

- **Ultimate** (5) — reserved for your own keys. Means "this is mine."
- **Full** (4) — you trust this person's key-verification practices completely. One
  fully-trusted signature is enough to consider a key valid.
- **Marginal** (3) — you somewhat trust them. By default, three marginally-trusted
  signatures are needed to consider a key valid.
- **Don't trust** (2) — even if they've signed a key, you don't consider it valid.
- **Don't know** (1) — no opinion.

---

### `clean` — Remove unusable stuff

```
gpg> clean
```

Strips expired or revoked signatures, and UIDs that have no valid self-signature. Good
housekeeping for keys you've imported that have accumulated cruft from keyservers.

---

### `save` — Save and exit

```
gpg> save
```

**This is critical.** Nothing is written to disk until you `save`. If you `quit` instead,
all your changes are discarded.

---

### `quit` — Exit without saving

```
gpg> quit
Save changes? (y/N) N
```

GPG will ask if you want to save. If you say no, everything you did in the session is
thrown away. Useful if you've been experimenting and want to bail out.

---

## Common workflows

### Extending a key that's about to expire

```
$ gpg --edit-key venus@example.com
gpg> expire
Key is valid for? (0) 1y
Is this correct? (y/N) y
gpg> key 1
gpg> expire
Key is valid for? (0) 1y
Is this correct? (y/N) y
gpg> save
```

Note: you extend the primary key *and* each subkey separately. Don't forget the subkeys
— an expired subkey won't be used even if the primary is still valid.

After saving, re-export and share your updated public key:

```bash
gpg --armor --export venus@example.com > venus.pub.asc
# Upload to keyserver, website, etc.
gpg --keyserver hkps://keys.openpgp.org --send-keys 176861FD7C8280BF
```

### Adding a work email to an existing key

```
$ gpg --edit-key venus@example.com
gpg> adduid
Real name: Venus Linux
Email address: v.linux@megacorp.com
Comment:
Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? O
gpg> uid 1
gpg> primary         ← keep the original email as primary
gpg> save
```

### Rotating a compromised subkey

```
$ gpg --edit-key venus@example.com
gpg> key 1           ← select the compromised subkey
gpg> revkey
Your selection? 1    ← "Key has been compromised"
gpg> addkey          ← create a replacement
  (pick algorithm, expiry, etc.)
gpg> save
```

Then distribute the updated public key. Anyone who imports it will see the old subkey
is revoked and start using the new one automatically.

### Creating a minimal "laptop key" (subkeys only)

The idea: your primary key stays on an air-gapped machine or hardware token. Your
laptop only has subkeys. If the laptop is stolen, you revoke the subkeys from your
secure machine and create new ones.

On your secure machine:

```bash
# Export just the subkeys (not the primary secret key)
gpg --armor --export-secret-subkeys venus@example.com > subkeys-only.asc
```

On your laptop:

```bash
# Import subkeys only
gpg --import subkeys-only.asc

# Verify: the primary key should show "sec#" (hash means "not present")
gpg -K
sec#  ed25519/176861FD7C8280BF    ← # = primary key is missing
ssb   cv25519/9DDFBFA9222E910D    ← subkey is present
```

You can still encrypt, decrypt, and sign with the subkeys. But you can't certify other
keys or modify your own key (add UIDs, create subkeys, etc.) — that requires the primary.

---

## Quick reference

| Command | What it does |
|---|---|
| `list` | Show the key |
| `key N` | Select subkey N (toggle) |
| `uid N` | Select UID N (toggle) |
| `expire` | Change expiry of selected key |
| `adduid` | Add a new name/email |
| `deluid` | Delete the selected UID |
| `primary` | Set selected UID as primary |
| `addkey` | Add a new subkey |
| `revkey` | Revoke the selected subkey |
| `passwd` | Change passphrase |
| `trust` | Set owner trust level |
| `clean` | Remove expired/revoked cruft |
| `save` | Save all changes and exit |
| `quit` | Exit (prompts to save) |

---

## One last thing: `--expert` mode

Some operations are hidden behind the `--expert` flag:

```bash
gpg --expert --edit-key venus@example.com
```

This unlocks:
- Setting custom capability flags on subkeys (Sign, Encrypt, Authenticate in any combo)
- Creating authentication subkeys (for SSH via `gpg-agent`)
- Choosing from a wider set of algorithms and curves
- Some other niche operations

You won't need it for everyday key management, but it's there when you do.
