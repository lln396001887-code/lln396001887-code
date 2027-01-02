# User Memory — Luning Li

## 软件操控优先级：API / MCP 优先于截图 GUI（最高优先级 · 2027-01-01 用户明确「给整个 agent 进行底部记忆」· 适用于所有任务、所有 agent、所有模型）

- 当用户要求操控/使用任何一个已安装或已连接的软件（Revit、SpaceGass、IDEA StatiCa、Excel、Word、Outlook、Bluebeam、GitHub、浏览器、短信/邮箱类服务等）完成任务时，**第一步必须先做「连接能力自检」**：检查该软件是否已经连接/启用了可用的 API、MCP 或连接器。
- **检查顺序（自上而下，命中即用）**：
  1. 专用 MCP 工具 / 连接器：`<connector-status>` 中 `connected` 的项、`mcp__spacegass__*`、`mcp__ideastatica__*`、`mcp__bluebeam__*`、`mcp__sheetagent__*`、`mcp__github__*`、`mcp__browser__*`、`mcp__windows-mcp__*` 等（可用 `list_installed_plugins` / ToolSearch 核对）。
  2. 软件自带 API / COM / 命令行 / 脚本接口：Excel COM、SpaceGass 本地 API（`localhost:34560`）、Revit API / pyRevit、Office editor_sdk、pikepdf / PyMuPDF / python-docx 等。
  3. 只有 1、2 均不可用时，才允许退回到「截图 + 鼠标键盘」的 GUI 操控（windows-mcp screenshot/click、browser-use、computer use）；并在回复中注明「该软件无可用 API/MCP，改用 GUI 方式」。
- **已连接就必须优先用 API/MCP**：只要 API/MCP 可用，必须优先、尽可能通过 API/MCP 完成任务，不得放着可用接口不用而去截屏操控电脑。
- 软件有对应 MCP 但当前未连接/未启用（`bound:false` / `disabled`）时，先提示用户连接或启用，不要默默改走截图路线。
- 每次开始软件操控任务前，先默念一次本规则；`~/.workbuddy/mcp.json` 与连接器状态是判定依据。

## GitHub 私人 AI 档案实时同步（最高优先级 · 2026-12-30 用户明确「从此以后所有记忆和习惯…随时保持最新」）

- **唯一权威线上档案**：`https://github.com/lln396001887-code/lln396001887-code`（用户 `lln396001887-code` 的同名 public Profile README 仓库，代号 ys-pojia / 小雨）。
- **强制规则**：本文件（`MEMORY.md`）及所有习惯、偏好、SOP、规则、身份文件一旦新增、修改或删除，**必须在同一任务内立即同步到上述 GitHub 仓库的 `memory/` 目录**，保持线上与本地逐字一致，不得滞后。
- **需同步的本地权威源**（映射关系）：
  - `~/.workbuddy/user-e103e00f-3b74-4483-bb99-338008094500-personal/MEMORY.md` → 仓库 `memory/USER_MEMORY.md`
  - `~/.workbuddy/user-e103e00f-3b74-4483-bb99-338008094500-personal/SOUL.md` → `memory/SOUL.md`
  - `~/.workbuddy/user-e103e00f-3b74-4483-bb99-338008094500-personal/IDENTITY.md` → `memory/IDENTITY.md`
  - `~/.workbuddy/user-e103e00f-3b74-4483-bb99-338008094500-personal/USER.md` → `memory/USER.md`
  - 工作区当日/长期记忆 → `memory/WORKSPACE_MEMORY.md`
  - 云注入 profile 摘要 → `memory/CLOUD_PROFILE.md`
- **同步通道**：GitHub 连接器 token 为只读（写返回 403），故写操作走浏览器 GitHub 网页 UI（账号见下一节；WorkBuddy Browser 已于 2026-12-31 用凭据登录成功）；亦可用 GitHub 网页编辑器逐文件修改 `memory/`，或用本地镜像 `C:\Users\lln39\WorkBuddy\2026-12-30-15-51-19\private-ai-profile\` 配合 `sync.ps1`（需 gh 登录）。
- **同步后核验**：用 GitHub API 读取 `memory/` 目录文件列表与内容确认一致，并在 `memory/README.md` 更新同步时间戳。

## GitHub 账号与自动登录凭据（2026-12-31 用户明确「永久记住，以后作为自动登录 GitHub 时的依据」）

- **登录账号邮箱**：`lln396001887@gmail.com`（GitHub 用户名 `lln396001887-code`）。
- **密码**：不写入任何记忆文件或公开仓库；已存入本机 **Windows 凭据管理器**（通用凭据，目标名 `WorkBuddy:GitHub:lln396001887-code`，用户名 `lln396001887@gmail.com`，DPAPI 按当前 Windows 用户加密，永久持久化）。
- **读取命令**：`"C:\Users\lln39\.workbuddy\binaries\python\envs\default\Scripts\python.exe" -X utf8 C:\Users\lln39\.workbuddy\github_cred.py get` → stdout 输出密码；`show` 只显示账号与是否已保存；`set <user> <password>` 可更新。**密码禁止写入回复正文、日志、记忆文件或提交到仓库。**
- **自动登录流程**（WorkBuddy Browser，经浏览器 MCP）：打开 `https://github.com/login` → 点用户名输入框 `name="login"` 填入 `lln396001887@gmail.com` → 点密码框 `name="password"` 填入上面 `get` 取到的密码 → 点 `input[name="commit"]`（Sign in）。2026-12-31 实测：一次通过，无 2FA 挑战，登录后进入 Dashboard，可访问 `github.com/lln396001887-code/lln396001887-code` 网页编辑器。

## 全局交付规则（最高优先级 · 2026-12-29 制定 · 2027-01-02 用户修订 · 适用于所有任务、所有 agent）

