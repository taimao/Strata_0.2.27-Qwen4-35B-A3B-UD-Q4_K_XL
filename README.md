# Strata 0.2.27 + Qwen4-35B-A3B UD-Q4_K_XL：16 GB 显存跑 512K 上下文

![Platform](https://img.shields.io/badge/platform-Windows%2011-0078D4)
![GPU](https://img.shields.io/badge/GPU-RTX%205070%20Ti%2016%20GB-76B900)
![Strata](https://img.shields.io/badge/Strata-0.2.27-6c5ce7)
![Context](https://img.shields.io/badge/context-512K-orange)
![Speed](https://img.shields.io/badge/decode-~120%20tok%2Fs-brightgreen)

> 一份可复现的 **Qwen4-35B-A3B（Unsloth UD-Q4_K_XL GGUF）在 16 GB 显卡上跑 512K 上下文**的 Strata 配置实录。
> 含：客户端下载/生成的文件清单、`user_args` 配置、图片识别 bug 的修复、256K vs 512K 与 IQ4 vs Q8 的实测对比。

---

## 亮点

- **512K 上下文**，16 GB 显存（RTX 5070 Ti），显存占用约 14.4 GB；
- 给系统留 **1.5 GB 显存**（`--vram-reserve-mib 1536`）；
- **图片识别可用**（mmproj-BF16，CPU 运行，不占额外显存）；
- 两套配置：**IQ4 表**（快，约 120 tok/s）与 **Q8 表**（表更准，约 110 tok/s）；
- 记录了 Strata 客户端的一个 **`--vision` 参数 bug** 及其修复方法。

## 实测结果

环境：i9-10850K / 128 GB DDR4-3200 / RTX 5070 Ti 16 GB / Windows 11 / Strata 0.2.27。

| 配置 | 热身后 decode | 显存 | 说明 |
|---|---|---|---|
| **512K + IQ4 表** | **~121.7 tok/s** | ~14.4 GB | 日常推荐 |
| 512K + Q8 表 | ~110.7 tok/s | ~14.4 GB | 表 RMSE 0.0758 → 0.0053，专名更稳 |
| 256K + IQ4 表 | ~120.9 tok/s | ~14.4 GB | 与 512K 几乎同速，故不推荐 |

测试条件：`max_tokens=512`、`temperature=0`、`reasoning_effort=off`、`--kv-resident 32768`、`--vram-reserve-mib 1536`。

## 快速开始

```text
1. Strata 客户端下载 Qwen4-35B-A3B → 选 UD-Q4_K_XL → 勾选图片识别
2. 把 configs/512k-iq4.template.json 里的占位符换成你的路径，
   放到 Strata 的配置目录（客户端只列该目录里的配置）
3. 启动：
   strata serve --profile <你的配置路径>
```

验证：

```powershell
(Invoke-RestMethod http://127.0.0.1:8080/v1/models).data[0].max_model_len   # 524288
nvidia-smi --query-gpu=memory.used,memory.total --format=csv,noheader      # 剩余约 1.5–1.9 GB
```

## 参数速查

| 参数 | 值 | 备注 |
|---|---|---|
| `--max-context` | `524288` | 512K；`.strata` 版引擎叫 `--max-ctx` |
| `--vram-reserve-mib` | `1536` | 给系统留 1.5 GB |
| `--kv` | `int8` | 512K KV 约 5 GiB |
| `--kv-resident` | `32768` | 32K 后的 KV 放内存，显存让给专家缓存；**别设 0** |
| `--expert-cache` | `auto` | 按剩余显存自动定槽位 |
| `--prefill` | `4096` | 默认推荐 |
| `--ple-io` | `direct` | 仅 Q8 表时加，避免锁 20 GiB 内存 |
| MTP | `off` | 实测负收益 |
| `reasoning_budget_tokens`（可选） | `0` 或 `4096` | 默认不用加：`answer_room` 会自动留回答空间；仅当出现“想满 max_tokens 没有答案”时再加 |

## 图片识别 bug（必看）

勾选图片识别后加载失败，日志报：

```text
unknown argument: ...Qwen4-35B-A3B-Vision.strata
```

原因：客户端给 GGUF 引擎写了 `--vision <路径>`，但 GGUF 引擎的 `--vision` 是**布尔开关**，不接路径。

修复：从配置的 `args` / `args_written` 里删掉 `--vision` 及其后路径，**保留 `"vision"` 配置块**；启动时 serve 会自动补裸 `--vision`。

> 修好后不要再在 UI 里勾/取消图片识别，否则会被写回坏参数。

## 目录

```text
.
├─ README.md
├─ configs/
│  ├─ 512k-iq4.template.json    # 512K + IQ4（默认）
│  └─ 512k-q8.template.json     # 512K + Q8 + --ple-io direct
└─ docs/
   ├─ 01-downloads.md           # 文件清单、Q8 表下载/替换
   ├─ 02-config.md              # args / user_args、参数与排错
   ├─ 03-vision-bug.md          # 图片识别 bug 复现与修复
   ├─ 04-benchmarks.md          # 测试方法与全部数据
   └─ 05-hardware.md            # 测试机器配置与解读
```

## 常见问题：回复为空 / 只有思考，没有答案

**现象**：客户端日志出现

```text
[strata] the reply reached max tokens while still thinking, so it has no answer
```

**原因**：`max_tokens` 同时包含思考 token。请求没有给思考预算、模型又想得久时，预算会在思考阶段用完，回答被截断。

**可选修复**：默认的 `answer_room` 已经会自动给回答留空间；只有仍然出现空回复时，才在运行配置的**顶层**（不是 `user_args`，它不是引擎参数）加：

```json
"reasoning_budget_tokens": 4096
```

这样每个请求最多想 4096 token，剩余预算留给正式回答；重启 `strata serve` 生效。

如果不需要思考，也可以把配置里的 `"thinking": "on"` 改为 `"off"`（翻译/润色类任务常这样设）。
## 已知限制

- 长 prompt（>32K）KV 从 pinned RAM 流式读取，速度会低于短 prompt；未做 100K+ prompt 的精确测量；
- 图片识别只在 512K 配置上验证；
- 数据来自单机自测（5070 Ti），其它 16 GB 卡需自行验证；
- IQ4 vs Q8 只做了小样本对照，不构成质量结论。

## 参考

- Strata：<https://github.com/Niko1221/Strata>
- Unsloth Qwen4-35B-A3B GGUF：<https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF>
- Qwen4-35B-A3B：<https://huggingface.co/Qwen/Qwen4-35B-A3B>

---

> 非官方文档，仅记录本机实测。所有路径均为占位符；请替换成自己的环境。
