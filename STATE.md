# STATE · 项目当前状态快照

> 维护者：阿墨（Capy · 执行方模型 DeepSeek-V4.1-Flash）
> 最近更新：2026-12-27
> 接手 AI：读完本文件 → `AI-USAGE.md` → `memory/project/PROJECT-COMMAND.md`。

## 主项目

- **名字**：Ralsei 桌面宠物（Deltarune 角色，PyQt5 / Python 3.11）
- **代码**：`C:\Users\23002\Desktop\项目文件夹\try - 副本\ralsei_pet\`（入口 `src/main.py`，单实例锁 `Global\RalseiPetMutex`）
- **记忆正文**：`D:\RalseiMemory`（卷标定位，禁硬编码盘符）

## 当前基线

- **分支/提交**：`local-223` = `fc6beda7`（第223轮：遗留 bug 修复 —— X4 桌面别名 + 208 AI 探活降级；补记 `fc6beda7` 对齐报告数字）
- **回归**：`code-quality-audit/regress/run_all.py` → **201 套件 / 8743 判据 / 全 IDENTICAL / FAIL=0**
- **最近一轮**：第223轮（完成）。要点：`_aliases.json` 补「电脑桌面」「桌面」→ desktop；`api_client.py` 加 `_tcp_probe`/`probe()`/`_log_unreachable()` 探活失败快速失败；`main.py` 加 `_ai_notice` 信号 + `_on_ai_notice` 60 秒节流气泡；新 `check223` 20 条；`_LOCAL_AI_NOISE` 补「探活失败」；`baseline.json` 更新 10 键。详见 `memory/project/logs/2026-12-27.md`。

## 下一轮（待拍板后执行）

- **第224轮 · 附身宿主范围扩大**（方案已写：`code-quality-audit/第224轮-附身宿主范围扩大/report224.md`，未改码）
  - 用户口头裁定（2026-12-27）：
    1. 三角符文（Deltarune）：**每一章的主线 boss + 主角团**可附身。
    2. UT 系列（含同人：undertale / undertale_yellow / outertale）：**除了小怪基本都可**。
    3. OneShot：**只有 Niko**，其余万万不可。
  - 确定名单 **51**：Deltarune 10（kris/susie/ralsei + king/queen/spamton/tenna/mike/flowery/knight）+ UT 系列 40（ut_ 14 + hy_ 15 + ot_ 11）+ os_niko 1。
  - 待拍板：边界候选 `lancer` / `berdly` / `rouxls`（加则 54）；带路（G 键）复用 `_possession_targets` 是否随附身一起扩大。
  - 改法：`ralsei_pet/modules/possession.py` 的 `POSSESSION_KINDS` 扩表（全 `KIND_CONSENT`）；`check82`/`check84` 对账口径更新（现硬编码 3 个 `['kris','os_niko','ut_frisk']`，负控制 susie/toriel 不可附身）。
  - 数据可查：`ralsei_pet/assets/npc/_registry.json`（96 条，含 `tier`/`chapters`/`notes`，notes 里标注了 ch1 Boss=king、ch2 Boss=queen、ch2 隐藏 Boss=spamton、ch3 Boss=tenna、ch5 Boss=flowery、主线反派=knight；ch4 对手=mike）。

## 待拍板（§5，没裁定不许猜）

1. 声音：原作 SE 音效 vs 系统 TTS。
2. `open_browser`：开网址算不算"开文件"。
3. 202 之后动 `assets/faces` 需先裁定（零像素改红线）。
4. `_worlds.json` 跨作品全 unknown（check77 C / check80 E 锁「不猜」）。
5. `ch1.hometown.*` 室外场景 bg=None 是否可用 E 盘备份的 34 张原作房间图（素材零像素改红线）。
6. 202 R1 任务栏遮挡口径（整屏 vs 工作区）。
7. 217 F1 记忆回溯兜底。
8. 224 名单边界 lancer/berdly/rouxls/mike/knight 及带路是否随附身一起扩大。

## 已裁定（不许重问；全文 `memory/project/MEMORY.md` §11）

- 开文件能力已废除（全封）。
- 桌面场景不置顶是设计。
- 场景与人物已是原 2/3，不放大。
- 桌面视口放大到整屏已证伪。
- 只在本地运行，不做云端构建/快照（2026-12-27）。

## 环境备忘（2026-12-27）

- E 盘未挂载；坏的是 Seagate Basic USB 外接盘（Harddisk1，12-12/12-15 有 disk 51/11/153/140 错误），内置 YMTC 1TB SSD（C:+D:）健康。
- D 盘有三份 E 盘备份：`D:\EdriveBackup_20261108`、`D:\E盘备份_20261028`、`D:\E盘备份_20261029`（含 deltarune 原作房间图 34 张、场景构建 173 张、Sound 语音、音效 4 个 audiogroup）。
