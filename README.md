<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/omdsh-dev/dsh-better-goal/main/docs/assets/hero-dark.svg">
    <img src="https://raw.githubusercontent.com/omdsh-dev/dsh-better-goal/main/docs/assets/hero-light.svg" width="100%" alt="dsh-better-goal — 模型自主推进，你握着方向盘和刹车">
  </picture>
</p>

<h1 align="center">dsh-better-goal</h1>

<p align="center">
  <strong>持久化长期目标：模型自主跨轮推进，不盲目空转，随时暂停改向。</strong>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/dsh-better-goal"><img src="https://img.shields.io/npm/v/dsh-better-goal.svg" alt="npm 版本"></a>
  <a href="LICENSE"><img alt="Apache-2.0" src="https://img.shields.io/github/license/omdsh-dev/dsh-better-goal?color=blue"></a>
  <a href="package.json"><img alt="DSH 0.3.x" src="https://img.shields.io/badge/DSH-0.3.x-15805B"></a>
  <a href="https://github.com/omdsh-dev/dsh-better-dsh"><img alt="Part of Better DSH" src="https://img.shields.io/badge/part%20of-dsh--better--dsh-246FA3"></a>
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#推进闭环">推进闭环</a> ·
  <a href="#命令与工具">命令与工具</a> ·
  <a href="#关键配置">关键配置</a>
</p>

> [!TIP]
> 本插件是 **[Better DSH](https://github.com/omdsh-dev/dsh-better-dsh)**（`dsh-better-dsh`）套装的一部分：支持单独安装，但**更推荐直接安装完整套装**（请勿同时显式添加两者）。

## 快速开始

```sh
# 推荐：安装 Better DSH 全家桶（已包含本插件与工程预设）
dsh plugin --profile <profile> add dsh-better-dsh

# 或仅单独安装本插件
dsh plugin --profile <profile> add dsh-better-goal
```

> 安装或升级后请**重启对应 profile**；适配 **DSH `0.3.x`**。在任意会话输入 `/goal 把 packages/foo 迁移到新 API，直到 pnpm test 全绿` 即可启动。

## 推进闭环

在空闲边界自动排入下一轮；续跑前先等待活跃子代理与后台 job，重启或 Fork 后需显式 `resume` 才继续，绝不偷跑。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/omdsh-dev/dsh-better-goal/main/docs/assets/lifecycle-dark.svg">
    <img src="https://raw.githubusercontent.com/omdsh-dev/dsh-better-goal/main/docs/assets/lifecycle-light.svg" width="100%" alt="dsh-better-goal 跨轮自动推进闭环">
  </picture>
</p>

## 命令与工具

输入框上方的 **GoalBar** 提供一键暂停、恢复、编辑、清除与历史检索；也支持斜杠命令：

| 命令 | 作用 |
| --- | --- |
| `/goal` / `/goal <objective>` | 查看当前目标，或创建并替换目标（轮数归零） |
| `/goal edit <objective>` | 就地修改目标，保留已跑轮数 |
| `/goal pause` / `/goal resume` | 暂停或恢复自动续跑（同 `off` / `on`） |
| `/goal complete` / `/goal fail <reason>` | 标记完成，或记录阻塞原因（仅人类）并停止 |
| `/goal clear` | 清除当前目标（历史仍可检索） |

<details>
<summary><strong>模型侧单个 <code>goal</code> 工具动作与行为边界</strong></summary>

- 工具动作：`get` / `set` / `pause` / `complete` / `resume`（`agent` 模式下暴露 `max_goal_rounds`）。
- 边界：不是定时任务（cron）；等待超时不会强杀后台 job；变更走 revision 校验并兼容原生 `goal/change` 格式。
</details>

## 关键配置

| 设置项 | 默认值 | 说明 | 生效方式 |
| --- | --- | --- | --- |
| `roundLimitMode` | `agent` | `agent`（模型自定）/ `fixed`（固定）/ `unlimited`（不限） | 保存即生效 |
| `roundLimit` | `256` | `fixed` 模式下的最大自动续跑轮数 | 保存即生效 |
| `spinHintSeconds` | `120` 秒 | 短于该时长自动附带防空转提醒（`0` 关闭） | 保存即生效 |
| `jobWaitSeconds` | `2400` 秒 | 续跑前等待上一轮后台 job 上限（`0` 不等） | 保存即生效 |
| `implementation` | `enhanced` | 切换增强实现或 DSH 原生实现（共用同一存储格式） | 需重载 profile |

<details>
<summary><strong>开发与测试</strong></summary>

```sh
npm test        # 单元与组件测试
npm run smoke   # 真实 DSH 宿主运行时冒烟
```

架构与数据格式见 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)。
</details>

## 许可

[Apache License 2.0](LICENSE)。
