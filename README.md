# GPG Guide Series

A collection of practical guides for learning GPG, from first key to programmatic usage.

1. **[GPG Basics: Inspecting and Using Your Keys](gpg-guide.md)**
   Commands to inspect your setup, signing, encrypting, decrypting, and key management.

2. **[Where Are My Keys, Actually?](where-are-my-keys.md)**
   What lives in `~/.gnupg/`, how it compares to SSH, and how to move keys between machines.

3. **[Sharing Keys: Keyservers, Websites, and `curl`](sharing-keys.md)**
   How to publish your public key, keyservers, GitHub/GitLab URLs, WKD, and exchanging keys with friends.

4. **[Bulk Operations: Encrypting and Decrypting at Scale](bulk-operations.md)**
   Batch processing, shell pipelines, scripting flags, and a backup rotation example.

5. **[Using GPG Programmatically: C, Python, and Node.js](programmatic-gpg.md)**
   GPGME in C, `python-gnupg` and GPGME bindings in Python, `openpgp.js` and subprocess spawning in Node.js.

6. **[Configuring GPG: `gpg.conf` and `gpg-agent.conf`](configuring-gpg.md)**
   Annotated starter configs, passphrase caching TTLs, pinentry programs, SSH agent emulation, and applying changes.

7. **[`gpg --edit-key`: Interactive Key Surgery](edit-key.md)**
   The interactive key editor — changing expiry, adding UIDs/subkeys, revoking subkeys, setting trust, expert mode, and common workflows.
