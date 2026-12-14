<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/omdsh-dev/dsh-better-goal/main/docs/assets/hero-dark.svg">
    <img src="https://raw.githubusercontent.com/omdsh-dev/dsh-better-goal/main/docs/assets/hero-light.svg" width="100%" alt="dsh-better-goal — 模型自主推进，你握着方向盘和刹车">
  </picture>
</p>

<h1 align="center">dsh-better-goal</h1>

<p align="center">
  <strong>给 DSH 会话装上长期目标：模型自主跨轮推进，方向和刹车始终在你手里。</strong><br>
  把需要几十轮工具调用的复杂任务沉淀为一个持久化目标，自动续跑、不盲目空转、随时可暂停或改向。
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/dsh-better-goal"><img src="https://img.shields.io/npm/v/dsh-better-goal.svg" alt="npm 版本"></a>
  <a href="LICENSE"><img alt="Apache-2.0" src="https://img.shields.io/github/license/omdsh-dev/dsh-better-goal?color=blue"></a>
  <a href="package.json"><img alt="DSH 0.3.0-rc.1" src="https://img.shields.io/badge/DSH-0.3.0--rc.1-15805B"></a>
  <a href="https://github.com/omdsh-dev/dsh-better-dsh"><img alt="Part of Better DSH" src="https://img.shields.io/badge/part%20of-dsh--better--dsh-246FA3"></a>
</p>

<p align="center">
  <a href="#它能带来什么">核心价值</a> ·
  <a href="#一次目标怎么推进">推进闭环</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#常用命令与-goalbar">命令与界面</a> ·
  <a href="#设置与轮数策略">设置</a> ·
  <a href="#恢复与行为边界">边界</a> ·
  <a href="#开发">开发</a>
</p>

---

## 它能带来什么

- **不用每轮盯着催进度**：目标持久化在会话里，跨轮保留 objective、轮数和状态；每一轮完成后在安静边界自动排入下一轮。
- **不会盲目空转烧额度**：续跑前会先等运行中的子代理结束，再给上一轮的后台 job 一个有界等待（默认最多 40 分钟，不会强杀 job）；上一轮短于 120 秒时自动附带防空转提醒。
- **人始终掌握方向盘**：输入框上方的 **GoalBar** 和 `/goal` 命令支持随时暂停、恢复、就地修改目标、标记失败或查看历史记录；轮数策略可在运行中热更新。
- **模型只有一个简洁工具**：增强实现只暴露单个 `goal` 工具（`get` / `set` / `pause` / `complete` / `resume`），模型无需维护繁琐的 ID 或版本号。
- **重启与 Fork 安全可控**：关闭页面、重启宿主或 fork 会话后，会从会话日志完整恢复目标与已跑轮数，但默认处于未激活状态，等你显式 `resume` 才继续跑，绝不偷跑。
- **支持随时切回原生实现**：可在设置页切换增强实现与 DSH 原生实现，两者共用同一份持久格式，切换不丢目标。

## 一次目标怎么推进

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/omdsh-dev/dsh-better-goal/main/docs/assets/lifecycle-dark.svg">
    <img src="https://raw.githubusercontent.com/omdsh-dev/dsh-better-goal/main/docs/assets/lifecycle-light.svg" width="100%" alt="dsh-better-goal 跨轮自动推进闭环">
  </picture>
</p>

1. **下达目标**：输入 `/goal <目标与验收标准>`，或由模型调用 `goal set`。目标立即激活，轮数从 `0` 开始。
2. **自主推进**：每轮结束后，驱动器在会话安静、没有人工排队消息且不在 plan mode 时自动发起下一轮。
3. **守卫与等待**：自动续跑前先等待活跃子代理；从第二轮起为上一轮的后台 job 留出最多 `jobWaitSeconds`（默认 `2400` 秒）等待窗口，并在过短轮次后提示模型避免空转。
4. **随时停下或收尾**：你可以随时 `/goal pause`、就地 `/goal edit` 或 `/goal fail <原因>`；模型遇到需要人拍板的问题也会主动 `pause` 说明；目标完全达成后调用 `complete` 收尾。

