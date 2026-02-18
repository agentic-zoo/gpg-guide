---
title: "Using GPG Programmatically: C, Python, and Node.js"
description: "GPGME in C, python-gnupg and GPGME bindings in Python, openpgp.js and subprocess spawning in Node.js."
part: 5
slug: programmatic-gpg
---

At some point you'll want GPG in an application, not just a terminal. Maybe you're
building an encrypted file vault, verifying package signatures in a CI pipeline, or
adding PGP-encrypted email to a web app.

There are two fundamental approaches:

1. **Bind to the GPGME library** — the official C API that GnuPG provides
2. **Shell out to the `gpg` CLI** — spawn `gpg` as a subprocess

Each language ecosystem has libraries for both. Let's go through them.

---

## C: GPGME (the official API)

**GPGME** (GnuPG Made Easy) is the canonical way to use GPG from code. It's a C library
maintained by the GnuPG project itself. It wraps the `gpg` binary behind a clean API —
so it still needs GPG installed, but you don't have to parse CLI output.

### Install

```bash
# Debian/Ubuntu
sudo apt install libgpgme-dev

# Fedora
sudo dnf install gpgme-devel

# macOS
brew install gpgme
```

### Example: encrypt a string

```c
#include <stdio.h>
#include <string.h>
#include <gpgme.h>

int main(void) {
    gpgme_ctx_t ctx;
    gpgme_data_t plaintext, ciphertext;
    gpgme_key_t key;
    gpgme_error_t err;

    // Required: check version (also initializes the library)
    gpgme_check_version(NULL);

    // Create a context
    err = gpgme_new(&ctx);
    if (err) { fprintf(stderr, "gpgme_new: %s\n", gpgme_strerror(err)); return 1; }

    // Use ASCII armor output
    gpgme_set_armor(ctx, 1);

    // Look up the recipient's key
    err = gpgme_get_key(ctx, "venus@example.com", &key, 0);
    if (err) { fprintf(stderr, "get_key: %s\n", gpgme_strerror(err)); return 1; }

    // Prepare plaintext
    const char *message = "Hello from C!";
    gpgme_data_new_from_mem(&plaintext, message, strlen(message), 0);
    gpgme_data_new(&ciphertext);

    // Encrypt
    gpgme_key_t keys[] = { key, NULL };
    err = gpgme_op_encrypt(ctx, keys, GPGME_ENCRYPT_ALWAYS_TRUST, plaintext, ciphertext);
    if (err) { fprintf(stderr, "encrypt: %s\n", gpgme_strerror(err)); return 1; }

    // Read out the result
    gpgme_data_seek(ciphertext, 0, SEEK_SET);
    char buf[4096];
    ssize_t n;
    while ((n = gpgme_data_read(ciphertext, buf, sizeof(buf))) > 0) {
        fwrite(buf, 1, n, stdout);
    }

    // Cleanup
    gpgme_key_release(key);
    gpgme_data_release(plaintext);
    gpgme_data_release(ciphertext);
    gpgme_release(ctx);
    return 0;
}
```

### Compile and run

```bash
gcc -o encrypt_example encrypt_example.c $(gpgme-config --cflags --libs)
./encrypt_example
```

### Example: decrypt

```c
gpgme_data_t cipher_in, plain_out;
gpgme_data_new_from_file(&cipher_in, "secret.asc", 1);
gpgme_data_new(&plain_out);

err = gpgme_op_decrypt(ctx, cipher_in, plain_out);
// gpg-agent handles the passphrase prompt
```

### Example: verify a signature

```c
gpgme_data_t sig, signed_data;
gpgme_data_new_from_file(&sig, "file.sig", 1);
gpgme_data_new_from_file(&signed_data, "file.txt", 1);

err = gpgme_op_verify(ctx, sig, signed_data, NULL);
gpgme_verify_result_t result = gpgme_op_verify_result(ctx);

if (result->signatures->status == GPG_ERR_NO_ERROR) {
    printf("Good signature from %s\n", result->signatures->fpr);
}
```

### GPGME key points

- Always call `gpgme_check_version(NULL)` first — it initializes the library.
- GPGME talks to `gpg` / `gpg-agent` behind the scenes. It doesn't implement crypto
  itself.
