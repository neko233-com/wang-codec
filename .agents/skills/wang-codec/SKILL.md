---
name: wang-codec
description: "Encode LEB128/ZigZag/Base58/Base62 values with exact error positions."
---

<!-- wang-library-agent-skill:v1 -->
# wang-codec

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-codec`, manifest version `0.2.0`, entry `src/Codec.wang`.
- Source revision: `42494f85092b8d728eed5d0ef92a653bc3fb9cfe` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency alias: Varint (exact b896a5717d09bc6718811b6d2b7c9575ebf692c4, transitive ByteCodec e5fda831df8bcdfb8f518cdf58fb2223ad042fce). Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Codec.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Codec = { git = "https://github.com/neko233-com/wang-codec", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Codec;`. Do not silently update an existing lock.

## Choose the API

- `Uleb128Hex(uint64)` / `DecodeUleb128Hex` use the exact new Varint dependency, return full-width unsigned value. `ZigZagEncode64(int64)->uint64` / `ZigZagDecode64(uint64)->int64` reuse the same implementation.
- `Sleb128Hex(int64)` / `DecodeSleb128Hex` accept the full signed int64 domain. All LEB decoders permit shortest canonical encodings only, reject overflow/truncation/overlong or malformed consumed hex, and return Error plus Next=-1 on failure. Success Next counts hex characters (not bytes). Trailing unconsumed bytes are not validated; odd total hex length rejected.
- Base58 Bitcoin alphabet and Base62 0-9A-Za-z preserve leading zero bytes exactly. `TryBase58EncodeHex(hex,maxBytes)` / `TryBase62EncodeHex` return typed Ok/Text/Code/ErrorAt, validate complete even-length hex; legacy string convenience returns empty on failure or valid empty. `Base58DecodeLimited(text,maxBytes,maxText)` / `Base62DecodeLimited`: caller-selected budgets 0..4096 decoded bytes, 0..8192 input characters; explicit limit errors and no partial output. Default wrappers use these hard maxima. Invalid text ErrorAt identifies the first bad ASCII symbol; hex error index is the input byte offset; limit errors use -1.
- BaseX uses quadratic byte division, intended for IDs/keys/tokens and modest data; no unbounded allocation or MB-scale claim.
- Exact dependency locks: Varint b896a5717d09bc6718811b6d2b7c9575ebf692c4; ByteCodec e5fda831df8bcdfb8f518cdf58fb2223ad042fce.

## Boundaries

- Encodings are not cryptography or authentication; preserve all explicit size and decoding errors.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/Codec.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Codec.test.wang --strict -j 1` and `CWANG=0 wang test tests/Codec.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Actual source SHA256 `ac7921b25a3c1f026d7536a3a16b44e9db170f1ebddf554ca27bd5b226f5e221`, exact strict compiler 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 CWANG=0, root/test/smoke strict, primary 8/8; earlier source revision is historical catalog provenance. No new native or cross-platform claim.
