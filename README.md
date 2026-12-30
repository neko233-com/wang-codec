# wang-codec

English | [简体中文](README-CN.md)

- `Uleb128Hex(uint64)` / `DecodeUleb128Hex` use the exact new Varint dependency, return full-width unsigned value. `ZigZagEncode64(int64)->uint64` / `ZigZagDecode64(uint64)->int64` reuse the same implementation.
- `Sleb128Hex(int64)` / `DecodeSleb128Hex` accept the full signed int64 domain. All LEB decoders permit shortest canonical encodings only, reject overflow/truncation/overlong or malformed consumed hex, and return Error plus Next=-1 on failure. Success Next counts hex characters (not bytes). Trailing unconsumed bytes are not validated; odd total hex length rejected.
- Base58 Bitcoin alphabet and Base62 0-9A-Za-z preserve leading zero bytes exactly. `TryBase58EncodeHex(hex,maxBytes)` / `TryBase62EncodeHex` return typed Ok/Text/Code/ErrorAt, validate complete even-length hex; legacy string convenience returns empty on failure or valid empty. `Base58DecodeLimited(text,maxBytes,maxText)` / `Base62DecodeLimited`: caller-selected budgets 0..4096 decoded bytes, 0..8192 input characters; explicit limit errors and no partial output. Default wrappers use these hard maxima. Invalid text ErrorAt identifies the first bad ASCII symbol; hex error index is the input byte offset; limit errors use -1.
- BaseX uses quadratic byte division, intended for IDs/keys/tokens and modest data; no unbounded allocation or MB-scale claim.
- Exact dependency locks: Varint b896a5717d09bc6718811b6d2b7c9575ebf692c4; ByteCodec e5fda831df8bcdfb8f518cdf58fb2223ad042fce.

Use exact dependency alias `Codec` in the consumer and `import Codec;`. Distribution package name unchanged. Version 0.2.0 corrects incompatible invalid-input/typed API behavior; historical tags unchanged. Actual compiler 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 strict root/test/smoke source; 8/8 VM tests, smoke actual. CWANG=0, no new native claim.
