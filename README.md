# Amazon Egypt Tracker — encrypted backup

Public repository, **encrypted data**: every file under `data/` is an ENC1
envelope (AES-256-CBC + HMAC-SHA256, keys derived from one passphrase via
PBKDF2-HMAC-SHA256 with separate "enc"/"mac" labels). Nothing readable is
stored here without the passphrase.

Contents:

- `data/amazon-4000-store.json.enc` — the Amazon Project 2 price store
  (4,065 products: baselines, latest prices, alert history).
- `data/cookers-store.json.enc` — the Amazon cookers price store
  (198 freestanding gas cookers: baselines, latest prices, alert history).

`manifest.json` is plaintext on purpose: it lists each original file name,
its size, and the SHA-256 of its *plaintext*, so a restore can be verified
byte-for-byte after decryption.

Restore: decrypt `data/*.enc` with `tools/enc1.py` (passphrase from the
`BACKUP_PASSPHRASE` environment variable) and check every SHA-256 against
this manifest. Integrity is re-checked every 6 hours by the
`backup-integrity` workflow, which decrypts every file and hash-checks it
against `manifest.json`.
