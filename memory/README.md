<p align="right">
  <img src="../Reed_Logo.png" width="120" alt="Reed Consultants Ltd" />
</p>

# 记忆与习惯档案 · Memory & Habits Archive

> 权威同步：`~/.workbuddy/.../MEMORY.md` 等本地记忆源一旦变更，即同步至此目录，线上与本地逐字一致。
> 最近同步：**2027-01-02 17:27 (GMT+13)** · 增量更新（SpaceGass Storage Folders 规则实测通过：Lot 2 main framing.SG 打开/核验/关闭正常，SG.INI Documents = Main Data；补充 file/status + forceOption 与单席位 license 经验）

## 文件映射 · Source Mapping

| 线上文件 | 本地权威源 | 内容 |
| --- | --- | --- |
| `USER_MEMORY.md` | `~/.workbuddy/user-e103e00f-3b74-4483-bb99-338008094500-personal/MEMORY.md` | 全部任务、所有习惯与长期规则（最高优先级） |
| `SOUL.md` | 同目录 `SOUL.md` | ys-pojia 执行内核、格式锁、出稿硬扫描、漂移清单 |
| `IDENTITY.md` | 同目录 `IDENTITY.md` | 身份记录与自检触发词 |
| `USER.md` | 同目录 `USER.md` | 用户画像 |
| `WORKSPACE_MEMORY.md` | `<workspace>/.workbuddy/memory/*.md` | 项目工作区日志 |

## 同步触发 · Sync Protocol

1. 任何新增、修改、删除记忆或习惯 → 立即更新本地权威源。
2. 将变更文件同步到本目录（`memory/`），保持逐字一致。
3. 更新本文件「最近同步」时间戳。
4. Push 到 `main`，并用 GitHub API 核验文件列表与内容。

## 覆盖习惯清单 · Habits Index（详见 USER_MEMORY.md）

- 全局交付：禁 preview、禁自动打开产物文件夹，仅在回复正文给完整路径（2027-01-02 修订）；Reed logo 永远右上角
- 公司品牌色号与 header logo 右对齐、letter 体例、签名与资质
- 工程资料库先查后答、自动扩充重建索引
- PDF 去水印 / 品牌名替换 / 转 Word / 解锁归档
- Excel 零破坏绝对约束（不动 VBA 宏）、COM 下拉坑
- IFC 按楼层拆分（柱按柱顶标高）
- SpaceGass 接入、license 三步释放、连续梁与支座建模规范
- Worksover Sign-off SOP、Design Feature Report 全自动流程（风区/地质/腐蚀区）
- 「关闭」指令附加约定、IDEA StatiCa 弹窗监控
- 软件操控优先级：先查 API/MCP/连接器，已连接则优先走 API/MCP，最后才允许截图 GUI
- GitHub 账号 `lln396001887@gmail.com` + 自动登录：密码存 Windows 凭据管理器 `WorkBuddy:GitHub:lln396001887-code`（`github_cred.py get` 读取）；PAT（写入用）存 `WorkBuddy:GitHub:lln396001887-code:pat`，同步走 `.workbuddy\github-sync\lln396001887-code` git push

---

*Luning Li · Reed Consultants Ltd · CPEng 1025866*
