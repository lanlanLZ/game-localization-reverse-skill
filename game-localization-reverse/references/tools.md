# 逆向工具表（EXE 层）

本表只是查询卡：只列程序层汉化常用的只读/最小编辑工具；具体使用流程与已实测配置按所用汉化技能，不在这里重复。安装以官网、GitHub Releases 为准，许可证以各自 LICENSE 或官网为准。**工具本体不随汉化发布包分发**，发布说明给名称与链接即可。

## 选型顺序

1. 先识别：DIE + 字符串提取 → 判断 Win32 资源、.NET、native 还是加壳。
2. 再选编辑器：Win32 资源 → Resource Hacker 或 pefile；.NET → dnSpyEx / ILSpy；native 大程序 → Ghidra；动态确认 → x64dbg（先确认没有保护/反调试，按 SKILL.md 的“保护与风险确认”）；加载路径 → Process Monitor / Process Explorer。
3. 安装器/压缩包 → 7-Zip、innoextract；Electron → @electron/asar；DOS 老程序 → DOSBox。
4. 编码/字库/文本排查 → fontTools、FontForge；图字/影片 → Tesseract、GIMP、ffmpeg；运行期文本定位 → Textractor（只读定位）；已确认需要加载层 → BepInEx、XUnity.AutoTranslator（先过保护确认门）。
5. 其它引擎/封装 → 先用工具表末尾的成熟解包器只读盘点；能回到数据层就交回所用汉化技能，不要为汉化去绕加密/DRM。

## 系统自带（无需另装）

| 用途 | 命令 / 用法 |
|---|---|
| 文件哈希 | `Get-FileHash <file> -Algorithm SHA256` |
| 数字签名 | `Get-AuthenticodeSignature <file>`（看 `Status` 与 `SignerCertificate`） |
| 文件版本 | `(Get-Item <file>).VersionInfo`（FileVersion / ProductVersion / CompanyName） |
| PE 头（装了 VS Build Tools 时） | `dumpbin /headers <file>` |

## 工具

| 工具 | 用途 | 官方入口 | 许可提示 |
|---|---|---|---|
| Detect It Easy (DIE) | 文件类型、.NET、编译器与保护壳识别，支持批量 | https://github.com/horsicq/Detect-It-Easy | 开源，见仓库 LICENSE |
| PE-bear | PE 头、区段、导入表与资源查看 | https://github.com/hasherezade/pe-bear | 开源，见仓库 LICENSE |
| strings（Sysinternals） | 提取 ASCII / UTF-16LE 等字符串 | https://learn.microsoft.com/sysinternals/downloads/strings | Microsoft 许可 |
| HxD | 十六进制查看与编辑 | https://mh-nexus.de/en/hxd/ | 免费软件，条款见官网 |
| Process Monitor | 看进程实际读取/查询了哪些文件 | https://learn.microsoft.com/sysinternals/downloads/procmon | Microsoft 许可 |
| Process Explorer | 查进程加载的 DLL、命令行与子进程 | https://learn.microsoft.com/sysinternals/downloads/process-explorer | Microsoft 许可 |
| 7-Zip | 解压缩包与部分自解压安装包 | https://www.7-zip.org/ | LGPL（含 unRAR 限制） |
| innoextract | 解 Inno Setup 安装包 | https://github.com/dscharrer/innoextract | 见仓库 LICENSE |
| Resource Hacker | 查看/替换 Win32 字符串、对话框、菜单、图标、字体资源 | https://www.angusj.com/resourcehacker/ | 免费软件，再分发条款见官网 |
| pefile（Python） | 脚本枚举/编辑 PE 资源与字符串表 | https://github.com/erocarrera/pefile | MIT |
| dnSpyEx | .NET 程序集反编译、资源与元数据查看/编辑、调试 | https://github.com/dnSpyEx/dnSpy | 见仓库 LICENSE |
| ILSpy | .NET 反编译与资源查看 | https://github.com/icsharpcode/ILSpy | MIT |
| Ghidra | native 反汇编/反编译 | https://github.com/NationalSecurityAgency/ghidra | Apache-2.0 |
| x64dbg | Windows 用户态调试 | https://github.com/x64dbg/x64dbg | GPL-3.0 |
| @electron/asar | Electron asar 解包与重打包 | https://github.com/electron/asar | MIT |
| DOSBox | 运行 DOS 老程序 | https://www.dosbox.com/ | GPL |
| Python（Windows） | 运行 pefile 等脚本、做编码/字符串处理 | https://www.python.org/downloads/windows/ | PSF 许可 |
| Node.js | 运行 @electron/asar 等工具 | https://nodejs.org/en/download | MIT |

## 补充：编码、字库、媒体、运行期与其它封装（按需）

