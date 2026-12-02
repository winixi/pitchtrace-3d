# PitchTrace Edge Web UI

本地设备监控与采集控制界面。核对日期：2026-12-02。当前软件行为以 `WebUICommand.swift`、`SystemMonitor.swift` 和浏览器资源源码为准；阶段报告中的手工估算不作为当前性能承诺。

## ⚡ 快速开始

```bash
# 启动服务器
swift run --package-path edge pitchtrace-edge web-ui

# 访问界面
open http://127.0.0.1:8765
```

---

## 当前能力与边界

- Swift/Swifter HTTP 服务、单页监控界面及 WebSocket 状态推送。
- 后台约每秒汇总一次状态，有变化时广播；前端重连失败后可改用 5 秒 HTTP 轮询。这是代码中的调度间隔，不是端到端延迟保证。
- 采集开始／结束控制、处理暂停／恢复、机位预览、推理积压、待上传数及整机 CPU／内存采样。
- 默认监听 `127.0.0.1:8765`。当前控制接口没有身份验证；局域网部署边界见下方安全说明。
- 帧率和曝光偏差不在当前采集状态文件中，不能当作已经接入的实测指标；GPU 指标仍待实现。

未保留独立测量依据的“低于 100 ms 延迟”“节省 50–90% 带宽”“CPU 低于 0.1%”“50 KB 内存”“永不掉线”和“生产就绪”结论不作为当前声明。实际表现需在具体版本、设备、数据源和负载下测量。

## 数据来源

`SystemMonitor` 读取 capture 输出根目录的 `health.json`、`raw/<机位>/<周期>/status.json` 及已封口媒体。指定 `--run-dir` 时还读取 stream-match 的处理状态。缺少数据或未采集的指标保持缺测，不用示例数值代替现场测量。

## 📖 文档

| 文档 | 说明 |
|-----|------|
| [final-delivery.md](history/final-delivery.md) | 最终交付报告 |
| [demo-guide.md](demo-guide.md) | 演示指南 |
| [summary-three-phases.md](history/summary-three-phases.md) | 三阶段总览 |
| [phase3.5-complete.md](history/phase3.5-complete.md) | Phase 3.5 详情 |

---

## 🧪 验证

```bash
# 完整验证
./edge/scripts/webui/verify-webui.sh

# 单元测试
swift test --package-path edge --disable-xctest

# 手动测试
curl http://127.0.0.1:8765/api/health  # → OK
curl http://127.0.0.1:8765/api/status  # → JSON
```

---

## 🔧 命令行参数

```bash
# 指定监听地址
swift run --package-path edge pitchtrace-edge web-ui --bind 0.0.0.0:8765

# 只读监控一个采集目录（capture 的输出根目录）
swift run --package-path edge pitchtrace-edge web-ui --match-dir /path/to/session
# 监控并允许场务开始／结束采集
swift run --package-path edge pitchtrace-edge web-ui --match-dir /path/to/session --capture-config cameras.json
# 同时显示 stream-match 的推理积压与待上传数
swift run --package-path edge pitchtrace-edge web-ui --match-dir /path/to/session --capture-config cameras.json --run-dir /path/to/stream-run

# 显示帮助
swift run --package-path edge pitchtrace-edge web-ui --help
```

---

## 🌐 API 端点

| 端点 | 类型 | 说明 |
|-----|------|------|
| `/` | HTTP | HTML 前端 |
| `/api/health` | HTTP | 健康检查 |
| `/api/status` | HTTP | 状态查询 |
| `/api/live` | WebSocket | 实时推送 |
| `/api/control/start` | POST | 以 `--capture-config` 启动 `capture`，已有采集在写同一目录时返回 409 |
| `/api/control/stop` | POST | 写入 `STOP` 标记有序停止，也能停止 Web UI 之外启动的采集；采集尚未写出首份 health.json 时返回 409 |
| `/api/preview/:cameraId` | GET | 最新已封口片段首帧的 320×180 JPEG，无片段时 404 |
| `/api/metrics` | GET | 最近 5 分钟、每秒一个点的积压行数、队列年龄、处理速率、待上传数和录制码率，另给队列年龄 P50／P95／最大值 |

