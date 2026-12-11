# tigr-argon2

Argon2id password hashing (PHC string format) and BLAKE2b for Tigr. Hash a password into a storable `$argon2id$...` string and verify it later. Runs on Windows x64.

## Install

```
daomai install tigr-argon2
```

## Quick start

```tigr
from argon2_phc import phc_hash_with_salt, phc_verify

# Hash a new password (provide a random 16-byte salt in real use)
salt: list[int] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
stored: str = phc_hash_with_salt("correct-horse-battery-staple", salt)
# "$argon2id$v=19$m=19456,t=2,p=1$AQIDBA...$..."

# Verify at login time
ok: bool = phc_verify(stored, "correct-horse-battery-staple")  # True
bad: bool = phc_verify(stored, "wrong-password")               # False
```

## API

### `phc_hash_with_salt(password: str, salt: list[int]) -> str`
Hash `password` with the given 16-byte salt using Argon2id (v=19, m=19456 KiB, t=2, p=1) and return a PHC string.

### `phc_verify(stored: str, password: str) -> bool`
Parse a PHC string and verify `password` against it. Returns `False` on any parse or parameter error.

### `phc_phc_ok(s: str) -> bool`
Return `True` when `s` is a syntactically valid PHC string (shape check only, no recomputation).

### `phc_parse(s: str) -> PhcHash`
Parse a PHC string into a `PhcHash` struct. Check `result.ok` before reading fields.

### `PhcHash`
Parsed PHC string. Fields: `ok: bool`, `alg: str`, `version: int`, `names: list[str]`, `values: list[str]`, `has_salt: bool`, `salt: str`, `has_hash: bool`, `tag: list[int]`.

### `blake2b(data: list[int], outlen: int) -> list[int]`
Compute a BLAKE2b digest of `data` with output length `outlen` (1–64 bytes).

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ❌ |
| Android ARM64 | ❌ |

## License
MIT or Apache-2.0 — see LICENSE files.
