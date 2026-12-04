# 05 · 测试机器配置

> 仅列硬件与系统版本，不含机器名、序列号、IP 等可识别信息。

| 部件 | 配置 |
|---|---|
| CPU | Intel Core i9-10850K，10 核 20 线程，3.60 GHz（Comet Lake，AVX2） |
| 主板 | MSI MPG Z490M GAMING EDGE WIFI (MS-7C76) |
| 内存 | 128 GB（4 × 32 GB Kingston KHX3200C16D4/32GX，DDR4-3200，实际运行 3200 MT/s） |
| 显卡 | NVIDIA GeForce RTX 5070 Ti，16 GB（16 303 MiB），Blackwell sm_120 |
| 显卡驱动 | NVIDIA 621.24（Windows 驱动版本 32.0.16.2124） |
| 系统盘 | Samsung SSD 970 EVO Plus 500 GB（NVMe） |
| 模型盘 | Samsung SSD 970 EVO Plus 1 TB（NVMe，E:，模型与 compat 包都在这里） |
| 内存盘 | 32 GB RamDisk（Y:，与推理无关） |
| 操作系统 | Windows 11 Pro，build 26300 |
| 推理软件 | Strata 0.2.27（build 0.1.74.2），引擎 0.1.74 CUDA13，内置 Python 3.12.15 |
| 模型 | Qwen4-35B-A3B UD-Q4_K_XL（Unsloth GGUF） |

## 这些配置为什么重要

- **16 GB 显存是硬约束**：512K + int8 KV 约 5 GiB，dense/head 约 2.3 GiB，预留 1.5 GiB 后，专家缓存只剩约 1.6–2 GiB；所以 `--kv-resident 32768` 把老 KV 放到内存、把显存让给专家，是 512K 能跑出 ~120 tok/s 的关键。
- **128 GB 内存**：专家 arena 约 20 GB + 512K 的 pinned KV 约 5 GB + 运行时；如果换 Q8 engram 表并让策略选 `--ple-io ram`，还会再锁约 20 GB。64 GB 能跑，128 GB 更从容。
- **DDR4-3200**：当专家缓存未命中、需要 CPU 参与计算时，内存带宽会直接影响 decode；这也是 16 GB 卡上“专家缓存命中率”比 CPU 型号更重要的原因。
- **NVMe 模型盘**：GGUF 与 engram 表都从这块盘读；`--ple-io direct` 时 PLE 行读取走 SSD，本机探测约 10.6 万行/秒。
- **CPU 无 AVX-512**：i9-10850K 是 Comet Lake，只有 AVX2；Strata 的 CPU 专家路径在 AVX2 下工作，实测不构成瓶颈（瓶颈在显存/缓存）。

## 对照参考

同一份配置在 RTX 5080 16 GB 上（UP 主数据，Strata 0.1.66）可到 145 tok/s @32K、126 tok/s @235K；本机 5070 Ti 在 512K + reserve 1536 下约 120 tok/s。差异主要来自 GPU 算力与驱动/引擎版本，不是配置问题。
