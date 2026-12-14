# AGENTS.md

本文件供在仓库中工作的 AI 编程代理阅读，给出项目范围、目录布局、可运行的构建测试命令、架构边界和数据约定。定位运行和测试命令时查对应子项目的 README。涉及 Edge 与 Live 的数据契约时核对 `docs/02-technical-design.md` 和 `schemas/v2/`，性能或验收门槛查 `docs/04-performance-requirements.md`，其他专题按 `docs/README.md` 选读。文档均用简体中文编写，提交信息、注释和新增文档请保持同一语言；根 `README.md` 例外，采用英文默认、中文（`README.zh-CN.md`）可切换的双语形式。

## 项目概览

场迹（PitchTrace 3D）是一个面向足球比赛的三维跟踪与回放系统。第一阶段 MVP 以 2 台摄像头起步，可扩展至 8 台或更多，每个支架一台，计划在 M6 Mac mini 上从多路同步画面重建球员、足球和骨骼动作，再经直播服务分发给浏览器，让观众自由切换视角回看传球、射门和拼抢。整体设计、功能需求和验收门槛见 `docs/`，实现状态见下文「实现状态」。

仓库规划两个独立构建、测试和发布的产品：

- **PitchTrace Edge**（`edge/`）—— 场边采集、三维重建与媒体片段生产。Swift / SwiftPM。
- **PitchTrace Live**（`live/`）—— 接收、归档、分发数据并提供三维观赛与复核。Node.js / TypeScript、Fastify、WebSocket、Vite、Three.js。

两端通过场景快照与媒体接口解耦，可分别用固定样例独立开发。

## 仓库结构

```
pitchtrace-3d/
├── README.md                  项目入口与本地试播（英文默认，README.zh-CN.md 为中文版）
├── README.zh-CN.md            根 README 中文版，与 README.md 一一对应
├── AGENTS.md                  本文件
├── LICENSE                    MIT
├── docs/
│   ├── 01-requirements.md     详细需求说明（R01–R12 与验收口径）
│   ├── 02-technical-design.md  技术实现方案（模块、对时、契约）
│   ├── 03-development-plan.md 落地开发计划（排期、放行条件）
│   └── 08-edge-web-ui-design.md Edge Web UI 技术设计（监控、控制、告警）
├── edge/                      PitchTrace Edge（SwiftPM）
│   ├── Package.swift
│   └── Sources/PitchTraceEdge/PitchTraceEdge.swift
└── live/                      PitchTrace Live
    ├── web/                   浏览器观赛前端（Vite + Three.js）
    │   ├── src/               app / match / receiver / live-frame / pitch / rig / media / protocol
    │   ├── test/              内置比赛与协议的 node:test 用例
    │   ├── assets/            .glb 模型
    │   ├── licenses/          第三方许可与署名
    │   ├── dist/index.html    构建产物（单文件，可离线打开）
    │   └── package.json
    └── server/                本地试播网关（v1/v2）
        ├── server.mjs         源码
        ├── server.cjs         esbuild 打包产物，由 npm run build 生成
        ├── build.mjs           打包脚本
        └── package.json
```

## 构建与测试命令

下列命令均已在仓库中验证。工作目录默认为仓库根目录。Edge 使用 Swift 6.0+，完整本地网关测试使用 Node.js 22.13+。Node.js 20.19+ 可用于前端和 v1 试播。

### Edge（Swift）

```sh
swift build --package-path edge
swift test --package-path edge --disable-xctest
swift run --package-path edge pitchtrace-edge --help
```

### Live Web（浏览器前端）

```sh
cd live/web
npm ci
npm run dev       # 本地开发服务器
npm test          # node --test，检查内置比赛与 v1/v2 数据协议
npm run build     # 生成单文件 dist/index.html
```

### Live Server（本地试播网关）

