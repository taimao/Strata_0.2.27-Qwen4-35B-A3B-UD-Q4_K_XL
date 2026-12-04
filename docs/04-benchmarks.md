# 04 · 实测数据与方法

> 机器：RTX 5070 Ti 16 GB / 128 GB RAM / Windows 11 / Strata 0.2.27（引擎 0.1.74 CUDA13）
> 模型：Qwen4-35B-A3B UD-Q4_K_XL（Unsloth GGUF）
> 数据来自短周期自测，不是严谨 benchmark；用于判断量级和取舍。

## 1. 测试方法

- 服务：`strata serve --profile <config>`，前台启动，等 `ready`；
- 请求：OpenAI 兼容 `/v1/chat/completions`，`temperature=0`、`reasoning_effort=off`；
- 计时：`curl` 总耗时（含 prefill），tok/s = `usage.completion_tokens / 总耗时`；
- 每项跑两轮，取第二轮（热身后）；
- 基准 prompt：

  > Write a detailed, structured explanation of how mixture-of-experts models work, with 8 numbered points.

  `max_tokens=512`。

## 2. 256K vs 512K

两份配置除 `--max-context` 外完全相同：`vram-reserve-mib 1536`、`kv-resident 32768`、`kv int8`、MTP off、vision on。

| | 256K | 512K |
|---|---|---|
| 冷启动第一轮 | 94.2 tok/s | 103.7 tok/s |
| **热身后第二轮** | **120.9 tok/s** | **121.7 tok/s** |
| 显存占用 | 14 355 MiB | 14 472 MiB |
| 显存空闲 | ~1.9 GB | ~1.9 GB |
| 专家缓存命中率 | 94.4% | 94.7% |
| `max_model_len` | 262 144 | 524 288 |

**结论**：`kv-resident 32768` 把 32K 之后的 KV 放到内存，显存占用不随上下文线性增长，所以 512K 与 256K 速度几乎一样 → **直接选 512K**。

> 注意：这里的 tok/s 是短/中长度回复的均值；长 prompt（>32K）会因 KV 从内存流式读取而下降，本次未做 100K+ prompt 的精确测量。

## 3. kv-resident 的影响（512K）

| 设置 | 热身后速度 | 说明 |
|---|---|---|
| `--kv-resident 0` | ~68 tok/s | KV 全放显存，专家缓存被挤到很小 |
| `--kv-resident 32768` | ~96–121 tok/s | KV 放内存、显存留给专家；**推荐** |

## 4. IQ4 表 vs Q8 表（512K）

| | IQ4（默认第二片） | Q8（engram-Q8_0） |
|---|---|---|
| 热身后 | **121.7 tok/s** | **110.7 tok/s** |
| 表 RMSE（vs BF16） | 0.0758 | **0.0053** |
| 启动 | 正常 | `--ple-io direct` 正常；`auto` 会锁 20.3 GiB 内存、启动多约 23 s |

**质量观察**：同 3 条固定 prompt、`temperature=0`，两边输出全部不同，但差异主要是措辞、分段和“要不要给多版本翻译”这类风格问题；专名处理各有胜负。Q8 更接近 BF16 是确定的，但“端到端更好”需要更大样本盲测才能下结论。

**取舍**：日常用 IQ4（快 ~9%）；需要抠专名/术语时用 Q8。

## 5. 图片识别

- 修复 `--vision` 后（见 `03-vision-bug.md`），512K 配置启动正常；
- 发送一张 0.87 MB PNG，模型正确描述出图中标题（“Qwen4.0 5080 实测”）；
- vision 编码器走 CPU（`"gpu": false`），不占额外显存。

## 6. 其他观察

- 512K 配置显存约 14.4 GB，空闲约 1.9 GB，满足“给系统留 1.5 GB”的目标；
- 若桌面程序占用较多，可把 `--vram-reserve-mib` 提到 `1792`，让系统实际可用余量更接近 1.5 GB；
- MTP 已关闭（UP 主数据：MTP 让 32K 从 145.7 降到 130.4，235K 从 126.3 降到 81.8，本机同样不划算）。

## 7. 可复现的最小命令

```powershell
# 启动
& "<STRATA_DIR>\control\bin\strata.cmd" serve --profile "<STRATA_INSTALL>\strata-qwen4-35b-a3b-ud-q4_k_xl-512k.json"

# 计时一次 512-token 生成（PowerShell + curl）
$body = '{"model":"qwen4-35b-a3b-ud-q4_k_xl","messages":[{"role":"user","content":"Write a detailed, structured explanation of how mixture-of-experts models work, with 8 numbered points."}],"max_tokens":512,"temperature":0,"reasoning_effort":"off"}'
[IO.File]::WriteAllText("$env:TEMP\bench.json", $body, (New-Object Text.UTF8Encoding($false)))
Measure-Command { curl.exe -sS -X POST http://127.0.0.1:8080/v1/chat/completions -H "Content-Type: application/json" --data-binary "@$env:TEMP\bench.json" -o "$env:TEMP\bench.out.json" }
```
