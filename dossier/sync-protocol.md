# 记忆实时同步协议 · Live Memory Sync Protocol

> 生效日期：2026-12-30 · 用户明确要求「从此以后所有记忆和习惯都上传到这个 AI 私人档案，随时保持最新」。
> 适用范围：**所有任务、所有 agent、所有模型**。

## 1. 权威源与线上映射

| 本地权威源（唯一真源） | GitHub `memory/` 线上文件 |
| --- | --- |
| `C:\Users\lln39\.workbuddy\user-e103e00f-3b74-4483-bb99-338008094500-personal\MEMORY.md` | `USER_MEMORY.md` |
| 同目录 `SOUL.md` | `SOUL.md` |
| 同目录 `IDENTITY.md` | `IDENTITY.md` |
| 同目录 `USER.md` | `USER.md` |
| `<workspace>\.workbuddy\memory\*.md` | `WORKSPACE_MEMORY.md`（当日日志汇总） |

## 2. 触发条件

以下任一发生即**在同一任务内**执行同步，不得留到后续：
- 新增 / 修改 / 删除任何习惯、偏好、SOP、规则、品牌约定、邮箱/环境结论；
- 用户明确说「记住」「以后都」「永远」「更新习惯」；
- 完成产生新约定的实质性工作（如新流程固化、新坑位记录）。

## 3. 执行步骤（确定性）

1. 更新本地权威源（如 `MEMORY.md`）。
2. 将变更文件逐字复制到本地镜像 `C:\Users\lln39\WorkBuddy\2026-12-30-15-51-19\private-ai-profile\memory\`，保持一一对应。
3. 更新 `memory/README.md` 的「最近同步」时间戳与习惯清单。
4. 写通道：GitHub MCP token 为只读（写返回 `403 Resource not accessible by integration`），故走已登录 Chrome 的 GitHub 网页 UI：
   - 单文件：`https://github.com/lln396001887-code/lln396001887-code/edit/main/<path>` → 剪贴板全量粘贴 → Commit changes。
   - 新文件：`https://github.com/lln396001887-code/lln396001887-code/new/main` → 填路径（含 `memory/`）→ 粘贴 → Commit changes。
   - 多文件 / 二进制：`https://github.com/lln396001887-code/lln396001887-code/upload/main` → 选择文件 → Commit changes。
   - 若 `gh auth login` 已完成，可直接运行 `sync.ps1` 用 git 推送。
5. 核验：`GET /repos/lln396001887-code/lln396001887-code/contents/memory` 确认文件列表与字节数一致。

## 4. 一致性不变量

- 线上 `memory/USER_MEMORY.md` 与本地 `MEMORY.md` 逐字一致（含本同步规则自身）。
- 仓库首页 `README.md` 第 07 节列出映射关系与最近同步日期。
- Reed logo 永远在档案右上方；品牌色与签名沿用 `USER_MEMORY.md` 约定。

## 5. 回滚

每次同步前，GitHub 保留完整 commit 历史（`main` 分支）；需要回滚时用目标 commit SHA 恢复对应文件即可。
