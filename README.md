# Game Localization Reverse Skill（游戏汉化逆向技能）

面向 **Windows PC 游戏汉化**的**程序层逆向支线**。它不是通用逆向、破解或安全工具包，只处理“正常文本/字库/资源流程解决不了”的那一小段：EXE/DLL 里的文本与资源、启动器/安装器、老游戏的编码/字库/换行、运行时文本、贴图/影片内文字，以及代理 DLL/加载链。

建议配合汉化主技能 **`game-localization-public`**（[newbility/Windows-PC-Game-Localization-Skill](https://github.com/newbility/Windows-PC-Game-Localization-Skill)）使用；先按主技能做内容盘点和常规处理，卡在程序层时再加载本技能。

## 什么时候用

- 内容盘点确认文本不在数据文件（`.pak` / `.assets` / `.rpyc` / `.dat` 等）里，需要从 EXE、DLL 或程序资源里找；
- 启动器、安装器、加载层需要判定；
- 替换文件后不生效、崩溃、回退原语言、出现校验提示，需要确认实际加载的是哪一份；
- 方块、乱码、截断、缺字、换行溢出，普通字体检查解释不了；
- 文本只在运行时拼接/生成，或文字在 UI 贴图、图集、过场影片里；
- 已有引擎速查未覆盖的封装需要先只读识别。

**普通汉化流程不要加载本技能。** 只是翻译文本表、换字库、排版、打包或发布时，继续用汉化主技能即可。

## 内容

```text
game-localization-reverse/
├─ SKILL.md                 入口：触发条件、保护确认门、五步最小闭环
└─ references/
   ├─ scenarios.md          十一类程序层场景：怎么认 → 怎么定位 → 怎么改 → 怎么验 → 何时停下来问
   ├─ tools.md              工具用途、官方入口、许可证提示
   ├─ patterns.md           PE / .NET / 引擎封装 / 编码识别与保护信号
   ├─ encoding-fonts.md     代码页、多字节被破坏处、字形码表/索引、CJK 换行机制
   ├─ runtime-hooks.md      代理 DLL、加载时/绘制时替换、运行时翻译适配器
   ├─ engine-quickref.md    常见引擎入口、TMP/位图字库、排版预检与加载层速查
   └─ record.md             逆向记录模板与示例
```

## 安装

把 `game-localization-reverse` 整个目录放到所用 Agent 的技能目录，目录名保持 `game-localization-reverse`（与 `SKILL.md` 里的 `name` 一致）。

**DeepSeek Harness（DSH）** 用户级技能：

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.dsh\skills\game-localization-reverse" `
  -Target "<本仓库路径>\game-localization-reverse"
```

也可以复制目录而不是建 Junction；项目级可放在项目的 `.dsh/skills/` 下（是否扫描以宿主版本为准）。

**Codex / Claude / Gemini 等读取 Agent Skills 的工具**：按它们各自的技能目录放，例如项目内 `.agents/skills/game-localization-reverse/` 或 `.claude/skills/game-localization-reverse/`。安装后重开或新开会话，确认技能列表里出现 `game-localization-reverse`。

## 安全边界

- **默认前提**：单机、离线、自己持有游戏本体。联机/在线服务相关部分即使由用户明确确认，也要额外说明封号与影响他人的风险。
- **保护信号先停再问**：检测到 DRM、正版/授权校验、反作弊、加壳/虚拟化、完整性/签名/防篡改校验等，默认不继续；必须先向用户说明证据、风险与继续需要做什么，由用户针对本项目明确确认，并写进记录。更细的规则见 `SKILL.md` 的“保护与风险确认”。
- 不写内核驱动、不改系统目录、不关闭安全软件；不下载或分发游戏本体、破解版、绕过工具；公开只放自有脚本、译表与说明。
- 本仓库**不包含**任何游戏资源、游戏本体、破解补丁或第三方工具二进制；`tools.md` 只写工具名称、官方入口与使用注意。工具许可证以各自项目为准。

## 参考与致谢

本技能是重新整理后的程序层操作手册，参考了下列公开项目的结构或经验，**未复制其代码或原文**；各项目的许可与版权见 [NOTICE.md](NOTICE.md)：

- [dhicoc/dsh-reverse-skill](https://github.com/dhicoc/dsh-reverse-skill)（MIT）——场景拆分与 DSH 技能结构参考；
- [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill)（MIT）——上游逆向技能；
- [higesho/jp-localization-skill](https://github.com/higesho/jp-localization-skill)（CC0-1.0）——老游戏编码、字库、注入与测试经验参考；
- [timeance/unity-text-locator](https://github.com/timeance/unity-text-locator)（AGPL-3.0）——Unity/TMP 字体替换与运行期文本适配经验参考；
- [newbility/Windows-PC-Game-Localization-Skill](https://github.com/newbility/Windows-PC-Game-Localization-Skill)——推荐配套的汉化主技能（仅作兼容与搭配，不包含其内容）。

## License

[MIT](LICENSE) © 2026 lanlanLZ