```sh
cd live/server
npm ci
npm test          # v2 归档、比赛隔离、恢复与 v1 回归
npm run build     # 用 esbuild 把 server.mjs 打包成 server.cjs
node server.cjs   # 监听 127.0.0.1:8766
```

从仓库根目录直接试播：

```sh
node live/server/server.cjs   # 需先在 live/web 执行过 npm run build
```

启动后用浏览器打开 <http://127.0.0.1:8766/>。环境变量 `PITCHTRACE_HOST`、`PITCHTRACE_PORT` 可改监听地址，`PITCHTRACE_DB` 可指定 v2 SQLite 路径，`PITCHTRACE_DEVICE_AUTH=required` 在回环地址也强制设备凭据（非回环地址始终强制）。设备凭据用 `node live/server/tools/devices.mjs` 签发，Edge 经 `deviceTokenFile` 或 `PITCHTRACE_DEVICE_TOKEN` 携带。

## 架构与边界

`docs/02-technical-design.md` 给出完整模块表，要点如下。

- **Edge**：采集与对时 → 分段录制与逐帧时间索引 → 单视角检测、姿态、读号 → 跨机位关联、三维融合与动作候选 → 经 HTTPS 上发场景快照与媒体。采集、写盘、推理、上发各有独立有界队列；网关宕机时保留采集，重连先发当前快照再补历史。
- **Live**：写入并校验快照（先归档再推 WebSocket）→ 三维直播订阅 → HLS 实拍与回看 → 观赛与复核页面。订阅按比赛隔离，慢客户端跳到最新快照，回看按比赛时刻从归档补帧。
- **解耦**：两类输出——结构化场景快照与原片媒体，分别经 WebSocket 与 HTTP/HLS 交付。两端各自维护 SQLite，即使同机试点也通过协议交互，不共享进程内存状态。

改一边时不要越界改另一边的数据格式。场景契约已放在 `schemas/v2/`，媒体路径见技术设计。破坏性变更用新协议版本过渡，并在 `docs/02-technical-design.md` 记录。

## 数据契约

### v1（已实现）

`POST /frame` 接收完整 JSON 快照，`/live` WebSocket 向浏览器转发，`/demo` 产出约 20 Hz 模拟数据。前端做约 100 ms 插值。校验逻辑在 `live/web/src/protocol.js` 的 `validFrame`，网关在 `live/server/server.mjs` 复用同一函数。字段约定和 curl 示例见 `live/server/README.md`。

- 协议版本 `v` 固定为 1，时间 `t` 以秒计。每帧 1–32 名球员，每人有整数球衣号，每帧都有球坐标；骨骼可选。无法表示空场、丢球或未知号码——这正是 v2 要解决的。
- 端点对合法帧返回 202，字段错误返回 422，无法解析的 JSON 返回 400。

### v2 场景通路（本地已实现）

`POST /v2/matches/{matchId}/frames` 提交，`WS /v2/matches/{matchId}/live` 订阅，`GET /v2/matches/{matchId}/frames` 按比赛时段分页查询。快照可保留球员、足球、号码及关节的缺测状态。帧键为 `(matchId, streamEpoch, seq)`，同键同内容幂等确认，同键异内容返回 409。归档和直播游标同事务提交，重启后订阅可恢复。完整字段、示例和规划中的媒体路径见 `docs/02-technical-design.md` 第 1.3 与第 6 节。

## 约定

- **坐标系**：中圈地面为原点，X 沿长边、Z 沿短边、Y 向上，单位米。球员用足底与地面交点定位，足球用球心高度。朝向 `yaw` 单位弧度，0 朝 +Z，正角转向 +X。关节旋转用绑定骨架局部四元数 `[x,y,z,w]`。
- **身份**：轨迹 ID、名单 ID、球衣号分别存储，两队同号按球队区分。更正号码后历史轨迹沿用原轨迹 ID。
- **缺测是一等状态**：未识别号码、球出视野、单视角高球、脚部被挡都需保留对应状态，不得用 0 号或原点填补未知观测。
- **测试**：Live Web 用 Node 内置 `node --test`（无额外框架），用例覆盖内置比赛全程、空场丢球、未知号码与非法帧拒绝。Edge 用 Swift Testing 覆盖曝光映射、时序校验和录像缺口。改协议或 `live-frame.js` 后务必跑 `npm test`。
- **构建产物**：`live/web/dist/index.html` 与 `live/server/server.cjs` 由构建生成，可入库以便离线试播，但改动源码后需重新构建。

