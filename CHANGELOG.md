# 汉化工作台 0.4.4 测试版修订 · Localization Workbench 0.4.4 Beta

**Windows x64 · 2026-12-30 (UTC+8) · [v0.4.4 原发布页](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.4)**

[下载 EXE](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.exe) · [便携 ZIP](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.zip) · [SHA-256](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.sha256) · [版本清单 / Manifest](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.json) · [第三方材料 / Notices](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-THIRD_PARTY.md)

> **12 月 29 日下载过 0.4.4 的用户请重新下载。** 版本号、标签与文件名沿用原值。原包缺少这次备份去重、清理保护及启动校验的修正。请用下方完整 SHA-256 辨认，GitHub 的首发时间和程序标题不能区分两次构建。
>
> **Already downloaded the original 0.4.4? Download it again.** The tag, filenames and version number are unchanged. Use the hashes below to identify the corrected build.

## 这次修正了什么

- **重复备份。** 旧流程压缩完才比较内容。现在按项目和用途复用已核验的压缩件。内容没变时跳过重新压缩，内容变化后校验新包再替换。遇到损坏、占用或归属不明的备份，保留原件并提示处理。
- **误收程序和旧包。** 旧目录扫描会放过不超过 20 MiB 的 EXE，指定文件和内存写入也有不同的过滤规则。现在统一排除程序、运行目录和旧包，核对改名的内容，保留可验证的必要恢复材料。
- **清理保护。** 清理前再次核实保留件、依赖和作业归属。保留件发生变化时停止。运行环境和用户数据不按体积直接归入缓存。
- **启动与交付。** 从同一份现用主程序、共享组件及核过摘要的公共依赖组装。启动前检查组件和共享文件。不要只替换主程序或把两次下载混装。与原包相比，95 个同路径文件的内容有变，移除 43 个旧界面、重复入口及过时文件。

## 如何复核

