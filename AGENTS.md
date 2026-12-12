# AGENTS.md — dsh-better-goal

DSH 目标域（goal / change）增强插件与会话 UI。版本与依赖以 `package.json` 为准。

## 常用命令

- `pnpm typecheck` — TypeScript 检查
- `pnpm build` — 构建 `lib/` 与浏览器 closure（`lib/client.js`）
- `pnpm test` — 构建并运行单测
- `pnpm smoke` — 运行冒烟验证

## 规则

- **历史会话兼容**：保持原生 goal/change v1 日志与 projection 兼容，安装或升级不得自动改动已有会话的 phase、预算或 activation。
- **测试边界**：客户端测试使用 esbuild + `react-test-renderer`，不用 jsdom 替代真实渲染边界。
- **产物与许可**：不提交 `lib/`；保留 `LICENSE`。

## 文档目录

- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) — 目标域实现与架构说明
- [README.md](README.md) — 安装与配置说明
- 主仓共享规范：`docs/UI-KIT.md`（UI/测试契约）、`docs/RELEASE.md`（多仓发版）
