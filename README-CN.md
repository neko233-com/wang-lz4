# wang-lz4

[English](README.md) | 简体中文

纯 Wang 的 LZ4 原始块编解码：

- `Compress(data: bytes) -> bytes` / `CompressHex(hex) -> string`
- `Decompress(data: bytes, maxOutput: int64) -> Decoded` / `DecompressHex`
- `Decoded { Ok, Bytes, ErrorAt }`，带严格边界、偏移和输出上限检查。

仅支持原始 LZ4 块；不包含帧头、校验和、字典或流式解析器。
