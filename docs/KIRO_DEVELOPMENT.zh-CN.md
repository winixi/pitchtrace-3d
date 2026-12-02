# Kiro 开发记录与仓库证据

[English](KIRO_DEVELOPMENT.md) | 简体中文

核对日期：2026-12-02。本文将仓库中的 Kiro 配置与 Git 可核实的实现改动分开记录，替代缺少保留执行记录支持的案例叙述和效率估算。

## Kiro 案例的范围

维护者于 2026-12-02 确认，Kiro 实际参与了 **Live 前端、网关和 v2 场景／媒体协议**的实现与修改。项目开发记录还将 **Edge Web UI** 列为具体案例，包括 Swift/Swifter HTTP 服务、浏览器监控界面、运行状态采集、WebSocket 推送，以及重连和 HTTP 轮询降级。这里说明 Kiro 参与的范围，不表示这些模块每一行代码都由 Kiro 独立完成。

上述工具使用范围来自维护者确认；下表则是可独立检查的仓库历史。每个提交说明具体文件改动，不表示该提交的全部代码都由 Kiro 生成。本文不将其他 Edge 处理模块和整个代码库整体归于 Kiro。Git 不能独立证明使用的代理、提示词历史或某次 hook 是否执行。

## 可核实的时间线

以下提交链接已同步至 2026-12-02 清理三份厂商 PDF 后的历史。应用源码与资源、作者／提交者时间及提交关系均已保留，提交号因历史重写而变化；厂商资料通过原厂链接查阅。


以下日期采用提交作者的 UTC+08:00 时间。首次提交是当前保留历史中最早的仓库记录，不能单独证明此前没有任何开发工作。

| 日期 | 提交 | Git 中实际可见的改动 |
| --- | --- | --- |
| 2026-11-24 | [c8dcf43](https://github.com/winixi/pitchtrace-3d/commit/c8dcf43) | 初始化仓库并加入 MIT 许可证。 |
| 2026-11-24 | [68fc23d](https://github.com/winixi/pitchtrace-3d/commit/68fc23d) | 加入 `.kiro/` 代理、hooks、steering 和发布清单。 |
| 2026-11-24 | [7c66779](https://github.com/winixi/pitchtrace-3d/commit/7c66779) | 加入浏览器人物展示及体型、外观控制。 |
| 2026-11-25 | [ef8330d](https://github.com/winixi/pitchtrace-3d/commit/ef8330d) | 加入 v2 场景网关、SQLite 归档与比赛隔离。 |
| 2026-11-25 | [3ab11a4](https://github.com/winixi/pitchtrace-3d/commit/3ab11a4) | 加入分页归档回放与浏览器面板。 |
| 2026-11-25 | [ffcac93](https://github.com/winixi/pitchtrace-3d/commit/ffcac93) | 加入 fMP4 媒体归档、逐帧曝光索引及同步复核。 |
| 2026-11-26 | [2c3362a](https://github.com/winixi/pitchtrace-3d/commit/2c3362a) | 更新 `.kiro/` 配置，并非骨骼渲染修复或构建产物发布。 |
| 2026-11-27 | [588fdfc](https://github.com/winixi/pitchtrace-3d/commit/588fdfc) | 加入 Edge Web UI HTTP 服务、静态界面、CLI 入口、依赖和测试。 |
| 2026-11-27 | [cae1ac5](https://github.com/winixi/pitchtrace-3d/commit/cae1ac5) | 通过 `SystemMonitor` 接入运行状态采集。 |
| 2026-11-27 | [96f2fc5](https://github.com/winixi/pitchtrace-3d/commit/96f2fc5) | 为异步监控加入线程安全状态缓存。 |
| 2026-11-27 | [f888d32](https://github.com/winixi/pitchtrace-3d/commit/f888d32) | 加入 WebSocket 连接管理和状态广播。 |
| 2026-11-27 | [c3bbe56](https://github.com/winixi/pitchtrace-3d/commit/c3bbe56) | 加入浏览器 WebSocket 监控和 HTTP 轮询降级。 |

设计草案和阶段报告保留开发过程信息，不是当前性能认证。后续源码增加了采集控制、预览与处理指标；当前能力以源码和 [Edge README](../edge/README.md) 为准。

## 已入库的 Kiro 配置

配置位于仓库根目录 [`.kiro/`](../.kiro/)。以下说明配置请求执行的工作，不将其写成每次开发会话均已成功执行的事实。

| 配置 | 用途及对应的项目问题 |
| --- | --- |
| [Steering](../.kiro/steering/) | 保存产品范围、目录边界、构建测试命令、协议约定、缺测处理及中文提交规范。`protocol.md` 区分轨迹、名单与球衣号身份，并保留缺测状态。 |
| [`edge-dev`](../.kiro/agents/edge-dev.md) | 配置 Swift/Python Edge 开发角色，写入规则覆盖 `edge/` 与 `.kiro/`，另有其他路径及命令规则。 |
| [`live-web-dev`](../.kiro/agents/live-web-dev.md) | 配置浏览器与网关开发角色，范围覆盖 `live/`、`schemas/` 与 `.kiro/`。 |
| [协议测试 hook](../.kiro/hooks/test-on-protocol-change.json) | `PostFileSave` 提示：修改协议、场景转换、比赛、接收或归档源码后运行 Web 测试。 |
| [网关重建 hook](../.kiro/hooks/rebuild-on-server-source-change.json) | `PostFileSave` 提示：修改 `.mjs` 后运行网关测试并重新生成 `server.cjs`。 |
| [Edge 测试 hook](../.kiro/hooks/test-on-edge-swift-change.json) | `PostFileSave` 提示：修改 Edge Swift 源码后运行 Swift 测试。 |
| [发布清单](../.kiro/skills/release-checklist/SKILL.md) | 可复用的构建、测试、产物、文档和可选集成核对流程。 |

Hooks 是给代理的指令，不是独立 CI 作业。代理加载、权限解释与 hook 执行取决于 Kiro 产品版本和会话设置。仓库文件本身不能证明运行时强制生效、测试全部执行，也不能证明曾使用 Kiro CLI、Web、Crew、MCP、powers 或属性测试。

## 验证与边界

以当前源码、测试输出和构建日志验证功能。从仓库根目录运行：

```sh
npm test --prefix live/web
npm test --prefix live/server
swift test --package-path edge --disable-xctest
```

网关测试需要 Node.js 22.13+ 和监听回环端口的权限。部分 Command Line Tools 环境需要增加 Swift Testing 插件路径，见 [Edge README](../edge/README.md)。

本文不宣称开发速度、回归率、提醒次数或节省时间的前后对照结果。旧版百分比、精确开发工时、测试失败故事和不匹配的提交归属缺少仓库证据，已移除。测试通过也不等于完成实拍重建精度、多机位持续吞吐或生产部署验收。

## 评委入口

- [浏览器演示](https://winixi.github.io/pitchtrace-3d/)：内置模拟比赛，支持暂停和虚拟机位控制。
- [两分钟视频](https://www.youtube.com/watch?v=7eKhGtz6zi4)：先介绍八机位规划，再展示现有软件；规划示意与生成样例有明确说明。
- [英文安装与离线 Edge 样例](../README.md#edge-cli-preview--offline-quick-start)：双机位生成输入，不作为实拍验收证据。
- [第三方素材署名](../live/web/licenses/CREDITS.txt)：复用素材及其许可引用。

本文有对应英文版本，可作为中文开发总结的英文评审入口；中文工程与历史记录提供额外实现背景。
