<p align="center">
  <img src="docs/assets/logo-256.png" width="104" height="104" alt="游戏汉化逆向技能图标">
</p>

<h1 align="center">游戏汉化逆向技能</h1>

<p align="center">
  给 Windows PC 汉化准备的 Agent 技能。只在主流程卡在程序层时加载：认清文件与加载链，做最小改动，再交回主技能验证。
</p>

<p align="center">
  <img alt="范围-程序层卡点" src="https://img.shields.io/badge/范围-程序层卡点-2E7FB0?style=for-the-badge&labelColor=26221C">
  <img alt="配套-game-localization-public" src="https://img.shields.io/badge/配套-game--localization--public-A9761C?style=for-the-badge&labelColor=26221C">
  <img alt="场景-11 类" src="https://img.shields.io/badge/场景-11_类-6B6457?style=for-the-badge&labelColor=26221C">
  <img alt="许可-MIT" src="https://img.shields.io/badge/许可-MIT-3F8F5E?style=for-the-badge&labelColor=26221C">
</p>

<p align="center">
  <img src="docs/assets/workflow.png" alt="使用路径：正常汉化 → 卡在程序层 → 加载本技能 → 交回主技能验证" width="100%">
</p>

> [!TIP]
> **普通汉化不用加载这个技能。** 文本表、字体选型、翻译、排版预检、实机抽检与打包发布仍按主技能走。能留在数据层的，不要进入程序层。

> [!IMPORTANT]
> 它是汉化主技能的配套技能，不是通用的逆向、破解或安全工具包。仓库只放技能文档，不含游戏本体、游戏资源、破解补丁或第三方工具二进制。遇到 DRM、反作弊、加壳、完整性校验等保护机制时，按技能里的“保护与风险确认”先停下询问用户；默认不继续。

## 🎯 加载场景

先按主技能做内容盘点。下面这些情况通常说明卡在程序层，可以加载本技能：

- 文本或字库不在数据文件里，只能从 EXE、DLL 或程序资源中找；
- 游戏由安装器或带更新的启动器拉起，需要判断实际加载链；
- 替换文件后不生效、崩溃、回退原语言，或出现校验提示；
- 老游戏或引擎出现方块、乱码、截断、缺字、换行溢出，常规字体检查解释不了；
- 文本只在运行时拼接或生成；
- 文字烘焙在 UI 贴图、图集或过场影片里；
- 遇到引擎速查之外的封装，需要先只读识别。

翻译、字体、常规排版、实机抽检与发布仍归主技能。

