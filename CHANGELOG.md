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