- Passphrase entry goes through `pinentry` / `gpg-agent`, same as CLI usage.
- Thread-safe as long as each thread has its own context (`gpgme_ctx_t`).
- [Full API docs](https://gnupg.org/software/gpgme/index.html)

---

## Python

Python has two main options, and they take very different approaches.

### Option 1: `python-gnupg` (subprocess wrapper)

This is the most popular choice. It spawns the `gpg` binary as a subprocess and parses
its output. No compiled dependencies — just needs `gpg` installed.

```bash
pip install python-gnupg
```

```python
import gnupg

gpg = gnupg.GPG()

# List keys
public_keys = gpg.list_keys()
private_keys = gpg.list_keys(True)  # True = secret keys

for key in public_keys:
    print(f"{key['uids'][0]} — {key['fingerprint']}")

# Encrypt a string
encrypted = gpg.encrypt(
    "Hello from Python!",
    recipients=["venus@example.com"],
    armor=True,
)
print(str(encrypted))  # ASCII-armored ciphertext

# Decrypt
decrypted = gpg.decrypt(str(encrypted))
print(decrypted.data.decode())  # b"Hello from Python!"

# Encrypt a file
with open("secret.txt", "rb") as f:
    encrypted = gpg.encrypt_file(f, recipients=["venus@example.com"],
                                  output="secret.txt.gpg")

# Decrypt a file
with open("secret.txt.gpg", "rb") as f:
    decrypted = gpg.decrypt_file(f, output="secret.txt.decrypted")

# Sign
signed = gpg.sign("I wrote this.", keyid="176861FD7C8280BF")
print(str(signed))

# Verify
verified = gpg.verify(str(signed))
if verified:
    print(f"Good signature from {verified.fingerprint}")

# Import / export keys
key_data = gpg.export_keys("venus@example.com", armor=True)
import_result = gpg.import_keys(key_data)

# Generate a key (programmatically)
input_data = gpg.gen_key_input(
    key_type="eddsa",
    key_curve="ed25519",
    subkey_type="ecdh",
    subkey_curve="cv25519",
    name_real="Bot Account",
    name_email="bot@example.com",
    expire_date="2025-12-31",
)
key = gpg.gen_key(input_data)
print(f"Generated key: {key.fingerprint}")
```

#### Bulk operations in Python

```python
import gnupg
from pathlib import Path

gpg = gnupg.GPG()

# Decrypt all .gpg files in a directory
encrypted_dir = Path("/path/to/encrypted")
output_dir = Path("/path/to/decrypted")
output_dir.mkdir(exist_ok=True)

for f in encrypted_dir.glob("*.gpg"):
    with open(f, "rb") as fh:
        result = gpg.decrypt_file(fh, output=str(output_dir / f.stem))
        if result.ok:
            print(f"Decrypted: {f.name}")
        else:
            print(f"FAILED: {f.name} — {result.status}")
```

### Option 2: `gpg` (GPGME bindings)

This is the official Python binding for GPGME — the same C library from the previous
section. It's faster and more "correct," but harder to install (needs GPGME dev
headers).

```bash
# Install the C library first
sudo apt install libgpgme-dev

# Then the Python bindings
pip install gpg
```

```python
import gpg

# Encrypt
with gpg.Context(armor=True) as c:
    recipient = c.get_key("venus@example.com")
    plaintext = b"Hello from GPGME Python!"
    ciphertext, _, _ = c.encrypt(plaintext, recipients=[recipient])
    print(ciphertext.decode())

# Decrypt
with gpg.Context() as c:
    plaintext, decrypt_result, verify_result = c.decrypt(ciphertext)
    print(plaintext.decode())

# Sign
with gpg.Context(armor=True) as c:
    signed, _ = c.sign(b"I wrote this.")
    print(signed.decode())
```

### Which Python library should I use?

| | `python-gnupg` | `gpg` (GPGME) |
|---|---|---|
| Install | `pip install python-gnupg` | Needs GPGME C library + `pip install gpg` |
| How it works | Subprocess (`gpg` CLI) | C bindings (GPGME) |
| Speed | Slower (process spawn per op) | Faster (in-process) |
| Portability | Anywhere `gpg` exists | Needs GPGME headers at build time |
| API style | Pythonic, simple | Lower-level, mirrors C API |
| Best for | Scripts, apps, most use cases | High-throughput, embedded systems |

**For most people: use `python-gnupg`.** It's simpler, installs cleanly, and works
everywhere GPG does.

---

## Node.js

### Option 1: `openpgp` (pure JavaScript, no GPG needed)

This is the big one in the JS ecosystem. **`openpgp.js`** is a complete, standalone
OpenPGP implementation in JavaScript. It does NOT use the system's `gpg` binary at
all — it implements the crypto natively.

```bash
npm install openpgp
```

