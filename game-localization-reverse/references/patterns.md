# 识别与保护信号（EXE 层）

先读 SKILL.md 的“保护与风险确认”。识别阶段只做只读检查；发现保护或校验信号时，停下询问用户，默认不继续。不要拿“只试一下”当例外，也不要自行脱壳或绕过。

## 1. 文件类型速判

- `MZ` 头之后有 `PE\0\0` → PE/Windows；只有 NE/LE 或 16 位 DOS → 老程序（场景 4）。
- 可执行体不是 PE（如 `.js`、`.asar`、`.pak`、`.rpyc`、`.assets`）→ 先回到所用汉化技能的引擎判定；本技能只在真正卡在程序/打包层时才介入。
- `.NET Framework` 传统程序集：PE 导入表有 `mscoree.dll`，或带 CLR 头/元数据（`BSJB`）；DIE 通常会标出，dnSpyEx 或 ILSpy 通常能直接展开。
- 现代自包含 `.NET` / apphost：exe 可能只是原生启动宿主。看同目录是否有 `*.runtimeconfig.json`、`*.deps.json`、`coreclr.dll`/`hostfxr.dll`，以及同名托管 `.dll`。单文件发布（single-file bundle）可能没有独立 DLL，不能只凭缺少 `mscoree.dll` 就判为非 .NET；先只读确认是否单文件、是否混淆/签名/受保护，再决定走程序集资源还是数据层。
- Electron：exe 同目录有 `resources/app.asar`；用 @electron/asar 查看结构。
- 架构：COFF Machine，`0x14c` = x86、`0x8664` = x64、`0x1c0` = ARM、`0xaa64` = ARM64（用 PE-bear/DIE 看即可）。

## 2. PE 里先看什么

- **区段名**
  - 常见 MSVC：`.text`、`.rdata`、`.data`、`.rsrc`、`.reloc`，可能另有 `.pdata`。
  - .NET Framework 程序集：常见 `.text` + `.rsrc` + `.reloc`，导入表往往只有 `mscoree.dll`。
  - 现代自包含 `.NET` 的 apphost：宿主本身是原生 PE，导入表不一定有 `mscoree.dll`；是否托管内容要看同目录的 `*.runtimeconfig.json`、`*.deps.json`、`coreclr.dll`/`hostfxr.dll`、同名 `.dll`，或单文件 bundle 特征。
  - 保护壳线索只能作为提示，不能仅凭它定性：`UPX0`/`UPX1`（UPX）、`.vmp0`/`.vmp1`（VMProtect）、`.themida`/`.winlice`（Themida/WinLicense）、`.aspack`/`.adata`（ASPack）、`.enigma`（Enigma Protector）、`.petite`、`.MPRESS`；另有入口点指向末区段、导入表极小、区段熵高、可读字符串很少等迹象。
- **资源**：有 `.rsrc` 且 Resource Hacker 能展开 → 字符串表、对话框、图标、字体等（场景 2）。
- **签名**：`Get-AuthenticodeSignature` 看 `Status` 与签名者；有签名只说明文件被签名，不代表不能汉化；改动会使签名失效，若程序校验签名 → 先停下来问用户（默认不继续）。
- **版本信息**：FileVersion / ProductVersion / CompanyName 记入记录，便于对应游戏更新与多份副本。

## 3. 引擎线索（用于判断要不要进 EXE 层）