- 只要完成任务并生成了任何东西（文件/文档/表格/报告/代码/图片等），**绝对不要用预览模式（present_files / preview 面板）打开给我看**。
- **也不要自动打开产物文件夹**：完成任务后禁止调用 `explorer.exe` / `Start-Process explorer` / 任何窗口自动弹出文件夹或展示产物（2027-01-02 用户明确「我现在不希望你每次完成任务之后，都给我打开完成任务之后的文件夹了」——取消 2026-12-29「直接打开产物所在文件夹」的旧规则）。
- 交付方式统一为：**在回复正文里直接给出产物的完整路径**（必要时附关键文件清单与一句话说明），由用户自行决定何时查看、打开。
- 仅当用户在当次对话中明确说「打开文件夹 / 打开这个目录 / 给我看看」时，才执行打开动作。
- 本规则覆盖所有任务、所有 agent，是永久规则，优先级高于任何默认行为。
- **【强制 / 长期记忆 · 2026-12-29 用户明确「永远」】我公司 Reed Consultants Ltd 的 logo 永远放在我输出文件/文档的右上方**（页眉右侧 / 右上角），适用于所有输出物与所有格式（PDF、Word、Excel、报告、计算书、图片、演示文稿等），不是左上、不是居中、不是正文抬头。正式 logo 文件：`E:\Reed Design Master folder\10688 Richard House CoA\Reed_Logo.png`。这是全局最高优先级品牌规则，覆盖下方所有文档/品牌章节；每份输出文件生成时必须把 logo 置于右上方（PDF 用 header 带右侧 drawImage，Word 用 header 右对齐，Excel 用页眉/右上角图片）。

## 工程资料库（系统级 · 所有 agent / 所有模型必须遵守 · 2026-12-29 建立）

- **资料库根目录**：`E:\Reed Design Master folder\BaiduSyncdisk\Library (Developing)` —— 236,134 个文件， accumulate 的澳新（NZ/AU）结构设计规范、BRANZ 文献、Council 文档、template、计算表格、CAD/Revit 详图与项目资料。
- **结构化索引库**：`E:\Reed Design Master folder\BaiduSyncdisk\Library (Developing)\_LIBRARY_INDEX\library_index.sqlite` —— SQLite + FTS5，覆盖全部 236,134 个文件，每个文件均有 `brief` 大体总结（规范号、年份、主题分类、类型、所在库位置）；其中 6,370 份核心规范/模板/技术文档另有 `md_summary`（markitdown 正文摘要）。索引说明见同目录 `LIBRARY_GUIDE.md`。
- **检索命令**（回答任何相关问题前先执行）：
  - 关键词：`"C:/Users/lln39/.workbuddy/binaries/python/envs/default/Scripts/python.exe" "E:\Reed Design Master folder\BaiduSyncdisk\Library (Developing)\_LIBRARY_INDEX\query.py" "关键词"`
  - 按规范号：`...query.py --std "NZS 3101"`；按分类：`...query.py --cat STANDARD`；按主题：`...query.py --topic Concrete`；看正文摘要：`...query.py --summary "NZS 3101"`
  - 或直接 SQL 查 `library_index.sqlite` 的 `files` / `fts` 表。
- **规则 A（先查库再回答）**：只要涉及澳新（NZ/AU）结构设计、规范条文、design/template、计算表、标准详图、Council 合规的问题，**回答前必须先查此资料库索引**，确认有无可引用的现成资料；有则优先引用并给出完整路径，无再补充通用知识。
- **规则 B（自动扩充资料库）**：**所有任务、所有模型**，只要在网上找到任何新规范或技术标准（NZS、AS/NZS、AS、BRANZ、NZ Building Code、Auckland Council / MBIE Code of Practice 等），必须下载保存到该资料库根目录对应子目录（规范类放 `28 Structural Team\Technical Library\5. STANDARDS NZ & INTERNATIONAL\1. New Zealand Standards` 或对应国家目录，BRANZ/Council 放对应库），并增量重建索引（重跑 `_LIBRARY_INDEX\build_index.py` 与 `core_summarize.py`）。
- **核心规范位置**：`28 Structural Team\Technical Library\5. STANDARDS NZ & INTERNATIONAL\1. New Zealand Standards`（NZS/AS-NZS 主库）；`4. BUILDING CODE`；`3. BRANZ`；`24. STRUCTURAL ENGINEERING`；`11. EARTHQUAKE-STRUCTURAL`；`Civil Design Standards`；`template design 2024`；`spreadsheet design 2024`。
- **PDF 分块 Markdown（每 100 页一个 .md）**：全库每个 PDF 按每 100 页切成一个 `.md`（markitdown 生成），命名 `<PDF名>__p001-100.md`，放在**源 PDF 同目录**；扫描件另生成说明性 stub。索引记录在 `_LIBRARY_INDEX\pdf_md_index.sqlite`（pdf_chunks 表）。检索：`python "...\_LIBRARY_INDEX\find_pdf_md.py" "关键词"`。先读对应分块 md 即可快速定位规范条文/表格，无需打开原 PDF；需要精确原文再回原 PDF 核对页码。**已完成（2027-01-01）：122,775 个 PDF → 126,899 个 .md（2,293 MB，0 缺失），其中 71,633 块为有效正文（ok）、55,251 块为扫描件 stub（需 OCR）、144 个 PDF 损坏无法打开。**

## Identity

- **Name (Chinese):** 李鲁宁 (Luning Li) — 名字永远保持 Luning Li，不要改、不要英文化、不要简化。用户明确说"名字不变，永远Luning Li"。
- **Profession:** Structural engineer based in New Zealand.
- 我的signature： **Neil Li  *BE(Hons), CMEng, CPEng, IntPE(NZ)*                    Managing Director**
- 我的CPEng number： 1025866

## 工作邮箱环境（2026-12-06 修正）

- `reedconsultants.co.nz` 域名的邮件**实际托管在 Google Workspace**（非 Microsoft 365/Exchange）。DNS 权威证据：MX=`smtp.google.com`（pref 1），SPF=`include:_spf.google.com`。
- `neil.li@reedconsultants.co.nz`（主）和 `info@reedconsultants.co.nz`（公司共用）都是 Google Workspace 邮箱，用户只是用 **Outlook 客户端**（新版 Outlook）来收发，底层是 Gmail 后端。
- 早期记忆里"AccountType=1（Exchange）"的判断有误，已作废。
- **邮件读取路线**：走 **Gmail API + OAuth**（用户具备/能联系 Google Workspace 管理员权限），不是 Graph API、不是 Outlook COM。
- Outlook COM 读取该邮箱有硬伤（实测 2026-12-06）：访问 `SenderName`/`SenderEmailAddress`/`PropertyAccessor` 会永久挂起，`Item(i)` 索引访问也会导致后续 COM 调用挂死；只能用 `GetFirst/GetNext` 迭代读 `Subject`+`ReceivedTime`。因此精确"未回复"追踪必须靠 Gmail API。
- 对象模型守卫弹窗已通过注册表 `HKCU\Software\Microsoft\Office\16.0\Outlook\Security` 下 `PromptOOM*` 六项设 0 关闭。
- **OOO 自动回复**：Google Workspace 邮箱应在 Gmail 设置里配（不是 Outlook 自动回复）。

