# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，12267 字节，SHA-256 `e7c8b08fdeed0062ffb4fb0752e12d3eecd2a0701c7e5b4887ac03551430bd7b`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 16356 个字符的 base64 串；`base64.b64decode(...)` 后应为 12267 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `7ab4e5d151e42f887609ede1923a9586346652f0f8e3e46cd4a96363a8da688e` | 6000 | `9643b39d786e311b54396f09d4830075aff14053b8836487e4235fa6a8030012` |
| `part02.txt` | 8000 | `688ffd9608d2fb10407e3569310bbcd473187ea39bb546fc7b322a53111570ca` | 6000 | `2a0080caa51912f7c6a457abc89f78cfce84bb5e09267f0c68a7a6b3f66cdafe` |
| `part03.txt` | 356 | `120a3a3d3d410a9db7a2657fa7a2648817eb715cf03bf5bbed13a90b72fcbdc1` | 267 | `e46827c073cc2a94c41f6f40bc2b9cdf3685f9a49002ae7ced00a40e7c470ec1` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "7ab4e5d151e42f887609ede1923a9586346652f0f8e3e46cd4a96363a8da688e", "decoded_bytes": 6000, "decoded_sha256": "9643b39d786e311b54396f09d4830075aff14053b8836487e4235fa6a8030012"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "688ffd9608d2fb10407e3569310bbcd473187ea39bb546fc7b322a53111570ca", "decoded_bytes": 6000, "decoded_sha256": "2a0080caa51912f7c6a457abc89f78cfce84bb5e09267f0c68a7a6b3f66cdafe"}, {"part": "part03.txt", "chars": 356, "text_sha256": "120a3a3d3d410a9db7a2657fa7a2648817eb715cf03bf5bbed13a90b72fcbdc1", "decoded_bytes": 267, "decoded_sha256": "e46827c073cc2a94c41f6f40bc2b9cdf3685f9a49002ae7ced00a40e7c470ec1"}]
```