[演示一 · 改稿与备份 / Edit & back up](https://1666059026.github.io/Localization-Workbench/edit-and-backup.mp4) · [演示二 · 跨项目参考 / Reuse a translation](https://1666059026.github.io/Localization-Workbench/memory.mp4)

1. 在专业模式里确认一句译文，重启后检查原位置及「历史」。进入「资产管理 → 备份项目」，内容不变再备份。测试中只保留一份项目 ZIP，摘要、修改时间和文件标识均未变。
2. 在另一个项目选中相同的原文，等待当前查询完成。进入「记忆 → 核对其他项目的同句记忆」，选「查看」，核对位置和语境。选择「仅供当前条目参考」，填写依据并预览，确认后返回原条目。
3. 参考会出现在旁栏。点选参考填入译文框，人工确认适用后保存。重启检查来源和「人工采用」标记。示例仅授权该位置参考，不包含自动显示或发送到外部服务的权限。

**本次实测。** 在 Windows 本机用实际自解压 EXE 安装到新目录，逐项对照 ZIP 的 11,758 个清单文件，核对 83 个宿主组件和 116 个共享组件。重复安装拒绝覆盖。玩家与专业模式切换通过。Ren’Py 8.3.2、8.3.4、8.5.3 的必要文件检查通过。

两段视频取自本次安装包的工作台界面，使用两个自编 RPG Maker MV 格式样例。1 条已确认整句被另一项目查到，经位置授权、手工采用后重启仍能读回。样例不随包分发。这里验证到编辑器，未重测真实游戏画面、其他引擎的运行时表现或整库命中率。

**已知限制。** 条目检索尚未结束时立即点跨项目核对，可能收到等待提示。请等查询完成，并保存或撤销草稿后再试。自定义窗口、图片文字和部分脚本可能无法定位或需要重新构建。新包提供空白资产库，不附带游戏、个人项目、译文或翻译服务密钥。

**安装与回退。** 程序未签名，需要 Windows x64 和 WebView2。先核对重要项目的恢复材料。任选一个安装附件，解压到新的可写短目录，运行 `LW044Beta\启动.cmd`。核对已有项目与修订后再切换。遇到问题时退出新程序并返回原安装目录。请不要覆盖项目或存档。

## English

The original December 29 download lacked the revised backup and cleanup checks. Unchanged inputs now reuse a verified archive. Changed inputs replace it only after validation. Program files and prior packages are excluded consistently. Cleanup rechecks dependencies and the retained copy before removal. Startup checks the host and shared files together. The revision changed 95 files at matching paths and removed 43 obsolete files.

We extracted the published EXE into an empty Windows folder and checked all 11,758 listed files against the ZIP. The host has 83 components and uses 116 shared files. A second installation refused to overwrite the first. Both modes opened, and the file checks for all three bundled Ren’Py SDKs passed.

The silent walkthroughs use two original MV-format fixtures. An exact match from another project became available as a reference after a position-specific review. We inserted it manually, saved it and reopened the project to check attribution. A repeated backup kept the same file, checksum and timestamp. These results cover the editor. This revision has no new in-game display or library-wide coverage figures.

Wait for the current lookup to finish and resolve any draft before checking another project. Some custom interfaces and image text need separate handling. This unsigned beta requires WebView2. Verify your recovery data, extract either file into a new writable folder and use `LW044Beta\启动.cmd`. Keep the old installation separate until you have checked your data.

## 新旧文件校验 / SHA-256 comparison

| 文件 / File | 12 月 29 日原包 · 已撤下 / Superseded | 12 月 30 日修订包 / Current |
| --- | --- | --- |
| Windows EXE | `37fd02ea38653c2bf4b002bdf0ec5dfe4c63436c4e4c6173d28a80a49ff069f7` | `5ac8834d6641a2091e5521ddbb72a01c7773fa0bf2d68c1e7412d711139b6929` |
| Windows ZIP | `498bcea4dfa435496abf9d7a78adab2b3e1effd7e9f4a28eb79201fdde025e91` | `45bcabfcde6b4f8a608a7c069e478ecdcf52db08102171ab65194a041e909876` |
| 安装后主程序 / Installed app | `e485c3c6a6985337af3c968ed13833c83253ff8fd24941457a2eee5661afce50` | `6576adc25ecac3cf5ea57903e510b1fee069c44b39329cdbfdb36667c4caf7a1` |
| FILES.sha256 | `789812b171be447eff201987a171f7ce53ae9332756f8d9ca340c967018b85ab` | `19ce4cb08889042dddf5db0d2171e041893092f18dbfe9d1d3e029adf4656e90` |

仅校验下载文件时请以 [win64.sha256](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.sha256) 为准。解压后可在 `发布信息.json` 核对 `hostSha256` 与 `componentManifestSha256`。  
Use the current checksums for downloads. After extraction, check the host and component manifest against `发布信息.json`.

<details>
<summary>六个发行附件的完整校验对照 · All six asset hashes</summary>

文件名前缀 / Prefix · `Localization-Workbench-0.4.4-`

| 文件 / File | 2026-12-29 | 2026-12-30 |
| --- | --- | --- |
| `CHANGELOG.md` | `582942cee786c4fc46d72bdd13be16623ae8c9468f4257f6bed5e6f9a4e87be2` | `090fcef14b898e2d5c6a94473121392691b7c8b4868646aee0851451f4d2c4ad` |
| `THIRD_PARTY.md` | `08bfa46415cbe4205aaee9d4a01b26b2dd00dd3fb30f0780b8af8d246f9ac4ba` | `ecfd59afd435f9537f3f045e036dd4420b2e76b672c0b4e7c70e1dbc7dfbc7d6` |
| `win64.json` | `39c06a41ba33a6977c3015f9cf93484059ad0bd3fdf4b3f0fefe88f22d72f4f0` | `9515aa077061ec3bddf29149da42ceace3817e6634193d419a56d3bf977e5fab` |
| `win64.zip` | `498bcea4dfa435496abf9d7a78adab2b3e1effd7e9f4a28eb79201fdde025e91` | `45bcabfcde6b4f8a608a7c069e478ecdcf52db08102171ab65194a041e909876` |
| `win64.exe` | `37fd02ea38653c2bf4b002bdf0ec5dfe4c63436c4e4c6173d28a80a49ff069f7` | `5ac8834d6641a2091e5521ddbb72a01c7773fa0bf2d68c1e7412d711139b6929` |
| `win64.sha256` | `656a092108ef583a9203b1c085fb9b33f04e384864d1fb7210cdb4e019f8aba4` | `ed2533ef50afb3683eaf83d3514a98027538832e195a669a51cee3f036eb795b` |

</details>

## 历史版本 / Release history

| 标签 / Tag | 首发日期 / First published (UTC+8) | 状态 / Status |
| --- | --- | --- |
| [v0.4.4](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.4) | 2026-12-29 | 2026-12-30 原位修订 · Revised in place |
| [v0.4.3](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.3) | 2026-12-27 | 历史预发布 · Archived pre-release |
| [v0.4.0-dev.1](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.0-dev.1) | 2026-12-21 | 历史预发布 · Archived pre-release |
| [v0.4.0-beta.2](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.0-beta.2) | 2026-12-19 | 历史预发布 · Archived pre-release |
| [v0.4.0-beta](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.0-beta) | 2026-12-19 | 历史预发布 · Archived pre-release |
| [v0.3.0.1-beta](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.3.0.1-beta) | 2026-12-15 | 历史预发布 · Archived pre-release |

以下记录描述各次发布时的测试和限制。当前下载与原记录时间不同，旧标签对应的页面文档保存在 Git 历史中。[首版 0.4.4 的页面记录](https://github.com/1666059026/Localization-Workbench/tree/7c524fafa30fb0148bb08934000067096a3c33f8)。  
Earlier results are dated observations. The v0.4.4 tag retains its original commit. Download links on the live release now point to the corrected build.

---

# 0.4.4 首发记录 · Original release · 2026-12-29

**历史记录，原附件已替换。以下实机样本来自当时的测试。**  
**Historical notes. The files were replaced on December 30. The in-game samples below refer to the earlier tests.**

本次更新让你能从已有双语资料中找出当前对白，按位置试用并单独撤销译文。修复了 MV 连续改稿丢失位置、修改器重复启动及分批导入混入旧译文的问题。

Find a line in bilingual files, try it at a specific location and revoke that permission independently. This release also fixes MV editing, repeated modifier startup and mixed revisions during import.

## 如何复用一句旧译文

1. 在专业模式「翻译编辑」中选中一句原文，打开「记忆 → 核对其他项目的同句记忆」。
2. 还没登记来源时，点「从双语来源只提取同句」。可查当前句或编辑器筛选范围，支持部分 Ren’Py TL、RPA、同键 JSON 和带稳定标识的 CSV。
3. 核对源语言、目标语言、说话人和版本。待审核记录不会直接进入游戏。只想参考时保留参考权限，需要试玩时按位置授权。手工采用后，译文作为项目修订保存。
4. 在支持的游戏中选择「纯本地启动」，到原场景核对中文。双击可定位的当前文本可以改稿。切换模式后仍可在同一局继续校对。

## 修复与整合

- 修复查询空白本地工作区时漏查已有资产、部分语种别名漏配及同一来源在第二个位置取得许可后挤掉第一个位置的问题。每个位置可以单独撤销。术语提示与整句命中分开统计。
- 切换双语来源格式时清除不适用的表单选项。同版本的来源内容发生变化时，阻止新旧内容分批混入。遇到缺少原文、键冲突或旧版本不符时保留复核边界。
- 修复部分 MV 连续保存后定位丢失、语言列撤回错误及修改器重复启动带来的等待。改善玩家端与专业端的当前文本联动，修正部分 Unity、Ren’Py 及 Flash 的恢复与预览状态。
- 保留三套 Ren’Py SDK 的 Windows 环境，去除无关平台的运行文件。ZIP 和 EXE 内含同一套组件。

## 实测范围与限制

- 在隔离的 RPG Maker MV 和 Ren’Py 样本中，定点回放验证了 4 个已授权位置的自动显示，涉及 3 条不同原文。另有 1 条从 Ren’Py 双语资源取出、经编辑器手动采用的对白，在 MV 重启后显示。撤销试玩许可可恢复未改稿位置的原文，已手工保存的项目修订仍保留。这些数字只描述本次样本。
- 开发期还验证了 MZ 同页撤回、Unity Mono 部分正文改稿与跨模式联动，以及 Flash 的 Ruffle 重建预览。Flash 部分改动需要重建。自定义界面、图片文字和特定插件仍可能无法定位，首次加载和游戏刷新可能有延迟。
- 首发时在原生 Windows 新目录验证启动、两种模式切换、离线预览及 5 个旧 Unity 项目样本的升级和回退。未覆盖独立全新系统、所有游戏或付费翻译服务。没有附带游戏、用户项目、测试译文、授权或 API 密钥。新安装的记忆库为空。
- 后续 V4 重点仍是扩大可靠语料覆盖、改善启动和显示延迟，并按引擎及版本完善实际游戏验收。

## 安装

选择下方 **win64.exe** 或 **win64.zip** 其中一个，按 `.sha256` 核对下载。保留旧安装和项目备份，解压到可写的新短路径。进入 `LW044Beta` 双击 `启动.cmd`。程序未签名，需要 Microsoft Edge WebView2 Runtime。Flash 重建还需 Java。GitHub 自动生成的源码压缩包仅包含公开仓库文件。

## English

- **Reuse a line.** In the professional editor, select a source line and check the Memory panel for exact matches from other projects. Search one line or the filtered selection in supported Ren’Py TL files and archives, keyed JSON or keyed CSV pairs. Review the language pair, context and scope before use.
- **Fixes.** The workbench now finds eligible memories when the local workspace is empty, handles regional language aliases and tracks permissions independently for each target position. It blocks mixed revisions of the same source across separate imports. The update also fixes stale form options, MV editing and undo issues, repeated modifier startup and several live session and preview problems.
- **Scope.** Isolated scene replays in MV and Ren’Py displayed four approved positions across three distinct source strings. One additional manually adopted line from Ren’Py appeared after an MV restart. Revoking a trial removes temporary use while preserving saved edits. Terms and pending pairs do not count as applied sentences.
- **Limits.** MZ, Unity Mono and Flash checks cover selected workflows. Flash can require a rebuild. Custom screens, images and some plugins may still lack a reliable location. Startup and redraw delays vary. Further V4 work will focus on coverage, latency and testing across game versions.
- **Install.** Verify the SHA-256 of either Windows x64 download. Extract to a new short writable path, keep your backups and run `启动.cmd` inside `LW044Beta`. This unsigned beta needs WebView2. Flash rebuilds also require Java. Both formats include the same Windows payload and a blank library. Local checks covered two UI modes and upgrade and rollback on five Unity project fixtures. No fresh OS or paid translation service was tested.

---

<details>
<summary>历史更新记录 · Previous releases</summary>

[返回 0.4.4 更新说明 · Read the 0.4.4 release notes](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.4)

# 汉化工作台 0.4.3 测试版 · Localization Workbench 0.4.3 Beta

Windows x64 · V4 · GitHub 预发布

## 先试一次本地改稿

1. 选择自解压 EXE 或便携 ZIP，二选一。确认 SHA-256 后解压到全新可写短路径。程序未签名，需要 Microsoft Edge WebView2 运行时。请保留旧安装和项目备份，避免覆盖解压。
2. 打开 `LW043Beta`，双击 `启动.cmd`。窗口应显示「汉化工作台 0.4.3 测试版」。首次使用请导入游戏副本，在支持的项目里选择「纯本地启动」。
3. 进入可定位的对白，选择「读取当前页面原文」。双击目标行，核对原文与当前显示后保存。受支持的 Ren’Py 标准对白可点「预览改稿」。切到专业模式核对同一条，重开试玩再看修改是否保留。
4. 查看历史来源时，打开「汉化资产中心 → 按来源查找」。可按记忆或术语、源语种、目标语种、项目或游戏、引擎及来源类型组合筛选。专业编辑器可从指定项目查当前句。筛选不会扩大使用许可。

## 新增与整合

- 玩家与专业编辑器共享项目、修订、来源和会话。可以核对原文与实际画面，对不合适的已有译文进行纠错。支持情况取决于具体游戏的文本定位和刷新能力。
- 支持按原生键对照 Ren’Py 双语脚本，部分 RPA 归档可直接提取候选。可在专业端复核同文、语向和位置。未审核候选不会自动成为共享译文。
- 增量汉化可在支持的项目中比较新旧版本，保留能核对的旧译，变动条目交给复核。游戏库、离线预估、启动和修改器入口按实际能力显示。
- 统一离线命中与同批请求的统计。区分候选、实际采用、画面显示和人工修订。纯本地模式无需翻译 API，在线翻译需另行配置和授权，可能收费。

## 修正

- 修复指定来源在候选截断后被漏查、同文异译误合并以及多行对白位置丢失等问题。保存改稿后保留原有来源，撤权后重新核验引用，保护已保存的个人修订。
- 修复 Ren’Py 玩家保存后画面尚未刷新，专业端在同一局误报正文不一致的问题。增加会话、位置和脚本内容复核，拒绝将过期预览发到新场景。
- 修复部分 MV 窗口中省略号读得到却画不出来、首次改稿丢失位置来源的问题。改善本地预检、重复查询和同批调度。
- 改进 Unity Mono 正文与多行映射、角色和版本校验，以及部分 Ren’Py 脚本边界与归档解析。调整运行依赖装配，保留三套 Ren’Py SDK。

## 实测范围与已知限制

- 下列数据来自本轮开发与隔离实机验收，采用已许可的本地测试数据。Steam 11 款样本观察到 36 个中文文字位置，图片另计 1 处。Unity Mono 隔离样本另验证 2 个菜单和 1 处正文。没有将整部游戏或整个引擎标为通过。
- 跨游戏临时授权共实显 18 个位置，自动 11 处（10 句对白、1 个菜单）、人工选用 7 处。该项与画面统计有重叠。临时授权已撤销，公开包使用空白资产库，不含游戏、私人项目、测试译文或密钥。
- 在 Benefitship 的标准对白中，两次不同改稿都经重启复核。在 RPG Maker MV 样本中核对了同文不同位置及画布显示。Ren’Py 同作升级样本中有 3,295 个位置能追到旧译，重复迁移未新增或替换译文。继承数不代表实际绘制数。
- MZ 插件、MV 自绘窗口、Ren’Py 自定义控件、Flash 字体与 Unity 版本差异仍可能造成漏字、延迟刷新或无法定位。部分改动要重新进入场景、重启或独立构建。首次准备大型游戏可能耗时较长。游戏数值修改仅限已验证功能。
- 本地模拟服务同批请求实收从 4 次降至 1 次。没有用真实付费服务估算节省金额。下一步继续验证更广泛的跨作品复用、非 MZ 游戏正文、更新继承和异常恢复。

---

## English · 0.4.3 Beta

**Install.** Choose the unsigned Windows x64 self-extractor or portable ZIP. Verify SHA-256, extract to a new writable short path and launch `LW043Beta/启动.cmd`. Microsoft Edge WebView2 is required. Back up projects first and keep the previous install. No games, personal data, translation corpus or API keys are bundled.

**New.** Read the current page and double-click a mapped line to correct an existing translation. Supported Ren’Py dialogue can preview a saved edit in the same session. The editor can filter memories and terminology by language pair, project, game, engine and source. Review keyed bilingual scripts and supported RPA archives, compare versions and reuse eligible older translations. Local-only play does not require a translation API. Online translation is optional and may incur charges.

**Fixed.** Improved retrieval for a selected source, conflicting translations, multiline mapping, attribution after edits, stale Ren’Py screens, missing MV punctuation, Unity Mono dialogue updates, script parsing and redundant batch requests. The package includes the runtime refresh component and three Ren’Py SDK versions.

**Evidence and limits.** Isolated runs covered 36 text locations and one image across 11 Steam samples. A separate Unity Mono sample covered two menus and one dialogue location. Temporary cross-game permissions covered 18 displayed locations, including 10 automatic sentences, one automatic menu and seven manual selections. These overlap with the display counts. Temporary permissions were revoked. Both tested edits to one Benefitship line survived restart. A Ren’Py upgrade traced 3,295 positions to earlier translations. A local mock batch produced one request instead of four. No paid savings were measured.

Results are specific to the tested versions and scenes. Custom controls, plug-ins, fonts and game updates can prevent mapping or require a scene change, restart or rebuild. Broader cross-game reuse, non-MZ dialogue, upgrade and recovery testing remain in progress.

---

# 汉化工作台 V4 进展 · 0.4.0-dev.1 开发预览版

**Windows x64 · 预发布**　这次可以在支持的 RPG Maker MV 项目中，从专业端修改译文，重开工作台后在玩家端用本地译文启动游戏，再撤销修改并核对画面。V4 仍在开发，多引擎的验证范围不同。

## 下载与使用

- 选择一个 `win64.exe` 自解压包或 `win64.zip` 便携包。两者包含同一套程序。需要 WebView2。程序未签名，请核对随附的 SHA-256。
- 先备份项目，在新的可写短路径下解压到 `LW040Dev1`。ZIP 完整解压后双击 `启动.cmd`。窗口显示「0.4.0 开发版」，具体构建号见 `发布信息.json`。保留旧版本，不要覆盖安装。
- 包内提供空白工作区，不附带游戏、测试语料、私人项目或翻译密钥。建议先用副本体验纯本地启动。在线补译需要自行配置并授权，服务商可能收费。

## 已经可以做什么

- **发现游戏**　整合 Steam 多库和其他本地目录扫描，区分同名游戏、多个启动入口和安装状态，用版本及资源指纹识别变化，支持增量扫描和中断恢复。
- **复用本地译文**　按项目修订、已启用文字包、术语和翻译记忆核对可用内容。支持预估覆盖，保留重复原文的不同位置，保护人工修订与明确清空。
- **编辑与试玩**　玩家和专业模式共享项目及修订。按具体游戏能力使用隔离构建、运行时映射或原译切换。MV 样本中，专业端将音量选项改为「配乐音量」，重启后从玩家页启动可见修改，撤销再启动恢复「背景音乐」。两次均未请求外部翻译。
- **更新与恢复**　Ren’Py 双版本样本继承主脚本 3,250 处，另补 11 条，重复导入新增为 0。MZ 在实际游戏与本机模拟服务组合下验证了等待时继续运行、合并重复请求和拦截迟到结果。

## 实机验证范围

| 引擎 | 本轮及已有证据 | 尚存限制 |
|---|---|---|
| RPG Maker MZ | 已验证部分场景原译切换、纠错、刷新和游戏回执 | 插件和场景差异仍会影响刷新 |
| RPG Maker MV | Ark of Artemis 1.6.1 完成实际界面编辑、保存、重启、启动、撤销 | 样本采用 3 / 5,859 个位置，重建和试玩校验可能耗时数分钟 |
| Ren’Py | Magebuster 在 Ren’Py 8.1 环境的引言显示中文，隔离画面与既有样本一致 | 引言采用测试脚本定位，未覆盖完整剧情 |
| Unity Mono | 2021.1.29f1 x64 隔离样本用临时本地词表实显 4 个中文菜单项 | 支持者链接仍为日文，正文覆盖待验，个别 TMP 接口有兼容警告 |
| Flash / SWF | Mode 在 Ruffle 中显示中文入口与开始提示 | 测试构建翻译 6 / 32 条，仍有英文，部分按钮对比度偏低 |

XP/VX、Wolf RPG、Egret 等路径已有探索或静态提取记录。Unity IL2CPP、Unreal 等未通过完整产品验收。不能从单个样本推断整个引擎兼容。

## 工程整合与修复

- 合并同类引擎业务入口，让玩家、专业端和命令行复用公共服务。保留存在编译差异的 Unity 修改器实现。
- 修复从工作台目录外发起翻译估算时子进程目录不匹配的问题，保留项目及停止文件的原始位置。复测人工 CSV 导出、离线估算与受保护条目跳过。
- 改进重复试玩副本管理、模块加载和错误退出码。开发工作树占用通过去重与外部归档缩减约 50%，该数字只描述开发目录，不代表下载体积或磁盘净释放量。

## V4 总进度与知识库

开发阶段已对账 645 个候选安装项，458 个有版本，119 个缺版本，35 个弱识别，3 个冲突，30 个未识别。这是扫描覆盖，不能当作可汉化游戏数量。

评测数据有 4,291,137 个原文位置、2,295,760 条独立原文。资产库记录 132,744 行、133,223 个来源位置、31,964 个归一原文键、49,832 个翻译对键。24,142 个确认位置中有 17,329 个缺明确源语种，另有 89,755 个外部候选位置待审。以上是开发评测统计，下载包不含这些内容。运行库索引更新完成 11 表及 423 次查询一致性核对。

**跨作品整句实际采用仍为 0。** 同系列样本的 4 个人名匹配、96 条提示与整句分开计数。隔离实机自然看到 1 个人名。唯一范围内的整句参考在目标的 6,200 个对白和选项位置没有完整匹配，片段相似未自动替换。没有可靠的费用节省金额。

最近一次会审的 12 项核心目标中，运行库索引部署完成，5 项有样本证据，6 项部分完成。58 条工程任务另计，12 项完成、22 项样本通过、22 项部分完成、2 项缺独立证据。两套统计有重叠，不能换算成整体完成率。

## 构建与安装验证

本次以 245 项已核验输入构建，交付 94 个运行组件、11,867 个清单文件。已核对 Ren’Py 8.3.2、8.3.4、8.5.3 三套 SDK。原生 Windows 新目录解包、首次与再次启动、玩家和专业模式切换通过。0.3.0.1、0.4.0 Beta 2 与本预览版之间的离线项目往返测试中，406 个样本文件保持一致。未在独立干净系统复测，实机记录来自相同源码基线的隔离验证。

## 下一步

优先取得获准跨作品整句复用的实机正例，完善 Unity 正文应用、Ren’Py 和 Flash 前端操作、跨版本增量汉化。继续减少启动及重复构建开销，扩大非 MZ 异步补译、缓存撤销和费用保护验证。正式发布仍需集中验收。

## English summary

**Windows x64 developer preview.** Choose the self-extracting EXE or the portable ZIP. Verify SHA-256, back up existing projects and use a fresh writable folder. WebView2 is required. Launch `启动.cmd` after extracting the ZIP. The window shows 0.4.0 Dev. The exact build is recorded in `发布信息.json`. The unsigned build starts with an empty workspace. No games, private memories or API keys are bundled.

The MV sample completed a real editor save, app restart, offline player launch and undo with the result visible in-game. MZ has scene-specific live editing and asynchronous translation tests with a mock service. Ren’Py has an observed introduction and a separate version migration test. Unity Mono rendered four menu items using a temporary glossary. Flash still has untranslated text and low-contrast controls. Rebuilding playtest copies can take minutes.

This preview fixes translation estimates launched outside the workbench directory. The scan covered 645 candidate installations. These counts describe test coverage only. Cross-game full-sentence reuse remains unproven. The next priorities are verified reuse, dialogue coverage, incremental updates, faster launches and more end-to-end tests outside MZ.

---

# 汉化工作台 0.4.0 测试版 2 · Localization Workbench 0.4.0 Beta 2

**Windows x64 · 公开测试版**　请保留旧版和项目备份，在新的短路径下运行。EXE 与 ZIP 选一种即可。EXE 解压后启动工作台，ZIP 需完整解压后打开 `启动.cmd`。本版未签名，请通过本项目的 GitHub Release 下载并核对 SHA-256。

## 新增功能

- 玩家模式可拖入游戏文件夹或 EXE。根据实际适配能力选择启动游戏、一键翻译或原版启动。一键翻译只处理当时能提取的有效条目。
- 专业模式可从编辑器保存修订、启动隔离试玩、在游戏里核对结果。兼容的 MZ 场景可定位当前对白、切换原译、刷新和撤销。其他游戏可能需要重新构建或重启。
- 增加本地汉化包兼容检查、冲突预览、停用及卸载。支持从适配的前作多语言资料分析术语和翻译记忆，并按游戏版本限制复用范围。
- 为已适配的 Steam 游戏增加补丁语言选择、来源和版本指纹核验。补丁和游戏资源需自行取得。
- 增加翻译任务错误分类、进度恢复、用量预留和费用核对。联网前请先设置单价、预算及授权范围。

## 整合与修复

- Beta 2 修正了打包时沿用旧版 MZ 静态提取脚本的问题。识别到指定格式的 AI 注释块时，过滤其中的非显示文本。同步静态工具目录的 MZ 脚本和引擎指纹。旧翻译脚本入口转至宿主的同一套翻译模块。命令行调用请从工作台根目录运行。已有项目不会自动清洗。

- 改进批量翻译部分成功时的结果保存和恢复，避免对已完成条目重复提交。结果未知时暂停自动重发，请先核对账单。
- 改进有效文本过滤、相同文本的语境区分及本地缓存复用，保留来源位置和人工修订。
- 修正部分 MZ 对白刷新、Unity 中文字体显示和 Flash 按钮文字问题。补齐 Ren’Py 8.3.2、8.3.4、8.5.3 工具文件。
- 修正可选音频组件缺失时连带影响 Unity 贴图读取的问题。已移除未随本版提供的 Texture Replacer 和 FMOD 二进制文件。

## 已知问题与可能遇到的 BUG

- 游戏版本、插件、字体和自定义窗口可能造成漏译、截断、定位不准或延迟显示。图片中的文字和未捕获的动态文本可能仍为原文。
- MV、Ren’Py、Unity 已在部分样本验证重启后显示与撤销恢复。同进程自动定位、派发和显示回执仍有缺口。Ren’Py 直接撤销限本次工作台会话，关闭前请核对修订。
- 并非所有游戏都支持实时修改、原译切换或自动补丁安装。Flash 重建需另装 Java。部分 Unity 音频转换和贴图替换功能不可用。
- 测试版尚未在独立干净 Windows 中验收。请使用可写目录并确认已安装 WebView2 Runtime。第三方原生依赖的完整构建复现仍在核查。在线费用保护已用本地模拟服务测试，实际收费以服务商为准。

## 已验证样本与边界

以下是开发及候选版的分项实测。Beta 2 在本机新目录复测安装和启动，未逐款重跑。

|样本|已观察到的结果|限制|
|---|---|---|
|RPG Maker MZ 1.8.1 · 720a（游戏 1.2.0）|开场中文、定位、原译切换、保存和撤回回执|图像文字仍可能为日文|
|MV · Ark of Artemis|已有中文正文，重建后标题改译和撤回|未证实热切换|
|Ren’Py · ElectricSheep 0810 R46|首句中文，重启后标题改译和撤回|直接撤销限同次工作台运行|
|Unity Mono · RJ01704529|菜单和正文中文、快捷键切换，重新试玩验证菜单改译和撤回|未验证自动派发回执|
|Flash AS3 · Mode|重建后按钮改译及恢复|未验证即时替换及存档持久性|

## V4 方向

计划扫描本地游戏库，按引擎与版本持续适配，批量提取语言资料，建设本地知识库并结合低延迟检索与授权后的异步 AI 补译。下一轮将进行较大改动，目标是逐项修复全部已知 BUG 并完成回归验证，重点解决跨引擎联动、文字显示、安装兼容和异常恢复。欢迎在 [Issues](https://github.com/1666059026/Localization-Workbench/issues) 提交游戏版本、复现步骤、预期效果和脱敏截图。请勿上传密钥、存档或游戏资源。

---

## English · Windows x64 pre-release

Keep your previous installation and back up your projects. Choose the self-extracting EXE or the ZIP. Use a new writable folder with a short path. Extract the entire ZIP and open `启动.cmd`. This build is unsigned. Download from this repository and verify SHA-256.

**New** — Drop a folder or EXE into Player mode. Available actions depend on the game. Translate extractable text, launch a translated session, or start the original game. Professional mode supports editing and isolated playtests. Supported MZ scenes offer dialogue tracking and live updates. Local package previews, version-scoped terminology and translation memory, language checks for supported Steam patches, and API budget controls are included.

**Integration and fixes** — Beta 2 packages the corrected MZ static extractor to filter recognized AI comment blocks. Static MZ scripts and engine fingerprints are aligned with the build. Legacy translation entries now use the host translation modules. Run command-line tools from the workbench root. Existing projects are unchanged. Improved partial-result recovery, context-aware reuse, MZ refresh, Unity font handling and Flash labels. Restored three Ren’Py SDKs and isolated optional Unity audio dependencies from texture loading.

**Known issues** — Custom windows, fonts and dynamic text may cause misses, clipping or delayed updates. Some edits require a rebuild or restart. Live mapping and display receipts vary by game. Direct Ren’Py undo is session-only. Texture Replacer and FMOD binaries are excluded. Flash rebuilds require Java. WebView2 Runtime is required. Independent clean Windows testing and full native dependency reproduction remain open. Billing safeguards were tested with a local mock service. Reconcile unknown requests with your provider before retrying.

**Test scope** — Development and candidate runs covered opening dialogue, switching and edit receipts in MZ 1.8.1 (720a, game 1.2.0), existing Chinese dialogue and rebuilt titles in MV (Ark of Artemis), Chinese dialogue and relaunched titles in Ren’Py (ElectricSheep 0810 R46), switching and menu revisions after relaunch in Unity Mono (RJ01704529), and rebuilt buttons in Flash AS3 (Mode). These samples do not establish universal compatibility. Beta 2 was checked in fresh local directories without replaying every game.

**V4 plans** — Scan local libraries, expand engine and version coverage, extract language data at scale and combine a local knowledge base with low-latency lookup and authorized asynchronous AI translation. Major changes are planned. Our goal is to fix and regression-test all known bugs, prioritizing engine integration, display, installation and recovery. Report issues with steps and redacted screenshots.

</details>
