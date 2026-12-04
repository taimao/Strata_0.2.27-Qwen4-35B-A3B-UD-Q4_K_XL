# 01 · 下载与文件

## 1. 用 Strata 客户端下载（推荐）

1. 打开 Strata → `strata launch`（或客户端的 Launch 页）；
2. 模型选择 Qwen4-35B-A3B，量化选 **UD-Q4_K_XL**；
3. 勾选图片识别（会顺带下载 `mmproj-BF16.gguf`，约 0.84 GB）；
4. 选择模型目录 `<MODELS_DIR>\qwen4-35b-a3b\`，开始下载。

客户端会准备：

| 文件 | 大小（实测） | 来源 |
|---|---|---|
| `Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf` | 23.02 GB | 下载 |
| `Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf` | 10.73 GB | 下载（IQ4_NL engram 表） |
| `mmproj-BF16.gguf` | 0.84 GB | 下载（视觉） |
| `trunk40.gguf` | 22.47 GB | **导入时生成**（兼容主干，不是下载） |
| `expert-profile-40x256.bin` | 很小 | 生成（专家缓存画像） |
| `Qwen4-35B-A3B-MTP.strata` / `mtp-rt` | 0.35 GB 级 | 可选；本配置不用 |

以及 `<MODELS_DIR>\packs\qwen4-35b-a3b-ud-q4_k_xl\` 下的 compat 包与 tokenizer。

> `trunk40.gguf` 和 `packs\...` 是导入产物。不要手工删；如果删了，需要重新导入 GGUF。

## 2. 手动补 Q8 engram 表（可选）

默认第二片是 IQ4_NL 表（RMSE 0.0758）。想要更高精度，可下载 Q8_0 表（RMSE 0.0053）：

- 地址：`https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/main/engram/Qwen4-35B-A3B-engram-Q8_0.gguf_file`
- 大小：21.76 GB（20.27 GiB）
- SHA256（LFS oid）：`0d6fdae2bf06db3dc0275cc307f147b2b4f74d0c1406f22713a6ee45ce4e31ec`

下载并改名：

```powershell
# 任选其一：hf CLI / curl
hf download unsloth/Qwen4-35B-A3B-GGUF `
  --include "engram/Qwen4-35B-A3B-engram-Q8_0.gguf_file" `
  --local-dir "<MODELS_DIR>\qwen4-35b-a3b\hf-engram"

# 或
curl.exe -L -C - -o "<MODELS_DIR>\qwen4-35b-a3b\engram-Q8_0.gguf" `
  "https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/resolve/main/engram/Qwen4-35B-A3B-engram-Q8_0.gguf_file?download=true"
```

下载后把 `.gguf_file` 改成 `.gguf`。

**推荐做法：不替换原第二片**，只在配置的 `user_args` 里加：

```json
"--ple-gguf", "<MODELS_DIR>\\qwen4-35b-a3b\\engram-Q8_0.gguf",
"--ple-io", "direct"
```

`--ple-io direct` 让表直接从 SSD 读，不锁 20 GiB 内存；不加的话 Strata 的 residency 策略可能自动选 `ram`，启动会多约 23 秒（速度几乎一样）。

### 如果一定要替换第二片

1. 原第二片改名留底，如 `...-00002-of-00002.gguf.iq4.bak`；
2. 用 Unsloth 仓库里的 `engram/set_split.py` 给 Q8 文件盖章：

   ```text
   python set_split.py Qwen4-35B-A3B-engram-Q8_0.gguf 2 2
   ```

3. 改名成 `Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf` 放回原目录；
4. 配置里去掉 `--ple-gguf` 覆盖，重启即可。

## 3. 磁盘与内存预算

| 项 | 大小 |
|---|---|
| 两个 GGUF 分片 | 约 34 GB |
| trunk40.gguf + compat pack | 约 22 + 若干 GB |
| mmproj | 0.84 GB |
| Q8 engram（可选） | 20.27 GiB |
| **合计** | **约 70–90 GB**（含 Q8 表） |

RAM：专家 arena 约 20 GB + KV（512K，int8）约 5 GB + 运行时；16 GB 显卡建议 64 GB 以上内存，128 GB 很宽裕。

## 4. 目录示例

```text
<MODELS_DIR>\qwen4-35b-a3b\
├─ Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf
├─ Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf
├─ mmproj-BF16.gguf
├─ trunk40.gguf
├─ expert-profile-40x256.bin
├─ engram-Q8_0.gguf            ← 可选
└─ Qwen4-35B-A3B-MTP.strata    ← 本配置不用

<MODELS_DIR>\packs\qwen4-35b-a3b-ud-q4_k_xl\   ← compat 包 + tokenizer
```
