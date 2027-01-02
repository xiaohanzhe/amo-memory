# STATE · 项目当前状态快照

> 维护者：阿墨（Capy · 执行方模型 DeepSeek-V4.1-Flash）
> 最近更新：2026-12-30
> 接手 AI：读完本文件 → `AI-USAGE.md` → `memory/project/PROJECT-COMMAND.md`。

## 主项目

- **名字**：Ralsei 桌面宠物（Deltarune 角色，PyQt5 / Python 3.11）
- **代码**：`C:\Users\23002\Desktop\项目文件夹\try - 副本\ralsei_pet\`（入口 `src/main.py`，单实例锁 `Global\RalseiPetMutex`）
- **记忆正文**：`D:\RalseiMemory`（卷标定位，禁硬编码盘符）

## 当前基线

- **分支/提交**：`local-249` = `8b4b0cff`（第249轮：main.py 剩余 bug 修复（第二批 4 处）+ 附身入口改 Z+右键）
- **回归**：`code-quality-audit/regress/run_all.py` → **225 套件 / 9532 判据 / 全 IDENTICAL / FAIL=0**
- **最近一轮**：第249轮（完成）。main.py 剩余 bug 修复（第二批 4 处）+ 附身入口改 Z+右键（用户 2027-01-02「别用 Ctrl+Z，用，Z+右键」）：按住 Z + 右键点他 = toggle_possession（Z 分支记 _z_held、keyRelease/focusOut 清、RightButton 分支 geometry().contains 判定；普通右键仍弹菜单；只按 Z = 原场景交互）· 剧情标记落盘（新增模块级 _JsonKVStore 落 data_store.app_file("plot_marks.json")，临时文件 + os.replace；init_plot_mark 兜底建它；init_plot_mark() 提前到 init_item_systems() 之前）· 小憩守卫 _nap_blocked()（空中/摔扁/被拖/施法/躲猫猫/看视频/游戏里不许打盹）+ enter_sleep_mode 清物理状态 · get_drop_destination 三处改传 _foot_point。新套件 `check249`（21 条），check248 D 段改写（36→39 条），套件 224→225；回显 `--update`：check182/185/186/190/191/195（行号/计数）+ round8_anim/soul_round55/npc_persona55/npc_place56/check67/check73/check89/check99（启动日志「剧情标记就绪」提前）+ check234（行号）。详见 `memory/project/logs/2027-01-02.md`。
- **最近一轮**：第248轮（完成）。main.py 剩余 bug 修复（第一批 6 处）：附身/带路同意流程落定（新增 _npc_consent_verdict：他自己记忆里有 who=="player" ⇒ 同意；_possession_ask_consent / _escort_ask_consent 同意 ⇒ grant()+成立收尾，不同意 ⇒ refuse()）· Ctrl+Z = 请求附身（并进同一个 Z 分支，Z 令牌只出现一次）· snd_squeak 走真实 API play_file("snd_squeak.wav") · 就寝窗口 = [base-jitter, base+jitter] · note_user_active 刷新 last_interaction_time · check_entertainment_needs 删罐头娱乐建议 + has_active_conversation 守卫。新套件 `check248`（36 条），套件 223→224；夹具：check52c C6 / check91 _END 窗口末改 base+jitter；回显 `--update`：check91 · check182/185/186/190/191。详见 `memory/project/logs/2027-01-02.md`。
- **最近一轮**：第247轮（完成）。Lysmor 非记忆可借鉴点 —— 主动开口节律：安静时段（本地 23–8）· 每日上限 6（本地日期，跨天清零）· 用户刚活跃让位 300s（note_user_active：用户发话/点他）· 被忽略退避（proactive_outcome：显示成功挂 pending，宽限 300s 后没回 ⇒ ignored+1、间隔 ×2 封顶 ×8，回过话清零）· 未完成话题（open-loop：assistant 问句收尾且 6h 内 ⇒ timer prompt 接着问）· 「忽然想起」重要记忆 nudge（salience≥0.8 非 inner 未取代、最久没被想起优先、冷却 1800s）。新助手一律 getattr 兜底（SimpleNamespace 轻桩不炸），无 open-loop/无 nudge 时 prompt 与旧版逐字相同。新套件 `check247`（48 条），套件 222→223；round6_verify 夹具关安静时段；check246 detail 去墙钟回显；回显 `--update`：check136/190/192/194/195。详见 `memory/project/logs/2027-01-02.md`。
- **最近一轮**：第246轮（完成）。借鉴 Lysmor（AGPL-3.0/已归档，只借思路不抄代码）的记忆层升级：memory_system.classify_claim 元记忆（fact 0.90 / preference 0.80 / inference 0.55，说不清→0.45；add_fragment 与 remember_key 落 claim_type/confidence；recall_text 推断尾注「这句是猜的，不一定准」）· 事件 vs 主张冲突护栏（claim_kind/_claim_polarity/_claim_subject/claim_conflict + _reconcile_claims：主张vs主张同主题反极性 → superseded/superseded_by；否定事件不改写、≥2 条才 challenged 且 confidence×0.6；被取代的不再被召回；尾注「不过后来好像不是这样了」）· 归档不删（forget_cycle 忘掉/溢出的片段进 archive，archived_at/archive_reason，MAX_ARCHIVE=200，不参与召回，落盘读回，reset_all 连归档一起清）。新套件 `check246`（36 条），套件 221→222；回显 `--update`：check194/195（sha1）· check227（AST 名单）· round5_verify（落盘键）。详见 `memory/project/logs/2027-01-02.md`。
- **最近一轮**：第245轮（完成）。全量审查后的第三批 bug 修复（modules 层 5 处 + main.py 1 处）：memory_system.forget_cycle 衰减基准记 decay_at（原来用 seen ⇒ 每 10s 一拍叠乘衰减）+ _reinforce 归零 · npc_intent / npc_roam 时段小时改本地时钟 _local_hour（原 UTC 偏 8 小时）· main.py 读回的 roam 继承当前 NPC_AUTONOMOUS_MOVE（关 ⇒ clear）· dr_textbox.paint_dark_box_scaled 未缩放几何跑 darkbox_blits 再整体过 _m（原偏移没按倍率）· scene_controller ctx["mood"] 补探 get_current_emotion()。新套件 `check245`（26 条），套件 220→221；check79 夹具改本地整点；回显 `--update`：check78 / check113p / check182/185/186/190/191 / check194/195。详见 `memory/project/logs/2027-01-02.md`。
- **最近一轮**：第244轮（完成）。全量审查后的第二批 bug 修复（main.py 中危 10 处）：_npc_scene_of 委托 _npc_roam_scene_of · bond.resolve(ba.pos(), bb.pos()) · _npc_anchor_pos 调 b.pos() · _npc_body_center 读 pos() · _npc_life_gate 看 dialogue_ui._ai_inflight / is_dragging_mouse / _is_being_dragged · _on_scene_switched_npc 在 board=None 时仍 _npc_seed_bodies · 差事 dropped 补 roam.drop · _npc_interact_actor_room_xy 灵魂不可见退回桌宠窗口中心 · _floor_entry_plan 落点用 left()/top()（桌面+四边）· DESKTOP_PARTY_OFFSETS 补第 4 位 -88.0。新套件 `check244`（46 条），套件 219→220；回显 `--update`：check230（D11 源下标）/ check241（落点 y 435→400、x 567→500）/ check182/185/186/190/191（行号）。详见 `memory/project/logs/2027-01-02.md`。
- **最近一轮**：第243轮（完成）。全量审查后的第一批 bug 修复（4 个只读子代理通读 main.py + modules，本批全在 main.py）：import json · _npc_talking 只在 text 非空时写/跟 Ralsei 说话时清 · world_of_scene 传 _scene_state · _npc_life_speak_main 回复走 _npc_say_line 并删重复 transmit/meet · 单实例 _pid_alive + _notify_already_running · save_config 合并 api_config · pop_pending_* 清 _pending_inner_acts · update_bounce 最后一帧 move。新套件 `check243`（30 条），套件 218→219；回显 `--update`：check73（场景标签生效）/ check182/185/186/190/191/195。详见 `memory/project/logs/2026-12-29.md`。
- **最近一轮**：第242轮（完成）。`walk_induced` 不再把「新窗口盖在正在走路的宠物头上」当成「自己走上去」（楼诊断·中）：每拍记 `_cwm_prev_pos`，判据补「上一拍脚底是否已在新楼层可见区域里」（`_appeared_over`）。新套件 `check242`（15 条），套件 217→218；回显 `--update`：check190 / check195 / check232。详见 `memory/project/logs/2026-12-29.md`。
- **最近一轮**：第241轮（完成）。向上跳——相邻的上一层从四条边都能进（用户口径 2026-12-31「能跳上上一层，但不能说穿墙的那种跳法」）：`FloorManager.adjacent_upper_floor` + `_nearest_floor_jump` 把相邻上一层显式加进候选（不过滤原有向上候选：round14 B2b 锁「从正下方跳最高的可见楼板」）；`_floor_entry_plan` 的「推得太远」改比落点处宠物中心（右边进不再被误拒）。新套件 `check241`（24 条），套件 216→217；回显 `--update`：check190。详见 `memory/project/logs/2026-12-29.md`。
- **最近一轮**：第240轮（完成）。楼层归属改用**脚底**（用户口径 2026-12-31「然后用脚底是对的」· 楼诊断·中）：模块级 `_foot_point(pet, pos=None)` = (x + w//2, y + h - 1)；`check_window_movement` 两处 `get_current_floor` 改走脚底。新套件 `check240`（15 条），套件 215→216；回显 `--update`：check232 / check182 / check185 / check186 / check190 / check191。详见 `memory/project/logs/2026-12-29.md`。
- **最近一轮**：第239轮（完成）。`pick_insert_after_by_foot_y` 下沿并列时取 z 序更靠后的那扇当锚点（楼诊断·低「并列取 z 更前」）：`key = (bottom, -(w.get('z_order') or 0))`；`check178 A12` 语义修正（anchor 52→51，理由「宠物落在两者之后」原不成立）。新套件 `check239`（14 条），套件 214→215；回显 `--update`：check179。详见 `memory/project/logs/2026-12-29.md`。
- **最近一轮**：第238轮（完成）。用户抽走楼板的坠落不受「落差 ≥ 2 层」门槛约束（楼诊断·中「关唯一窗口不 splat → fall_mad 被 idle 顶掉」）：`handle_gravity_fall` 落地条件多一条 `_fall_reason in FALL_MAD_REASONS` ⇒ 走 `trigger_splat()`（splat_mad 5s/3s）；层数门槛只管自己摔的。新套件 `check238`（16 条），套件 213→214；回显 `--update`：check190。详见 `memory/project/logs/2026-12-29.md`。
- **最近一轮**：第237轮（完成）。飞行途中按「要落上去的那一层」排 z 序（`跳跃要求` 遮挡关系）：`_apply_pet_z_order(self, floor=None)` 多一个可选 floor（不给照旧读 current_floor）；`handle_jump` 飞行段 `self.move(x, y)` 之后按 `jump_target_floor` 换一次层（`_jump_z_applied` 去重）；`start_jump` 清 `_jump_z_applied`。新套件 `check237`（17 条），套件 212→213；回显 `--update`：check166 / check190 / check195 / check233 / check235 / check236。详见 `memory/project/logs/2026-12-29.md`。
- **最近一轮**：第236轮（完成）。`handle_jump` 穿透检查只认「中间层 + 可见区域」（楼诊断·中）：进循环前算 `_h_lo/_h_hi`（current_floor / jump_target_floor 的 platform_height），只对 `_h_lo < _fh < _h_hi` 的楼层判穿透，相交改用 `visible_rects`；桌面层排除与 `_hop_mode` 短路原样保留。新套件 `check236`（18 条），套件 211→212；回显 `--update`：check190。详见 `memory/project/logs/2026-12-29.md`。
- **上一轮**：第235轮（完成）。脚步 SE：`FOOTSTEP_INTERVAL_S=0.36` + `_footstep_tick` 接进 `update_movement` 移动分支；`"设置" in title` 过滤过宽 ⇒ `is_windows_settings_window(title, class_name)`；`start_jump` 的 `play_jump()` / `change_animation(jump_ball)` / `last_jump_time` / `jump_count`+`needs_rest` 全挪到 `_jump_reach_ok` 之后。新套件 `check235`（37 条）。详见 `memory/project/logs/2026-12-29.md`。
- **上上轮**：第228轮（完成）。要点：新 `assets/npc/_register.json`（语体登记表，6 个 formal：rouxls / os_cedric / os_the_author / hy_guardener / berdly / os_the_world_machine）；`npc_persona.py` 新增 `COLLOQUIAL_RULE` / `register_of` 等，`build_system_prompt` 注入（条件 = kind != machine 且 register != formal）；4 份 formal 人设撤掉第199轮补的口语正例，`apply199.SKIP_EX` 12→16，4 张训练卡重建；新套件 `check228`（40 条），套件 203→204。详见 `memory/project/logs/2026-12-28.md`。
- **上上轮**：第227轮（完成）。要点：`memory_system.py` 四类记忆（`MEMORY_TIERS` / `TIER_TAU` / `TIER_FLOOR` / `TIER_PROMOTE_REHEARSALS` / `RECOLLECT_CUES` / `KEY_MEMORY_RE`）；`DIGEST_AFTER_DAYS` 2→1.0；`add_fragment` 写 tier + 关键句自动 `remember_key`；`_reinforce` 升档；`forget_cycle` 按档位 τ 衰减、先压摘要再忘；`recall()` 回溯兜底；`recall_text` 记 `_last_recall_token`；`main.chat_with_ai` 回填 `recall_feedback`。新套件 `check227`（38 条），套件 202→203。详见 `memory/project/logs/2026-12-28.md`。

## 下一轮（待处理）

1. **第232轮已完成**（见上）。**下一批待办**：用户 2026-12-28 21:52 的 `跳跃要求`（拖拽默认最高层级 / 跨层走到边缘预留跳跃距离再 2D 跳跃轨迹 / 超 3 个文件夹宽度不能跳 / 向下跳层数差超 3 层 splat 约 2s 恢复）**未做**；楼诊断剩余 4 高 7 中 4 低未做；`play_footstep()` 未接线。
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
