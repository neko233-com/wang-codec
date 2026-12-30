# wang-codec

[English](README.md) | 简体中文

- Uleb128Hex(uint64)/DecodeUleb128Hex 和 ZigZagEncode64(int64)->uint64、ZigZagDecode64(uint64)->int64 复用精确 Varint 依赖，支持完整整数域。Sleb128Hex/DecodeSleb128Hex 支持 int64 最小/最大值。只接受最短规范 LEB，拒绝溢出、截断、超长及已消费的非法 hex；失败 Error、Next=-1；成功 Next 是 hex 字符数（不是字节数），未消费后缀不校验，奇数长度拒绝。
- Base58 Bitcoin 字母表及 Base62 0-9A-Za-z 保留全部前导零。TryBase58EncodeHex/TryBase62EncodeHex 结构化 Ok/Text/Code/ErrorAt，验证完整偶数长度 hex；字符串便捷接口失败/空输入均为空，非可信输入使用 Try。
- Base58DecodeLimited/Base62DecodeLimited 调用方显式选择 0..4096 解码字节及 0..8192 输入字符预算；超限错误、不返回部分结果。便捷接口使用硬上限。非法 ASCII 字符/hex 报首个错误索引，超限 -1。O(n²) 算法适合 ID/key/token，不面向大型数据。
- 精确依赖：Varint b896a5717d09bc6718811b6d2b7c9575ebf692c4、ByteCodec e5fda831df8bcdfb8f518cdf58fb2223ad042fce。

消费者使用 PascalCase 依赖名及 import `Codec`，发行包名不变。main 0.2.0 更正旧 API/非法输入；历史标签不变。实际 CWANG=0 严格编译器 19f2689062bb 检查根、测试与 smoke，VM 8/8，没有新增原生/跨平台承诺。