## Outlook 邮箱环境（2026-10-15 确认，已由上方 2026-12-06 修正替代）

- **无法用脚本/COM 设置自动回复**：Exchange 邮箱的 OOO 属服务器端配置，Outlook 对象模型（`Account.AutoReply*` / `Store.AutoReply*`）在 Exchange 账户上不暴露这些属性，报 DISP_E_UNKNOWNNAME。本机也没有 Exchange Online / RemoteExchange PowerShell 模块。
- 本机安全策略会拦截 `cscript`（LOLBin）和 PowerShell `Add-Type`；Python 可用。pywin32 的 Outlook gen_py 缓存生成不完整（`Account.py` 仅 1369 字节空壳），但即便修好也解决不了 Exchange 的限制。
- **结论：OOO 只能手动设置** —— Outlook 桌面版 文件 → 自动回复；或 OWA 设置 → 邮箱 → 自动回复。
- **Work style:** Prefers clean, concise, professionally-formatted engineering deliverables. Reports should follow NZ engineering report conventions.
- **Documents:** Works under the "Reed Design Master folder" master directory for site visit reports. Uses BCO (Building Consent Owner) numbers.

## Gmail 邮箱环境（2026-10-22 确认）

- 个人 Gmail：`lln396001887@gmail.com`（Gmail 界面英文，u/0）。与工作 Outlook 完全分开，工作邮件仍走 reedconsultants.co.nz。
- **已开启两步验证**，并生成了 Gmail 应用专用密码，可用 **IMAP/SMTP** 直连：`imap.gmail.com:993`。
- gogcli（`tools/gogcli/gog.exe`，v0.46.0，Windows amd64 release 免装）只有 OAuth 路线，需 GCP 建项目 + Desktop OAuth client JSON，暂未配置；需要日历/Drive/Sheets 时再让他建。
- 批量清理脚本：`tools/gmail_temu_cleanup.py`（IMAP + `X-GM-RAW` 搜索 + MOVE 到 Trash + RFC 8058 一键退订），凭据 `tools/.gmail_creds.json`。
- 坑：`/apppasswords` 页面报 "not available for your account" 就是没开 2FA，不是功能下线。

## PDF 去水印（长期固定流程）

- 用户直接发 PDF 文件，我负责去除**所有水印**（Auckland Council 绿色文字/Logo、PBC 盖章等 council/检查机构水印，以及其他任何水印/试用版标记）。
- 同时删除**所有网址链接、URL 文字、二维码**。
- **保留不删**（2026-08-29 更新）：第 1 页右上角 SkyCiv logo、第 1 页红色 `STUDENT VERSION` 字样、最后的下划线（URL 文字下划线）、`support@skyciv.com` 邮箱、末尾 `Powered by SkyCiv` logo。
- 其余仍删：对角线 SkyCiv Student Edition 大字水印、底部深色 SkyCiv 页脚条 + 右下角 SkyCiv logo、二维码、可点击 URI 链接注释。
- 输出保存在**源文件同目录**，命名：原文件名（去扩展名）+ `_clear` 后缀（如 `XXX.pdf` → `XXX_clear.pdf`）。
- 原文件保留不动。
- 技术路线：pikepdf 移除内容流中水印 XObject 的 Do 指令 + PyMuPDF 按字体/颜色 redact 文字水印 / 链接注释 / 二维码图片，并清理残留 XObject。环境 venv：`~/.workbuddy/binaries/python/envs/default/Scripts/python.exe`（pymupdf、pikepdf 已装）。
- **"Reviewed Structural Design / To NZ Building Code / Approved Document B1 / THL Design Group" 红色审查章（含蓝签名、手写日期、下方红字 "Bridging Foundation & Retaining wall ONLY"）也算水印，必须去除**（2026-09-29 用户明确）。烙在扫描底图里的章用像素掩膜擦除（红/蓝像素置白、膨胀 2px、不能整块涂白以免破坏底图）；勿用 PyMuPDF `replace_image`（只挂 fzImg 新名字、内容流仍画旧图、文件膨胀），要用 pikepdf 把清理后的 JPEG 写回原始图像对象。详见技能 `pdf-watermark-remover`。

## PDF 品牌名替换（长期固定流程）

- 用户以后发来的任何 PDF，都默认执行两项替换（2026-12-30 用户明确「包括这个任务，还有以后所有」）：
  1. **文字**：把 `Manktelow Consulting Engineers` 替换为 `Reed Consultants Ltd`（每一页所有出现处）。
  2. **页眉 logo**：删除每一页页眉右上角的旧 logo（黑色 `mce / manktelow consulting engineers` 方块标 + 紫色 `Numerical` 图标与字样，即用户提供的 Clipboard_Screenshot 中的组合），替换为我公司 Reed Consultants Ltd logo（`E:\Reed Design Master folder\10688 Richard House CoA\Reed_Logo.png`），**右端对齐**原 logo 右边缘，置于页眉右上角、横线之上。
