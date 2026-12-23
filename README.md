<p align="center">
  <img src="docs/assets/logo-256.png" width="104" height="104" alt="游戏汉化逆向技能图标">
</p>

<h1 align="center">游戏汉化逆向技能</h1>

<p align="center">
  Windows PC 游戏汉化的程序层技能。主流程卡在 EXE、DLL、字库编码、运行时文本或加载链时，再用它定位和改动；验证与发布仍交回主技能。
</p>

<p align="center">
  <img alt="范围-程序层卡点" src="https://img.shields.io/badge/范围-程序层卡点-2E7FB0?style=for-the-badge&labelColor=26221C">
  <img alt="配套-game-localization-public" src="https://img.shields.io/badge/配套-game--localization--public-A9761C?style=for-the-badge&labelColor=26221C">
  <img alt="场景-11 类" src="https://img.shields.io/badge/场景-11_类-6B6457?style=for-the-badge&labelColor=26221C">
  <img alt="许可-MIT" src="https://img.shields.io/badge/许可-MIT-3F8F5E?style=for-the-badge&labelColor=26221C">
  <img alt="更新-2026.12.23" src="https://img.shields.io/badge/更新-2026.12.23-6B6457?style=for-the-badge&labelColor=26221C">
</p>

<p align="center">
  <img src="docs/assets/workflow.png" alt="使用路径：正常汉化 → 卡在程序层 → 加载本技能 → 交回主技能验证" width="100%">
</p>

> [!TIP]
> **普通汉化不需要加载这个技能。** 文本表、字体选型、翻译、排版预检、实机抽检和打包发布由主技能负责。能在数据层处理的，不必再进程序层。

> [!IMPORTANT]
> 它是汉化主技能的配套技能，不是通用的逆向、破解或安全工具包。仓库只放技能文档，不含游戏本体、游戏资源、破解补丁或第三方工具二进制。遇到 DRM、反作弊、加壳或完整性校验，先按技能里的“保护与风险确认”停下来询问用户；默认不继续。

## 🎯 加载场景

先用主技能做内容盘点。出现下面这些情况，通常说明卡在程序层，这时再加载本技能：

- 文本或字库不在数据文件里，只能从 EXE、DLL 或程序资源中找；
- 游戏由安装器或带更新的启动器拉起，需要判断实际加载链；
- 替换文件后不生效、崩溃、回退原语言，或出现校验提示；
- 老游戏或引擎出现方块、乱码、截断、缺字、换行溢出，常规字体检查解释不了；
- 文本只在运行时拼接或生成；
- 文字烘焙在 UI 贴图、图集或过场影片里；
- 遇到引擎速查之外的封装，需要先只读识别。

翻译、字体、常规排版、实机抽检与发布仍由主技能负责。

