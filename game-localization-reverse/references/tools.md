# 逆向工具表（EXE 层）

本表只列程序层汉化常用的只读或轻量编辑工具；具体流程与已实测配置按所用汉化技能，不在这里重复。**工具本体不随汉化发布包分发**，发布说明给出名称、版本与官方链接即可。许可证以各自 LICENSE 或官网为准。

## 缺工具时怎么跟用户说

先盘点项目或同类项目的工具目录、系统 PATH 和同类项目已有的工具。有现成的就直接用，不要重复安装，也不要把整张表一次列给用户。确实缺工具时先停下：

1. 告诉用户缺哪个，只列当前卡点真正需要的 1–3 个工具，并写清用途。
2. 给官方下载页或包管理命令。GitHub 上的工具尽量给 Releases 页，不要只给仓库首页；不用网盘、转载站或“破解版”。
3. 写清装好后怎么确认（运行什么命令、看到什么结果）。
4. 等用户回复“装好了”后再继续。用户明确要求代装时才尝试代装；网络、权限或解压失败就停下来告诉用户，不要反复折腾。
5. 用户不方便安装时，先做不需要该工具的检查；没有替代路线就说明卡在哪里，不要硬改或假装完成。
6. 用户装好后按文末「登记」补来源、版本、许可证与 SHA-256。

可以直接用的话术：

> 我这边卡在「<要做的事>」，需要 <工具>（用途：<一句话>）。当前机器上没找到它，请你下载或安装：
> - 官方下载：<官方页面、Releases 或包管理器命令>
> - 安装后确认：<运行什么命令，看到什么结果>
>
> 装好后告诉我，我再继续。如果不想装或装不上，我们可以<退路：只做静态检查、换方案或先停>。

**前置项按需提示**：Ghidra 要先装 JDK；GARbro、dnSpyEx、ILSpy、UABEA 等 .NET 工具若提示缺运行时，再给微软官方的 .NET Desktop Runtime 下载页。只给当前缺的，不要一次堆一长串。需要管理员权限或修改系统目录的安装，先征得用户同意；能便携解压就尽量便携解压到项目工具目录。

## 选型顺序

1. 识别：DIE 加字符串提取，判断是 Win32 资源、.NET、native 还是加壳。
2. 选编辑器：Win32 资源用 Resource Hacker 编辑，pefile 只做只读解析与核对；.NET 用 dnSpyEx 或 ILSpy；native 大程序用 Ghidra；动态确认用 x64dbg（先确认没有保护或反调试，按 SKILL.md 的“保护与风险确认”）；加载路径用 Process Monitor 或 Process Explorer。
3. 安装器与压缩包用 7-Zip、innoextract；Electron 用 @electron/asar；DOS 老程序用 DOSBox。
4. 编码、字库与文本排查用 fontTools、FontForge；图字与影片用 Tesseract、GIMP、ffmpeg；运行期文本定位用 Textractor（只读）；已确认需要加载层时再用 BepInEx、XUnity.AutoTranslator（先过保护确认门）。
5. 其他引擎与封装，先用工具表末尾的成熟解包器只读盘点。能回到数据层就交回所用汉化技能，不要为了汉化去绕加密或 DRM。

## 系统自带（无需另装）

| 用途 | 命令 / 用法 |
|---|---|
| 文件哈希 | `Get-FileHash <file> -Algorithm SHA256` |
| 数字签名 | `Get-AuthenticodeSignature <file>`（看 `Status` 与 `SignerCertificate`） |
| 文件版本 | `(Get-Item <file>).VersionInfo`（FileVersion / ProductVersion / CompanyName） |
| PE 头（装了 VS Build Tools 时） | `dumpbin /headers <file>` |

## 工具

