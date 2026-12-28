# STATE · 项目当前状态快照

> 维护者：阿墨（Capy · 执行方模型 DeepSeek-V4.1-Flash）
> 最近更新：2026-12-27
> 接手 AI：读完本文件 → `AI-USAGE.md` → `memory/project/PROJECT-COMMAND.md`。

## 主项目

- **名字**：Ralsei 桌面宠物（Deltarune 角色，PyQt5 / Python 3.11）
- **代码**：`C:\Users\23002\Desktop\项目文件夹\try - 副本\ralsei_pet\`（入口 `src/main.py`，单实例锁 `Global\RalseiPetMutex`）
- **记忆正文**：`D:\RalseiMemory`（卷标定位，禁硬编码盘符）

## 当前基线

- **分支/提交**：`local-226` = `ab233e37`（第226轮：坠落偏俯视（只桌面）+ 删部位互动只留点击察觉）
- **回归**：`code-quality-audit/regress/run_all.py` → **202 套件 / 8826 判据 / 全 IDENTICAL / FAIL=0**
- **最近一轮**：第226轮（完成）。要点：`main.py` 新增 `_fall_ground_y`（= 起点 y + `_fall_projection_px`），`handle_fall` / `_update_bounce` 改走它、删 `_hit_launch`；甩飞/弹跳补写 `_fall_from_height`；`_dispatch_pet_event` 只认 `Gesture.PUSH` → `poke_default`；`mouseDoubleClickEvent` 删部位 `double_*`；`dialogue_ui` 删「抚摸/摸摸头/摸我」三条与 `_HARD_CMDS` 三词；锁对账 check162/check76/round6/round8_fling/s7 + baseline 12 键。详见 `memory/project/logs/2026-12-28.md`。
- **上一轮**：第225轮（完成）。要点：`_routes.json` 2843 → 3302（+459：6 light_entry / 441 uty_doorway / 10 uty_link / 2 elevator_link，priority 9111~9569）；五章光世界各 1 扇 `obj_dark_door`；新 `_extra_ops.json`（239 场景 / 463 条）；`_link.json` wiring=wired；新模块 `elevator_ride.py`（74800ms 四拍）；`item_interact` 虚拟门/电梯 + `main` 四个方法；新套件 `check225`（47 条）；回归锁 20 余处引账。详见 `memory/project/logs/2026-12-27.md`。

## 下一轮（待处理）

1. **「楼」也没做好**，记得看看（第226轮已派只读子代理诊断，排队中未返回；未改楼层代码）。
2. **记忆审计（用户 2026-12-28）**：看记忆共享里的记忆，列出「用户想要但代码实现有偏差」的功能清单，**先别动手**，等用户决定。
3. 已处理：坠落偏俯视（第226轮）、删部位互动（第226轮）、场景系统结构图（已展示）。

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