建议配合汉化主技能 [`game-localization-public`](https://github.com/newbility/Windows-PC-Game-Localization-Skill) 使用，完整流程和规则见那里。本技能只处理程序层的卡点，和主技能是上下游关系。

## 📦 安装

本技能遵循 [Agent Skills](https://agentskills.io/specification) 规范，内容只有 `SKILL.md` 和 Markdown 参考文件，不依赖 DSH 专用的工具或配置，因此在 Claude Code、Codex CLI、Gemini CLI 等支持该规范的客户端里都能用。建议同时安装汉化主技能 [`game-localization-public`](https://github.com/newbility/Windows-PC-Game-Localization-Skill)。

### 发给 AI 安装

复制下面这段话，发给当前使用的 AI：

```text
请帮我安装一个 Agent 技能：https://github.com/lanlanLZ/game-localization-reverse-skill
把仓库里的 game-localization-reverse/ 目录安装到你当前客户端（DSH / Claude Code / Codex CLI / Gemini CLI 等）的用户级技能目录。如果不确定该用哪个目录，先读仓库 README 的“安装”一节；安装后确认技能可以被发现，并告诉我安装到了哪里。
```

AI 通常会先判断自己所在的客户端，再把技能装到对应的用户级技能目录；如果它没有写入权限或网络受限，会向你说明原因。安装后如果技能列表里没有出现，重开会话。

各客户端的技能目录与调用方式：

| 客户端 | 用户级目录 | 项目级目录 | 确认/调用 |
| --- | --- | --- | --- |
| DSH | `~/.dsh/skills/game-localization-reverse/` | `.dsh/skills/game-localization-reverse/` | 技能列表可见；直接用文字描述程序层卡点 |
| Claude Code | `~/.claude/skills/game-localization-reverse/` | `.claude/skills/game-localization-reverse/` | `/skills`；`/game-localization-reverse` 或自动加载 |
| Codex CLI | `~/.agents/skills/game-localization-reverse/` | `.agents/skills/game-localization-reverse/` | 提示词中用 `$game-localization-reverse` 点名 |
| Gemini CLI | `~/.agents/skills/`（或 `~/.gemini/skills/`） | `.agents/skills/`（或 `.gemini/skills/`） | `/skills list` 确认，再在任务中点名 |

目录约定见各客户端文档：[Agent Skills 规范](https://agentskills.io/specification)、[Claude Code Skills](https://code.claude.com/docs/en/skills)、[Codex Skills](https://learn.chatgpt.com/docs/build-skills)、[Gemini CLI Skills](https://geminicli.com/docs/cli/skills/)。

实际使用时把卡点说清楚即可，例如：“数据表里找不到这段 UI 文本，用 game-localization-reverse 看一下这个 EXE。”没有程序层问题时，不必特意提到它。

## 🔄 更新

Agent Skills 没有自动更新：已经装到技能目录里的文件是本机的副本，不会自己变化。要拿到新内容，可以按下面任一种方式：

**让 AI 更新**：把下面这段话发给当前客户端里的 AI：

```text
请帮我把已安装的 game-localization-reverse 技能更新到最新版本：https://github.com/lanlanLZ/game-localization-reverse-skill
先看仓库的 README「更新」一节，比较本地和远端的差异；保留我的本地修改；确认后再更新，更新后确认技能能被发现。
```

**git 安装的**：如果技能目录里有 `.git`，在技能目录执行 `git pull --ff-only`。有冲突说明本地改过，先备份再处理。

更新只覆盖 `game-localization-reverse/` 目录，不动汉化主技能。每次更新的内容记在 [CHANGELOG.md](CHANGELOG.md)；当前内容日期：**2026-12-23**。

## 🗂️ 内容

```text
game-localization-reverse/
├─ SKILL.md                 入口：触发条件、保护确认门、五步最小闭环
└─ references/
   ├─ scenarios.md          11 类场景：怎么认、怎么定位、怎么改、怎么验、何时停下来问
   ├─ tools.md              工具用途、官方下载/安装与许可提示
   ├─ patterns.md           PE / .NET / 引擎封装 / 编码识别与保护信号
   ├─ encoding-fonts.md     代码页、多字节破坏点、字形码表与 CJK 换行
   ├─ runtime-hooks.md      代理 DLL、加载时/绘制时替换、运行时翻译适配器
   ├─ debugging.md          程序层故障排查：复现取证、找对照、单假设验证、最小修复
   ├─ engine-quickref.md    常见引擎入口、TMP/位图字库、排版预检与加载层速查
   └─ record.md             逆向记录模板与示例
```

仓库自身的文档在 `README.md`、`CHANGELOG.md` 与 `NOTICE.md`，插图在 `docs/assets/`。

## 🧰 缺工具时

本技能只带文档，不带第三方工具二进制。发现当前卡点缺工具时，会先停下来，只列当前需要的 1–3 个工具：工具名、用途、官方下载页或安装命令，以及装好后怎么确认；等你确认装好后再继续。

工具入口集中在 [tools.md](game-localization-reverse/references/tools.md)。不会让你一次装完整张表，也不会从网盘、转载站找安装包。你不想装或装不上时，会先退回不需要该工具的静态检查，或者明确说明卡在哪里。

## 🛡️ 安全边界

- **默认前提**：单机、离线、自己持有游戏本体。联机或涉及在线服务的部分，即使用户确认，也要额外说明封号和影响他人的风险。
- **保护机制先停再问**：检测到 DRM、正版或授权校验、反作弊、加壳/虚拟化、完整性/签名/防篡改校验时，默认不继续。先说明证据、风险和继续需要做什么，得到针对本项目的明确确认后再动，并写进记录。细则见 [SKILL.md](game-localization-reverse/SKILL.md) 的“保护与风险确认”。
- 不写内核驱动，不改系统目录，不关闭安全软件。不下载或分发游戏本体、破解版、绕过工具；公开内容只放自有脚本、译表和说明。
- 仓库不含游戏资源、游戏本体、破解补丁或第三方工具二进制。[tools.md](game-localization-reverse/references/tools.md) 只列工具名称、官方下载/安装入口和使用注意，工具许可证以各自项目为准。

## 📚 参考与致谢

本技能在下列公开项目的结构和经验基础上重新整理，没有复制代码或原文。各项目的许可与版权见 [NOTICE.md](NOTICE.md)。

- [dhicoc/dsh-reverse-skill](https://github.com/dhicoc/dsh-reverse-skill)（MIT）：场景拆分与 DSH 技能结构；
- [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill)（MIT）：上游逆向技能；
- [higesho/jp-localization-skill](https://github.com/higesho/jp-localization-skill)（CC0-1.0）：老游戏编码、字库、注入与测试经验；
- [timeance/unity-text-locator](https://github.com/timeance/unity-text-locator)（AGPL-3.0）：Unity/TMP 字体替换与运行期文本适配经验；
- [newbility/Windows-PC-Game-Localization-Skill](https://github.com/newbility/Windows-PC-Game-Localization-Skill)：推荐搭配的汉化主技能，仅作兼容说明，不包含其内容。

## ⚖️ License

[MIT](LICENSE) © 2026 lanlanLZ

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
