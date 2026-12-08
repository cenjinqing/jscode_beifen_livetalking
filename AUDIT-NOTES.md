# 审计与使用备注（LiveTalking）

> 本文件由备份流程添加，用于记录来源、审计结论与上线要点，不修改上游任何代码。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/lipku/LiveTalking |
| 备份仓库 | https://github.com/cenjinqing/jscode_beifen_livetalking |
| 关系 | fork，默认分支 main |
| 审计提交 | 2aa3ca11ab48d519997bed3b9a274faaa68c4604（2026-12-08） |
| 许可证 | Apache-2.0 |
| 星标 | 11,837（2026-12-09 查询） |
| 仓库体积 | 约 48.7 MB |
| 审计时间 | 2026-12-09 |

## 审计结论

静态审查**未发现后门或恶意代码**，未做任何代码改造，原样备份。

覆盖范围：依赖清单、外发域名、动态执行与解码、进程调用、序列化、安装钩子、二进制与混淆。

## 已检查项

| 检查项 | 结果 |
|---|---|
| 依赖 | 均为知名包（flask、aiortc、transformers、edge_tts、dashscope、openai 等），无拼写伪装 |
| 公网 IP 硬编码 | 无，仅 127.0.0.1 / localhost |
| 二进制 | 无 .so / .pyd / .exe / .pyc |
| 安装钩子 | 无 .pth / sitecustomize / setup.py |
| CI | 无 .github/workflows |
| 对外域名 | 官方 API（火山、阿里 dashscope、orcarouter）、公共 STUN、前端 CDN、whisper 模型下载 |
| 动态执行 | base64 仅用于解码 TTS 返回音频；无恶意 eval |
| 序列化 | pickle 仅读本地 avatar 缓存 |
| 进程调用 | 仅 ffmpeg，shell=False |
| 遥测 / 远程开关 | 无 |

审计局限：仅静态扫描与关键文件阅读，未做沙箱动态运行；历史提交未逐一审查。

## 已知风险点（非后门，使用前建议处理）

1. `avatars/base_avatar.py` 用 `os.system` 拼接 ffmpeg 命令，路径含特殊字符时存在命令注入风险。
2. 管理页依赖 `cdn.jsdelivr.net`、`code.jquery.com`，离线环境会加载失败，也存在 CDN 供应链风险。
3. `config.yaml` 默认 STUN 为 `stun.freeswitch.org`，正式部署建议替换为自建。
4. 仓库不含模型权重，需另行下载；LLM / TTS 需自备 API key。

## 运行方式

```bash
conda create -n livetalking python=3.12
conda activate livetalking
pip install -r requirements.txt
python app.py --transport webrtc --model wav2lip --avatar_id wav2lip256_avatar1
```

- 默认监听端口：**8010**（`--listenport` 可改）
- 浏览器访问：`http://<服务器IP>:8010/index.html`
- 公网部署需放行 TCP 8010 与 UDP 端口段（WebRTC）
- 其他模型：musetalk / ultralight / ernerf，用 `--model` 切换

## 用途备注

实时数字人推流：24 小时无人直播、AI 客服、大屏互动。支持 WebRTC / RTMP / 虚拟摄像头三种输出。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork** 拉取上游更新；本地同步：

```bash
git remote add upstream https://github.com/lipku/LiveTalking.git
git fetch upstream && git merge upstream/main
```