<p align="center">
  <img src="docs/assets/logo-256.png" width="104" height="104" alt="游戏汉化逆向技能图标">
</p>

<h1 align="center">游戏汉化逆向技能</h1>

<p align="center">
  配合汉化主技能使用的程序层技能。主流程卡在 EXE、DLL、字库编码、运行时文本或加载链时，用它定位和做最小的改动；验证和发布仍按主技能的流程走。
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
> **普通汉化不用加载这个技能。** 文本表、字体选型、翻译、排版预检、实机抽检和打包发布都按主技能来。数据层能解决的问题，不用进程序层。

> [!IMPORTANT]
> 它是汉化主技能的配套技能，不是通用的逆向、破解或安全工具包。仓库只有技能文档，不含游戏本体、游戏资源、破解补丁或第三方工具安装包。碰到 DRM、反作弊、加壳或完整性校验，先按技能里的“保护与风险确认”停下来问清楚，默认不继续。

## 🎯 加载场景

先用主技能盘点内容。下面这些情况通常说明卡在程序层，这时再加载本技能：

- 文本或字库不在数据文件里，只能从 EXE、DLL 或程序资源中找；
- 游戏由安装器或带更新的启动器拉起，需要判断实际加载链；
- 替换文件后不生效、崩溃、回退原语言，或出现校验提示；
- 老游戏或引擎出现方块、乱码、截断、缺字、换行溢出，常规字体检查解释不了；
- 文本只在运行时拼接或生成；
- 文字烘焙在 UI 贴图、图集或过场影片里；
- 遇到引擎速查之外的封装，需要先只读识别。

翻译、字体、常规排版、实机抽检和发布仍按主技能执行。

