# 03 · 图片识别导致加载失败的 bug 与修复

## 1. 现象

Strata 客户端里勾选“图片识别”后，点加载/启动，模型加载失败；取消勾选则正常。

客户端日志（`<STRATA_INSTALL>\strata-<model>.log`）第一条：

```text
[strata] ... engine started: ...\strata.exe --serve --pack ... --native ... --ple-gguf ... \
         --expert-cache auto --prefill 4096 --kv int8 --max-context 131072 --vision <MODELS_DIR>\qwen4-35b-a3b\Qwen4-35B-A3B-Vision.strata --vram-reserve-mib 512 ...
unknown argument: <MODELS_DIR>\qwen4-35b-a3b\Qwen4-35B-A3B-Vision.strata
```

之后引擎打印帮助并退出（exit 2）。

## 2. 原因

- **GGUF 引擎**（`qwen4exp`）的 `--vision` 是**布尔开关**：`--vision` 就表示“serve 接收图片”，不带值；
- **`.strata` 版引擎**（`qwen4-lite`）才接受 `--vision <Vision.strata 路径>`；
- 客户端给 GGUF 配置沿用了 `.strata` 的写法，把路径写进了 `args`，于是路径被当成“多余的位置参数” → `unknown argument`。

图片编码器本身由配置里的 `"vision"` 块描述（`strata-vision.exe` + `mmproj-BF16.gguf` + `trunk40.gguf`，CPU 运行），引擎只需要裸 `--vision`。

## 3. 修复步骤

编辑 `<STRATA_INSTALL>\strata-<model>.json`：

1. 从 `args` 数组中删除这一对：

   ```json
   "--vision",
   "<MODELS_DIR>\\qwen4-35b-a3b\\Qwen4-35B-A3B-Vision.strata"
   ```

2. 对 `args_written` 做同样删除（保持同步，避免被当成“手改参数”重新捕获）；
3. **保留** `"vision": { ... }` 配置块；
4. 保存后启动（或先 `--plan`）。

启动时 `serve` 会检测到“有 vision 块、args 里没有 --vision”，自动补一个裸 `--vision`，日志会有一条：

```text
[strata] the config has a "vision" section but no --vision in its args: added --vision (...)
```

## 4. 验证

```powershell
# 1) 看合并后的引擎参数应以 --vision 结尾（没有路径）
& "<STRATA_DIR>\control\bin\strata.cmd" serve --profile "<配置路径>" --plan

# 2) 启动后发一张图片：应能描述图片内容，且日志无 unknown argument
```

本机验证：512K 配置启动成功，`max_model_len=524288`；发一张 0.87 MB PNG，模型正确读出图中标题文字。

## 5. 注意事项

- **不要在客户端 UI 里再次勾选/取消“图片识别”**：客户端会重新写入 `--vision <路径>`，bug 复发；
- 需要改 vision 开关时，直接编辑 JSON：需要图片就保留 `vision` 块（并确保 `args` 没有 `--vision` 路径），不需要就删除整个 `vision` 块；
- 如果以后 Strata 修复了这个问题，可以恢复用 UI 控制。
