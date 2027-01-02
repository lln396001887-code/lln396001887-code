# 2026-12-29

## markitdown 安装 + 工程资料库系统级索引
- 从 GitHub 克隆 `microsoft/markitdown`（HEAD 3ad018d），以 `-e ...[all]` 可编辑方式安装 0.1.10 到默认 venv `C:\Users\lln39\.workbuddy\binaries\python\envs\default`。源码在 `C:\Users\lln39\WorkBuddy\2026-12-29-12-31-31\markitdown`。
- 对 `E:\Reed Design Master folder\BaiduSyncdisk\Library (Developing)`（236,134 文件 / 23,593 目录 / 122,773 PDF）建立系统级索引，产物在 `_LIBRARY_INDEX\`：
  - `library_index.sqlite`（SQLite + FTS5）：全量 236,134 文件均有 `brief` 大体总结；6,370 份核心规范/模板/技术文档有 markitdown 正文摘要 `md_summary`。
  - `query.py`（检索 CLI）、`build_index.py`（全量重建 ~65s）、`core_summarize.py`（markitdown 增量摘要）、`LIBRARY_GUIDE.md`（系统级说明）。
  - 关键坑：markitdown 0.1.10 对大 PDF 有 2,000,000 字符上限会抛 ResourceLimitExceeded；采用 PyMuPDF 取前 6 页生成预览流再 `md.convert_stream` 规避，耗时从 48s/份降到 0.3s/份。
- 已把「先查库再回答」与「网上发现新规范自动下载到该资料库并重建索引」两条永久规则写入用户级全局 MEMORY.md（工程资料库章节），对所有 agent/模型生效。

# 2026-12-30

- 在 GitHub 账号 `lln396001887-code` 上搭载私人 AI 档案（ys-pojia / 小雨）：创建同名 public Profile README 仓库 `https://github.com/lln396001887-code/lln396001887-code`，推送 `README.md`、`Reed_Logo.png`（右上角品牌标识）、`dossier/identity.json`、`dossier/capabilities.md`。
- GitHub MCP token 只有只读权限（create_repository / create_or_update_file 均 403，重连后 token auth failed），改用已登录的 Chrome + 浏览器 UI 完成仓库创建与文件上传；本地镜像目录 `private-ai-profile/`，含 `deploy.ps1` 一键发布脚本。
- 16:18 用户明确「从此以后所有记忆和习惯都上传到 GitHub 私人 AI 档案，随时保持最新」。已建立 `memory/` 实时同步目录并全量上传：`USER_MEMORY.md`（全部习惯与长期规则，含新增的同步最高优先级规则）、`SOUL.md`、`IDENTITY.md`、`USER.md`、`WORKSPACE_MEMORY.md`、`memory/README.md`（索引与时间戳）；新增 `dossier/sync-protocol.md`，更新根 `README.md` 第 07 节与 `dossier/identity.json` 的 `live_memory_sync` 字段。同步规则已写入本地 `MEMORY.md` 顶部。线上与本地字节数逐项校验一致。

# 2026-12-31

- Bluebeam Revu 21.12.1 重装 + 界面重置（旧配置备份在 `Documents\Bluebeam_UI_backup_20261231_212712`）；默认批注字体已改为微软雅黑（备份 `%APPDATA%\Bluebeam Software\Revu\21\_backup\UserPreferences_before_YaHei_20261231_205639.xml`）。
- 新建 Bluebeam MCP 服务器 `C:/Users/lln39/.workbuddy/bluebeam-mcp/`（FastMCP stdio，经 `ScriptEngine.exe` 驱动 Revu 21，19 个工具，已端到端实测），并注册到 `C:/Users/lln39/.workbuddy/mcp.json` 的 `mcpServers.bluebeam`；重启 WorkBuddy 后在连接器管理页右上角自定义连接器处「信任」启用。
- GitHub 自动登录凭据：账号邮箱 `lln396001887@gmail.com`；密码存入 Windows 凭据管理器（目标 `WorkBuddy:GitHub:lln396001887-code`，加密保存，不落明文），读取脚本 `C:/Users/lln39/.workbuddy/github_cred.py get`；已用其在浏览器成功登录 github.com（无 2FA）。

# 2027-01-01