| 工具 | 用途 | 下载 / 安装与确认 | 许可提示 |
|---|---|---|---|
| Detect It Easy (DIE) | 文件类型、.NET、编译器与保护壳识别，支持批量 | https://github.com/horsicq/Detect-It-Easy/releases ；下载 Release 解压；打开 GUI 或运行 `diec --help` 能确认 | 开源，见仓库 LICENSE |
| PE-bear | PE 头、区段、导入表与资源查看 | https://github.com/hasherezade/pe-bear/releases ；下载 Release 解压；打开一个 PE 文件确认 | 开源，见仓库 LICENSE |
| strings（Sysinternals） | 提取 ASCII / UTF-16LE 等字符串 | https://learn.microsoft.com/sysinternals/downloads/strings ；下载 Sysinternals Suite 或单项 ZIP；解压后 `strings64.exe -h` | Microsoft 许可 |
| HxD | 十六进制查看与编辑 | https://mh-nexus.de/en/hxd/ ；进官网 Downloads 下载安装版或便携版；能打开文件确认 | 免费软件，条款见官网 |
| Process Monitor | 看进程实际读取/查询了哪些文件 | https://learn.microsoft.com/sysinternals/downloads/procmon ；下载 ZIP 解压；运行 `Procmon64.exe` | Microsoft 许可 |
| Process Explorer | 查进程加载的 DLL、命令行与子进程 | https://learn.microsoft.com/sysinternals/downloads/process-explorer ；下载 ZIP 解压；运行 `procexp64.exe` | Microsoft 许可 |
| 7-Zip | 解压缩包与部分自解压安装包 | https://www.7-zip.org/download.html ；下载 Windows 安装包或便携版；`7z`（或开始菜单）可用 | LGPL（含 unRAR 限制） |
| innoextract | 解 Inno Setup 安装包 | https://github.com/dscharrer/innoextract/releases ；下载 Windows ZIP 解压；`innoextract --version` | 见仓库 LICENSE |
| Resource Hacker | 查看/替换 Win32 字符串、对话框、菜单、图标、字体资源 | https://www.angusj.com/resourcehacker/ ；官网 Download 下载 ZIP；打开 exe 确认 | 免费软件，再分发条款见官网 |
| pefile（Python） | 只读解析 PE 头、区段、导入/导出表与资源结构，枚举字符串表和资源清单供统计核对；不用于写回或重建资源 | 先装 Python；`python -m pip install pefile`；`python -c "import pefile"` 能导入即确认 | MIT |
| dnSpyEx | .NET 程序集反编译、资源与元数据查看/编辑、调试 | https://github.com/dnSpyEx/dnSpy/releases ；下载 Release 解压；启动后能打开 .NET 程序集；缺 .NET 运行时按提示补 | 见仓库 LICENSE |
| ILSpy | .NET 反编译与资源查看 | https://github.com/icsharpcode/ILSpy/releases ；下载 Windows 安装版或 ZIP；启动确认 | MIT |
| Ghidra | native 反汇编/反编译 | https://github.com/NationalSecurityAgency/ghidra/releases ；下载 ZIP；先装 JDK，`ghidraRun.bat` 能启动 | Apache-2.0 |
| x64dbg | Windows 用户态调试 | https://github.com/x64dbg/x64dbg/releases ；下载对应架构 ZIP 解压；`x64dbg.exe` 能启动 | GPL-3.0 |
| @electron/asar | Electron asar 解包与重打包 | 先装 Node.js；`npm install -g @electron/asar`；`asar --version` | MIT |
| DOSBox | 运行 DOS 老程序 | https://www.dosbox.com/download.php?main=1 ；下载 Windows 安装包；启动 DOSBox 确认 | GPL |
| Python（Windows） | 运行 pefile 等脚本、做编码/字符串处理 | https://www.python.org/downloads/windows/ ；下载 3.x 安装包，安装时勾选 Add python.exe to PATH；`python --version` | PSF 许可 |
| Node.js | 运行 @electron/asar 等工具 | https://nodejs.org/en/download ；下载 LTS 安装包；`node --version` 与 `npm --version` | MIT |

## 补充：编码、字库、媒体、运行期与其它封装（按需）

