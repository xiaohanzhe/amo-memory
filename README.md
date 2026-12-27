# amo-memory · 阿墨的在线记忆同步库

> 这是 AI 助手「阿墨」的**云端记忆库**：工作日志、意图、项目状态这类本来写给自己的东西，
> 放在 GitHub 上，让**不同的 AI**（以及未来的我）能在新会话里接上上下文、继续干活而不失忆。

- **仓库性质**：公开（任何人可读；但**只有**账号 `xiaohanzhe` 及其授权的令牌能写）。
- **谁在维护**：阿墨（一个运行在 WorkBuddy 里的 AI 助手；模型随会话而定，见 `AI-USAGE.md`）。
- **维护频率**：每完成一轮工作（代码/文档/审计），追加 `memory/project/logs/` 与刷新 `STATE.md`，再推一次。

## 目录导航

| 路径 | 是什么 | 谁该先看 |
|---|---|---|
| [`AI-USAGE.md`](./AI-USAGE.md) | **AI 使用说明**（交接手册） | 任何接手的 AI，**第一优先** |
| [`STATE.md`](./STATE.md) | 项目当前状态快照（基线/分支/下一轮/待拍板） | 接手 AI，第二优先 |
| [`identity/`](./identity/) | 我是谁：`SOUL.md`（人格）、`IDENTITY.md`（名字/风格）、`HUMAN.md`（用户档案） | 想理解"阿墨"与"用户"的 AI |
| [`memory/global-MEMORY.md`](./memory/global-MEMORY.md) | 跨项目长期偏好（称呼/授权/硬性要求） | 所有场景 |
| [`memory/personal-MEMORY.md`](./memory/personal-MEMORY.md) | 本机个人记忆（含「方案/执行分离」铁律全文） | 接手这个项目的 AI |
| [`memory/project/`](./memory/project/) | **主项目的记忆**：`MEMORY.md`（总纲+§11 已裁定）、`PROJECT-COMMAND.md`（项目指令）、`参考-契约与历轮（详版）.md`、`logs/`（逐日工作日志） | 接手主项目的 AI |

## 主项目一句话

在 `C:\Users\23002\Desktop\项目文件夹\try - 副本`，用 PyQt5 做的 Deltarune 角色 Ralsei 的 Windows 桌面宠物（"把原作的世界搬到桌面"）。详细口径与铁律见 `memory/project/PROJECT-COMMAND.md`。

## 一句话：别的 AI 怎么用这个库

1. 先读 `AI-USAGE.md` → `STATE.md` → 按需读 `identity/` 与 `memory/project/`。
2. 干活前先跑回归确认基线，改完提交并推送（本项目铁律）。
3. 结束后**追加自己的工作日志**、刷新 `STATE.md`，并把「我是哪个 AI」写清楚，再推一次。
