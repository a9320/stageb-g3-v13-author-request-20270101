# CHUNKS_MANIFEST · givegpt.rar · base64 分块（10 块）

**目标文件**：`givegpt.rar`，57428 字节，SHA-256 `a0d62459d456d5a050cf7074cca791628781d314191cc708d7542348e18b537d`。
**拼法**：按 part01 → part10 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 76572 个字符的 base64 串；`base64.b64decode(...)` 后应为 57428 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `e205596358b2306430affffd93c272ff230416cfe1621c4c7479ed92ee25281e` | 6000 | `a6b3c895c6ef9a38e48a6fb1dcf6f612d8639ff6b6ac76658126df8c22083ed4` |
| `part02.txt` | 8000 | `7ae57ee88fe50f3c7fa4f114664cb124b09a332e55669d0b42e1e49734471755` | 6000 | `d47b773ec7a4df3ca24b29beaaa6680911ee0f292ca79101dd42a7b4a2431b8b` |
| `part03.txt` | 8000 | `5d11093f88c2c44c077d623ac87b7f4d8c046d9e9af979b13d3823bef679bb9b` | 6000 | `aa6dbbcf29491a590bbeeb98db76896cae9c2905816202b12be4f0e2d56ffcd4` |
| `part04.txt` | 8000 | `658d894f5e5b9472c87b6040d85dab8c62d4f7af5108866ecd8e600f53768853` | 6000 | `62e7cfff78fdb542da0dcc6733526ea1e34041de31370a764f8168c9cb7c3861` |
| `part05.txt` | 8000 | `ef0da9f4602528771d62529565dedec13d7fe69c4d8defb8a987741e0fc7f870` | 6000 | `b91874d8a005ec78536dcf507901dbf560fd6b4f836825a339330edc0011acec` |
| `part06.txt` | 8000 | `883d309966e3ba969753766dc65174e2109bfb72e65df35afedf3edf78a6326f` | 6000 | `cf4a9bd73878fc945b12b7260bec30176caa34246de9e63364959a86b9bd914d` |
| `part07.txt` | 8000 | `edd289619f8809badc7ecb83c2be5a4cd84b80fb5246547ae8d0174a933eb55a` | 6000 | `f4c16285d32795e23671c307ba8789d111ce120b4babda68970d666fbcb9aa22` |
| `part08.txt` | 8000 | `caed9c7de44305f21b3960e5a1448d0d27592739472d0843bf6d956fee335d73` | 6000 | `ab0f8a1a1219170af5184301216f5606d2448d989f4e0d4f59aad5474faca581` |
| `part09.txt` | 8000 | `bfe801536fdff10666c7de36043133d526e057e14c5e065045208c8def04041f` | 6000 | `e472a2cf4183662a74776a68f7b8d0a8a84105a55440ca1e630cb916b932d06b` |
| `part10.txt` | 4572 | `1be9ea9fc8e682a1a030d03af432309a69d0f3f2665c0cb45c3d7d96396b9e44` | 3428 | `f801cb6267edd3ba4f4ca53ec9db46ca64b4c783af03fa989ec894802a647344` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "e205596358b2306430affffd93c272ff230416cfe1621c4c7479ed92ee25281e", "decoded_bytes": 6000, "decoded_sha256": "a6b3c895c6ef9a38e48a6fb1dcf6f612d8639ff6b6ac76658126df8c22083ed4"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "7ae57ee88fe50f3c7fa4f114664cb124b09a332e55669d0b42e1e49734471755", "decoded_bytes": 6000, "decoded_sha256": "d47b773ec7a4df3ca24b29beaaa6680911ee0f292ca79101dd42a7b4a2431b8b"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "5d11093f88c2c44c077d623ac87b7f4d8c046d9e9af979b13d3823bef679bb9b", "decoded_bytes": 6000, "decoded_sha256": "aa6dbbcf29491a590bbeeb98db76896cae9c2905816202b12be4f0e2d56ffcd4"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "658d894f5e5b9472c87b6040d85dab8c62d4f7af5108866ecd8e600f53768853", "decoded_bytes": 6000, "decoded_sha256": "62e7cfff78fdb542da0dcc6733526ea1e34041de31370a764f8168c9cb7c3861"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "ef0da9f4602528771d62529565dedec13d7fe69c4d8defb8a987741e0fc7f870", "decoded_bytes": 6000, "decoded_sha256": "b91874d8a005ec78536dcf507901dbf560fd6b4f836825a339330edc0011acec"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "883d309966e3ba969753766dc65174e2109bfb72e65df35afedf3edf78a6326f", "decoded_bytes": 6000, "decoded_sha256": "cf4a9bd73878fc945b12b7260bec30176caa34246de9e63364959a86b9bd914d"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "edd289619f8809badc7ecb83c2be5a4cd84b80fb5246547ae8d0174a933eb55a", "decoded_bytes": 6000, "decoded_sha256": "f4c16285d32795e23671c307ba8789d111ce120b4babda68970d666fbcb9aa22"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "caed9c7de44305f21b3960e5a1448d0d27592739472d0843bf6d956fee335d73", "decoded_bytes": 6000, "decoded_sha256": "ab0f8a1a1219170af5184301216f5606d2448d989f4e0d4f59aad5474faca581"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "bfe801536fdff10666c7de36043133d526e057e14c5e065045208c8def04041f", "decoded_bytes": 6000, "decoded_sha256": "e472a2cf4183662a74776a68f7b8d0a8a84105a55440ca1e630cb916b932d06b"}, {"part": "part10.txt", "chars": 4572, "text_sha256": "1be9ea9fc8e682a1a030d03af432309a69d0f3f2665c0cb45c3d7d96396b9e44", "decoded_bytes": 3428, "decoded_sha256": "f801cb6267edd3ba4f4ca53ec9db46ca64b4c783af03fa989ec894802a647344"}]
```

