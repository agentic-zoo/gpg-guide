---
title: "Sharing GPG Keys: Keyservers, Websites, and curl"
description: "How to publish your public key, keyservers, GitHub/GitLab URLs, WKD, and exchanging keys with friends."
part: 3
slug: sharing-keys
---

You've got a GPG key. Your friend has a GPG key. Now you want to exchange public keys so
you can send each other encrypted messages. How do you actually do that?

---

## The simplest way: just send the file

Export your public key and hand it over however you like:

```bash
gpg --armor --export venus@example.com > venus.pub.asc
```

That creates a text file that looks like this:

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEZ9T3TRYJKwYBBAHaRw8BAQdAmC...
(more base64)
...
-----END PGP PUBLIC KEY BLOCK-----
```

You can email it, paste it in a chat, attach it to a message — whatever works. Your
friend imports it with:

```bash
gpg --import venus.pub.asc
```

This is perfectly fine for small circles. But it doesn't scale, and your friend has to
trust that the file actually came from you.

---

## Hosting it on your website

This is a popular approach, especially among developers and sysadmins. Put your public
key on a URL you control:

```bash
# Export it
gpg --armor --export venus@example.com > pubkey.asc

# Upload to your website (however you deploy)
scp pubkey.asc myserver:/var/www/html/pubkey.asc
```

Now anyone can grab it:

```bash
curl https://venus.example.com/pubkey.asc | gpg --import
```

Or download first, inspect, then import (safer):

```bash
curl -O https://venus.example.com/pubkey.asc
cat pubkey.asc          # eyeball it
gpg --show-keys pubkey.asc  # preview without importing
gpg --import pubkey.asc     # import if it looks right
```

### Convention: `/.well-known/openpgpkey/`

There's actually a standard for this called **Web Key Directory (WKD)**. The idea is
that your email provider (or your own domain) hosts keys at a predictable URL so GPG
can fetch them automatically.

The key lives at:

```
https://example.com/.well-known/openpgpkey/hu/<hash-of-local-part>
```

If you control your domain, you can set this up so that anyone can find your key just
by knowing your email address:

```bash
gpg --locate-keys venus@example.com
```

GPG will try WKD automatically. This is the "right" way to do it if you run your own
domain, but it takes some setup.

---

## Keyservers

Keyservers are public directories of GPG keys. You upload yours, anyone can search for
it. Think of them as a phone book for public keys.

### Uploading to a keyserver

```bash
# Upload to the default keyserver
gpg --send-keys 176861FD7C8280BF

# Or specify one explicitly
gpg --keyserver hkps://keys.openpgp.org --send-keys 176861FD7C8280BF
```

### Searching and downloading from a keyserver

```bash
# Search by email
gpg --keyserver hkps://keys.openpgp.org --search-keys venus@example.com

# Fetch by key ID
gpg --keyserver hkps://keys.openpgp.org --recv-keys 176861FD7C8280BF
```

### Which keyserver should I use?

| Server | URL | Notes |
|---|---|---|
| **keys.openpgp.org** | `hkps://keys.openpgp.org` | Modern, requires email verification. Strips unverified UIDs. The recommended default. |
| **keyserver.ubuntu.com** | `hkps://keyserver.ubuntu.com` | Widely used, traditional SKS-style. No email verification. |
| **pgp.mit.edu** | `hkps://pgp.mit.edu` | The classic. Has been around forever. No verification. |

**`keys.openpgp.org`** is the modern choice. It verifies your email before publishing
your UID, which cuts down on spam and impersonation. The trade-off is that it strips
identity information from keys that haven't been verified.

You can set a default in `~/.gnupg/gpg.conf`:

```
keyserver hkps://keys.openpgp.org
```

### The catch with keyservers

Keyservers prove that a key *exists*, not that it belongs to who it claims. Anyone can
upload a key with any name and email. You still need to verify the fingerprint through
a trusted channel (in person, video call, signed message on a known account, etc.).

The exception is `keys.openpgp.org`, which does email verification — so you at least
know the person controls that email address.

---

## Other places people publish keys

### GitHub

GitHub exposes users' GPG keys at a predictable URL:

```bash
curl https://github.com/torvalds.gpg | gpg --show-keys
```

The format is `https://github.com/<username>.gpg`. This works for any GitHub user who
has added a GPG key to their account. Handy for verifying commit signatures.

### GitLab

Same idea:

```bash
curl https://gitlab.com/<username>.gpg | gpg --show-keys
```

### Keybase (mostly legacy now)

Keybase tried to solve the identity-verification problem by linking GPG keys to social
media accounts. The service still exists but hasn't been actively developed since Zoom
acquired it. If someone has a Keybase profile, you might find their key there, but it's
not something to build a workflow around in 2026.

### DNS (DANE/OPENPGPKEY records)

You can publish your key as a DNS record (OPENPGPKEY type). GPG can look it up
automatically if configured. This is niche but elegant — your key is as discoverable
as your MX record. Requires DNSSEC to be meaningful.

---

## A practical workflow for exchanging keys with a friend

**You:**
```bash
# Export your key
gpg --armor --export venus@example.com > venus.pub.asc

# Send it (email, Signal, whatever)
# Also send your fingerprint through a DIFFERENT channel
gpg --fingerprint venus@example.com
```

**Your friend:**
```bash
# Import your key
gpg --import venus.pub.asc

# Verify the fingerprint matches what you sent separately
gpg --fingerprint venus@example.com

# If it matches, sign it to mark it as verified
gpg --sign-key venus@example.com
```

Then they do the same in reverse for their key.

The reason you send the fingerprint through a *different* channel: if someone intercepts
the key file and swaps in their own key, they'd also need to compromise the second
channel to fake the fingerprint. Two channels are harder to attack than one.

---

## Can I just paste my public key in my Twitter/Mastodon bio?

Yes! A public key is *public*. There's zero risk in sharing it as widely as possible —
that's the entire point. The more places your key exists, the easier it is for people
to verify it came from you (especially if it's consistent across accounts you control).

What you should **never** share: your private key (the `--export-secret-keys` output)
or your revocation certificate.