| 工具 | 用途 | 官方入口 | 许可提示 |
|---|---|---|---|
| fontTools（Python） | 查 cmap/覆盖、字体子集化、表结构检查 | https://github.com/fonttools/fonttools | MIT |
| FontForge | 字体编辑/转换、字形检查 | https://github.com/fontforge/fontforge | 见仓库 LICENSE |
| Tesseract OCR | 图中文字识别（只作草稿） | https://github.com/tesseract-ocr/tesseract | 见仓库 LICENSE |
| GIMP | 重绘图、图集与 UI 贴图 | https://www.gimp.org/ | GPL |
| ffmpeg | 视频/音频信息、解码、转码、字幕处理 | https://ffmpeg.org/ | 按构建的 LGPL/GPL |
| GARbro | 视觉小说/常见 galgame 封包查看与提取 | https://github.com/morkt/GARbro | 见仓库 LICENSE |
| QuickBMS | 通用封包提取/回封（配格式脚本） | https://aluigi.altervista.org/quickbms.htm | 见官网条款 |
| GDRE Tools | Godot `.pck` 解包/反编译 | https://github.com/GDRETools/gdsdecomp | 见仓库 LICENSE |
| FFDec | SWF/GFX 反编译、字体替换 | https://github.com/jindrapetrik/jpexs-decompiler | 见仓库 LICENSE |
| UABEA | Unity AssetBundle/资源编辑 | https://github.com/nesrak1/UABEA | 见仓库 LICENSE |
| BepInEx | Unity 插件加载器（现成加载层优先） | https://github.com/BepInEx/BepInEx | 见仓库 LICENSE |
| XUnity.AutoTranslator | Unity 运行时文本适配器（最后手段） | https://github.com/bbepis/XUnity.AutoTranslator | 见仓库 LICENSE |
| Textractor | 视觉小说运行时文本提取/定位（只读） | https://github.com/Artikash/Textractor | 见仓库 LICENSE |

## 上手要点

- **DIE**：拖入文件看类型、编译器与加壳识别结果；需要批量时用它的命令行版（参数以发布页为准）。
- **strings**：切换 ASCII 与 Unicode/UTF-16LE 输出（不同版本参数不同）；结果只是线索，最终以解码或资源查看为准。
- **Process Monitor**：过滤 `Process Name is <游戏 exe>`，看 `Path` 与 `Operation`（ReadFile / QueryOpen）确认实际读取的文件。
- **Process Explorer**：用 `Find > Find Handle or DLL`（Ctrl+F）查某文件/DLL 被哪个进程加载；同时看命令行与子进程。
- **Resource Hacker / pefile**：改资源前备份副本，改后重新打开核对；注意字符编码、语言块与长度限制。
- **dnSpyEx / ILSpy**：先只读查看，确认资源和字符串所在程序集后再决定是否编辑；只编辑副本。
- **Ghidra**：需要 JDK（版本要求见官方）；只用于定位字符串引用、数据来源与解码逻辑，不自行脱壳；发现保护模块先停下来问用户（默认不继续）。
- **x64dbg**：只用于确认数据来源或显示函数；遇到反调试或保护组件先停下来问用户（默认不继续）。
- **@electron/asar**：Node 环境下 `asar extract <app.asar> <out>` 解包；重打包前确认没有完整性校验。
- **7-Zip / innoextract**：只解到临时目录，不改安装器本体与原安装包。
- **fontTools / FontForge**：先只读核对 cmap/字形覆盖与度量，再决定换字体或补字模；字形表/图集与流式数据的约束见 `encoding-fonts.md`。
- **Tesseract / GIMP / ffmpeg**：OCR 与缩略图结果只作草稿，最终以游戏内原尺寸渲染为准；影片字幕先查有无字幕轨，改视频前确认引擎支持的编解码（`scenarios.md` 场景 9/10）。
- **GARbro / QuickBMS / GDRE Tools / FFDec / UABEA**：先只读解包与识别格式，脚本/工具从官方或项目页获取并登记来源与哈希；加密资源、DRM 或完整性校验先过保护确认门，不为了汉化去破解受保护内容。
- **BepInEx / XUnity.AutoTranslator / Textractor**：属于加载/注入/定位层，先确认游戏是否受反作弊/完整性/DRM 保护，按 SKILL.md 的确认门处理；Textractor 只用于定位文本，不当作发布用的注入方案；适配器只作为最后手段（`runtime-hooks.md`）。
- 以上工具不随汉化发布包分发；发布只写名称、版本与官方链接，第三方运行时的再分发规则见所用汉化技能。

## 登记

- 来源只走官网或 GitHub Releases，不用转载站或“破解版”。
- 首次引入记：名称、版本、来源 URL、许可证、SHA-256；写进项目工具清单（位置按所用汉化技能约定），更新后重记。
- 项目里不留安装包；发布包不带工具本体。GPL/LGPL 与闭源免费软件尤其只给链接。
