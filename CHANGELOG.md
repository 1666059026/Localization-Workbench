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
