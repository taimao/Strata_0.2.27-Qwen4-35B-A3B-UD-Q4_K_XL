# 02 · 配置怎么写

## 1. 三个字段的关系

Strata 的 run config（`strata-<model>.json`）里：

| 字段 | 含义 |
|---|---|
| `args` | setup / 客户端生成的引擎参数基线；每次 Load 可能被重写 |
| `args_written` | 上次生成时 `args` 的快照，用于判断“哪些是手改的” |
| `user_args` | **你自己写的覆盖项**，启动时按同 flag 覆盖合并进 `args` |

合并逻辑在 `strata_control/user_args.py`：`merge(args, user)` 会把 `args` 里同名的 flag 组**整组替换**为 `user_args` 里的组，其余保留。

**结论：改配置只改 `user_args`，不要改 `args`。**

## 2. 本机生效参数

```text
--pack <MODELS_DIR>\packs\qwen4-35b-a3b-ud-q4_k_xl
--native <MODELS_DIR>\qwen4-35b-a3b\trunk40.gguf
--native-dense-gguf <MODELS_DIR>\qwen4-35b-a3b\trunk40.gguf
--ple-gguf <MODELS_DIR>\qwen4-35b-a3b\Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf
--expert-profile <MODELS_DIR>\qwen4-35b-a3b\expert-profile-40x256.bin
--expert-cache auto
--prefill 4096
--kv int8
--max-context 524288
--vram-reserve-mib 1536
--kv-resident 32768
--vision
```

`--vision` 是 serve 在检测到 `vision` 块、但 `args` 里没有 `--vision` 时**自动补的裸 flag**（见 `03-vision-bug.md`）。

## 3. 参数说明

| 参数 | 推荐值 | 说明 |
|---|---|---|
| `--max-context` | `524288` | 512K；`.strata` 版引擎叫 `--max-ctx` |
| `--vram-reserve-mib` | `1536` | 给系统留 1.5 GB；GGUF 引擎的写法（`.strata` 版是 `--vram-reserve`） |
| `--kv` | `int8` | 512K 下 fp16 放不下；int8 约 5 GiB |
| `--kv-resident` | `32768` | 32K 之后的 KV 放 pinned RAM，把显存让给专家缓存；**不要设 0** |
| `--expert-cache` | `auto` | 按剩余显存自动定专家槽位 |
| `--prefill` | `4096` | 推荐默认 |
| `--ple-io` | `direct`（Q8 表时） | 避免把 20 GiB 表锁进内存；不写则可能被策略选成 `ram` |
| MTP | `qwen4_mtp_mode: "off"` | 实测负收益，直接关闭 |
| `--vision` | 裸 flag | 不要写路径；见第 4 节 |

### 思考把 `max_tokens` 吃光（回复为空）

现象：日志出现

```text
[strata] the reply reached max tokens while still thinking, so it has no answer
```

原因：`max_tokens` 是“思考 + 回答”的总预算。请求没给思考预算、模型又想得久时，预算会在思考阶段耗尽。

可选修复：默认行为下 Strata 会给回答自动留空间；只有仍然出现空回复时，才在配置**顶层**加（这是 serve 的配置字段，不是引擎参数，不要放进 `user_args`）：

```json
"reasoning_budget_tokens": 4096
```

`0` 表示不限制。重启 serve 后，每个请求最多思考 4096 token，其余留给回答；不需要思考时也可以把 `"thinking"` 设为 `"off"`。
## 4. 两份模板

- `configs/512k-iq4.template.json`：默认 IQ4 表，日常用，约 120 tok/s；
- `configs/512k-q8.template.json`：Q8 表 + `--ple-io direct`，约 110 tok/s，专名更稳。

把 `<MODELS_DIR>`、`<STRATA_INSTALL>`、`<STRATA_DIR>` 换成你的路径，放到 `<STRATA_INSTALL>` 下（客户端只列这个目录里的配置）。

## 5. 启动与检查

```powershell
# 只看合并后的参数，不加载模型
& "<STRATA_DIR>\control\bin\strata.cmd" serve --profile "<STRATA_INSTALL>\strata-qwen4-35b-a3b-ud-q4_k_xl-512k.json" --plan

# 正式启动（前台，Ctrl+C 停止）
& "<STRATA_DIR>\control\bin\strata.cmd" serve --profile "<STRATA_INSTALL>\strata-qwen4-35b-a3b-ud-q4_k_xl-512k.json"
```

```powershell
(Invoke-RestMethod http://127.0.0.1:8080/v1/models).data[0].max_model_len   # 524288
nvidia-smi --query-gpu=memory.used,memory.total --format=csv,noheader      # 剩余约 1.5–1.9 GB
```

## 6. 切换配置

| 需求 | 用哪份 |
|---|---|
| 日常 | 512K + IQ4（默认） |
| 抠专名/术语 | 512K + Q8 |
| 省资源（自行配置） | 本仓库只提供 512K 配置；如需更省资源，把模板里的 `--max-context` 改成 `131072`（128K）即可 |

三份配置互不影响；`log` 字段各自指向不同日志文件即可（模板里已区分）。

## 7. 常见错误

| 现象 | 原因 | 处理 |
|---|---|---|
| `unknown argument: ...Vision.strata` | `args` 里写了 `--vision <路径>` | 删掉该 flag 对，保留 `vision` 块 |
| 加载后很慢（~68 tok/s） | `--kv-resident 0` 或没设 | 设 `32768` |
| 启动多等约 23 秒、内存多 20 GB | `--ple-io` 被策略选成 `ram` | 显式加 `--ple-io direct` |
| `max_model_len` 不是 524288 | `user_args` 没生效 | 用 `--plan` 检查合并结果 |
| 显存只剩 0.5 GB 左右 | reserve 太小/被其它程序占用 | 把 `--vram-reserve-mib` 调到 1792 |
