# EasyDarwin

EasyDarwin 是个社区，本着为社会创造价值的理念，从流媒体音视频的行业角度出发，能干多少就干多少！为大家提供丰富的行业产品聚合，让大家在纷繁复杂的行业产品中，能选择到属于自己的高性价比的产品和内容。

本仓库是 EasyDarwin 官网（www.easydarwin.org）的站点内容，聚合了社区旗下各产品的介绍、架构说明、应用场景与下载入口。

## 产品矩阵

### 设备端 / 接入组件

| 产品 | 定位 | 源码 / 下载 |
| --- | --- | --- |
| **EasyRTMP** | 轻量跨平台的 RTMP 推流 SDK，把采集到的音视频数据稳定推送到流媒体服务器，是设备端最基础的接入组件 | [GitHub](https://github.com/easydarwin/easyrtmp) |
| **EasyGBD** | GB/T 28181 设备端实现库，支持实时视频、云台控制、位置订阅、图像抓拍、语音广播与历史音视频回放 | [GitHub](https://github.com/EasyDarwin/EasyGBD) |
| **EasyRTC** | 一套 WebRTC，三种工作方式：P2P 呼叫、WHIP 推流与 IP 直连，音视频与 DataChannel 数据混合传输 | [GitHub](https://github.com/EasyDarwin/EasyRTC) |
| **EasyAVFilter** | 把 ffmpeg 改造成动态库的 SDK，9 个接口覆盖创建、输入、滤镜、输出、开始、停止与释放，可用于拉转推、转码与录像 | [GitHub](https://github.com/EasyDarwin/EasyAVFilter) |

### 服务端

| 产品 | 定位 | 源码 / 下载 |
| --- | --- | --- |
| **EasyDarwin** | 开源流媒体服务器：接入 RTMP / RTSP 推流与拉流，一路流同时以 RTMP、RTSP、HLS、HTTP-FLV、WebRTC 分发，内置 Web 管理界面与 RESTful API | [GitHub](https://github.com/EasyDarwin/EasyDarwin) |
| **EasyAIServer** | 视频智能分析服务，以插件形态分析平台已接入的视频流：内置 15 种行业算法与视频质量诊断，单通道多算法并行，异常即时告警并抓拍 | [官网](https://www.easydarwin.com/?k=easyaiserver) |
| **EasyNTS** | 上云网关：TCP/UDP 端口映射穿透与动态组网，内网转外网、Web 远程运维，无需公网 IP、无需改动路由器即可远程访问现场设备 | [官网](https://www.easydarwin.com/?k=easynts) |

### 客户端 / 播放

| 产品 | 定位 | 源码 / 下载 |
| --- | --- | --- |
| **EasyPlayer** | 流媒体播放器，提供 EasyPlayer-RTSP 专用版与 EasyPlayerPro 全功能版，支持 RTSP、RTMP、HTTP、HLS、UDP、RTP 等协议与本地文件 | [RTSP-Win](https://github.com/EasyDarwin/EasyPlayer-RTSP-Win) · [RTSP-Android](https://github.com/EasyDarwin/EasyPlayer-RTSP-Android) · [RTSP-iOS](https://github.com/EasyDarwin/EasyPlayer-RTSP-iOS) · [Pro](https://github.com/EasyDarwin/EasyPlayerPro) |
| **EasyPlayer.js** | H5 播放器，支持 HTTP-FLV、HLS、WS、WebRTC、FMP4，兼容 H.264 / H.265，支持 MSE、WASM、WebCodec 多种解码方式 | [GitHub](https://github.com/EasyDarwin/EasyPlayer.js) |
| **EasyRTSPClient** | 稳定易用、支持重连的 RTSP Client 组件，简化 OPTIONS / DESCRIBE / SETUP / PLAY 全流程，是二次开发与现场排障的得力帮手 | [GitHub](https://github.com/EasyDarwin/EasyRTSPClient) |
| **EasyStreamClient** | 基于 ffmpeg 二次封装的通用音视频提取组件，支持 File、RTSP、RTMP、HTTP 等协议，回调音视频 ES 数据给上层应用 | [GitHub](https://github.com/EasyDarwin/EasyStreamClient) |

### 联调与压测工具

| 工具 | 用途 | 下载 |
| --- | --- | --- |
| **EasyGBD 国标设备批量模拟器** | 一台 PC、一个窗口批量模拟最多 3000 路国标设备，支持视频文件或图片模拟画面、一键批量上下线与 CSV / JSON 导入导出 | [GitHub](https://github.com/EasyDarwin/EasyGBDMulti) |
| **RTSP 流模拟器** | 把本地视频文件或网络视频流转换成标准 RTSP 流，虚拟出任意路摄像机视频源，支持 H.264 / H.265 | [官网](https://www.easydarwin.com/?k=rtspsimulator) |

## 社区与支持

- **开发资料**：GitHub 源码、Issue 与 Release
- **视频教程**：[B站 EasyDarwin 官方账号](https://space.bilibili.com/3546839548692857)
- **合作咨询**：188-5511-5353（Tel & WeChat）
- **社区服务**：安徽合肥高新区
- **微信公众号 / 微信视频号**：EasyDarwin

### 线下快速响应服务

为帮助用户更高效地解决技术需求与问题，EasyDarwin 推出线下快速响应服务，通过面对面支持大幅提升问题解决效率。

- **方式一**：需求方前往 EasyDarwin 团队所在地（安徽合肥高新区）。技术服务费 ¥2000 元 / 人 / 天，安排专职人员全程接待，进行需求对接与调试支持；需求方人员的食宿费用由 EasyDarwin 团队承担。
- **方式二**：EasyDarwin 团队前往需求方所在地（中国任意一 / 二 / 三线城市）。技术服务费 ¥2500 元 / 人 / 天，派遣专职人员赴需求方现场进行技术支持与调试；EasyDarwin 团队差旅及食宿费用自理。

如有需要，欢迎联系进一步沟通具体安排：188-5511-5353（Tel & WeChat）。

---

Copyright © 2026 EasyDarwin · 皖ICP备14018369号
