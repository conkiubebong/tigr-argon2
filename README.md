# tigr-argon2

Derive keys with Argon2 and compute BLAKE2b digests.

## Capabilities

Install with `daomai install tigr-argon2`. Imports: `argon2`, `blake2b`. Dependencies: `tigr-bytesutil`. Verified targets: Windows x64, native release build. See the [install commands and example](#import).

| Task | Public API | Source owner |
| --- | --- | --- |
| Derive a key from a password, salt and explicit memory, lane and pass costs | `argon2_hash` | `argon2_impl/kdf/argon2.tg` |
| Compute a BLAKE2b digest of a byte buffer | `blake2b` | `argon2_impl/hash/blake2b.tg` |

The key derivation API supports Argon2d (variant 0). `argon2_modes` adds Argon2d, Argon2i and Argon2id (versions 0x10 and 0x13, any lane count, associated data) with `ar_hash`, about 200 ms for the default 19 MiB parameters; `argon2_phc` parses and verifies PHC strings (`phc_verify`, `phc_parse`, `phc_phc_ok`) and builds the default Argon2id string (`phc_hash_with_salt`), checked against the Rust `argon2` 0.5.3 and `password-hash` 0.5.0 crates with golden tests in `tests/`. The BLAKE2b API accepts unkeyed input and a digest length of 1 to 64 bytes.

## Install

Run from the consumer project's directory.

```sh
daomai install tigr-bytesutil-0.1.5
daomai install tigr-argon2
```

You can also pass the ZIP URL from the [latest release](https://github.com/conkiubebong/tigr-argon2/releases/latest) to `daomai install`.

## Import

```tigr
from blake2b import blake2b
from hexcodec import bytes_to_hex

print(bytes_to_hex(blake2b([97, 98, 99], 64)))
```

Save as `app.tg` and build with `daomai build app.tg --release -o app.exe` on Windows x64. The example hashes the bytes for `abc` to a 64-byte digest.

The source tree keeps public entry files in `argon2_impl/exports/`. The release ZIP exposes the names listed above directly.

The standalone workload is in `benchmarks/argon2.tg`.

## Test

From this repository, check out any dependency repos beside it and run the release-profile test.

```sh
daomai build tests/test_argon2.tg --path . --path argon2_impl/exports --path ../tigr-bytesutil --path ../tigr-bytesutil/bytes_utils/exports --release -o module-test
./module-test
```

On Windows use `module-test.exe` for the output and executable. Verified native hosts: windows-x64.
The release-profile RFC 9106 test is the Windows acceptance check.

## Metadata and license

[update.json](update.json) records the release ZIP, SHA-256, public imports and dependencies.

[LICENSE-APACHE](LICENSE-APACHE), [LICENSE-MIT](LICENSE-MIT)
## API reference

Import symbols from `argon2` or `blake2b`, as listed below. Byte lists contain integers from 0 to 255.

| Import | API | Purpose |
| --- | --- | --- |
| `argon2` | `argon2_hash(password, salt, secret, ad, p, tag_len, m_kib, t, argon2_type)` | Derive a tag of `tag_len` bytes. `p` is the lane count, `m_kib` is the memory cost in KiB and `t` is the pass count. Pass `0` for Argon2d, the implemented variant. Use valid Argon2d parameters and keep the memory and pass counts within your application's budget. |
| `argon2` | `build_h0_input`, `h_prime`, `blake2b_into` | Serialize the initial hash inputs, expand variable-length Argon2 output or append a BLAKE2b digest to a destination list. |
| `argon2` | `argon2_g`, `gb_mix`, `gb_step`, `permute_row`, `permute_col`, `permute_p` | Mix words and apply Argon2 block compression and permutations. |
| `argon2` | `seed_lane_initial_blocks`, `fill_one_block`, `fill_memory`, `copy_block_from_memory` | Initialize or populate caller-owned lane memory and copy a block from it. |
| `argon2` | `append_all`, `le32_append`, `bytes_to_u64_words`, `words_to_bytes`, `lo32` | Append bytes or convert words and byte lists in little-endian order. `lo32` extracts the low 32 bits. |
| `blake2b` | `blake2b(data, outlen)` | Hash a complete byte list with unkeyed BLAKE2b. Supply a digest length from 1 to 64 bytes. |
| `blake2b` | `blake2b_rotr`, `blake2b_iv`, `sigma_row`, `g_mix`, `compress` | Rotate a word, return the initial vector or message permutation, mix a lane or compress a block. |
| `blake2b` | `le_bytes_to_u64`, `le_word_from`, `u64_to_le_bytes`, `words_from_block`, `byte_at` | Read or append little-endian words and load bytes and words for a message block. |

Use the import name shown in each heading. The benchmark source runs as a standalone workload.

### `blake2b`

- `blake2b_rotr(x: u64, n: int) -> u64` â€” Rotate a 64-bit word right.
- `blake2b_iv() -> Array[u64, 8]` â€” Return the eight BLAKE2b initial words.
- `sigma_row(round_idx: int) -> Array[int, 16]` â€” Return the message permutation for the requested round.
- `le_bytes_to_u64(data: list[int], offset: int) -> u64` â€” Read a full unsigned little-endian word at a byte offset.
- `u64_to_le_bytes(v: u64, out: list[int]) -> None` â€” Append an unsigned 64-bit word in little-endian order.
- `le_word_from(data: list[int], total_len: int, base: int) -> u64` â€” Read a little-endian word and zero-fill bytes beyond the message length.
- `words_from_block(data: list[int], total_len: int, block_offset: int) -> Array[u64, 16]` â€” Load the 16 little-endian words of a padded message block.
- `g_mix(v: Array[u64, 16], a: int, b: int, c: int, d: int, x: u64, y: u64) -> Array[u64, 16]` â€” Apply the BLAKE2b G mixing operation to four lanes.
- `compress(h_in: Array[u64, 8], data: list[int], total_len: int, block_offset: int, t0: u64, t1: u64, is_last: bool) -> Array[u64, 8]` â€” Compress one message block using the split byte counter and final-block flag.
- `blake2b(data: list[int], outlen: int) -> list[int]` â€” Compute an unkeyed BLAKE2b digest of the requested length.

- `byte_at(data: list[int], total_len: int, idx: int) -> int` â€” Read the byte at the given index, using zero beyond the declared length. Re-exported from `byteints`.

### `argon2`

`argon2` also re-exports `blake2b`, `blake2b_rotr` and `u64_to_le_bytes` with the contracts above.

- `append_all(dst: list[int], src: list[int]) -> None` â€” Append the source bytes to the destination list.
- `le32_append(n: int, out: list[int]) -> None` â€” Append the lower 32 bits as four little-endian bytes.
- `blake2b_into(data: list[int], outlen: int, out: list[int]) -> None` â€” Append a BLAKE2b digest to the destination list.
- `h_prime(input_bytes: list[int], outlen: int) -> list[int]` â€” Compute the Argon2 variable-length hash Hâ€².
- `bytes_to_u64_words(data: list[int]) -> list[u64]` â€” Convert complete groups of eight bytes to little-endian 64-bit words.
- `words_to_bytes(words: list[u64]) -> list[int]` â€” Encode words as little-endian bytes.
- `lo32(x: u64) -> u64` â€” Extract the low 32 bits of a word.
- `gb_mix(v: Array[u64, 16], a: int, b: int, c: int, d: int) -> Array[u64, 16]` â€” Mix four words with Argon2â€™s BlaMka operation.
- `gb_step(v: Array[u64, 16]) -> Array[u64, 16]` â€” Apply one Argon2 permutation step to 16 words.
- `permute_row(blk: list[u64], row: int) -> None` â€” Apply the permutation step to one row of the supplied block in place.
- `permute_col(blk: list[u64], c: int) -> None` â€” Apply the permutation step to one column pair in place.
- `permute_p(blk: list[u64]) -> None` â€” Apply the row and column permutations to one block in place.
- `argon2_g(x: list[u64], y: list[u64]) -> list[u64]` â€” Compress two 1 KiB Argon2 blocks into one block.
- `copy_block_from_memory(memory: list[u64], block_idx: int) -> list[u64]` â€” Copy one indexed block out of the working memory.
- `fill_one_block(memory: list[u64], p: int, lane_length: int, segment_length: int, pass_i: int, slice_i: int, lane: int, idx: int) -> None` â€” Compute and store one block for the specified lane, pass and slice.
- `fill_memory(memory: list[u64], p: int, m_prime: int, t: int) -> None` â€” Fill the supplied working memory over the requested number of passes.
- `seed_lane_initial_blocks(memory: list[u64], h0: list[int], lane: int, lane_length: int) -> None` â€” Seed the first two blocks of the specified lane from H0.
- `build_h0_input(password: list[int], salt: list[int], secret: list[int], ad: list[int], p: int, tag_len: int, m_kib: int, t: int, argon2_type: int) -> list[int]` â€” Encode the Argon2 initial hash input with its parameters and length-prefixed byte lists.
- `argon2_hash(password: list[int], salt: list[int], secret: list[int], ad: list[int], p: int, tag_len: int, m_kib: int, t: int, argon2_type: int) -> list[int]` â€” Derive an Argon2d tag from caller-provided password, salt, secret and associated data. Pass type zero.

## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

