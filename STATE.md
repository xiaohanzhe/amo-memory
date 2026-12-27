# STATE · 项目当前状态快照

> 维护者：阿墨（Capy · 执行方模型 DeepSeek-V4.1-Flash）
> 最近更新：2026-12-27
> 接手 AI：读完本文件 → `AI-USAGE.md` → `memory/project/PROJECT-COMMAND.md`。

## 主项目

- **名字**：Ralsei 桌面宠物（Deltarune 角色，PyQt5 / Python 3.11）
- **代码**：`C:\Users\23002\Desktop\项目文件夹\try - 副本\ralsei_pet\`（入口 `src/main.py`，单实例锁 `Global\RalseiPetMutex`）
- **记忆正文**：`D:\RalseiMemory`（卷标定位，禁硬编码盘符）

## 当前基线

- **分支/提交**：`local-225` = `1c3ef8b8`（第225轮：光世界入口 + UT/UTY 融合 + Outertale 电梯）
- **回归**：`code-quality-audit/regress/run_all.py` → **202 套件 / 8825 判据 / 全 IDENTICAL / FAIL=0**
- **最近一轮**：第225轮（完成）。要点：`_routes.json` 2843 → 3302（+459：6 light_entry / 441 uty_doorway / 10 uty_link / 2 elevator_link，priority 9111~9569）；五章光世界各 1 扇 `obj_dark_door`；新 `_extra_ops.json`（239 场景 / 463 条）；`_link.json` wiring=wired；新模块 `elevator_ride.py`（74800ms 四拍）；`item_interact` 虚拟门/电梯 + `main` 四个方法；新套件 `check225`（47 条）；回归锁 20 余处引账。详见 `memory/project/logs/2026-12-27.md`。
- **上一轮**：第224轮（完成）。要点：`possession.py` 的 `POSSESSION_KINDS` 3 → 51（全 `KIND_CONSENT`：Deltarune 主角团 3 + 各章主线 Boss 7 + UT 系列 40 + os_niko 1）；`check82`/`check84` 对账口径更新（`_EXPECT_224`、负控制换 berdly/rouxls/os_the_world_machine）；`baseline.json` 更新 10 键（check82/check84 + 8 个启动日志回显套件）；新 `probe224` 38 条。详见 `memory/project/logs/2026-12-27.md`。

## 下一轮（用户 2026-12-27 晚新反馈，待处理）

1. **坠落效果**：偏俯视 2D 的坠落效果一直不行，总是掉到屏幕底下（这明明是侧视 2D）。用户澄清：**偏俯视只针对桌面**，其他世界遵循各自世界的规定。
2. **删掉对各部位的互动**（摸头之类），只保留「点击他这样的能察觉到」（只是察觉到，不是对部位的特殊互动）。
3. **「楼」也没做好**，记得看看。
4. 用户想先看到场景系统的样子（已用 show_visual 展示结构图：10 章 / 85 区域 / 2168 场景 / 8 个 `scene_*` 模块 / 2843 条门边）。

## 待拍板（§5，没裁定不许猜）

1. 声音：原作 SE 音效 vs 系统 TTS。
2. `open_browser`：开网址算不算"开文件"。
3. 202 之后动 `assets/faces` 需先裁定（零像素改红线）。
4. `_worlds.json` 跨作品全 unknown（check77 C / check80 E 锁「不猜」）。
5. `ch1.hometown.*` 室外场景 bg=None 是否可用 E 盘备份的 34 张原作房间图（素材零像素改红线）。
6. 202 R1 任务栏遮挡口径（整屏 vs 工作区）。
7. 217 F1 记忆回溯兜底。
8. 224 名单边界 lancer/berdly/rouxls/mike/knight（本轮未列入，待拍板；加则 54）。

## 已裁定（不许重问；全文 `memory/project/MEMORY.md` §11）

- 开文件能力已废除（全封）。
- 桌面场景不置顶是设计。
- 场景与人物已是原 2/3，不放大。
- 桌面视口放大到整屏已证伪。
- 只在本地运行，不做云端构建/快照（2026-12-27）。
- 附身宿主范围（2026-12-27）：Deltarune 每章主线 boss + 主角团；UT 系列除小怪基本都可；OneShot 只有 Niko。
- 偏俯视只针对桌面；其他世界遵循各自世界的规定（2026-12-27）。

## 环境备忘（2026-12-27）

- E 盘未挂载；坏的是 Seagate Basic USB 外接盘（Harddisk1，12-12/12-15 有 disk 51/11/153/140 错误），内置 YMTC 1TB SSD（C:+D:）健康。
- D 盘有三份 E 盘备份：`D:\EdriveBackup_20261108`、`D:\E盘备份_20261028`、`D:\E盘备份_20261029`（含 deltarune 原作房间图 34 张、场景构建 173 张、Sound 语音、音效 4 个 audiogroup）。
