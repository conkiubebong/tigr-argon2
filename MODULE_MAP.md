# Module map

Generated from the current .tg source tree for **tigr-argon2**.

- Distribution/import identifiers: `argon2, blake2b`

## Capabilities

Install with `daomai install tigr-argon2`. Imports: `argon2`, `blake2b`. Dependencies: `tigr-bytesutil`. Verified targets: Windows x64, native release build. See the [install commands and example](README.md#import).

| Task | Public API | Source owner |
| --- | --- | --- |
| Derive a key from a password, salt and explicit memory, lane and pass costs | `argon2_hash` | `argon2_impl/kdf/argon2.tg` |
| Compute a BLAKE2b digest of a byte buffer | `blake2b` | `argon2_impl/hash/blake2b.tg` |

The key derivation API supports Argon2d (variant 0). The BLAKE2b API accepts unkeyed input and a digest length of 1 to 64 bytes.

| Argon2d/i/id tag with version, lanes and associated data | `ar_hash` | `argon2_modes.tg` |
| Parse and verify PHC strings, build the default Argon2id string | `phc_parse`, `phc_verify`, `phc_hash_with_salt` | `argon2_phc.tg` |

## Source ownership

- `argon2_modes.tg`, `argon2_phc.tg`

- `argon2.tg`
- `blake2b.tg`
- `argon2_impl/hash/blake2b.tg`
- `argon2_impl/kdf/argon2.tg`

## Public API

- `argon2_impl/hash/blake2b.tg` â€” `blake2b_iv()`
- `argon2_impl/hash/blake2b.tg` â€” `blake2b_rotr(x: u64, n: int)`
- `argon2_impl/hash/blake2b.tg` â€” `blake2b(data: list[int], outlen: int)`
- `argon2_impl/hash/blake2b.tg` â€” `compress(h_in: Array[u64, 8], data: list[int], total_len: int, block_offset: int, t0: u64, t1: u64, is_last: bool)`
- `argon2_impl/hash/blake2b.tg` â€” `g_mix(v: Array[u64, 16], a: int, b: int, c: int, d: int, x: u64, y: u64)`
- `argon2_impl/hash/blake2b.tg` â€” `le_bytes_to_u64(data: list[int], offset: int)`
- `argon2_impl/hash/blake2b.tg` â€” `le_word_from(data: list[int], total_len: int, base: int)`
- `argon2_impl/hash/blake2b.tg` â€” `sigma_row(round_idx: int)`
- `argon2_impl/hash/blake2b.tg` â€” `u64_to_le_bytes(v: u64, out: list[int])`
- `argon2_impl/hash/blake2b.tg` â€” `words_from_block(data: list[int], total_len: int, block_offset: int)`
- `argon2_impl/kdf/argon2.tg` â€” `append_all(dst: list[int], src: list[int])`
- `argon2_impl/kdf/argon2.tg` â€” `argon2_g(x: list[u64], y: list[u64])`
- `argon2_impl/kdf/argon2.tg` â€” `argon2_hash(password: list[int], salt: list[int], secret: list[int], ad: list[int], p: int, tag_len: int, m_kib: int, t: int, argon2_type: int)`
- `argon2_impl/kdf/argon2.tg` â€” `blake2b_into(data: list[int], outlen: int, out: list[int])`
- `argon2_impl/kdf/argon2.tg` â€” `build_h0_input(password: list[int], salt: list[int], secret: list[int], ad: list[int], p: int, tag_len: int, m_kib: int, t: int, argon2_type: int)`
- `argon2_impl/kdf/argon2.tg` â€” `bytes_to_u64_words(data: list[int])`
- `argon2_impl/kdf/argon2.tg` â€” `copy_block_from_memory(memory: list[u64], block_idx: int)`
- `argon2_impl/kdf/argon2.tg` â€” `fill_memory(memory: list[u64], p: int, m_prime: int, t: int)`
- `argon2_impl/kdf/argon2.tg` â€” `fill_one_block(memory: list[u64], p: int, lane_length: int, segment_length: int, pass_i: int, slice_i: int, lane: int, idx: int)`
- `argon2_impl/kdf/argon2.tg` â€” `gb_mix(v: Array[u64, 16], a: int, b: int, c: int, d: int)`
- `argon2_impl/kdf/argon2.tg` â€” `gb_step(v: Array[u64, 16])`
- `argon2_impl/kdf/argon2.tg` â€” `h_prime(input_bytes: list[int], outlen: int)`
- `argon2_impl/kdf/argon2.tg` â€” `le32_append(n: int, out: list[int])`
- `argon2_impl/kdf/argon2.tg` â€” `lo32(x: u64)`
- `argon2_impl/kdf/argon2.tg` â€” `permute_col(blk: list[u64], c: int)`
- `argon2_impl/kdf/argon2.tg` â€” `permute_p(blk: list[u64])`
- `argon2_impl/kdf/argon2.tg` â€” `permute_row(blk: list[u64], row: int)`
- `argon2_impl/kdf/argon2.tg` â€” `seed_lane_initial_blocks(memory: list[u64], h0: list[int], lane: int, lane_length: int)`
- `argon2_impl/kdf/argon2.tg` â€” `words_to_bytes(words: list[u64])`

## Dependencies

- `argon2.tg` â†’ `argon2_impl.kdf.argon2`
- `argon2.tg` â†’ `blake2b`
- `blake2b.tg` â†’ `argon2_impl.hash.blake2b`
- `blake2b.tg` â†’ `byteints`
- `argon2_impl/hash/blake2b.tg` â†’ `byteints`
- `argon2_impl/kdf/argon2.tg` â†’ `blake2b`
