**[English](README.md)** | 中文

# <sup><img src="assets/pitchtrace-logo.png" width="28" height="28" align="middle" alt=""></sup> 场迹 · PitchTrace 3D

[![CI](https://img.shields.io/github/actions/workflow/status/winixi/pitchtrace-3d/pages.yml?branch=main&label=CI&logo=github)](https://github.com/winixi/pitchtrace-3d/actions/workflows/pages.yml)
[![Release](https://img.shields.io/github/v/release/winixi/pitchtrace-3d?display_name=tag)](https://github.com/winixi/pitchtrace-3d/releases/latest)
[![Stars](https://img.shields.io/github/stars/winixi/pitchtrace-3d?style=flat&color=blue)](https://github.com/winixi/pitchtrace-3d/stargazers)
[![License](https://img.shields.io/github/license/winixi/pitchtrace-3d?color=blue)](LICENSE)

场迹是一个面向足球比赛的三维跟踪与回放项目。第一阶段 MVP 在球场四周各设一台单摄像头，共四个机位，计划在 M6 Mac mini 上利用同步画面重建球员、足球和骨骼动作，让观众自由切换视角回看传球、射门和拼抢。

**[在线体验 3D 演示](https://winixi.github.io/pitchtrace-3d/)**，观看内置的 60 秒比赛和人物展示。

[在 YouTube 观看两分钟参赛演示，了解从机位规划到实际三维观赛的流程](https://www.youtube.com/watch?v=7eKhGtz6zi4)。

[![内置三维比赛在导播机位暂停时的画面，包含机位控件和动作时间轴](assets/pitchtrace-demo.png)](https://winixi.github.io/pitchtrace-3d/)

[直播观赛前端](live/web/) 也支持连接 WebSocket 直播数据和播放外部 HLS 实拍视频。克隆仓库后可直接用浏览器打开[离线观赛页](live/web/dist/index.html)。

## Edge CLI 预览版 · 离线快速开始

在运行 macOS 14 或更高版本的 Apple Silicon Mac 上，可以离线处理一段两秒的双机位比赛样例。预览包内含已编译的 CLI、配套资源包和生成录像的脚本。[下载 v0.1.0-alpha.2（arm64 ZIP）](https://github.com/winixi/pitchtrace-3d/releases/download/edge-v0.1.0-alpha.2/pitchtrace-edge-v0.1.0-alpha.2-macos-arm64.zip) · [SHA-256 校验文件](https://github.com/winixi/pitchtrace-3d/releases/download/edge-v0.1.0-alpha.2/pitchtrace-edge-v0.1.0-alpha.2-macos-arm64.zip.sha256) · [发布说明与已知限制](https://github.com/winixi/pitchtrace-3d/releases/tag/edge-v0.1.0-alpha.2)

样例需要 Python 3.10+、NumPy 和带 FFmpeg 后端的 OpenCV，`PATH` 中需有 `ffmpeg`（含 `libx264` 编码器）和 `ffprobe`。将 ZIP 和校验文件下载到同一目录，在该目录执行以下命令。

```sh
shasum -a 256 -c pitchtrace-edge-v0.1.0-alpha.2-macos-arm64.zip.sha256
unzip -q pitchtrace-edge-v0.1.0-alpha.2-macos-arm64.zip
cd pitchtrace-edge-v0.1.0-alpha.2-macos-arm64

trial_dir=$(mktemp -d)
python3 -B samples/generate-match.py "$trial_dir/input"
./pitchtrace-edge run-match "$trial_dir/input/match.json" "$trial_dir/run"
./pitchtrace-edge scene-evidence "$trial_dir/run/scenes.sqlite" training video 5
```

预期两路合计导出 40 帧，录像缺口为 0，并在 `$trial_dir/run/scenes.sqlite` 中生成 20 个场景快照。最后一条命令列出场景序号 5 对应的原始机位帧。

## 使用 Kiro AI 开发

维护者确认 [Kiro](https://kiro.dev) 参与了 Live 前端、网关、v2 场景／媒体协议与 Edge Web UI 的实现和修改。仓库还包含 steering、限定范围的开发角色、测试／重建提示 hooks 和发布清单。详见 [**KIRO_DEVELOPMENT.zh-CN.md**](docs/KIRO_DEVELOPMENT.zh-CN.md) 中的贡献范围、已核实提交时间线和证据边界。快速参考：[KIRO_QUICK_REFERENCE.md](docs/KIRO_QUICK_REFERENCE.md)（英文）。这些记录不将整个代码库归于 Kiro，也不宣称已经测得开发效率提升。

`.kiro/` 配置目录包含可复用的多语言、独立子系统项目模式。

## 子项目与职责分工

**Edge 生产比赛数据，Live Server 接收、归档和分发，Live Web 向观众呈现。** 项目包含两个独立构建和发布的产品：PitchTrace Edge（`edge/`）和 PitchTrace Live（`live/`）。Live 内含服务端和浏览器前端。下表说明完整系统中的职责，包含规划功能；实际实现状态在后文单独列出。

| 组成部分 | 运行位置与技术 | 完整系统中的职责 |
| --- | --- | --- |
| [PitchTrace Edge](edge/) | 场边 Mac mini；Swift/SwiftPM。规划采用 Core ML、Vision、C++/OpenCV、FFmpeg、VideoToolbox。 | 接入并同步四路相机、完成标定，检测和追踪球员与足球、识别球衣号、重建三维位置和骨骼、生成动作候选，保存并上传视频片段与曝光时间索引。 |
| [Live Server](live/server/) | Mac mini 或独立服务器。本地网关使用 Node.js、`ws` 和 SQLite。完整网关规划采用 TypeScript 和 Fastify。 | 接收并校验 Edge 上传，按比赛管理访问权限，归档场景与媒体，分发直播快照，提供历史查询，发布 HLS 实拍视频。 |
| [Live Web](live/web/) | 观众的浏览器；Vite 构建、Three.js 渲染、HLS 播放。 | 根据场景位置和骨骼绘制球员与足球，提供虚拟机位切换、跟随球员、暂停回看、实拍对照和人工复核界面。 |

相机标定、识别与三维测量归 Edge；画面渲染与六个虚拟机位归 Web，四个实体相机视角提供原始实拍。Server 负责数据交付、存储与访问管理。详见[边缘端设计](docs/02-technical-design.md#pitchtrace-edge)与[直播端设计](docs/02-technical-design.md#pitchtrace-live)。

### 实现状态

| 组成部分 | 当前已实现 | 规划中／尚未实现 |
| --- | --- | --- |
| Edge | 文件、RTSP 与 AVFoundation 采集，曝光映射、标定、人球轨迹、骨骼与动作候选，以及场景和原片归档补传。 | 目标相机曝光时钟接入、模型精度和目标 Mac 四路持续吞吐验证。 |
| Live Server | 提供观赛页、模拟流和 v1 转发。本地 v2 网关归档并发布场景，提供分页历史查询，并归档 fMP4 原片及逐帧曝光索引。 | 设备与观众鉴权、公网分发和媒体留存管理。 |
| Live Web | 内置比赛、六个虚拟机位、跟随球员、骨骼显示、v1/v2 直播、本地 v2 归档回放及按曝光时刻暂停复核原片。v2 支持空场、丢球和未知球衣号。 | 人工审核与修订。 |

归档回放可按暂停画面的曝光时间定位选定机位的原片。页面也提供独立的外部 HLS 播放。

### 当前可运行的数据流

```text
内置 60 秒比赛 → Web（可离线运行，无需 Edge 或 Server）
外部 v1 发送程序 → POST /frame → Server → WS /live → Web
v2 样例或发送程序 → POST /v2/matches/{matchId}/frames → SQLite → 按比赛订阅 WebSocket → Web
Server 模拟数据生成器 → WS /demo → Web
外部 HLS 视频源 → HTTP(S) → Web（独立播放视频）
```

Edge 可从两路有曝光映射的录像生成 v2 场景，连同原片交给本地网关。[离线跑完整场样例](edge/README.md#不接相机跑完一场样例)

### 规划中的完整数据流

Edge 通过独立接口交付结构化场景和带曝光索引的视频。下图展示两者在浏览器汇合的路径。

```mermaid
flowchart LR
    C["四个机位／四路单摄"] --> E["Edge：采集与重建"]
    subgraph live["PitchTrace Live"]
        S["Server：接收、归档、分发"]
        W["Web：浏览器观赛与复核"]
    end
    E -->|"HTTPS：场景快照"| S
    E -->|"HTTPS：视频片段与时间索引"| S
    S -->|"WebSocket：场景数据"| W
    S -->|"HTTP / HLS：实拍视频"| W
```

规划中，Server 先归档快照再广播，收到匹配的视频片段和索引后才发布 HLS 播放列表。Web 通过比赛 ID 与曝光时间戳对齐三维场景和实拍，历史回看从服务端归档查询。

Edge 和 Server 可以作为独立进程同驻一台 Mac mini，也可以分别部署。规划中两端各自存储，通过版本化网络接口交换数据。Server 当前提供 Web 的 `dist/index.html`；Web 也可独立部署到静态站点，内置演示可以离线运行。详见[场景与媒体契约](docs/02-technical-design.md#edge-live-contract)。

### 公网 Server + 局域网 Mac mini Edge（规划中）

这种部署将摄像头和 Mac mini Edge 留在场内局域网，Live Server 部署在公网主机。Edge 在本地采集与重建，观众通过 Server 观看三维直播、实拍与历史回看。**这是规划中的部署方式，当前示例网关尚不具备完整能力。**

下图箭头表示**哪一端主动发起连接**，并非每条数据消息的流向。Server 的响应与直播推送沿已建立的连接返回。

```mermaid
flowchart LR
    subgraph lan["场内局域网"]
        E["Mac mini / Edge"]
    end
    subgraph internet["公网主机"]
        S["Live Server"]
    end
    W["观众浏览器"]
    E -->|"主动出站 HTTPS：上传场景、视频与索引"| S
    W -->|"HTTPS 请求 / WSS 订阅"| S
```

- **Edge → Server：** Edge 使用配置的公网服务地址和设备凭据，主动发起出站 HTTPS 请求，上传场景快照、视频片段与曝光时间索引。Mac mini 只需具备访问 Server 的出站能力，无需公网 IP 或入站端口映射；相机接入留在场内局域网。
- **浏览器 → Server：** 浏览器主动发起 HTTPS 请求获取网页、实拍与历史数据，并建立 WSS 连接订阅场景。Server 沿浏览器发起的连接推送快照。观众访问公网服务，无需连接 Edge。
- **访问控制（规划中）：** Server 分别校验设备对比赛的写入权限，以及观众对比赛的读取权限。

**断网与恢复（规划中）：**

1. 场内外网中断或 Server 不可用时，Edge 继续在本地采集、录像与重建，持久化场景快照、视频片段、索引及待上传记录；上传失败不阻塞采集。断网期间公网观众无法收到新的现场数据，观赛页面标明数据中断。
2. 重连后，Edge 先发送当前快照并恢复实时上传，再按可用带宽补传历史快照、视频片段与索引；实时数据优先于历史积压。
3. Server 按场景帧键和稳定媒体路径对重试做幂等处理。补传旧帧进入归档，不回退观众的直播时钟；媒体文件与对应索引齐备后，片段才加入 HLS 播放列表。

本地网关支持 v2 归档、幂等处理和浏览器重连。Edge 持久化场景并支持恢复上行。设备与观众鉴权的公网部署仍在规划中。

## 项目文档

| 文档 | 用途 |
| --- | --- |
| [详细需求说明](docs/01-requirements.md) | 确定比赛流程、功能范围及现场验收标准。 |
| [技术实现方案](docs/02-technical-design.md) | 设计四路采集、Mac mini 三维重建、数据分发及复核链路。 |
| [落地开发计划](docs/03-development-plan.md) | 安排场勘、开发、实拍验收与发布，明确各阶段负责人和放行条件。 |
| [Edge 需求与开发计划](docs/07-edge-development-plan.md) | 划分场边模块，列出双机位实拍、四路开发和独立比赛验收的逐周任务。 |
| [MVP 硬件选型](docs/05-hardware-selection.md) | 选择 Mac mini、统一内存和可换录像盘，估算四路相机的带宽与存储。 |
| [实时三维还原方案评估](docs/06-real-time-reconstruction-assessment.md) | 评估五层技术方案、两路样机实拍和 100～200 ms 延迟目标。 |

## 仓库结构

```
pitchtrace-3d/
├── docs/                      需求、技术方案与开发计划
├── edge/                      PitchTrace Edge · 场边边缘计算（Swift / SwiftPM）
│   ├── Package.swift
│   └── Sources/PitchTraceEdge/
└── live/                      PitchTrace Live · 直播与观赛
    ├── web/                   浏览器观赛前端（Vite + Three.js）
    │   ├── src/               app / match / receiver / live-frame / pitch / rig / media / protocol
    │   ├── test/              内置比赛与协议用例（node:test）
    │   └── dist/index.html    构建产物，可离线打开
    └── server/                本地试播网关（v1/v2，Node.js）
        ├── server.mjs         源码
        └── server.cjs         打包产物
```

各子项目的说明见 [edge/README.md](edge/README.md)、[live/web/README.md](live/web/README.md) 和 [live/server/README.md](live/server/README.md)；给 AI 代理的工作指引见 [AGENTS.md](AGENTS.md)。

## 构建与测试

从源码构建 Edge 需要 Swift 6.0+，本地 v2 网关需要 Node.js 22.13+。前端也支持 Node 20 系列的 20.19+。下列命令从仓库根目录运行。

```sh
# Edge · 构建和测试
swift build --package-path edge
swift test --package-path edge --disable-xctest

# Live Web · 开发、测试与构建单文件前端
cd live/web && npm ci && npm run dev      # 开发服务器
cd live/web && npm test                   # 检查内置比赛与数据协议
cd live/web && npm run build              # 生成 dist/index.html

# Live Server · 构建并启动试播网关
cd live/server && npm ci && npm test && npm run build
node live/server/server.cjs               # 监听 127.0.0.1:8766
```

## 本地试播

要试播 WebSocket 数据流，先在 `live/web` 执行 `npm run build`，再从仓库根目录运行以下命令，然后打开 <http://127.0.0.1:8766/>。v1 试播也可使用 Node.js 20.19+。

```sh
node live/server/server.cjs
```

默认监听 `127.0.0.1:8766`。可信局域网内可用 `PITCHTRACE_HOST`、`PITCHTRACE_PORT` 指定 Mac 的局域网 IP 与端口，观众用对应地址打开页面。机位操作、数据帧格式和重新构建网关的说明见[观赛前端说明](live/web/README.md)和[网关接口说明](live/server/README.md)。

打开 [trial-01](http://127.0.0.1:8766/?match=trial-01) 订阅本地 v2 流，提交样例后可点击「归档回放」重看。[试播命令](live/server/README.md#v2-本地场景联调) · [回放步骤](live/server/README.md#v2-历史查询与回放)

[两路测试视频](live/server/README.md#v2-原片归档与同步复核)提供生成、导入和暂停切换实拍机位的步骤。

两段短样片可直接播放，也可一条命令生成四路各 30 分钟的 MP4 和配套 Edge 重放输入。[Edge 测试录像](edge/samples/README.md)

## 许可证

原创代码采用 [MIT 许可证](LICENSE)。演示使用的第三方模型、动画和依赖保留各自许可，详见[素材署名与许可](live/web/licenses/)。
