# MiniMax Media Hub

一个简洁好用的 AI 创作工具，输入文字描述即可生成图片、音乐、视频和语音。

![MiniMax Media Hub](pic/ScreenShot_2026-04-16_123720_249.png)

## 功能一览

| 模块 | 功能 |
|------|------|
| 文生图 | 输入文字，AI 生成精美图片 |
| 图生图 | 上传图片，AI 风格转换 |
| 音乐生成 | 描述音乐风格，AI 创作歌曲 |
| 歌词生成 | AI 帮你写歌词 |
| 文生视频 | 输入文字，生成视频 |
| 首帧视频 | 提供首图，生成完整视频 |
| 首尾帧视频 | 提供首尾图，生成过渡视频 |
| 图生视频 | 静态图片转动态视频 |
| 语音合成 | 文字转自然语音 |

## 快速开始

### 1. 启动程序

下载对应系统的二进制文件，运行命令：

```bash
# Windows cmd终端中运行
minimaxweb.exe -p 8080 -key 你的API密钥

# Linux
./minimaxweb -p 8080 -key 你的API密钥
```

> 参数说明：
> - `-p` 服务端口，默认 8080
> - `-key` MiniMax API 密钥（必填）

### 2. 打开网页

启动成功后，浏览器打开：`http://localhost:8080`

### 3. 开始使用

1. **选择功能** - 点击顶部导航栏切换模块
2. **输入内容** - 填写文字描述或上传图片
3. **调整参数** - 设置图片比例、生成数量、语音参数等
4. **点击生成** - 等待 AI 完成创作
5. **预览下载** - 查看结果，支持下载到本地

## 语音合成示例

语音合成模块支持丰富的参数调节，可生成自然的语音效果：

| 参数 | 说明 | 可选值 |
|------|------|--------|
| 模型 | 音色选择 | speech-2.8-hd 等 |
| 语速 | 播放速度 | 0.5x ~ 2.0x |
| 音量 | 音量大小 | 0 ~ 10 |
| 音调 | 声音高低 | -12 ~ +12 |
| 情感 | 语气风格 | 自动识别 |

![语音合成界面](pic/ScreenShot_2026-04-16_124625_145.png)

## 注意事项

- 首次使用需要配置 MiniMax API Key
- 生成速度取决于网络和服务器负载
- 图片和音视频文件会自动保存到本地

建议开启tokenplan 九折 : 
🚀 MiniMax Token Plan 惊喜上线！新增语音、音乐、视频和图片生成权益。邀请好友享双重好礼，助力开发体验！
好友立享 9折 专属优惠 + Builder 权益，你赢返利 + 社区特权！
👉 立即参与：https://platform.minimaxi.com/subscribe/token-plan?code=nAAsoATPsf&source=link
---
![立即参与](pic/MiniMax_TokenPlan_Invitation.png)

## 下载地址

| 平台 | 架构 | 下载链接 |
|------|------|----------|
| Windows | x64 | [minimaxweb.exe](bin/minimaxweb.exe) |
| Linux | amd64 | [minimaxweb-linux-amd64](bin/minimaxweb-linux-amd64) |
| Linux | arm64 | [minimaxweb-linux-arm64](bin/minimaxweb-linux-arm64) |
| macOS | amd64 | [minimaxweb-darwin-amd64](bin/mac/minimaxweb-darwin-amd64) |
| macOS | arm64 | [minimaxweb-darwin-arm64](bin/mac/minimaxweb-darwin-arm64) |

---

MIT License
