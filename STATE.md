# STATE · 项目当前状态快照

> 维护者：阿墨（Capy · 执行方模型 DeepSeek-V4.1-Flash）
> 最近更新：2026-12-29
> 接手 AI：读完本文件 → `AI-USAGE.md` → `memory/project/PROJECT-COMMAND.md`。

## 主项目

- **名字**：Ralsei 桌面宠物（Deltarune 角色，PyQt5 / Python 3.11）
- **代码**：`C:\Users\23002\Desktop\项目文件夹\try - 副本\ralsei_pet\`（入口 `src/main.py`，单实例锁 `Global\RalseiPetMutex`）
- **记忆正文**：`D:\RalseiMemory`（卷标定位，禁硬编码盘符）

## 当前基线

- **分支/提交**：`local-230` = `84b7f7c2`（第230轮：NPC 行为补全（I3 说话时看向对方 / I9 待机朝向回落 / stand 低频踱步 / 无 marker 回退最近可见点））
- **回归**：`code-quality-audit/regress/run_all.py` → **206 套件 / 8999 判据 / 全 IDENTICAL / FAIL=0**
- **最近一轮**：第230轮（完成）。要点：`npc_placement.py` 新增 `STAND_SHUFFLE_PERIOD=24.0` / `STAND_SHUFFLE_PX=14.0` / `STAND_SHUFFLE_SPEED=18.0`、`Body.__slots__` +`home_facing`/`shuffle_t`/`shuffle_target`/`shuffle_dir`、`reset_facing()` / `_pick_shuffle_target()` / `_step_stand()`（`step()` 分派：`MODE_STAND` 不再直接 `return False`）；`main.py` 新增类属性 `NPC_FACE_HOLD=6.0`、`self._npc_face_hold={}`、`_npc_face_actor` 写 hold、`_npc_face_pair(a,b)`（说话时看向对方，接在 `_npc_life_speak_plain` / `_npc_life_speak_main` 的 `others` 块）、`npc_placement_tick` 在结对**之后**递减 hold 到期 `reset_facing()`、**模块级** `_npc_nearest_visible_point(scene_id, entry, box)`（★ 模块级不是方法：轻宿主桩没有该方法，否则 check216 D7 直接 AttributeError）、`_npc_place_visitors` else 分支改调它；新套件 `check230`（57 条），套件 205→206；check182/185/186/190/191/195 行号回显 `--update`。详见 `memory/project/logs/2026-12-29.md`。
- **上一轮**：第229轮（完成）。要点：`npc_errand.py` 新增 `OUTSOURCE_CHANCE=0.35` / `OUTSOURCE_COOLDOWN=900.0` / `MAX_OUTSOURCED=3` / `OUTSOURCE_MAX_WORK=300.0`、`_roll`（稳定哈希）、`Errand.delegated_by`、`ErrandBoard.outsource()`（九道闸）/ `can_outsource` / `outsource_cooldown_left` / `outsourced_count`、`to_dict`/`from_dict` 带 `outsource` 冷却表；`main.py` 新增类属性 `NPC_ERRAND_OUTSOURCE=True`、模块级 `_errand_outsource_pick` / `_errand_try_outsource`（★ 模块级不是方法：轻宿主桩没有该方法，否则 AttributeError 被 demo 的 except 吞掉）、`assign_errand` 末尾试外包、`_npc_errand_tick` 的 `delegated_by` 闭环回音；新套件 `check229`（38 条），套件 204→205；check150 F7 门控 3→4 处、check157 B1/B4 键数、check158 A10、check227 E2 去掉墙钟日期回显、check182/185/186/190/191 行号回显 `--update`。★ `take_results()` 仍未消费（`result_of` 必须跨拍存活，check152 A5 钉着）→ 留第232轮死代码清单。详见 `memory/project/logs/2026-12-28.md`。
- **上上轮**：第228轮（完成）。要点：新 `assets/npc/_register.json`（语体登记表，6 个 formal：rouxls / os_cedric / os_the_author / hy_guardener / berdly / os_the_world_machine）；`npc_persona.py` 新增 `COLLOQUIAL_RULE` / `register_of` 等，`build_system_prompt` 注入（条件 = kind != machine 且 register != formal）；4 份 formal 人设撤掉第199轮补的口语正例，`apply199.SKIP_EX` 12→16，4 张训练卡重建；新套件 `check228`（40 条），套件 203→204。详见 `memory/project/logs/2026-12-28.md`。
- **上上轮**：第227轮（完成）。要点：`memory_system.py` 四类记忆（`MEMORY_TIERS` / `TIER_TAU` / `TIER_FLOOR` / `TIER_PROMOTE_REHEARSALS` / `RECOLLECT_CUES` / `KEY_MEMORY_RE`）；`DIGEST_AFTER_DAYS` 2→1.0；`add_fragment` 写 tier + 关键句自动 `remember_key`；`_reinforce` 升档；`forget_cycle` 按档位 τ 衰减、先压摘要再忘；`recall()` 回溯兜底；`recall_text` 记 `_last_recall_token`；`main.chat_with_ai` 回填 `recall_feedback`。新套件 `check227`（38 条），套件 202→203。详见 `memory/project/logs/2026-12-28.md`。

## 下一轮（待处理）

1. **第231轮：数据线**（50 跨作品 NPC 生成 / `_worlds.json` 填 light-dark / bg=None 有素材的补、无源的登记 / 437 无出边场景补边）。
2. **第232轮：声音 + 楼 + 死代码 + 运动成长**（原作 SE；楼修复：子代理 5 高 8 中 4 低，含第226轮 `_update_bounce` 每次弹跳下沉 32px 回归；删 `_apply_scale_to_scene` / `move_to_edge_and_shrink` / `_is_thrown` 分支；`move_ok` 接线；`take_results` 仍未消费 → 一起裁定）。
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