## 快速开始

验收基线为 **DSH `0.3.0-rc.1`**。既可以单独安装，也可以随 [Better DSH](https://github.com/omdsh-dev/dsh-better-dsh) 整套装配：

```sh
# 单独安装本插件
dsh plugin --profile <profile> add dsh-better-goal

# 或安装 Better DSH 全家桶（已包含本插件）
dsh plugin --profile <profile> add dsh-better-dsh
```

> 安装或升级后请**重启对应 profile**；不要同时显式添加本插件与 `dsh-better-dsh`（保留一个入口即可）。

安装完成后，在任意会话里直接输入：

```text
/goal 把 packages/foo 迁移到新 API，验收标准是 pnpm test 全绿
/goal pause
/goal resume
/goal clear
```

## 常用命令与 GoalBar

输入框上方的 **GoalBar** 会实时展示当前目标、已跑轮数和运行状态，并提供一键暂停、恢复、编辑、清除与历史检索入口；同样可以通过斜杠命令操作：

| 命令 | 作用 |
| --- | --- |
| `/goal` | 查看当前目标 |
| `/goal <objective>` | 创建或整体替换当前目标（轮数归零并立即开始） |
| `/goal edit <objective>` | 就地修改当前目标，保留已执行轮数 |
| `/goal pause` / `/goal off` | 暂停自动续跑 |
| `/goal resume` / `/goal on` | 恢复自动续跑 |
| `/goal complete` | 标记当前目标已完成 |
| `/goal fail <reason>` | 仅人类可用：记录阻塞原因并停止续跑 |
| `/goal clear` | 清除当前目标（历史记录仍可查阅） |

<details>
<summary><strong>模型侧 <code>goal</code> 工具动作</strong></summary>

| 动作 | 说明 |
| --- | --- |
| `get` | 读取当前目标，不存在则返回 `null` |
| `set` | 替换为新目标：重置轮数并立即激活 |
| `pause` | 暂停续跑，等待人类回复 |
| `complete` | 仅在当前证据覆盖完整目标时标记完成 |
| `resume` | 恢复现有目标，保留 objective 与已执行轮数 |

在 `agent` 轮数模式下，`set` / `resume` 还会暴露 `max_goal_rounds` 参数让模型自行评估轮数上限。
</details>

## 设置与轮数策略

在 Plugins 页的 `dsh-better-goal`（或 Better DSH 的「集成设置 → Goals」）中可按需调整：

| 设置项 | 默认值 | 作用 | 生效方式 |
| --- | --- | --- | --- |
| 轮数策略（`roundLimitMode`） | `agent` | `agent`（模型自定上限）/ `fixed`（固定上限）/ `unlimited`（不设策略上限） | **保存即生效** |
| 固定轮数上限（`roundLimit`） | `256` | `fixed` 模式下的最大自动续跑轮数 | **保存即生效** |
| 空转提醒阈值（`spinHintSeconds`） | `120` 秒 | 上一轮短于该时长时在下一轮附带防空转提示；`0` 关闭 | **保存即生效** |
| 后台任务等待上限（`jobWaitSeconds`） | `2400` 秒 | 续跑前等待上一轮后台 job 的最长时间；`0` 表示不等 | **保存即生效** |
| 实现选择（`implementation`） | `enhanced` | 切换本插件增强实现或 DSH 原生实现 | 需重载 profile |

## 恢复与行为边界

- **它不是定时任务（cron）**：续跑由上一轮结束后的空闲边界触发，不按墙钟时间定时唤醒。
- **不强杀、不越权**：等待超时不会取消后台 job；遇到需要人类决策的问题不会替你拍板。
- **安全可追溯**：所有变更都走 revision 校验并兼容 DSH 原生 `goal/change` 格式；已完成与已清除的目标均保留在目标历史中，支持搜索与筛选。

## 开发

```sh
npm test        # 单元与组件测试
npm run smoke   # 真实 DSH 宿主运行时冒烟
```

架构实现、数据格式与测试说明见 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)。

## 许可

[Apache License 2.0](LICENSE)。