- Unity Mono：`<Game>_Data/Managed/Assembly-CSharp.dll`、`Mono/`、`UnityPlayer.dll`；IL2CPP：`GameAssembly.dll` + `il2cpp_data/`。
- UE：`<Game>/Content/Paks/*.pak` 或 `.utoc`/`.ucas`；exe 多只是启动壳。
- Ren'Py：`game/*.rpyc`、`game/archive.rpa`。
- GameMaker：`data.win`（IFF 格式）。
- RPG Maker：VX/Ace 看 `*.rgss2a`/`*.rgss3a` 与 `Data/*.rvdata*`；MV/MZ 看 `www/` 或 `js/` 与 `data/*.json`（加密资源可能是 `*.rpgmvp`、`*.png_` 等）。
- Godot：`*.pck` 与启动器；
- KiriKiri：`*.xp3`（如 `data.xp3`）；Wolf RPG Editor：`Data.wolf`；NScripter：`nscript.dat`/`arc.nsa`；
- Flash/Scaleform：`.swf`（`SWF`/`CWS`/`ZWS`，Scaleform 也可能以 `GFX` 嵌在引擎包内）；Adobe AIR：`META-INF/AIR`；Java：`.jar` 与附带的 JRE。
- 数据层能解决的按所用汉化技能的引擎速查处理；本技能只在**必须**碰程序/加载层时介入。
- 以上只是只读识别线索：不熟悉的数据格式先用成熟解包器/官方脚本看结构，不在没弄清格式前手改二进制；工具见 `tools.md`。

## 4. 保护与风险确认信号（见到先停再问）

- **反作弊/DRM 组件或名称**：EasyAntiCheat、BattlEye、nProtect/GameGuard、Denuvo、平台 DRM/授权包装、在线激活或账号登录。
- **保护壳/虚拟化**：VMProtect、Themida/WinLicense、Enigma Protector、ASPack、UPX（只识别）、Obsidium 等；区段/熵/导入表异常但无法 100% 确认时，按疑似处理并记录证据，先停下来问用户，不自行脱壳。
- **自校验/防篡改**：启动提示完整性、哈希或签名错误；程序/加载器定期比对文件；安装器带“校验/修复”并会把文件改回原样。
- **内核驱动与反调试**：游戏目录带 `.sys` 驱动、反调试/反虚拟机检测、调试器一开就退出。
- 出现以上任一信号时，把证据（文件名、版本、截图、日志）和风险一并告知用户：继续可能需要脱壳、绕过校验、修改副本或更换加载层。说明后询问是否继续，默认不继续；只有用户明确确认，才在本项目继续，并把原话与日期写进记录。未确认就停手，可以建议官方中文、放弃或换版本。

## 5. 编码与文本

- 深入内容（代码页、多字节破坏点、字库/图集、换行与溢出）见 `encoding-fonts.md`；本节只给识别线索。
- 常见编码：UTF-8（有无 BOM）、UTF-16LE（Win32 字符串资源常见）、GBK/CP936（老程序中文字）以及游戏自定义编码；先试解码再判断。
- 线索：`\x00` 间隔的 ASCII → UTF-16LE；中文乱码但长度一致 → 先查编码/代码页，不要直接判“文本不存在”。
- 资源字符串按 16 条一组、多为 UTF-16LE；用 Unicode API 的对话框/菜单也常是 UTF-16LE。
- 长度限制：固定长度缓冲区、长度前缀、对齐；译文变长会截断或越界。首轮留余量、逐条验证。
- **显示文本 ≠ 逻辑字符串**：命令词、ID、文件名、路径、保存目录、设置键、作弊码等用于逻辑/存档/网络的字符串不要翻译；同一原文可能既出现在显示处又出现在逻辑处。
- **占位符与控制符**：`%s`、`%d`、`{0}`、`\n`、颜色标记等保持数量、类型与顺序；不要为了通顺改变参数位置（除非确认引擎支持重排）。
- 字体/字形/换行先按所用汉化技能的字体与排版预检；确认是程序层（系统字体、位图字库、编码、运行时回退）再看 `encoding-fonts.md`；不要因“程序里没找到字体”就去改程序。

## 6. 证据清单（写记录用）

- 文件：本机路径、大小、SHA-256、版本、来源（原始包/更新后/mod）。
- 识别：架构与语言、.NET 或 native、签名者与状态、区段特征、是否疑似加壳。
- 证据：截图、Process Monitor 导出/截图、日志行、DIE 结果。
- 结论：可做/不可做/需用户确认；停手时写明保护信号属于哪一类、是否已告知用户并拿到确认。