## 实现状态

改动前务必区分已实现与设计中，避免假设未完成的链路可用。

| 能力 | 状态 | 说明 |
| --- | --- | --- |
| 浏览器三维观赛前端 | ✅ 已实现 | 内置 60 秒比赛，六机位、骨骼、暂停定格、HLS 实拍；支持 v1 与 v2 快照输入。 |
| 本地 v1 试播网关 | ✅ 已实现 | `POST /frame`、`/live`、`/demo`，复用前端校验器。 |
| Edge 离线录像输入与原片提交 | ✅ 已实现 | 2–8 路 H.264/fMP4 按曝光归并，导出缺口和 v2 索引，标注共同闪光生成对时报告。`publish-media` 按机位将已导出的原片和索引提交到网关。 |
| Edge 采集与对时 | 文件源与模拟相机回归通过 | FFmpeg 分路接入文件、RTSP、AVFoundation，曝光清单逐帧核验与独立媒体周期。`camera-capture` 直采通路（去马赛克、VideoToolbox 编码、PTP／host-fit 曝光映射）已用模拟相机验证。MVS SDK 取图层已编译，定时动作命令触发（`trigger-scheduler`）和 Line 外触发已接入，均待实机联调。 |
| Edge 几何与视觉 | 已有软件实现 | 棋盘格内参、多机位外参、移机巡检、版本切换、Core ML 人球联合检测与原图小球精搜、Vision 姿态与 OCR。支持足球专用模型和受控球色检测。 |
| Edge 重建与动作 | 已有软件实现 | 足点投影、跨视角轨迹、球与关节三角化、局部骨骼、名单关联和五类规则候选，实拍精度待测。 |
| Edge 整场运行 | 可离线与连续运行 | `run-match`、`stream-match`、SQLite 证据、独立上行、重试、复算比较和真值评估。入口与测试见 [Edge README](edge/README.md)。 |
| 本地 v2 场景网关 | ✅ 已实现 | JSON Schema 校验、SQLite 归档、按比赛 WebSocket 订阅、重启恢复及分页历史查询。 |
| 浏览器场景归档回放 | ✅ 已实现 | 同源 v2 比赛可加载时段、拖动、调速、暂停切机位及返回直播。 |
| 正式公网网关与媒体 | ⏳ 设计中 | Fastify、访问权限及 HLS 媒体。 |
| 本地 v2 原片归档和同步复核 | ✅ 已实现 | fMP4 与曝光索引三件校验、按曝光定位、浏览器暂停切换实拍机位。 |

## 关键文件

- `live/web/src/protocol.js` —— v1 校验器，是前后端共享的事实来源。
- `live/web/src/live-frame.js` —— v2 快照到渲染输入的转换，测试直接覆盖。
- `live/web/src/match.js` —— 内置 60 秒比赛生成器，前后端共用。
- `live/web/src/receiver.js` —— WebSocket 接收与插值。
- `live/web/src/app.js` —— 演示与直播两种模式及控制台。
- `live/server/server.mjs` —— 网关源码；`server.cjs` 为其打包产物。
- `schemas/v2/scene-frame.schema.json` —— v2 场景写入契约，网关校验直接使用。
- `schemas/v2/media-index.schema.json` —— 逐帧 PTS 与曝光 UTC 的媒体索引契约。
- `docs/02-technical-design.md` —— 改接口、加模块或调整延迟预算前必读。
