## 听课笺 V0.0.1

首个 Windows x64 发布版本。Python 运行环境与 SenseVoice Small INT8 模型随包提供，可离线使用。

### 下载与启动

- **TingkeJian-V0.0.1-Windows-x64-Portable.zip**：全部解压后，双击“听课笺.exe”。
- **TingkeJian-V0.0.1-Windows-x64-Setup.exe**：选择空文件夹安装，可创建桌面快捷方式。
- **SHA256SUMS.txt**：文件校验值。
- **RELEASE_NOTES.zh-CN.txt**：离线发布说明。

适用于 Windows 10 / 11 64 位，建议至少 8 GB 内存，使用 Chrome 或 Edge。首次录音需由用户允许本机页面访问麦克风。

### 功能

- 本机离线转写、连续录音、实时音量、录音设备选择。
- 约 2.5 秒一次草稿，约 1.5 秒重叠片段与上下文复核。
- 持久暂存、自动补传、识别任务重启恢复。
- 课堂记录、文字校对、TXT 和完整 WAV 导出。
- 所有资源从应用目录定位，录音保存在 `./data/recordings`。
- 发布包不含个人录音、转写、会话或运行日志。

### 验证与限制

已在 Windows 11 验证异目录启动（含中文与空格）、启动环境 PATH 中无 Python、端口冲突、合成语音识别、重复上传、校对与导出。连续采集链路通过逐样本检查；合并 WAV 与输入逐帧一致。

本版未附数字签名，尚未在另一台全新 Windows 电脑上实机验收。识别可能出现错漏，专业名词与公式请结合原始录音校对。

模型为 Alibaba / FunAudioLLM / FunASR 的 SenseVoice Small INT8，使用 sherpa-onnx 运行。模型与第三方组件的署名、许可均随包提供。
