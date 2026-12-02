# TUT 数字人直播 Windows EXE 构建分支

本分支仅用于将用户上传的 `digital-human-live-master.zip` 对应源码打包为 Windows x64 EXE；`main` 分支保持不变。

## 源码来源
- 上游：`H1nk5/digital-human-live`
- 固定提交：`3453854bcafd74e498f215a9a6fff10569bdcd00`
- 已核对上传压缩包中的 `main.py`、`config.yaml`、`llm/chat.py`、`README.md`、`requirements.txt`、`barrage/douyin.py` 与该提交的 Git blob SHA 一致。

## 交付目标
- Windows x64 控制台 EXE：`TUT数字人直播.exe`
- PyInstaller one-file
- 内置 FFmpeg
- 首次运行时将可编辑的 `config.yaml` 和默认头像复制到 EXE 同目录

## 当前源码限制
- 这是 Python 命令行/交互程序，不是带图形界面的桌面管理软件。
- 默认配置没有大模型 API Key、直播间 ID、RTMP 地址或推流密钥，需要用户自行填写。
- MuseTalk、CosyVoice、GPT-SoVITS 等模型和权重不在压缩包中。MuseTalk 不可用时，当前源码会回退到静态头像加音频的视频合成。
- 抖音弹幕模块仍是未完成原型：WebSocket 地址解析函数目前返回 None，protobuf 解析也只是简化文本匹配。不能宣称已通过真实抖音直播联测。
- Edge TTS 需要联网。
- EXE 构建成功不等于真实直播、AI 回复、口型同步和 RTMP 推流端到端验收通过。

## 构建修正
- 空 API Key 时不再阻止软件启动，并提示先配置。
- 修复交互模式运行标志未置位、导致交互循环直接退出的问题。