### 采集控制

- 控制请求须带 `X-PitchTrace-Control: 1`，带 `Origin` 时须与 `Host` 同源，否则返回 403。这样其他网页无法借场务浏览器发起跨站 POST。控制接口仍无认证，`--bind 0.0.0.0` 时局域网内任何人都能开始或结束采集。
- 未提供 `--capture-config` 时控制接口返回 501，页面按钮保持禁用。
- 开始前若目录里留有上一次的 `STOP`，且确认没有采集在运行，Web UI 会移走它。由 Web UI 启动的采集退出后，它写入的 `STOP` 也会被移走。
- Web UI 退出不会结束它启动的采集；重启 Web UI 后按 health.json 识别正在运行的采集，仍可结束。终端里按 Ctrl-C 会同时向前台进程组发送 SIGINT，采集会有序封口退出。

### 状态口径

状态只来自 capture 写盘的文件。`matchState` 取 `idle`、`capturing`、`stopping`、`stopped`、`unresponsive`（health.json 超过 5 秒未刷新但仍有活动机位）。机位给出最新媒体周期、周期数、已封口段数、实测码率、输入类型、曝光时钟来源和失败原因。帧率和曝光偏差不在采集层记录，状态中不提供；剩余录制时长只在 capture 已估算时给出。

指定 `--run-dir` 后，`processing` 字段来自 stream-match 的 `stream-state.json`：状态、场景帧数、处理速率、积压行数、队列年龄（`backlogExposureSeconds`）和待上传数。超过 5 秒未刷新的运行显示为 `unresponsive`。队列年龄达到 60 秒告警、240 秒报错，对应曝光到首次绘制 300 秒的上限。指标历史只在内存中保存，Web UI 重启后清空。

---

## 🎨 UI 组件

### 连接状态指示器
```
[● WebSocket]      ← 实时推送 (绿色)
[● HTTP Polling]   ← HTTP 降级 (绿色)
[● Connecting...]  ← 正在连接 (黄色)
[● Reconnecting (N)...] ← 重连中 (黄色)
```

### 机位与告警

机位卡片和告警以 `/api/status` 返回的观测为准。当前未采集的帧率、曝光偏差保持缺测；历史界面草图中的示例值不作为实际测量。

## 🔐 安全

**开发环境**:
- ✅ 本地回环 (127.0.0.1)
- ⚠️ 无身份验证
- ⚠️ 无加密 (ws://)

**进一步部署前需要实现并验证的事项**：
1. 使用 Nginx/Caddy 反向代理
2. 终止 TLS (wss://)
3. 添加 JWT 认证
4. 配置速率限制

---

## 🚧 已知限制

- Session-UUID 映射缺失（60 秒超时清理）
- 广播无确认机制（重连发送完整状态）
- 无消息队列（短暂断线丢失更新）
- 单进程实现；并发客户端容量尚无保留的负载测试结果。

---

## 🔮 未来增强

- [x] 控制接口 (启动/停止)
- [x] 机位预览
- [x] 暂停/恢复处理（`--run-dir`，运行目录 `PAUSE` 标记）
- [x] 性能指标 `/api/metrics`（积压、队列年龄、待上传数）
- [x] 整机 CPU／内存指标（`/api/metrics` 的 `resources`）
- [ ] GPU 指标
- [ ] 录像回放
- [ ] 性能监控 (Prometheus)
- [ ] 多比赛支持
- [ ] 增量更新 (JSON Patch)

---

## 验证记录与历史材料

当前测试结果以实际运行日志为准。历史阶段中的测试数量、代码行数和工时不作为当前版本的测量结论；当前实现仍有上方列出的限制。

- [Kiro 开发说明（英文）](../../../docs/KIRO_DEVELOPMENT.md)
- [Kiro 开发说明（中文）](../../../docs/KIRO_DEVELOPMENT.zh-CN.md)
- [历史阶段报告](history/summary-three-phases.md)：保留开发过程背景，其中样例数据、手工估算与当时测试结果不能直接当作当前性能保证。

从仓库根目录运行测试与帮助命令：

```sh
swift test --package-path edge --disable-xctest
swift run --package-path edge pitchtrace-edge web-ui --help
```