```javascript
const openpgp = require('openpgp');

// ---- Generate a key pair ----
async function generateKey() {
    const { privateKey, publicKey } = await openpgp.generateKey({
        type: 'ecc',
        curve: 'curve25519',
        userIDs: [{ name: 'Venus', email: 'venus@example.com' }],
        passphrase: 'super-secret',
    });
    console.log(publicKey);   // ASCII-armored public key
    console.log(privateKey);  // ASCII-armored private key
    return { privateKey, publicKey };
}

// ---- Encrypt ----
async function encrypt(publicKeyArmored, text) {
    const publicKey = await openpgp.readKey({ armoredKey: publicKeyArmored });

    const encrypted = await openpgp.encrypt({
        message: await openpgp.createMessage({ text }),
        encryptionKeys: publicKey,
    });
    return encrypted; // ASCII-armored ciphertext
}

// ---- Decrypt ----
async function decrypt(privateKeyArmored, passphrase, ciphertext) {
    const privateKey = await openpgp.decryptKey({
        privateKey: await openpgp.readPrivateKey({ armoredKey: privateKeyArmored }),
        passphrase,
    });

    const message = await openpgp.readMessage({ armoredMessage: ciphertext });
    const { data } = await openpgp.decrypt({
        message,
        decryptionKeys: privateKey,
    });
    return data;
}

// ---- Sign ----
async function sign(privateKeyArmored, passphrase, text) {
    const privateKey = await openpgp.decryptKey({
        privateKey: await openpgp.readPrivateKey({ armoredKey: privateKeyArmored }),
        passphrase,
    });

    const signed = await openpgp.sign({
        message: await openpgp.createMessage({ text }),
        signingKeys: privateKey,
    });
    return signed;
}

// ---- Verify ----
async function verify(publicKeyArmored, signedMessage) {
    const publicKey = await openpgp.readKey({ armoredKey: publicKeyArmored });
    const message = await openpgp.readMessage({ armoredMessage: signedMessage });

    const { signatures } = await openpgp.verify({
        message,
        verificationKeys: publicKey,
    });

    const isValid = await signatures[0].verified;
    console.log(`Signature valid: ${isValid}`);
    return isValid;
}

// ---- Use it ----
(async () => {
    const { privateKey, publicKey } = await generateKey();

    const ciphertext = await encrypt(publicKey, "Hello from Node.js!");
    console.log("Encrypted:", ciphertext);

    const plaintext = await decrypt(privateKey, "super-secret", ciphertext);
    console.log("Decrypted:", plaintext);
})();
```

#### Streaming (for large files)

```javascript
const fs = require('fs');

async function encryptFile(publicKeyArmored, inputPath, outputPath) {
    const publicKey = await openpgp.readKey({ armoredKey: publicKeyArmored });

    const readStream = fs.createReadStream(inputPath);
    const message = await openpgp.createMessage({ binary: readStream });

    const encrypted = await openpgp.encrypt({
        message,
        encryptionKeys: publicKey,
        format: 'binary',
    });

    const writeStream = fs.createWriteStream(outputPath);
    // In Node.js, the encrypted result is a ReadableStream
    for await (const chunk of encrypted) {
        writeStream.write(chunk);
    }
    writeStream.end();
}
```

### Option 2: Shell out to `gpg` via `child_process`

If you want to use the system keyring (your existing keys) rather than managing keys in
JS, just call the `gpg` binary:

```javascript
const { execFile } = require('child_process');
const { promisify } = require('util');
const execFileAsync = promisify(execFile);

async function encryptWithSystemGPG(recipient, plaintext) {
    const { stdout } = await execFileAsync('gpg', [
        '--batch', '--armor', '--encrypt',
        '--recipient', recipient,
    ], {
        input: plaintext,
        encoding: 'utf-8',
    });
    // stdout is the input for execFile, use spawn for piping
    return stdout;
}

// Better approach with spawn for piping stdin:
const { spawn } = require('child_process');

function gpgEncrypt(recipient, plaintext) {
    return new Promise((resolve, reject) => {
        const gpg = spawn('gpg', [
            '--batch', '--armor', '--encrypt',
            '--recipient', recipient,
        ]);

        let output = '';
        let error = '';
        gpg.stdout.on('data', (d) => output += d);
        gpg.stderr.on('data', (d) => error += d);
        gpg.on('close', (code) => {
            if (code === 0) resolve(output);
            else reject(new Error(`gpg exited ${code}: ${error}`));
        });

        gpg.stdin.write(plaintext);
        gpg.stdin.end();
    });
}
```

### Which Node.js approach should I use?

| | `openpgp` | Shell out to `gpg` |
|---|---|---|
| Dependencies | None (pure JS) | `gpg` must be installed |
| Key management | In your app (you handle storage) | System keyring (`~/.gnupg/`) |
| Portability | Runs anywhere Node runs | Needs GPG on the host |
| Performance | Good (native JS crypto) | Process spawn overhead |
| Best for | Web apps, serverless, cross-platform | CLI tools, scripts, existing keyrings |

**For web applications and anything deployed to serverless/containers: use `openpgp`.**
It's self-contained and doesn't need GPG installed.

**For scripts and tools where you already have a GPG keyring: shell out.** You get
access to all your existing keys without re-importing them.

---

## Summary: picking your approach

| Language | Library | Type | Install |
|---|---|---|---|
| **C** | GPGME | C library (official) | `apt install libgpgme-dev` |
| **Python** | `python-gnupg` | Subprocess wrapper | `pip install python-gnupg` |
| **Python** | `gpg` | GPGME bindings | `apt install libgpgme-dev && pip install gpg` |
| **Node.js** | `openpgp` | Pure JS implementation | `npm install openpgp` |
| **Node.js** | `child_process` | Subprocess (built-in) | Nothing extra |

The general rule: if you need to use the system's existing GPG keyring, use a wrapper
around the `gpg` binary (or GPGME). If you want a fully self-contained implementation
with no system dependencies, use a native library like `openpgp.js`.
