> **Moved.** This guard is now `knead` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# knead

**Encryption keys derived from passwords with a salted KDF — a shared, password-leaking key proven blocked both ways in CI.**

Turning a password into an AES key by padding or truncating its bytes gives a key
that is low-entropy, **unsalted**, and *deterministic across users*: two accounts
with the same password share a key, and the key literally **contains** the
password. `knead` shows both failures, then shows PBKDF2-HMAC-SHA256 with a
per-user salt and a large iteration count fixing them — on every push, against the
real `hashlib`.

```
derive_unsafe("hunter2")  (user A) == derive_unsafe("hunter2") (user B)  → SHARED KEY (the risk)
b"hunter2" in derive_unsafe("hunter2")                                    → KEY LEAKS THE PASSWORD (the risk)
derive_safe("hunter2", saltA) != derive_safe("hunter2", saltB)            → per-user keys
b"hunter2" not in derive_safe("hunter2", saltA);  len == 32               → password-free, full length
derive_safe("hunter2", saltA) == derive_safe("hunter2", saltA)            → reproducible (can decrypt)
```

## How it works

[`knead.py`](knead.py):

- **`derive_safe(password, salt, iterations=200000)`** —
  `hashlib.pbkdf2_hmac("sha256", password, salt, iterations, dklen=32)`: a
  per-user salt separates identical passwords, the iteration count makes brute
  force expensive, and the output is a full 256-bit key that doesn't reveal the
  password. A salt under 16 bytes is rejected.
- **`derive_unsafe`** — pads the password to 32 bytes, included only to
  demonstrate the shared, password-leaking key.

## Run it

Requires Docker.

```bash
bash tests/run_kdf.sh
```

Expected tail:

```
 knead key derivation: 8 passed, 0 failed
```

## Layout

```
knead.py            derive_safe (PBKDF2 + salt) + derive_unsafe (the demo)
tests/test_knead.py the two-way proof (padded key shared + leaks password, then salted KDF per-user/password-free/reproducible)
tests/run_kdf.sh    runs it in a pinned Python image against real hashlib
.github/workflows/  CI: the key-derivation proof + shellcheck
```

## Limits (what this does and does not prove)

- **Store and reuse the per-user salt; keep iterations high.** The salt isn't
  secret but must be saved to re-derive the key for decryption; raise the
  iteration count over time. For new designs, Argon2id or scrypt are
  memory-hard and preferable to PBKDF2 (companion `brine` Argon2 repo covers
  password *storage*).
- **Key derivation ≠ password storage ≠ encryption.** This produces an
  encryption key; pair it with an authenticated cipher so ciphertext can't be
  tampered (companion `obscura` AES-GCM repo), and never reuse a key/nonce pair.
- **A weak password still limits you.** A KDF slows brute force but can't rescue
  `123456`; combine with a breach/strength check (companion `winnow` repo).
- **`derive_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
