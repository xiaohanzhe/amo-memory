# STATE · 项目当前状态快照

> 维护者：阿墨（Capy · 执行方模型 DeepSeek-V4.1-Flash）
> 最近更新：2026-12-27
> 接手 AI：读完本文件 → `AI-USAGE.md` → `memory/project/PROJECT-COMMAND.md`。

## 主项目

- **名字**：Ralsei 桌面宠物（Deltarune 角色，PyQt5 / Python 3.11）
- **代码**：`C:\Users\23002\Desktop\项目文件夹\try - 副本\ralsei_pet\`（入口 `src/main.py`，单实例锁 `Global\RalseiPetMutex`）
- **记忆正文**：`D:\RalseiMemory`（卷标定位，禁硬编码盘符）

## 当前基线

- **分支/提交**：`local-227` = `028dc788`（第227轮：四类记忆（瞬时/短期/长期/终身）+ 回溯型问句兜底 + 关键记忆/反馈接线）
- **回归**：`code-quality-audit/regress/run_all.py` → **203 套件 / 8864 判据 / 全 IDENTICAL / FAIL=0**
- **最近一轮**：第227轮（完成）。要点：`memory_system.py` 新增 `MEMORY_TIERS` / `TIER_TAU`（2h / 24h / 14d / None）/ `TIER_FLOOR` / `TIER_PROMOTE_REHEARSALS`（2 / 4 / 8）/ `TIER_LONG_SALIENCE` / `TIER_SHORT_SALIENCE` / `RECOLLECT_CUES` / `KEY_MEMORY_RE`；`DIGEST_AFTER_DAYS` 2→1.0；`_initial_tier` / `tier_of` / `looks_important` / `is_recollect_cue`；`add_fragment` 写 `tier` + 用户关键句自动 `remember_key('user_told', …, 0.95)`；`_reinforce` 复述达标升档；`forget_cycle` 按档位 τ 衰减（`tau*(0.5+sal)`）与门槛遗忘、被忘片段那天无摘要先 `_make_digest`；`recall()` 回溯兜底（cue 命中且无结果 → 最近 1 条 digest，无则最近 1 条片段）；`recall_text` 记 `_last_recall_token`；`main.chat_with_ai` 在 AI 回复非空时 `recall_feedback(token, True, 1)`。新套件 `check227`（38 条），套件 202→203；check194 / check195 sha1、check190 行号回显 `--update`。详见 `memory/project/logs/2026-12-28.md`。
- **上一轮**：第226轮（完成）。要点：`main.py` 新增 `_fall_ground_y`（= 起点 y + `_fall_projection_px`），`handle_fall` / `_update_bounce` 改走它、删 `_hit_launch`；甩飞/弹跳补写 `_fall_from_height`；`_dispatch_pet_event` 只认 `Gesture.PUSH` → `poke_default`；`mouseDoubleClickEvent` 删部位 `double_*`；`dialogue_ui` 删「抚摸/摸摸头/摸我」三条与 `_HARD_CMDS` 三词；锁对账 check162/check76/round6/round8_fling/s7 + baseline 12 键。详见 `memory/project/logs/2026-12-28.md`。
- **上上轮**：第225轮（完成）。要点：`_routes.json` 2843 → 3302（+459：6 light_entry / 441 uty_doorway / 10 uty_link / 2 elevator_link，priority 9111~9569）；五章光世界各 1 扇 `obj_dark_door`；新 `_extra_ops.json`（239 场景 / 463 条）；`_link.json` wiring=wired；新模块 `elevator_ride.py`（74800ms 四拍）；`item_interact` 虚拟门/电梯 + `main` 四个方法；新套件 `check225`（47 条）；回归锁 20 余处引账。详见 `memory/project/logs/2026-12-27.md`。

## 下一轮（待处理）

1. **第228轮：口语化按角色特色**（用户裁定「1里面有些人本身特色就是不怎么口语，记忆针对语人类的来参考」）。素材：`ralsei_pet/assets/npc/persona/*.txt`（76）、`_training/cards/*.json`（96）、`_training/corpus/*.jsonl`（77）。已量：corpus 书面语率最高 hy_flowey 8.77/千字、hy_guardener 6.77、ut_alphys 6.36、ot_kidd 5.48、tenna 4.73、os_calamus 4.57、berdly 4.26；最低 ut_sans / os_silver / os_prototype 0.00（每角色 48 条）。全仓仅 `queen.txt` 提「书面语」。
2. **第229轮：差事外包 + `take_results` 消费 + 节流**（概率 + 冷却 + 同时最多 N 条）。
3. **第230轮：NPC 行为补全**（I3 说话时看向对方 / I9 待机朝向 / stand 低频踱步 / 无 marker 回退最近可见点）。
4. **第231轮：数据线**（50 跨作品 NPC 生成 / `_worlds.json` 填 light-dark / bg=None 有素材的补、无源的登记 / 437 无出边场景补边）。
5. **第232轮：声音 + 楼 + 死代码 + 运动成长**（原作 SE；楼修复：子代理 5 高 8 中 4 低，含第226轮 `_update_bounce` 每次弹跳下沉 32px 回归；删 `_apply_scale_to_scene` / `move_to_edge_and_shrink` / `_is_thrown` 分支；`move_ok` 接线）。
6. **「楼」只读诊断已返回**（Subagent 1，未改码）。高 1：`get_insert_after_hwnd` 站窗口时返回所站窗口自身 hwnd（Win32 `hWndInsertAfter` 是"排在它前面"）⇒ 站上任何窗口都被该窗口盖住；修法返回 `GetWindow(A, GW_HWNDPREV)`（0 则 `HWND_TOP`）。高 2：`check_window_movement` 在 `start_falling()` 后没 return，紧接着 `current_floor = new_floor` ⇒ `get_drop_destination` 跳过第一块楼板。高 3：`_index_of_floor` 的 `i==0 → return 0` 跳过最高活楼层（被第34轮测试 B2 锁死）。高 4：`floor_check_interval` / `window_check_interval` / `get_all_visible_windows(cache_ttl)` 均 2.0s、`NEAR=60` ⇒ 关窗后悬空 2~4 秒。高 5：走出窗口边缘是原地横跳 90px（`_climb_landing` 对 desktop 无特殊处理）。中 8 条：`walk_induced` 用 `is_floor_valid` 误判；`_update_bounce` 每次弹跳下沉 32px（第226轮回归，`main.py:20907/20917`）；跳跃穿透 / 落空仍用旧楼层；`handle_jump` 穿透检查用整块 rect 且不限层间；`get_jump_destinations` 向上候选过滤使 left/right 分支成死代码；楼层归属用左上角 `self.pos()` 而非脚底；关唯一窗口（落差一层）不 splat → `fall_mad` 被 idle 顶掉；`get_all_visible_windows` 的 `"设置" in title` 过滤过宽。低 4 条：`pick_insert_after_by_foot_y` 并列取 z 更前；`climb_to_top_window` 仍走老启发式；`start_jump` 闸门拒绝前已切动画 / 吃冷却 / 计数；死代码与注释不符（`z_order_index` / `is_above` / `_last_z_pick` / `_is_thrown` / `_desktop_ground_y`）。
7. **用户新需求（2026-12-28 21:52，`跳跃要求` 文件）**：拖拽时默认最高层级；重点优化不同窗口间的移动衔接与遮挡关系；跨层要走到目标窗口边缘（预留跳跃距离）再以 2D 跳跃轨迹过去；距离超过 3 个文件夹宽度不能跳；向下跳且层数差超过 3 层触发 splat 动画、约 2s 恢复（只向下跳触发）。`要求` 同时删去「方案二 / 一、核心底层：桌面交互基础框架」一节。
8. 已处理：坠落偏俯视（第226轮）、删部位互动（第226轮）、场景系统结构图（已展示）、记忆审计清单（用户 2026-12-28 逐条裁定，分 6 轮执行）。

## 待拍板（§5，没裁定不许猜）

1. `open_browser`：开网址算不算"开文件"。
2. 202 之后动 `assets/faces` 需先裁定（零像素改红线）。
3. `_worlds.json` 跨作品全 unknown（check77 C / check80 E 锁「不猜」）。
4. `ch1.hometown.*` 室外场景 bg=None 是否可用 E 盘备份的 34 张原作房间图（素材零像素改红线）。
5. 202 R1 任务栏遮挡口径（整屏 vs 工作区）。
6. 224 名单边界 lancer / berdly / rouxls / mike / knight（本轮未列入，待拍板；加则 54）。
7. R2「走出窗口边缘 = 掉 vs 下楼用跳」划线（子代理高 5）。
8. 已裁：声音 = 原作 SE（第232轮做）；217 F1 记忆回溯兜底（第227轮已做）。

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