建议配合汉化主技能 [`game-localization-public`](https://github.com/newbility/Windows-PC-Game-Localization-Skill) 使用，完整流程和规则参见那边。这个技能只接手程序层的卡点，其余按主技能的流程走。

## 📦 安装

本技能按 [Agent Skills](https://agentskills.io/specification) 规范编写，内容只有 `SKILL.md` 和几份 Markdown 参考文件，不依赖 DSH 专用的工具或配置，Claude Code、Codex CLI、Gemini CLI 等支持该规范的客户端都能用。最好一起装汉化主技能 [`game-localization-public`](https://github.com/newbility/Windows-PC-Game-Localization-Skill)。

### 发给 AI 安装

复制下面这段话，发给当前使用的 AI：

```text
请帮我安装一个 Agent 技能：https://github.com/lanlanLZ/game-localization-reverse-skill
把仓库里的 game-localization-reverse/ 目录安装到你当前客户端（DSH / Claude Code / Codex CLI / Gemini CLI 等）的用户级技能目录。如果不确定该用哪个目录，先读仓库 README 的“安装”一节；安装后确认技能可以被发现，并告诉我安装到了哪里。
```

它一般会先判断自己在哪个客户端，再装到对应的用户级技能目录；没有写入权限或网络受限时，也会说明原因。装好后技能列表里没有出现的话，重开会话再看。

各客户端的技能目录与调用方式：

| 客户端 | 用户级目录 | 项目级目录 | 确认/调用 |
| --- | --- | --- | --- |
| DSH | `~/.dsh/skills/game-localization-reverse/` | `.dsh/skills/game-localization-reverse/` | 技能列表可见；直接用文字描述程序层卡点 |
| Claude Code | `~/.claude/skills/game-localization-reverse/` | `.claude/skills/game-localization-reverse/` | `/skills`；`/game-localization-reverse` 或自动加载 |
| Codex CLI | `~/.agents/skills/game-localization-reverse/` | `.agents/skills/game-localization-reverse/` | 提示词中用 `$game-localization-reverse` 点名 |
| Gemini CLI | `~/.agents/skills/game-localization-reverse/`（或 `~/.gemini/skills/game-localization-reverse/`） | `.agents/skills/game-localization-reverse/`（或 `.gemini/skills/game-localization-reverse/`） | `/skills list` 确认，再在任务中点名 |

目录约定见各客户端文档：[Agent Skills 规范](https://agentskills.io/specification)、[Claude Code Skills](https://code.claude.com/docs/en/skills)、[Codex Skills](https://learn.chatgpt.com/docs/build-skills)、[Gemini CLI Skills](https://geminicli.com/docs/cli/skills/)。

实际使用时把卡点说清楚即可，例如：“数据表里找不到这段 UI 文本，用 game-localization-reverse 看一下这个 EXE。”没有程序层问题时，不必特意提到它。

## 🔄 更新

Agent Skills 本身没有自动更新，装到技能目录里的文件只是本机的一份副本，不会跟着 GitHub 变化。想拿新内容，可以用下面两种办法：

**让 AI 更新**：把下面这段话发给当前客户端里的 AI：

```text
请帮我把已安装的 game-localization-reverse 技能更新到最新版本：https://github.com/lanlanLZ/game-localization-reverse-skill
先看仓库的 README「更新」一节，比较本地和远端的差异；保留我的本地修改；确认后再更新，更新后确认技能能被发现。
```

**git 安装的**：只有把仓库本身克隆下来、再用符号链接或目录联接把其中的 `game-localization-reverse/` 暴露到技能目录时，才在克隆目录执行 `git pull --ff-only`。如果是把 `game-localization-reverse/` 复制进技能目录（目录内没有 `.git`），不要在那里执行 git 命令；按上面的“让 AI 更新”重新拉取并更新技能目录。提示冲突说明本地改过，先备份再处理。

只更新 `game-localization-reverse/` 这个目录，不会碰汉化主技能。改动记在 [CHANGELOG.md](CHANGELOG.md)，本版内容日期是 **2026-12-23**。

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

更新记录见 [CHANGELOG.md](CHANGELOG.md)，致谢和许可见 [NOTICE.md](NOTICE.md)，插图放在 `docs/assets/`。

## 🧰 缺工具时

本技能只带文档，不带工具安装包。碰到当前卡点缺工具，它会先停下来，只给 1–3 个真正需要的工具，写清用途、官方下载页或安装命令，以及装好后怎么确认；你确认装好了，它再继续。

工具入口都在 [tools.md](game-localization-reverse/references/tools.md)。不会让你一次把整张表装完，也不会去网盘或转载站找安装包。你不想装、或者装不上，它会先退回不需要这个工具的静态检查；没有别的路时，就停在卡住的地方说明。

## 🛡️ 安全边界

- **默认前提**：单机、离线、自己持有游戏本体。联机或涉及在线服务的部分，就算你确认继续，也要额外说清封号和影响他人的风险。
- **保护机制先停再问**：检测到 DRM、正版或授权校验、反作弊、加壳/虚拟化、完整性/签名/防篡改校验时，默认不继续。先把证据、风险和继续要做什么讲清楚，你明确表示这个项目要继续后再动手，并把确认写进记录。细则见 [SKILL.md](game-localization-reverse/SKILL.md) 的“保护与风险确认”。
- 不写内核驱动，不改系统目录，不关闭安全软件。不下载或分发游戏本体、破解版、绕过工具；公开内容只放自有脚本、译表和说明。
- 仓库不含游戏资源、游戏本体、破解补丁或第三方工具二进制；[tools.md](game-localization-reverse/references/tools.md) 只写工具名称、官方下载或安装入口和使用提醒，许可证以各自项目为准。

## 📚 参考与致谢

本技能参考了下面这些公开项目的结构和经验，没有搬运代码或原文。各自的许可和版权见 [NOTICE.md](NOTICE.md)。

- [dhicoc/dsh-reverse-skill](https://github.com/dhicoc/dsh-reverse-skill)（MIT）：场景拆分与 DSH 技能结构；
- [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill)（MIT）：上游逆向技能；
- [higesho/jp-localization-skill](https://github.com/higesho/jp-localization-skill)（CC0-1.0）：老游戏编码、字库、注入与测试经验；
- [timeance/unity-text-locator](https://github.com/timeance/unity-text-locator)（AGPL-3.0）：Unity/TMP 字体替换与运行期文本适配经验；
- [newbility/Windows-PC-Game-Localization-Skill](https://github.com/newbility/Windows-PC-Game-Localization-Skill)：推荐搭配的汉化主技能，仅作兼容说明，不包含其内容。

## ⚖️ License

[MIT](LICENSE) © 2026 lanlanLZ

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
