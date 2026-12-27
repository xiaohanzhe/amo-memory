# STATE · 项目当前状态快照

> 维护者：阿墨（WorkBuddy · 执行方模型 DeepSeek-V4.1-Flash）
> 最近更新：2026-12-27
> 接手 AI：读完本文件 → `AI-USAGE.md` → `memory/project/PROJECT-COMMAND.md`。

## 主项目

- **名字**：Ralsei 桌面宠物（Deltarune 角色，PyQt5 / Python 3.11）
- **代码**：`C:\Users\23002\Desktop\项目文件夹\try - 副本\ralsei_pet\`（入口 `src/main.py`，单实例锁 `Global\RalseiPetMutex`）
- **记忆正文**：`D:\RalseiMemory`（卷标定位，禁硬编码盘符）

## 当前基线

- **分支/提交**：`local-222` = `6c7b694e`（第222轮：OneShot 虚拟门 + trigger 回填 + INIT autorun 续走）
- **回归**：`code-quality-audit/regress/run_all.py` → **200 套件 / 8723 判据 / 全 IDENTICAL / FAIL=0**
- **最近一轮**：第222轮（完成）。要点：`_routes.json` 420 条 oneshot `_original` 补 `trigger`；`item_interact.build_oneshot_doors` 按原作事件格建虚拟门（404 门/189 场景，trigger=3 不建）；`main._prop_room_pos` 两路取位 + `_oneshot_autorun_follow`（INIT 纯自动房到达即续走）；`check105` 加 B4b/B4c；新 `check221` 38 条；按批准改 `check149 A1`（登记第5个显示切换宿主）与 `check176 B5`（剥 trigger 比较）。

## 下一轮（建议）

- **第223轮 · 附身宿主范围扩大（先出方案）**
  - 用户口头裁定（2026-12-27）：
    1. 三角符文（Deltarune）：**每一章的主线 boss + 主角团**可附身。
    2. UT 系列（含同人：undertale / undertale_yellow / outertale）：**除了小怪基本都可**。
    3. OneShot：**只有 Niko**，其余万万不可。
  - 现状：`ralsei_pet/modules/possession.py` 的 `POSSESSION_KINDS` 只有 3 个（`kris`/`ut_frisk`/`os_niko`，全 `KIND_CONSENT`）。
  - 待办（方案轮，不落盘）：确定跨作品 id 名单（Deltarune 各章 boss 具体是谁、UT 里谁算"小怪"）；`check82`/`check84` 对 `_registry.json` 的对账口径；真机验证点。
  - 数据可查：`ralsei_pet/assets/npc/_registry.json`（96 条，含 `tier`/`chapters`/`notes`，notes 里标注了 ch1 Boss=king、ch2 Boss=queen、ch2 隐藏 Boss=spamton、ch3 Boss=tenna、ch5 Boss=flowery、主线反派=knight；ch4 对手=mike）。

## 待拍板三条（§5，没裁定不许猜）

1. 声音：原作 SE 音效 vs 系统 TTS。
2. `open_browser`：开网址算不算"开文件"。
3. 202 之后动 `assets/faces` 需先裁定（零像素改红线）。

## 已裁定（不许重问；全文 `memory/project/MEMORY.md` §11）

- 开文件能力已废除（全封）。
- 桌面场景不置顶是设计。
- 场景与人物已是原 2/3，不放大。
- 桌面视口放大到整屏已证伪。