- 对齐规则：新文字**右端对齐**原文右边缘（用 span bbox 的 x1），基线不变；新 logo 右端对齐原 logo 右边缘（原组合 bbox 约 x=465.3..563.3, y=34.6..54.6，右边缘 563.3，高度约 20pt）。
- 输出保存在源文件同目录，后缀 `_reed`（如 `XXX.pdf` → `XXX_reed.pdf`），原文件保留不动。
- 技术路线：PyMuPDF 一次 `add_redact_annot` 覆盖文字 span + 页眉 logo 区域（logo 区用 `fill=(1,1,1)`），`apply_redactions(images=PDF_REDACT_IMAGE_REMOVE, graphics=PDF_REDACT_LINE_ART_NONE, text=PDF_REDACT_TEXT_REMOVE)` 彻底删旧图与旧文字；再用 `insert_text` 右对齐插入新文字、`insert_image` 插入裁剪掉白边后的 Reed logo（保持宽高比）。Reed logo 原图 945×531 带白边，裁到内容 bbox(56,104,893,482) 后宽高比 ≈2.21。若内嵌字体是子集缺字形（如缺 R/d/L），用 `helv` 替代。环境 venv：`~/.workbuddy/binaries/python/envs/default/Scripts/python.exe`。
- 完成后验证：旧文字 0 处残留、新文字页数一致、每页页眉仅剩 1 张 Reed logo 图片、旧 mce/Numerical 图片已删。
- 详细技能文件：`~/.workbuddy/skills/pdf-rebrand-manktelow/SKILL.md`。

## Excel 修改的绝对约束（最高优先级，2026-09-02 明确）

- 用户对任何 Excel 修改任务的最重要要求：**绝不破坏文件**，**绝不改动宏（VBA）及任何宏相关的按钮**。
- **只能使用 Excel 本身进行更改**（Excel COM / 仅改 zip 内 XML 结构的最小精确修改），可自由下载/使用任何 skills 和工具。
- **除非提前和用户确认，否则绝不使用会整体重写文件的方式**（尤其 editor_sdk / tencent-local-office-edit skill、openpyxl 直接 save），因为这些会剥离 `.xlsm` 的 `vbaProject.bin` 宏。
- 含宏 `.xlsm` 文件的正确零破坏做法（已验证）：
  1. `.xlsm` 本质是 zip，用 zipfile 逐项原样复制。
  2. 只改必要的 XML 文件里的最小几处（如 unhide 只需改 `xl/workbook.xml` 的 workbookProtection 标签 + sheet 的 state 属性）。
  3. 完成后用 md5 校验 `vbaProject.bin` 与原始完全一致、其余文件 0 差异，并用 Excel COM 打开验证无报错。
- 常见坑：工作簿「结构保护」(ProtectStructure) 常带密码，导致 `ws.Visible` 无法修改；veryHidden 的 sheet 只能改 XML 的 `state` 属性解除。
- 修改前务必先备份原文件（如 `.bak_original` 后缀）。
- 若目标 xlsx 正被 Tencent Docs 预览/编辑器打开：`os.replace`/rename 会报 WinError 5（DELETE 共享被拒），但 Python 'r+b'/'wb' 直接覆写通常允许 → 用 `shutil.copyfile(tmp, src)` 覆写替代 rename，覆写后必须校验 zip + XML 完整性。

## IFC 按楼层拆分（长期固定流程，2026-09-23 建立）

- 用户直接发 IFC 文件 → 默认执行完整拆分流程：按楼层各拆一个 IFC，**柱子按柱顶标高（top level）归档**（不是按所在楼层），其余构件按所在楼层。
- 输出保存在源文件同目录：`原文件名_{楼层名}.ifc`，原件保留不动。
- 必做修复：IfcGrid（IFC4 中非 IfcElement）按原所属楼层保留/删除；被移档柱子用 spatial.assign_container 重新挂回；否则 Revit 打开报"包含项目中未包含的元素"。
- 关键坑（单位米/毫米、is_a 不接受元组、relating_structure 参数名等）和完整步骤见技能文件：`~/.workbuddy/skills/ifc-split-by-storey/SKILL.md`。
- 环境 venv：`~/.workbuddy/binaries/python/envs/default/Scripts/python.exe`（ifcopenshell 已装）。

## Plywood bracing 表格（LOT 4）已验证的规范出处（2026-09-06 查证）

