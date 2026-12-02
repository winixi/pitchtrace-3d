# Kiro configuration quick reference

[English development record](KIRO_DEVELOPMENT.md) | [中文开发记录](KIRO_DEVELOPMENT.zh-CN.md)

Reviewed on December 2, 2026. This guide describes checked-in configuration and verification commands; it is not a transcript of agent executions or evidence that every configured hook ran.

## Files and intended roles

| Path | Intended use |
| --- | --- |
| `.kiro/steering/product.md` | Product scope and implementation status. Consult the current source and root `AGENTS.md` when status differs. |
| `.kiro/steering/structure.md` | Directories, module responsibilities, and important source paths. |
| `.kiro/steering/tech.md` | Runtime requirements and build/test commands. |
| `.kiro/steering/protocol.md` | Coordinates, time units, identity, missing observations, and versioned contracts. |
| `.kiro/steering/testing.md` | Verification expectations by subsystem. |
| `.kiro/steering/commit.md` | Chinese commit-message conventions. |
| `.kiro/agents/edge-dev.md` | Swift/Python Edge role and configured file/shell rules. |
| `.kiro/agents/live-web-dev.md` | Browser/gateway role and configured file/shell rules. |
| `.kiro/hooks/test-on-protocol-change.json` | Requests web tests after selected protocol/playback sources are saved. |
| `.kiro/hooks/rebuild-on-server-source-change.json` | Requests gateway tests and `server.cjs` regeneration after `.mjs` changes. |
| `.kiro/hooks/test-on-edge-swift-change.json` | Requests Swift tests after Edge Swift source changes. |
| `.kiro/skills/release-checklist/SKILL.md` | Describes the build, test, generated-artifact, and optional integration checklist. |

## How to verify the configuration

Read the actual files under [`.kiro/`](../.kiro/). Hook JSON contains `PostFileSave` matchers and agent prompts. These are instructions requesting work, not standalone test runners. Product/version support, loading, permission behavior, and hook delivery must be checked in the active Kiro session.

Configured role names and permission rules do not prove that the role was invoked for a particular commit. Use session logs for tool attribution and test/build logs for execution results.

## Commands from the repository root

```sh
swift build --package-path edge
swift test --package-path edge --disable-xctest
npm test --prefix live/web
npm run build --prefix live/web
npm test --prefix live/server
npm run build --prefix live/server
```

The local v2 gateway needs Node.js 22.13+. See [Edge setup](../edge/README.md) for Python/media dependencies and the Swift Testing plugin-path workaround. Install each Node project's locked dependencies with `npm ci` in its own directory when needed.

`live/web/dist/index.html` and `live/server/server.cjs` are generated outputs. Rebuild the relevant project after source changes, inspect the diff, and record the checks actually run. Avoid reporting sample test counts, invented execution transcripts, or development-speed percentages as measured results.

## Commit evidence

Configuration was introduced in `68fc23d` (November 24, 2026) and revised in `2c3362a` (November 26, 2026). The Edge Web UI implementation sequence is documented with source commits in the [development record](KIRO_DEVELOPMENT.md). A configuration commit is not evidence of a business-logic change or a successful release build.
