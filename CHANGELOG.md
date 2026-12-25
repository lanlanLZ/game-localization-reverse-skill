# 更新记录

## 2026-12-23

- 新增 `references/debugging.md`（复现取证、找对照、单假设验证、最小修复与收尾），并在 `SKILL.md` 症状分流与第五步接入；`record.md` 增加“修改后 SHA-256”“未验证 / 残余风险”字段与说明。
- 统一“保护与风险确认”口径：代理 DLL、内存注入、API 钩子、加载时/绘制时替换、运行时翻译适配器即使未发现保护，也要先说明并取得用户本次明确同意；`engine-quickref.md` 新增第 6 节“独立使用时的最小验证与隔离基线”。
- `references/tools.md`、`references/scenarios.md`：将 `pefile` 明确限定为只读解析/导出，资源编辑改用 Resource Hacker 或 Win32 资源 API；补齐保护确认与程序层改动同意的边界。
- README 安装表补齐 Gemini CLI 的技能子目录名；`git pull` 说明限定为“独立克隆 + 符号链接/目录联接”的安装方式，复制安装改用“让 AI 更新”。
- 缺工具时先停下：只列当前卡点需要的 1–3 个工具，写清用途、官方下载/安装方式和确认方法，等用户确认装好后再继续。
- `references/tools.md`：为 31 个既有工具补上下载/安装与确认方式；新增 7 个引擎专用工具（AssetStudio、UnrealPak、repak、FModel、unrpa、rpatool、UndertaleModTool）和 JDK、.NET Desktop Runtime、ffprobe 的前置提示。
- README 增加「缺工具时」和「更新」说明；技能内注明不自动更新。

## 2026-12-20

- 首次发布：`game-localization-reverse` 技能与汉化主技能配合使用的安装、内容和安全说明。