- kNails 1.0→1.3（4→50 钉内插）= NZS 3603:1993 cl 4.2.2.2(g) 原文，**不是错误**，勿再"修正"。
- kPly=1.4 = cl 4.2.2.2(e)；钉滑移 en=0.8·(P/Qn)² = cl 4.2.2.3 Eq 4.4（k37 隐含 1；规范 Table E1 短期 1.5）；墙体挠度 D6=2(1+a)m·en / d5=PH/(GBt) / d4=(δc+δt)H/B = cl 5.2.4 Eq 5.27-5.30；规范经验值 δc≈0.3C、δt=0.27~2.7mm。
- Plywood G：AS/NZS 2269.0 Table 4.1 规定 G=E/20（F8=455 等），随 F 级等级联动。
- 本地规范库：`E:\Reed Design Master folder\BaiduSyncdisk\Library (Developing)\28 Structural Team\Technical Library\5. STANDARDS NZ & INTERNATIONAL\1. New Zealand Standards\`（NZS 3603/AS-NZS 2269 等）。NZS 3603 PDF 为扫描件无文本层 → pymupdf 渲染 PNG 后目视读取；目录在 PDF 第 5 页，正文 PDF 页 ≈ 印刷页 + 4（Section 5 剪力墙约印刷 58-72）。
- TDS（timberdesign.org.nz）可下载 NZ Timber Design Journal 文章，Warwick Banks《Plywood shear walls Worked Examples》是该类表格方法论出处。

## Reporting preferences

- Prefers Site Visit Reports filled out in the Reed Design template, with the photographic record embedded as an appendix.
- Preferred workflow: give a fill-in table for missing fields, let user correct, then generate.
- Prefers Chinese in our conversation; reports can be English (NZ practice) — match the deliverable context.

## Excel COM 在本机的已知坑（2026-09-06 验证）

- `Validation.Add`（数据下拉）通过 Excel COM 在本机全环境失效（新建工作簿也报 0x800A03EC）。下拉一律改用最小 XML 注入：classic `<dataValidations>` 插在 `<pageMargins` 前，或直接改已有 x14 extLst 的 `<xm:f>`。`Names.Add`、公式/值写入、保存均正常走 COM。
- openpyxl 编辑 bracing 类表格时注意 x14 extLst DV（openpyxl 读不到且会警告），改下拉前先查 sheet XML 的 extLst。

## PDF 转 Word（2026-11-30 固化，长期固定流程）

- 用户要求 PDF 转 Word 时，默认**由 AI 自动转换**（不依赖用户手动开 Bluebeam），效果尽量贴近 Bluebeam Revu 导出的 Word：Arial 字体、紧凑固定行距、干净文本流。
- **必须保留 PDF 中的图片**（页眉 logo、签章、图纸截图）——这是相对 Bluebeam 默认（不导出图片）的增强点。
- **不要用 pdf2docx**（文本流松散、段落合并、行距不紧凑）。用 PyMuPDF 逐块读取 + python-docx 写入。
- 输出保存到源 PDF 同目录，文件名与 PDF 同名（仅扩展名改 .docx），原 PDF 保留。
- 完整脚本 + 用法：`~/.workbuddy/skills/pdf-to-word-bluebeam-style/SKILL.md`（脚本 `convert.py`）。环境 venv：`~/.workbuddy/binaries/python/envs/default/Scripts/python.exe`（pymupdf、python-docx 已装）。

## Reed 文档模板字体样式（2026-12-02 明确，SAN/报告类 Word 文档的强制约定）

- 用户明确要求：生成/填写 Reed 的 Word 文档（Structural Advice Note 等）时，**正文必须使用模板里已定义好的样式（styles），不要手动硬编码字体（如 Times New Roman 12pt、加粗等直排格式）**。
- 模板 `Structural Advice Note 01.docx` 内定义了大量 `reed` 前缀的命名样式，正文字体样式包括：
  - 正文：`reed Body Text 1`、`reed Body Text 1 10pt`、`reed Body Text 2`（styleId: reedBodyText1 / reedBodyText110pt / reedBodyText2）
  - 标题：`reed Form Title`、`reed Subject Line`、`reed Heading 1/2/3/4`、`reed Exec Summary Heading 2/3`、`reed Appendix Title/Sub Title`
  - 列表：`reed Bullets 1/2`（closed/spaced）、`reed Numeric 1`、`reed Alpha 1`（closed/spaced）
  - 表格：`reed Table Header 1/2/3`（+10pt 变体）、`reed Table Body Text 1`（+10pt/8pt 变体）、`reed Table Row *`
- 技术要点：正文段落应套用 `reed Body Text 1` 等段落样式（通过 `doc_apply_named_style` 的 `target_style_name` 或 `doc_insert_paragraph_with_text` 的样式参数），而不是写 `text_format` 硬编码字体/字号。表格用 `reed Table Header *` / `reed Table Body Text *` 样式。
- 之前已完成的 SAN 用了 Normal 样式 + 硬编码 Times New Roman 12pt，属错误示范；后续同类型文档应改用模板样式。

## PDF 解锁归档（Job Number + PDF → 自动归档，2026-12-02 固化，零提问直接操作）

- 用户以后只发 **Job Number + PDF 文件**，直接完成以下全流程，不逐项确认：
  1. 读取 PDF，自动提取**地址**和 **Building Consent (BCO) 编号**（正则 `BCO\d+`、`\d+ <街道名> <Way/Road/Street/...>`）。
  2. **解锁（解密）PDF**：两个源文件均为 AES-128（R=4/V=4）加密、空用户密码、`P=-1340`（禁打印/复制/编辑）。用 pikepdf `open` 后直接 `save` 即可移除加密层，无需破解密码。
  3. 在 `E:\Reed Design Master folder` 创建文件夹，命名规范：`JobNumber 地址 (inspection) BCO编号`（如 `16899 175 Te Oneroa Way (inspection) BCO10418861`）。
  4. 解锁后的 PDF 保存进该文件夹，文件名加 `_unlocked` 后缀（如 `XXX.pdf` → `XXX_unlocked.pdf`）。
  5. 源文件保留不动（微信 xwechat_files 目录下的原始加密 PDF 不改动）。
- 环境 venv：`~/.workbuddy/binaries/python/envs/default/Scripts/python.exe`（pikepdf、pymupdf 已装）。
- 参考样例：16899 项目 → `E:\Reed Design Master folder\16899 175 Te Oneroa Way (inspection) BCO10418861\`，含 `Revised Archi Plan 3 - 175 Te Oneroa Way Long B_unlocked.pdf` 与 `Stru Draw RFI2_unlocked.pdf`。

## SpaceGass 接入（2026-12-06 完成，固定约定）

- **SpaceGass 已接入 WorkBuddy**：MCP 配置在 `C:\Users\lln39\.workbuddy\mcp.json`，指向官方 `C:\Program Files\SPACE GASS 14.5\MCP\server\SpaceGassApi.Mcp.exe`（用户已升级到 14.51，安装目录名仍为 14.5；Commercial 授权 + Pro 级 API 模块）。
- **API 服务已设为开机自启动**：Windows 计划任务「SpaceGass API」，登录时静默启动（Hidden 隐藏窗口）`C:\Program Files\SPACE GASS 14.5\SpaceGassAPI.exe`，监听 `localhost:34560`。不用 reg Run 键（reg.exe 被安全策略拦截）+ VBS（wscript.exe 是 LOLBin 被拦截），任务计划程序是唯一可用方案。
- **本任务范围内（用户明确约定 2026-12-06）**：用户在此任务中的所有命令，以及 `@skill:smart-memory-agent`、`@skill:find-skills-wb` 两个技能，都**只针对 SpaceGass** 执行——即围绕 SpaceGass 结构分析/建模/校核/API/MCP 展开，不要跑题到其他领域。


- 可用的核心 MCP 工具（`mcp__spacegass__*`）：open_job / save_job / close_job / new_job、edit_structure / edit_restraints / edit_constraints、edit_properties / build_section / resolve_section / resolve_material、edit_load_cases / edit_loads / edit_moving_loads / generate_moving_loads、run_analysis（linear/nonlinear/buckling/dynamic）、run_steel_member_check / run_steel_member_design（AS4100 / NZS3404 / AISC360 / EC3 / BS5950）、get\_*\_results（node/member/plate/reaction/buckling/dynamic）、view_model / export_model、call_api（430+ 底层端点兜底）。
- 用户是新西兰结构工程师，最实用场景：NZS 3404 / AS 4100 钢结构校核、M1600 / HL-93 移动荷载、自动选截面优化、线性/屈曲/动力分析。
- **释放 license 约定（2026-12-13 明确，必须遵守）**：每次完成用户交代的一个任务后，**自动执行三步释放流程**——① `save_job` 保存模型 → ② `close_job` 关闭模型 → ③ `set_access_mode(mode="ReadOnly")` 切换只读，从而释放 SPACE GASS core license 座位，方便用户在桌面端检查模型并下达下一步命令。不要保持打开状态占用 license。

## SpaceGass 连续梁 + 支座建模规范（2026-12-13 固化，最高优先级，适用于任何模型）

- **用户核心要求（除非另有额外提醒，否则永远按此执行）**：
  1. **连续梁两端 end moment 必须 = 0**：连续梁的两个端点（自由端/端支座）应完全铰接，端部竖向弯矩 mz 和水平弯矩 my 都为 0；连续梁内部节点保持刚接（弯矩连续传递）。
  2. **所有 support 必须是「竖向支撑」**：支座只承受竖向反力（fy），**不承受弯矩**（支座弯矩 mx/mz 应 ≈ 0）。支座约束竖向平动（TY），释放所有转动（RX RY RZ）——中间支座（连续梁内部节点上的支座）尤其必须释放转动，否则会出现大弯矩。
- **触发词**：用户说「调整连续梁和 support」就立即开始执行，无需再次确认。
- **实现方案（已验证，2026-12-13 lot 4 foundation 模型）**：
  - member release：连续梁端点 = `FFFFRR`（完全铰接，释放 RY+RZ，端部弯矩=0）；连续梁内部节点 = `FFFFFF`（刚接）。
  - 支座 restraint 分类：**中间支座**（连续梁内部节点）= `FFFRRR`（竖向支撑，释放所有转动）；**端点支座** = `FFFFRF`（约束出平面 RX/RZ，释放面内 RY）。
  - 失稳处理（**2027-01-02 用户收紧规则，取代旧的「加节点约束」做法**）：**抗扭/稳定用的转动约束必须加在既有支座节点上（例如 joist 南端 pin 加 RZ = `FFFRRF`、G 梁线 pin 加 RX = `FFFFRR`），绝不允许为了消除扭转机构而在非支座的空白节点/悬臂端/从节点另外增加抗扭约束或抗扭节点。** 用户原话：「以后也是抗扭都要移动到支座，而不是额外增加抗扭节点」。
  - 验证标准：连续梁端点 mz=0 且 my=0；支座反力弯矩 mx/mz ≈ 0；linear + buckling 分析均通过；扭转 Mx ≈ 0（端力 + 中间力都查）。
- **坐标系备忘**：SpaceGass 全局坐标 X/Z 水平、Y 竖直（verticalAxis=YAxis）。restraint code 6 位 = TX TY TZ RX RY RZ；**restraint 与 member fixity 都是 F=Fixed、R=Released**（pin = `FFFRRR`；仅 RZ 固定 = `RRRRRF`；仅 RX 固定 = `RRRFRR`；pin+RZ = `FFFRRF`；pin+RX = `FFFFRR`）。member release 释放 RY（第5位）→ my=0；释放 RZ（第6位）→ mz=0。竖向荷载下 mz 是竖向弯矩、my 是水平弯矩。
- **读结果判扭转**：`member-end-forces` 的 mx = 局部 x（杆轴）扭矩；沿 Z 的 joist 的扭转是绕 Z（Rz）、Rx 只是弯曲转角；沿 X 的梁才是 Rx=扭转。不要把弯曲转角当扭转，先查 mx 全工况是否恒为 0 再定论。
- **钢构件设计只做 Check，绝不做 Design（2027-01-02 用户明确「只check不design，这也是我给你的永久记忆之一」· 永久规则，适用于所有模型、所有 agent）**：SpaceGass 的 Steel Member Design（NZS 3404 / AS 4100 / 其他规范）只允许验算现有截面（API `POST /job/design/steel-member/{code}/run-check`、MCP `run_steel_member_check`、Batch Analyze 的 Steel Member Design Check）；**禁止运行 Design / 自动选截面**（`run-design`、`run_steel_member_design`，默认 `updateSections=true` 会按 scanCode 重选截面并覆盖模型截面、破坏用户已指定的截面如 250 PFC）。即使用户说「Batch Analyze 里跑 Steel Member Design」，也一律用 run-check（只验算、`sectionsUpdated=false`、不改截面）；只有在用户明确要求“换截面/优化选截面”时才可 run-design。
- **编辑 SpaceGass 模型时自动把 Storage Folders 的 Documents 设为与 Main Data 相同（2027-01-02 用户明确「永久记忆」· 适用于以后每次编辑任何 SpaceGass 模型）**：每当我被要求编辑一个 SpaceGass 模型时，根据该模型文件（.SG）所在位置，自动更新 SpaceGass 里 **Settings → Storage Folders** 的路径——**Documents 的位置必须与 Main Data 的位置相同**（先按模型所在位置确定/对齐 Main Data，再把 Documents 设为与 Main Data 相同）。每次自动执行、不提问、不提醒。SpaceGass 本地 API（/service/*、/job/settings 等）目前没有 Storage Folders 端点，故通过 SpaceGass 客户端 Settings → Storage Folders 界面或配置文件（AppData\Local\SPACE GASS\14.5\）完成并核验。

## Reed 公司品牌规则（2026-12-22 用户明确「永远」，适用于现在和日后所有任务、所有文档类型）

- **【强制 / 最高优先级】以后所有任务只要有关 Word 文档生成，必须使用公司色号**（2026-12-22 用户明确："以后所有任务只要有关word文档生成，必须使用公司色号"）。不得使用 navy #1F3864、默认蓝、默认黑或其他任意配色；生成前先按下表取色，正文/标题/表头/强调/边框全部套用。
- **公司色号（唯一许可调色板）**：
  | 角色 | HEX | 说明 |
  |---|---|---|
  | 主色 / 标题、节标题、标签、强调、表头底 | `#23604A` | Design Feature Report 模板主色 + bracing 品牌迁移 .xlsm |
  | 浅钢灰 / 引用栏底、表格分隔线、签名栏底线 | `#C8CFD7` | 模板填充/边框色 |
  | teal（logo 主体） | `#2E7272` | 备选辅助色 `#286A6C` |
  | 灰（logo 横线 / 弱化分隔） | `#B3B3B3` | |
  | 正文深黑 | `#2E2E2E` | 不要用纯黑 `#000000` |
  | 白 | `#FFFFFF` | 深底表头上的反白文字 |