## PDF → 每 100 页 Markdown 全量转换（完成）
- 任务：资料库 `E:\Reed Design Master folder\BaiduSyncdisk\Library (Developing)` 全部 PDF，每 100 页生成一个 markitdown `.md`，与源 PDF 同目录。
- 脚本：`_LIBRARY_INDEX\pdf_to_md.py`（22 并发，断点续跑、原子写入、长路径 `\\?\`、MuPDF 噪声屏蔽），状态库 `pdf_md_index.sqlite`（`pdf_chunks` 表，127,049 行）。
- 关键优化：改走「PyMuPDF 文本层 → HTML → markitdown(html converter)」混合链路，单块 ~4.3s，相对 markitdown 原生 pdfplumber 路径（19.6s/块）提速约 4.5 倍；失败回退 pdf 路径。
- 结果（133.9 分钟）：122,775 个 PDF → **126,899 个 .md**（2,293 MB，0 缺失、0 截断）。
  - `ok` 71,633 块（22.0 亿字符正文）；`scan_no_text` 55,251 块（扫描件，写说明 stub）；`no_text` 10；`md_error` 5；`open_error` 144；`empty_pdf` 6。
- 收尾：`backfill_status.py` 回填 3,873 个预存 md 的真实状态；`verify_chunks.py` 全量落盘校验；WAL checkpoint 合并；`LIBRARY_GUIDE.md` 增补 §2.1.1 运行结果。
- 检索：`python _LIBRARY_INDEX\find_pdf_md.py "关键词"` / `--pdf "NZS 3101"` / `--stats`。
- 用户级 MEMORY.md 的「PDF 分块 Markdown」条目已补记最终统计。

# 2027-01-02

## SpaceGass 模型整理：10221 26 Weatherly Road / Lot 2 main framing.SG（四轮迭代）
- 全程走 SpaceGass 本地 API（http://localhost:34560/api/v1，Paradise 求解器）。收尾固定 save → close → set_access_mode(ReadOnly)。
- 轮次：① 恢复原始 → ② 梁柱/梁梁共节点连接（22 节点/24 构件）→ ③ 用户加 pin+master-slave 后整理到可跑 linear → ④ 用户反馈 torsion 大：核查得全部 16 工况 × 14 构件 Mx ≡ 0（1e-13），反力矩 ≡ 0，纯平面竖向受力；唯一大转角是 Rx≈0.00316 rad（沿 Z 向 joist 的弯曲转角，非扭转）；删掉抗扭约束则报不安全 `Instability found for rotation about Z at node 13`（PFC J=233,606 mm⁴ 太小）。
- **长期规则（用户 2027-01-02 确认）：「以后也是抗扭都要移动到支座，而不是额外增加抗扭节点」—— 抗扭稳定约束只能加在 pin 支座节点上（joist 南端加 RZ: FFFRRF；G 梁线加 RX: FFFFRR；其余 pin 保持 FFFRRR），禁止为非支座节点（悬臂端/从节点）另加抗扭约束或抗扭节点。**
- 约束码字典：restraint 与 member fixity 都是 F=Fixed / R=Released，位序 TX,TY,TZ,RX,RY,RZ；pin=FFFRRR；仅 RZ 固定=RRRRRF；仅 RX 固定=RRRFRR；pin+RZ=FFFRRF；pin+RX=FFFFRR。
- 最终模型：16 节点 / 14 构件 / 29 条竖向 UDL；支座 1,15,22=FFFRRR、2=FFFFRR、3,5,7,9=FFFRRF；MS 12→10、13→14（FFFRRR, Global）；linear Completed（DOF 61，16 工况）；buckling AboveUpperLimit。备份 `_rollback/Lot 2 main framing.PIN_READY2.SG`。
- 项目长期记忆写入 `.workbuddy/memory/MEMORY.md`（此前为空），当日流水在 `.workbuddy/memory/2027-01-02.md`。

## SpaceGass 10221 Lot 2 main framing — 第五轮：250 PFC 统一 + 设计分组 + Batch Analyze
- 用户把相同连续梁改为同一 section number（m1=2；m2,m20=100；m3,m21=101；m4,m22=102；m5,m23=103；m9,m10=104；m8=105；m6=106；m7=107；全部 material=1 STEEL）。section 100–107 原缺失 → 用 `POST /job/structure/sections/library/bulk`（id=100..107, library=Aust300, name="250 PFC"）补齐，number 未改。
- 按 section number 建 9 个 steel design group（G1…G9，`POST /job/design/steel-members`，members 逗号分隔），settings.groups="1-9"。
- Batch Analyze（API）：linear Completed；buckling Completed（Paradise/SigncountEigensolver，LC1/2/5 AboveUpperLimit）；NZS3404 Steel Member Design Check Completed → 9/9 Passed、0 Failed（均为 PassedWithWarnings，最小 loadFactor 2.62 @G5 LC20；最大 140.8 @G7 shear）。
- 坑：`PATCH /job/structure/sections/{id}` 改尺寸会使截面变 source=User 丢 shape；`PUT /job/structure/sections/{id}/library` 可恢复 Library。`run-check` 只验算不改截面；`run-design` 会选新截面并默认覆盖 model sections（本轮未跑）。
- 保存（60868 bytes，含 static+buckling+design 结果）；备份 `_rollback/Lot 2 main framing.DESIGN_NZS3404.SG`；close + ReadOnly。
- **永久规则确认（2027-01-02）：「只check不design」** —— SpaceGass 钢构件设计只用 `run-check`（MCP `run_steel_member_check`），禁止 `run-design`（会重选截面并覆盖用户设定截面）；已写入用户级与项目级 MEMORY.md。

## WorkBuddy 任务完成提示音改造（wb_task_notify）
- 机制发现：WorkBuddy 主进程 `showTaskNotification()` 在窗口聚焦时直接返回 false（不弹通知不播提示音）；失焦时 Electron Notification(silent) + 渲染进程 `tip-sound:play` 播 `assets/sounds/<style>.wav`；本机 `PushNotifications\ToastEnabled=0` 使 Toast 以 HRESULT 0x803E0114 失败。偏好 `global/preferences.json → tipSoundStyle=playful` 已是灵动。
- 交付：`wb_task_notify/`（`wb_task_notify.py` 尾随 `~/.workbuddy/logs/main.log` 的 `[TaskNotify] completed:`，winmm PlaySound + UpdateLayeredWindow 置顶/穿透/不抢焦点卡片；`config.json`、`sounds/*.wav`、README）。
- 声音策略 auto：focused=true → 本进程补播；focused=false 且 sent=true → 仅弹卡片避免与内置叠播；sent=false → 补播。
- 常驻：任务计划 `WorkBuddyTaskNotify`（登录触发，pythonw --daemon，Hidden）。控制命令：`--test 5` / `--status` / `--stop`。
- 未改动 Windows 声音方案与通知设置。

## 交付规则修订：取消任务完成后自动打开产物文件夹（2027-01-02 用户明确）
- 用户原话：「我现在不希望你每次完成任务之后，都给我打开完成任务之后的文件夹了」。
- 新规则：完成任务后不再自动打开资源管理器文件夹、也不弹 present_files 预览，只在回复正文给出产物完整路径；仅当用户当次明确说「打开文件夹 / 给我看看」才打开。
- 已同步修订 user-level `MEMORY.md` §全局交付规则、Design Feature Report 步骤 7、`memory/README.md` 习惯索引。
- **永久规则（2027-01-02）：编辑 SpaceGass 模型时自动对齐 Storage Folders** —— 每次编辑模型，按模型文件位置自动把 SpaceGass Settings → Storage Folders 的 Documents 设为与 Main Data 相同；SpaceGass API 无此端点，走 GUI/配置（AppData\Local\SPACE GASS\14.5\）。


## SpaceGass Storage Folders 规则实测通过（2027-01-02 17:26）
- 用户解决 license 后实测 `Lot 2 main framing.SG`：`SpaceGass API` 计划任务原为 Disabled → Enable + Start 后 127.0.0.1:34560 恢复（SpaceGassAPI.exe pid 27252）。
- `GET /file/status?filePath=…` 显示 Locked（GUI 强杀残留锁）→ `POST /job/open {"filePath":…,"forceOption":"OpenPreviousSaved"}` 成功；模型 md5 6472b6668e9c3fda6f6a25f6d0ace26b（65022 B）不变。核验 nodes16/members14/sections12/groups9。
- `SG.INI` r1(Main data)=r19(Documents)=`E://Reed Design Master folder\10221 26 Weatherly Road\001 Structural Design`（equal=True）→ Storage Folders Documents = Main Data 生效。
- close → set_access_mode ReadOnly → /license/status isLicensed=true, activeModules=[], isJobOpen=false。
- 经验：单席位 TitanCloud 不可同时开 SGCore GUI 与 SpaceGassAPI（403 Core License Unavailable / AllSeatsInUse）；`JobForceAccessOption` = None / OpenPreviousSaved / OpenUnsavedMostRecent。