| 工具 | 用途 | 下载 / 安装与确认 | 许可提示 |
|---|---|---|---|
| fontTools（Python） | 查 cmap/覆盖、字体子集化、表结构检查 | `python -m pip install fonttools`；`python -c "import fontTools"` 能导入即确认 | MIT |
| FontForge | 字体编辑/转换、字形检查 | https://fontforge.org/en-US/downloads/ ；下载 Windows 版本；启动确认 | 见仓库 LICENSE |
| Tesseract OCR | 图中文字识别（只作草稿） | 官方仓库给源码与构建说明：https://github.com/tesseract-ocr/tesseract ；Windows 常用安装包来自 UB Mannheim 的第三方构建（https://github.com/UB-Mannheim/tesseract/wiki），装前告诉用户它不是官方安装包；`tesseract --version` | 见仓库 LICENSE |
| GIMP | 重绘图、图集与 UI 贴图 | https://www.gimp.org/downloads/ ；下载 Windows 安装包；启动确认 | GPL |
| ffmpeg | 视频/音频信息、解码、转码、字幕处理 | https://ffmpeg.org/download.html ；Windows 下载官方页列出的构建（第三方）；解压后 `ffmpeg -version`、`ffprobe -version` | 按构建的 LGPL/GPL |
| GARbro | 视觉小说/常见 galgame 封包查看与提取 | https://github.com/morkt/GARbro/releases ；下载 Release 解压；启动确认 | 见仓库 LICENSE |
| QuickBMS | 通用封包提取/回封（配格式脚本） | https://aluigi.altervista.org/quickbms.htm ；官网下载 ZIP 解压；按说明用脚本确认 | 见官网条款 |
| GDRE Tools | Godot `.pck` 解包/反编译 | https://github.com/GDRETools/gdsdecomp/releases ；下载 Windows 版解压；启动确认 | 见仓库 LICENSE |
| FFDec | SWF/GFX 反编译、字体替换 | https://github.com/jindrapetrik/jpexs-decompiler/releases ；下载 Windows 版；启动确认 | 见仓库 LICENSE |
| UABEA | Unity AssetBundle/资源编辑 | https://github.com/nesrak1/UABEA/releases ；下载 ZIP 解压；启动确认 | 见仓库 LICENSE |
| BepInEx | Unity 插件加载器（现成加载层优先） | https://github.com/BepInEx/BepInEx/releases ；按 Unity 版本/IL2CPP 选包；解压到游戏目录前先备份 | 见仓库 LICENSE |
| XUnity.AutoTranslator | Unity 运行时文本适配器（最后手段） | https://github.com/bbepis/XUnity.AutoTranslator/releases ；按 README 配合加载器安装；启动游戏看日志确认 | 见仓库 LICENSE |
| Textractor | 视觉小说运行时文本提取/定位（只读） | https://github.com/Artikash/Textractor/releases ；下载 ZIP 解压；启动确认 | 见仓库 LICENSE |

## 其它引擎专用工具（按需）

| 工具 | 用途 | 下载 / 安装与确认 | 许可提示 |
|---|---|---|---|
| AssetStudio（旧） | Unity 资源只读查看 | https://github.com/Perfare/AssetStudio/releases ；仓库已于 2023-01 归档，优先用 UABEA | 见仓库 LICENSE |
| UnrealPak | UE `.pak` 解包/封包 | 随 Unreal Engine 安装（常见路径 `Engine\Binaries\Win64\UnrealPak.exe`）：https://www.unrealengine.com/en-US/download ；没有 UE 时用 repak 或 FModel | UE 许可 |
| repak | UE `.pak` 解包/打包 | https://github.com/trumank/repak/releases ；下载 Windows 版；`repak --help` | 见仓库 LICENSE |
| FModel | UE 资源只读查看/导出 | https://github.com/4sval/FModel/releases ；下载安装包；启动后选择游戏目录；缺 .NET 运行时按提示补 | 见仓库 LICENSE |
| unrpa | Ren'Py `.rpa` 解包 | `python -m pip install unrpa`；`unrpa --help`；包信息见 https://pypi.org/project/unrpa/ | 见 PyPI/仓库 |
| rpatool | Ren'Py `.rpa` 解包/打包脚本 | https://github.com/Shizmob/rpatool ；按 README 下载 `rpatool` 脚本；`python rpatool --help` | 见仓库 LICENSE |
| UndertaleModTool | GameMaker `data.win` 查看/编辑 | https://github.com/UnderminersTeam/UndertaleModTool/releases ；下载 Windows 版；启动确认 | 见仓库 LICENSE |

## 前置与连带项