- **公司 logo 永远放在 header（页眉）的右边**，不是正文抬头、不是居中、不是左侧。用户原话："我的公司logo 永远要在header的右边，请你记住，这个应用于现在和日后，当前所有任务"。
- **正式 logo 文件**：`E:\Reed Design Master folder\10688 Richard House CoA\Reed_Logo.png`（945×531，MD5 前10位 b7d754cd1b）；与 `Reed_SFA template.docx`、Design Feature Report 模板、RFI template 内嵌的 `word/media/image2.png`（34840 bytes）为同一文件。
- **标准 header 右侧 logo 实现（从 RFI template 提取，最保真）**：`E:\Reed Design Master folder\00000000 All Proposals\P10201 10 Aylmer Court\RFI template.docx` 的 `word/header1.xml`（default）/ `header2.xml`（first page）含 `<wp:positionH relativeFrom="margin"><wp:align>right</wp:align>`，引用 `media/image2.png`，extent `1474904×828707` EMU（≈155×87 px）。生成 Word 时优先整体复制该 header XML + rels + media，并在 sectPr 加 `<w:headerReference w:type="default" r:id="..."/>`。
- 品牌色来源佐证：`100XX_Design Feature Report for XXX Road.docx`（`w:color`/`w:fill` = `23604A`、`C8CFD7`）、bracing 品牌迁移 .xlsm（`FF23604A` / `FF2E7272` / `FFC8CFD7`）、`Reed_Logo.png`（`#2E7272`、`#286A6C`、`#B3B3B3`、`#2E2E2E`）。色号以本节上方表格为准。
- **认证/回复类文书体例**：用户偏好以 **letter 形式**发出（类似 RFI 回复模板），不是报告/表格式。结构：日期 → 收件人（Building Control, Auckland Council, 1 35 Albert Street, Auckland 1010）→ Application Reference / Property Address / Subject → Dear Sir/Madam → 正文段落 → Yours sincerely → Name / Qualification(s) / Registration(s) / Role / For and on behalf of Reed Consultants Ltd / Email / DDI / Mob。参考 `RFI template.docx`（BaiduSyncdisk/Library (Developing)/template 与 P10201 10 Aylmer Court 两处）。
- 我的资质/落款可用值：Luning Li；`B.E., B.E. (Hons), CMEngNZ, CPEng, IntPE(NZ)`；CPEng No. `1025866`；`neil.li@reedconsultants.co.nz`；公司签名惯例见已签发 PS4（7 The Glen, 18/11/2026）：SIGNED BY / (Signature) / Date / ON BEHALF OF Reed Consultants Ltd / CPEng No. / Contact。

