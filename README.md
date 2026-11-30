# 听课笺

**让每堂课，留下字迹。**

听课笺是一款 Windows 离线课堂实时转写工具。打开本机网页，点击开始录音，就能边听边记录文字。Python 运行环境和 SenseVoice Small INT8 模型随包提供，无需账号，也无需另行下载模型。

当前版本：**V0.0.1** · Windows 10 / 11 x64

## 下载

前往 [V0.0.1 发布页](https://github.com/lcjobs/tingkejian/releases/tag/v0.0.1)，选择一种使用方式：

| 文件 | 使用方式 |
| --- | --- |
| [Portable.zip · 便携版](https://github.com/lcjobs/tingkejian/releases/download/v0.0.1/TingkeJian-V0.0.1-Windows-x64-Portable.zip) | 全部解压到有写入权限的文件夹，双击其中的 **听课笺.exe** |
| [Setup.exe · 安装版](https://github.com/lcjobs/tingkejian/releases/download/v0.0.1/TingkeJian-V0.0.1-Windows-x64-Setup.exe) | 选择空文件夹安装，可创建桌面快捷方式 |
| [SHA256SUMS.txt](https://github.com/lcjobs/tingkejian/releases/download/v0.0.1/SHA256SUMS.txt) | 核对下载文件的 SHA-256 校验值 |

请从 Release 下载完整安装包。仓库的 **Code → Download ZIP** 是文档归档，不包含可运行程序。

## 开始一堂课

1. 启动 **听课笺.exe**，浏览器会自动打开本机页面。
2. 点击 **开始新录音**，允许本机页面使用麦克风。
3. 首次出字一般需约 4～6 秒，之后约每 2.5 秒更新识别草稿，较长片段会自动复核。
4. 需要调整设备时，先暂停，再切换麦克风。点击 **继续这份记录** 可继续录音。
5. 点击 **结束并保存**，随后可校对文字，导出 TXT 或完整 WAV。
6. 使用结束后，点击页脚 **退出程序**。下次双击程序或桌面快捷方式即可打开。

建议使用 Chrome 或 Edge，至少 8 GB 内存，并为后续录音预留磁盘空间。保持录音标签页打开；电脑睡眠、关闭或刷新录音页面会中断采集。

## 功能

- 本机离线识别，无需账号。
- 连续音频采集、实时音量显示、麦克风选择、暂停与继续。
- 约 2.5 秒一次识别草稿，相邻音频保留约 1.5 秒重叠，后台进行上下文复核。
- 浏览器持久暂存、保存失败自动补传、识别任务重启恢复。
- 课堂历史、标题编辑、文字校对、单份与当天合并 TXT 导出。
- 完整 WAV 导出，保留原始音频供回查。

## 数据和迁移

所有程序资源都从应用所在文件夹查找，不依赖固定盘符或系统 Python。

```text
听课笺 V0.0.1/
├─ 听课笺.exe
├─ _internal/             # 随包运行环境及网页
├─ models/sensevoice/     # 离线识别模型
├─ licenses/             # 第三方组件与模型许可
└─ data/                 # 首次运行时自动创建
   ├─ recordings/        # 课堂录音及文字
   └─ logs/              # 本机运行日志
```

迁移时请先结束录音并退出程序，然后移动整个文件夹；移动后重新创建桌面快捷方式即可。卸载时退出程序，删除程序文件夹及快捷方式。需要保留的录音请先备份。

## 隐私

识别在本机运行，HTTP 服务只绑定 `127.0.0.1`。本程序不包含账号、广告、遥测、云端识别或自动上传功能。录音和转写保存在程序文件夹的 `./data/recordings` 内。

发布包初始数据为空，不包含课堂录音、转写、会话、运行日志或 API 密钥。

## 版本说明

V0.0.1 是首个 Windows 发布版本，已在 Windows 11 上完成异目录启动、端口冲突、合成语音识别、校对、TXT/WAV 导出、安装器与桌面快捷方式检查。

- 本版未附 Authenticode 数字签名。
- 尚未在另一台全新 Windows 电脑上完成实机验收。
- 专业术语、公式、数字、人名和远场噪声可能导致错漏，请结合原始录音校对。
- 本版不包含云端 AI 纠错、说话人分离或自动更新。

详见 [更新记录](CHANGELOG.txt)。使用问题可在本仓库提交 Issue，描述操作步骤和错误现象；请勿提交包含个人或课堂内容的录音及完整日志。

## 模型及第三方许可

识别模型为 **SenseVoice Small INT8**，原作者为 Alibaba / FunAudioLLM / FunASR，ONNX 转换和推理接口由 **sherpa-onnx** 提供。模型没有经过本项目训练或微调。

- [SenseVoice](https://github.com/QwenAudio/SenseVoice)
- [FunASR 模型开源协议](licenses/FunASR-MODEL-LICENSE.txt)
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)
- [第三方组件声明](licenses/THIRD_PARTY_NOTICES.txt)

本仓库用于分发构建产物、使用文档及许可声明。第三方模型和组件按各自许可证提供，原始署名和许可随安装包保留。