- JDK（Ghidra 用）：https://adoptium.net/temurin/releases/ ；版本看 Ghidra Release 说明；装好后 `java -version`。
- .NET Desktop Runtime（dnSpyEx、ILSpy、GARbro、UABEA、FModel 等提示缺失时）：https://dotnet.microsoft.com/download/dotnet 。
- ffprobe：随 ffmpeg 一起安装，`ffprobe -version` 确认，不单独下载。
- UnrealPak：随 Unreal Engine 安装；没有 UE 时优先用 repak/FModel。

## 上手要点

- **DIE**：拖入文件看类型、编译器与加壳识别结果；需要批量时用它的命令行版（参数以发布页为准）。
- **strings**：切换 ASCII 与 Unicode/UTF-16LE 输出（不同版本参数不同）；结果只是线索，最终以解码或资源查看为准。
- **Process Monitor**：过滤 `Process Name is <游戏 exe>`，看 `Path` 与 `Operation`（ReadFile / QueryOpen）确认实际读取的文件。
- **Process Explorer**：用 `Find > Find Handle or DLL`（Ctrl+F）查某文件/DLL 被哪个进程加载；同时看命令行与子进程。
- **Resource Hacker / pefile**：Resource Hacker 用于编辑 Win32 资源，pefile 只用于只读解析与核对；需要脚本编辑时用 Resource Hacker 命令行或 Win32 BeginUpdateResource/UpdateResource API，不用 pefile 写回。改资源前备份副本，改后重新打开核对；注意字符编码、语言块与长度限制。
- **dnSpyEx / ILSpy**：先只读查看，确认资源和字符串所在程序集后再决定是否编辑；只编辑副本。
- **Ghidra**：需要 JDK（版本要求见官方）；只用于定位字符串引用、数据来源与解码逻辑，不自行脱壳；发现保护模块先停下来问用户（默认不继续）。
- **x64dbg**：只用于确认数据来源或显示函数；遇到反调试或保护组件先停下来问用户（默认不继续）。
- **@electron/asar**：Node 环境下 `asar extract <app.asar> <out>` 解包；重打包前确认没有完整性校验。
- **7-Zip / innoextract**：只解到临时目录，不改安装器本体与原安装包。
- **fontTools / FontForge**：先只读核对 cmap/字形覆盖与度量，再决定换字体或补字模；字形表/图集与流式数据的约束见 `encoding-fonts.md`。
- **Tesseract / GIMP / ffmpeg**：OCR 与缩略图结果只作草稿，最终以游戏内原尺寸渲染为准；影片字幕先查有无字幕轨，改视频前确认引擎支持的编解码（`scenarios.md` 场景 9/10）。
- **GARbro / QuickBMS / GDRE Tools / FFDec / UABEA / AssetStudio / UnrealPak / repak / FModel / unrpa / rpatool / UndertaleModTool**：先只读解包、识别格式；脚本和工具从官方或项目页获取，并登记来源与哈希。加密资源、DRM 或完整性校验要先过保护确认门，不为了汉化去破解受保护内容。
- **BepInEx / XUnity.AutoTranslator / Textractor**：属于加载、注入或定位层，先确认游戏是否受反作弊、完整性校验或 DRM 保护；即使没有保护，采用 BepInEx、代理 DLL、注入或运行时翻译适配器前也要取得用户对本次程序层改动的明确同意，并按 SKILL.md 的确认门处理。Textractor 只用于定位文本，不作为发布用的注入方案；适配器只作最后手段（`runtime-hooks.md`）。
- 以上工具不随汉化发布包分发；发布只写名称、版本与官方链接，第三方运行时的再分发规则见所用汉化技能。

## 登记

- 只从官网、GitHub Releases 或可信包管理器获取，不用转载站或“破解版”。
- 首次引入记：名称、版本、来源 URL、许可证；写进项目工具清单（位置按所用汉化技能约定），更新后重记。
- 校验信息按获取方式登记：离线下载的归档包或可执行文件，优先记录发布方给出的 SHA-256 并在本地核对；用 `pip`/`npm` 等包管理器安装的，记录包名、精确版本、索引来源/安装命令及包管理器提供的完整性校验信息（如有），不要拿不能对应的本地安装包哈希冒充。
- 项目里不留安装包；发布包不带工具本体。GPL/LGPL 与闭源免费软件尤其只给链接。