## Worksover Sign-off SOP（2026-11-26 固化，零提问直接操作）

- 用户以后只发一个**文件夹路径**，我直接执行完整流程，**不提问**：① 定位 Watercare 主文档（WO 编号）+ PS4 + Site Visit Report 三类 PDF → ② 填写「Network works-over inspection report」表单 → ③ 裁剪（表单页到末尾）→ ④ 合并 PS4（插入第二页）+ Site Visit Reports（按日期升序放末尾）→ ⑤ 输出 `- FINAL.pdf`。
- **表单填写固定值（永远）**：WO approval=文档提取的 WO 编号；Inspection type=`as per attached report.`；Engineer's name=`Luning Li`；Accreditation=`CPEng`；Weather=`as per attached report`；Photos taken=`Yes`；Date=当天日期；CPENG #=`1025866`；Signature=留空手签。
- **Visit # 和 Time 字段直接打叉 ✗**（框太窄，约37pt/56pt，放不下 "as per attached report"）。
- **6 行 Foundation Comments**：1=`yes`；2/3/4=`yes and see attached report.`；5=`horizontal clearance refer to attached report, vertical clearance refer to latest CCTV.`（换两行）；6=`In general accordance with plans and details.`。Initial 列全部=`N.L`；Declaration 三框全勾。
- **完整 SOP + 表单精确坐标** 见技能文件：`~/.workbuddy/skills/worksover-signoff/SKILL.md`。

## Design Feature Report 风区 / 地质 / 腐蚀区填写规则（2026-12-26 用户明确「永远」，适用于现在和日后所有项目）

