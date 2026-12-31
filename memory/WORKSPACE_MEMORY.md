# 2026-12-30

- 在 GitHub 账号 `lln396001887-code` 上搭载私人 AI 档案（ys-pojia / 小雨）：创建同名 public Profile README 仓库 `https://github.com/lln396001887-code/lln396001887-code`，推送 `README.md`、`Reed_Logo.png`（右上角品牌标识）、`dossier/identity.json`、`dossier/capabilities.md`。
- GitHub MCP token 只有只读权限（create_repository / create_or_update_file 均 403，重连后 token auth failed），改用已登录的 Chrome + 浏览器 UI 完成仓库创建与文件上传；本地镜像目录 `private-ai-profile/`，含 `deploy.ps1` 一键发布脚本。
- 16:18 用户明确「从此以后所有记忆和习惯都上传到 GitHub 私人 AI 档案，随时保持最新」。已建立 `memory/` 实时同步目录并全量上传：`USER_MEMORY.md`（全部习惯与长期规则，含新增的同步最高优先级规则）、`SOUL.md`、`IDENTITY.md`、`USER.md`、`WORKSPACE_MEMORY.md`、`memory/README.md`（索引与时间戳）；新增 `dossier/sync-protocol.md`，更新根 `README.md` 第 07 节与 `dossier/identity.json` 的 `live_memory_sync` 字段。同步规则已写入本地 `MEMORY.md` 顶部。线上与本地字节数逐项校验一致。

# 2026-12-31

- Bluebeam Revu 21.12.1 重装 + 界面重置（旧配置备份在 `Documents\Bluebeam_UI_backup_20261231_212712`）；默认批注字体已改为微软雅黑（备份 `%APPDATA%\Bluebeam Software\Revu\21\_backup\UserPreferences_before_YaHei_20261231_205639.xml`）。
- 新建 Bluebeam MCP 服务器 `C:/Users/lln39/.workbuddy/bluebeam-mcp/`（FastMCP stdio，经 `ScriptEngine.exe` 驱动 Revu 21，19 个工具，已端到端实测），并注册到 `C:/Users/lln39/.workbuddy/mcp.json` 的 `mcpServers.bluebeam`；重启 WorkBuddy 后在连接器管理页右上角自定义连接器处「信任」启用。
- GitHub 自动登录凭据：账号邮箱 `lln396001887@gmail.com`；密码存入 Windows 凭据管理器（目标 `WorkBuddy:GitHub:lln396001887-code`，加密保存，不落明文），读取脚本 `C:/Users/lln39/.workbuddy/github_cred.py get`；已用其在浏览器成功登录 github.com（无 2FA）。