建议搭配汉化主技能 [`game-localization-public`](https://github.com/newbility/Windows-PC-Game-Localization-Skill) 使用，那里有完整的流程与规则。本仓库的技能负责程序层这段，二者是上下游关系，不是互相替代。

## 📦 安装

本技能按 [Agent Skills](https://agentskills.io/specification) 规范组织，只有 `SKILL.md` 和 Markdown 参考文件，不依赖 DSH 专有的工具或配置，因此 Claude Code、Codex CLI、Gemini CLI 等支持 Agent Skills 的客户端都能用。推荐同时安装汉化主技能 [`game-localization-public`](https://github.com/newbility/Windows-PC-Game-Localization-Skill)。

### 直接让你的 AI 安装（推荐）

复制下面这段话，发给当前使用的 AI：

```text
请帮我安装一个 Agent 技能：https://github.com/lanlanLZ/game-localization-reverse-skill
把仓库里的 game-localization-reverse/ 目录安装到你当前客户端（DSH / Claude Code / Codex CLI / Gemini CLI 等）的用户级技能目录。如果不确定该用哪个目录，先读仓库 README 的“安装”一节；安装后确认技能可以被发现，并告诉我安装到了哪里。
```

AI 通常会自己判断所在客户端，下载仓库并把技能放进用户级技能目录；如果它没有写入权限或网络受限，会提示你改用下面的手动命令。安装后如果当前会话没有刷新，重开会话。

### 手动安装（PowerShell）

如果 AI 无法执行命令，或者你想自己装，就按客户端选择下面一段，整段复制到 **Windows PowerShell** 运行。命令会下载本仓库 `main` 分支的 ZIP，把 `game-localization-reverse/` 放进对应客户端的用户级技能目录；重跑即可更新。需要能访问 GitHub。

### DeepSeek Harness（DSH）

```powershell
$dst = "$env:USERPROFILE\.dsh\skills\game-localization-reverse"
$tmp = Join-Path $env:TEMP ("glr-" + [guid]::NewGuid())
New-Item -ItemType Directory -Force $tmp | Out-Null
Invoke-WebRequest "https://github.com/lanlanLZ/game-localization-reverse-skill/archive/refs/heads/main.zip" -OutFile "$tmp\repo.zip"
Expand-Archive "$tmp\repo.zip" -DestinationPath $tmp
$src = Get-ChildItem $tmp -Directory | Select-Object -First 1
New-Item -ItemType Directory -Force $dst | Out-Null
Copy-Item (Join-Path $src.FullName "game-localization-reverse\*") $dst -Recurse -Force
Remove-Item -Recurse -Force $tmp
```

装好后，在技能列表里确认出现 `game-localization-reverse`；如果当前会话没有刷新，重开会话。

### Claude Code

```powershell
$dst = "$env:USERPROFILE\.claude\skills\game-localization-reverse"
$tmp = Join-Path $env:TEMP ("glr-" + [guid]::NewGuid())
New-Item -ItemType Directory -Force $tmp | Out-Null
Invoke-WebRequest "https://github.com/lanlanLZ/game-localization-reverse-skill/archive/refs/heads/main.zip" -OutFile "$tmp\repo.zip"
Expand-Archive "$tmp\repo.zip" -DestinationPath $tmp
$src = Get-ChildItem $tmp -Directory | Select-Object -First 1
New-Item -ItemType Directory -Force $dst | Out-Null
Copy-Item (Join-Path $src.FullName "game-localization-reverse\*") $dst -Recurse -Force
Remove-Item -Recurse -Force $tmp
```

在会话中输入 `/skills` 可以确认它已出现；调用时写 `/game-localization-reverse`，或在描述匹配时自动加载。

### Codex CLI、Gemini CLI 与其他 Agent Skills 客户端

```powershell
$dst = "$env:USERPROFILE\.agents\skills\game-localization-reverse"
$tmp = Join-Path $env:TEMP ("glr-" + [guid]::NewGuid())
New-Item -ItemType Directory -Force $tmp | Out-Null
Invoke-WebRequest "https://github.com/lanlanLZ/game-localization-reverse-skill/archive/refs/heads/main.zip" -OutFile "$tmp\repo.zip"
Expand-Archive "$tmp\repo.zip" -DestinationPath $tmp
$src = Get-ChildItem $tmp -Directory | Select-Object -First 1
New-Item -ItemType Directory -Force $dst | Out-Null
Copy-Item (Join-Path $src.FullName "game-localization-reverse\*") $dst -Recurse -Force
Remove-Item -Recurse -Force $tmp
```

Codex CLI 的用户级目录是 `~/.agents/skills/`，在提示词里可以用 `$game-localization-reverse` 点名。Gemini CLI 同样识别 `~/.agents/skills/`，也可以用它自带的安装命令：

```powershell
gemini skills install https://github.com/lanlanLZ/game-localization-reverse-skill.git --path game-localization-reverse --consent
```

其他兼容 Agent Skills 的客户端，按该客户端的文档把 `game-localization-reverse/` 放进 skills 目录，保持 `.../skills/game-localization-reverse/SKILL.md` 的结构即可。

**项目级安装**：在项目根目录运行同样的命令，把第一行 `$dst` 换成下表的项目级路径即可，其余不变。

| 客户端 | 用户级目录 | 项目级目录 | 确认/调用 |
| --- | --- | --- | --- |
| DSH | `~/.dsh/skills/game-localization-reverse/` | `.dsh/skills/game-localization-reverse/` | 技能列表可见；直接用文字描述程序层卡点 |
| Claude Code | `~/.claude/skills/game-localization-reverse/` | `.claude/skills/game-localization-reverse/` | `/skills`；`/game-localization-reverse` 或自动加载 |
| Codex CLI | `~/.agents/skills/game-localization-reverse/` | `.agents/skills/game-localization-reverse/` | 提示词中用 `$game-localization-reverse` 点名 |
| Gemini CLI | `~/.agents/skills/`（或 `~/.gemini/skills/`） | `.agents/skills/`（或 `.gemini/skills/`） | `/skills list` 确认，再在任务中点名 |

目录约定见各客户端文档：[Agent Skills 规范](https://agentskills.io/specification)、[Claude Code Skills](https://code.claude.com/docs/en/skills)、[Codex Skills](https://learn.chatgpt.com/docs/build-skills)、[Gemini CLI Skills](https://geminicli.com/docs/cli/skills/)。

用的时候把卡点说清楚即可，例如：“数据表里找不到这段 UI 文本，用 game-localization-reverse 看一下这个 EXE。”没有程序层问题时，不必提到它。

## 🗂️ 内容

```text
game-localization-reverse/
├─ SKILL.md                 入口：触发条件、保护确认门、五步最小闭环
└─ references/
   ├─ scenarios.md          11 类场景：怎么认、怎么定位、怎么改、怎么验、何时停下来问
   ├─ tools.md              工具用途、官方入口与许可提示
   ├─ patterns.md           PE / .NET / 引擎封装 / 编码识别与保护信号
   ├─ encoding-fonts.md     代码页、多字节破坏点、字形码表与 CJK 换行
   ├─ runtime-hooks.md      代理 DLL、加载时/绘制时替换、运行时翻译适配器
   ├─ engine-quickref.md    常见引擎入口、TMP/位图字库、排版预检与加载层速查
   └─ record.md             逆向记录模板与示例
```

仓库自身的文档在 `README.md` 与 `NOTICE.md`，插图在 `docs/assets/`。

## 🛡️ 安全边界

- **默认前提**：单机、离线、自己持有游戏本体。联机或涉及在线服务的部分，即使用户确认，也要额外说明封号和影响他人的风险。
- **保护机制先停再问**：检测到 DRM、正版或授权校验、反作弊、加壳/虚拟化、完整性/签名/防篡改校验时，默认不继续。先说明证据、风险和继续需要做什么，得到针对本项目的明确确认后再动，并写进记录。细则见 [SKILL.md](game-localization-reverse/SKILL.md) 的“保护与风险确认”。
- 不写内核驱动，不改系统目录，不关闭安全软件。不下载或分发游戏本体、破解版、绕过工具；公开内容只放自有脚本、译表和说明。
- 仓库不含游戏资源、游戏本体、破解补丁或第三方工具二进制。[tools.md](game-localization-reverse/references/tools.md) 只列工具名称、官方入口和使用注意，工具许可证以各自项目为准。

## 📚 参考与致谢

本技能是重新整理过的程序层手册，参考了下列公开项目的结构和经验，没有复制其代码或原文。各项目的许可与版权见 [NOTICE.md](NOTICE.md)。

- [dhicoc/dsh-reverse-skill](https://github.com/dhicoc/dsh-reverse-skill)（MIT）：场景拆分与 DSH 技能结构；
- [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill)（MIT）：上游逆向技能；
- [higesho/jp-localization-skill](https://github.com/higesho/jp-localization-skill)（CC0-1.0）：老游戏编码、字库、注入与测试经验；
- [timeance/unity-text-locator](https://github.com/timeance/unity-text-locator)（AGPL-3.0）：Unity/TMP 字体替换与运行期文本适配经验；
- [newbility/Windows-PC-Game-Localization-Skill](https://github.com/newbility/Windows-PC-Game-Localization-Skill)：推荐搭配的汉化主技能，仅作兼容说明，不包含其内容。

## ⚖️ License

[MIT](LICENSE) © 2026 lanlanLZ