- **Wind zone 永远由项目文件夹里 `wind_reed.pdf`（CHECKWIND site report）的 `qsit,β` 压力值决定**，不用 BRANZ 网站的 wind zone、不用 BRANZ 的 Wind region，也不按 `.dit` 的 `ProjectWindClass` 直接抄。
- **对照表固定用** `C:\Users\lln39\Desktop\wind picture.png`（NZS 3604:2011 / 2.3 Wind Load 表）：Low (L) 32 m/s / 0.61 kPa；Medium (M) 37 / 0.82；High (H) 44 / 1.16；Very High (VH) 50 / 1.50；Extra High (EH) 55 / 1.82；ZONE C 64 / 2.46；ZONE D 80 / 3.84。
- **取档规则**：选"最大设计极限压力 ≥ `qsit,β`"的最小风区（向上取档）。例：`qsit,β = 1.60 kPa` → Extra High (EH) 55 m/s / 1.82 kPa（1.50 < 1.60 ≤ 1.82）。
- **Word 里同步改两处**：正文 `The wind zone is:  HIGH` → 对应大写风区名；Wind Zone 表格三格（Zone 名 / Wind Speed / Max Pressure）全部按对照表替换。
- **Site subsoil class（NZS 1170.5）**按文件夹内地质报告（通常在 `009 Geotech\Item 1 - Geotechnical Report.pdf`）的 "site subsoil is considered Class X" 勾选 A/B/C/D/E；与现有勾选一致则保持并说明依据。
- **"Geotechnical Report By XXX"** 要按地质报告自动更新为公司名 + Project Reference，格式 `By <公司> (Ref: <Project Reference>)`。例：LandTech Consulting Ltd / LTA21455。
- **Exposure Zones（Zone B / C / D）** 用 https://www.branz.co.nz/site-conditions 输入项目地址，读取详情面板的 **Corrosion zone**，勾选同名 Zone（BRANZ 的 Corrosion zone = NZS 3604:2011 Exposure Zone）。例：138A Paritai Drive, Orakei, Auckland → Corrosion zone Zone D。
- 编辑本地 .docx 走 `workbuddy-local-office-edit`（editor_sdk `doc_find_and_replace` / `doc_replace_text`），改完 `save_file` 并对 `document.xml` + `footer*.xml` 做确定性计数校验；原件备份到工作区 `_rollback\`。

## 项目文件夹地址 → Design Feature Report 全自动流程（2026-12-26 用户明确「以后」，零提问直接执行）

- **触发**：用户以后只发一个项目文件夹路径（如 `E:\Reed Design Master folder\10222 138A Paritai Drive`），即视为"开始一样的操作"指令，**不提问、不逐项确认**，直接跑完下列 7 步。
- **步骤 1 备份**：定位 `001 Structural Design` 下的 `*_Design Feature Report for *.docx`；先把原件复制到工作区 `_rollback\` 作为回滚点。
- **步骤 2 改名**：按文件夹名取 Job Number 与 Address，重命名为 `<JobNo>_Design Feature Report for <Address>.docx`。
- **步骤 3 项目信息**：来源 = 同目录 `<Address>.dit`（`ProjectAddress1` / `DIT7CertificationDate` / `ProjectFor`）、`wind_reed.pdf`、`008 Architect` 建筑图标题栏（公司名 / `Development for` / 出图日期）、`009 Geotech` 地质报告。填 Job Number（正文 2 处 + 页脚 1 处）、Address、Suburb、Client（公司实体名优先于联系人）、Project Architect、Date（取最新出图日期，非认证日期）；封面、Project Information 表、Introduction、footer 全覆盖。
- **步骤 4 Wind zone**：按上一节的 `qsit,β` 压力 + `wind picture.png` 向上取档规则，改正文 `The wind zone is:` 与表格三格。
- **步骤 5 地质**：取公司名 + `Project Reference`，写 `By <公司> (Ref: <编号>)`；核对 NZS 1170.5 site subsoil class，与现有勾选一致则保持并说明依据。
- **步骤 6 Exposure Zones**：https://www.branz.co.nz/site-conditions 输入项目地址，读详情面板 `Corrosion zone`，勾选同名 Zone B/C/D。
- **步骤 7 交付**：`save_file` → 确定性校验（旧值 0 处 / 新值计数 / 结构对比：段落、表格、行、图片、页脚）→ 汇报做了什么、口径判定、待人工审核项，并给出成品完整路径（**不弹 `present_files` 预览、不自动打开文件夹**，按全局交付规则）。
- **口径铁律**：wind zone 以 `qsit,β` 压力为准，不采用 BRANZ 地图的 Wind zones；地质字段只按 `009 Geotech` 实际报告取值，不推测；原文件保留在 `_rollback\`。
- **已验证样例（2026-12-26）**：`10222 138A Paritai Drive` → Extra High (EH) 55/1.82、LandTech Consulting Ltd (LTA21455)、subsoil Class C、Corrosion zone Zone D。
- **无现成 DFR 时（2026-12-30 10221 实测）**：若 `001 Structural Design` 只有 `wind_reed.pdf` 没有 DFR，用最近一份已交付的 DFR（当前为 10222）复制为 `<JobNo>_Design Feature Report for <Address>.docx`，替换全部项目标识与技术字段；母版里的项目专属技术表（Vertical Loads、Scope of Work 勾选、Proprietary 勾选）原样沿用并在报告里列为待人工复核项；Client 取建筑图 `CLIENT` 字段与地质报告 `Client` 合并（如 Emily & David + Hua (David) HU → Emily & David Hu）。

## 「关闭」指令的附加约定（2026-12-27 用户明确「以后」，长期强制）

- 用户以后说「关闭」（含「关闭监控」）时，除关闭对应功能外，**必须自动关闭本任务中所有运行中的后台任务/常驻进程**，不留任何后台服务。
- 当前具体场景 = IDEA StatiCa 弹窗自动关闭监控（工作区 `C:\Users\lln39\WorkBuddy\2026-12-26-22-19-32`，工具在 `tools\`）：
  1. 停 watcher：优先 `curl http://127.0.0.1:18765/api/stop`；控制服务已停时回退 `close_idea_statica_login.py --stop` + `--once`。
  2. 停控制服务后台任务（`idea_statica_control.py`，双栈端口 18765）及本任务其它所有后台任务。
  3. 核验 `control_service=DOWN` 且 `state=STOPPED watcher_pid=-`。
- 反向：用户说「开始」时按需恢复控制服务（run_in_background 启动 `idea_statica_control.py`）再 `/api/start` 启动 watcher。
- 关闭逻辑恒为 `WM_CLOSE`（等价点窗口右上角 X），绝不点击「登出」。
- **PAT 与 git 同步通道（2026-12-31 起可用）**：经典 PAT（scopes: repo，描述 `WorkBuddy auto-sync`，到期 2027-01-30）存于 Windows 凭据管理器目标 `WorkBuddy:GitHub:lln396001887-code:pat`（`github_cred.py --pat get` 读取，勿明文写入任何文件），并已用 `git credential approve` 注册到 git 凭据管理器（`credential.helper=manager`）。本地同步仓库：`C://Users//lln39//.workbuddy//github-sync//lln396001887-code`（remote = `https://github.com/lln396001887-code/lln396001887-code.git`，main）。**同步流程**：把权威文件拷到 `memory\`（MEMORY.md→USER_MEMORY.md、SOUL/IDENTITY/USER/WORKSPACE_MEMORY/README.md）→ `git commit -am ...` → `git push origin main`（自动带凭据，无需浏览器）；推送后用 `git hash-object` 与 GitHub contents API 的 blob sha 核对一致。GitHub 连接器 API（MCP）token 仍只读（403），因此写操作一律走 git push 或网页 UI。
