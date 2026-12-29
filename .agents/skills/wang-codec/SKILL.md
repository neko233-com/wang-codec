---
name: wang-codec
description: "Encode LEB128/ZigZag/Base58/Base62 values with exact error positions."
---

<!-- wang-library-agent-skill:v1 -->
# wang-codec

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-codec`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `42494f85092b8d728eed5d0ef92a653bc3fb9cfe` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `codec = { git = "https://github.com/neko233-com/wang-codec", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import codec;`. Do not silently update an existing lock.

## Choose the API

`Uleb128Hex`, `DecodeUleb128Hex`, `Sleb128Hex`, `Base58EncodeHex`, `Base62Decode`

- Inspect decoder Ok/ErrorAt and Next, distinguish leading zero bytes and bounded integer ranges.

## Boundaries

- Signed ten-byte int64 extremes have documented limits; BaseX quadratic cost unsuitable for large blobs.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Codec.test.wang`.
- Example from repo root: `wang test tests/Codec.test.wang --strict -j 1` and `wang test tests/Codec.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
