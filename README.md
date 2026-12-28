# 汉化工作台 · Localization Workbench

## [0.4.4 测试版 · 0.4.4 Beta](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.4)　Windows x64

**2026-12-29 · [下载 EXE · Self-extracting EXE](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.exe) · [便携 ZIP · Portable ZIP](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.zip)**

[0.4.4 更新说明与已知问题 · Release notes](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.4) · [校验文件 · SHA-256](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.sha256) · [中英文更新日志 · Changelog](CHANGELOG.md)

### 0.4.4 新增与修正 · What changed

**查一条旧译。** 在专业模式「翻译编辑 → 记忆」中选择「核对其他项目的同句记忆」。已有双语文件时，可选「从双语来源只提取同句」，查询当前原文或筛选范围。支持部分 Ren’Py TL、RPA、同键 JSON 和 CSV。先核对语境、版本与权限，再决定是否采用。

**边玩边改。** 在支持的游戏中，双击可定位的当前文字改稿，再切到专业模式继续校对。修复部分 MV 连续改稿后丢失位置、撤回错误及修改器重复启动的问题。不同位置的离线试玩许可可单独撤销，手工保存的项目修订仍保留。

**验证范围。** MV 和 Ren’Py 隔离样本中，4 处按位置授权的译文自动显示，另有 1 条手动采用的跨游戏对白在 MV 重启后显示。下载包使用空白资产库，待审候选与术语提示不会自动成为整句译文。

**导入保护。** 切换双语表格式时，工作台会清除上一种格式的专属选项。分批导入时，如果同一版本的来源文件内容发生变化，工作台会阻止新旧译文混入。

**English.** Check a line against other projects or matching keys in supported TL, RPA, JSON and CSV files. Review the context and usage scope before applying it. This beta fixes per-position permissions, mixed source versions, MV editing and modifier delays. Four approved positions displayed automatically in isolated tests. One manually adopted line persisted after an MV restart. Downloads start with a blank library.

[中文教程](#中文教程) · [English guide](#english-guide) · [引擎支持 · Engines](#引擎支持--engine-support) · [反馈 · Issues](https://github.com/1666059026/Localization-Workbench/issues/new?template=bug.md) · [赞助与定制 · Support](https://1666059026.github.io/Localization-Workbench/)

在游戏里找到一句对白，回到编辑器修改，再到原场景核对效果。  
Find a line in the game, edit it in the workbench and check the result in context.

### 操作演示 · Demos

https://github.com/user-attachments/assets/74180dde-8592-4a69-84c0-33a756c5face

https://github.com/user-attachments/assets/04d368fd-8d4e-4bb4-9d9d-4615b05a42a1

## 实时汉化 · Live translation

连接 RPG Maker MZ 试玩会话后，工作台可以跟随当前对白定位。修改译文并选择 **确认并保存**，支持安全重绘的对白、角色名和选项会在游戏中更新。遇到带副作用的指令或分页变化，请按游戏回执在下次显示时核对。

In a connected RPG Maker MZ playtest, follow the line on screen, edit it and choose **Confirm and save**. Standard dialogue, speaker names and choices can update in place. If a script or layout change makes a redraw unsafe, check the game response and revisit the line.

![MZ 实时汉化流程示意 · Illustrated MZ editing workflow](media/mz-live.gif)

*流程示意，使用自编对白与绘制的游戏场景。下方截图来自测试版前端的样例预览。*  
*The animation illustrates the workflow with original dialogue and artwork. Screenshots below show sample data rendered by the beta UI.*

## 功能一览 · Highlights

| 功能 / Feature | 用法 | What you can do |
| --- | --- | --- |
| 智能文本归并 · Shared lines | 在 MZ 查看同句用到的所有位置，预览同步范围，保留语境不同的译法。 | Review matching locations before applying one translation. Keep context-specific variants. |
| 多语言对照 · Parallel text | 在适配的 Unity 原生表里，按键或任意语言检索，同屏核对四语原文。 | Search supported Unity tables by key or text and compare four original versions side by side. |
| 汉化资产中心 · Asset Center | 审核双语候选，跨项目查找术语和已确认的翻译记忆。 | Review bilingual candidates and reuse terms and approved translations across projects. |
| 质量校对 · Quality review | 在 MZ 按术语、控制符、疑似漏译或格式异常定位到条目，人工裁定。 | Jump to flagged MZ entries and review terminology, control codes, possible omissions and formatting. |
| 图片汉化 · Image localization | 在兼容的 MV / MZ 项目中预览标准加密图片、用本地 OCR 提取文字、预览和替换译图。 | Preview supported encrypted images, run local OCR and replace localized images in MV / MZ. |
| 自定义翻译 API · Translation services | 在全局设置添加 OpenAI 兼容、Gemini、DeepL 或微软 Translator 接口。 | Configure your preferred endpoint and service. You can also edit manually. |

## 项目中心 · Projects

![项目中心与五类示例项目 · Projects with five sample titles](media/home.png)

## 四语对照 · Parallel text

`Harbor.001` 对应同一句话的英语、日语、简体中文和繁体中文。原生表只读，提交双语候选后仍需人工审核。  
`Harbor.001` links the English, Japanese, Simplified Chinese and Traditional Chinese versions of one line. The originals are read-only. Imported pairs still require review.

![同一原生键的四语原文 · Four languages under one key](media/languages.png)

## 引擎支持 · Engine support

| 引擎 / Engine | 0.4.4 测试版 | Scope and limits |
| --- | --- | --- |
| RPG Maker MZ | 事件文本、同源归并、质量校对、实时定位与安全刷新、图片 OCR 与替换 | Live editing requires a connected playtest. Custom windows and script commands may defer updates. |
| RPG Maker MV | 文本提取、同原文整理、按位置纠错、显示文本补丁、图片预览与本地 OCR | Extract and review text, manage display patches and edit supported images. Rebuild or restart when prompted. |
| Unity | 部分 Mono 项目已验证正文映射和纠错。原生四语表适配《Azur Ring》，Mono 项目另有贴图区域编辑入口。 | Runtime capture depends on the game. The four-language reader targets Azur Ring. Texture region editing is for Mono projects. |
| Ren’Py | 通过兼容 SDK 提取、编辑 TL 译文并构建，部分标准对白支持改稿预览 | Extract and edit TL translations with a compatible SDK. Script and SDK versions matter. |
| Flash / SWF | 支持的 ABC 文本编辑与 SWF 重建，部分项目支持图片汉化 | Edit supported ABC text and rebuild with Java. Image tools require a compatible project. |

本地 OCR 依赖 Windows 对应语言包。各项目可用入口取决于引擎、插件与资源格式。  
Local OCR requires the corresponding Windows language pack. The available tools depend on the engine, plugins and file formats.

## 反馈与支持 · Feedback and support

- [反馈 BUG · Report a bug](https://github.com/1666059026/Localization-Workbench/issues/new?template=bug.md) — 请写明版本、引擎、复现步骤、预期和实际结果。Include versions, reproduction steps, expected and actual results.
- [定制需求 · Request a customization](https://github.com/1666059026/Localization-Workbench/issues/new?template=custom.md) — 给出可公开的示例和验收条件。Include a shareable example and acceptance criteria.
- [通过 Ko-fi 赞助 · Support on Ko-fi](https://ko-fi.com/localization) — 工作台可免费下载，欢迎自愿赞助，支持维护和引擎适配。The workbench is free to download. Optional tips help fund maintenance and support for more game engines.

Issues 公开可见。提交前请遮盖账号、密钥、本机路径和私人译文。  
Issues are public. Redact account details, keys, local paths and private translations.

## 中文教程

### 下载和启动

1. 打开 [0.4.4 测试版](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.4)，在 **Assets** 中任选一个带有 win64 的 EXE 或 ZIP。请先备份项目、术语、存档和设置。GitHub 自动生成的 Source code 压缩包只有仓库文件。
2. 运行 EXE，选择可写的短路径，程序会新建 `LW044Beta` 文件夹并启动。使用 ZIP 时，请完整解压到新目录，双击 `启动.cmd`。以后直接从该目录启动，无需再次解压。请勿覆盖旧版。
3. 首次启动显示简体中文。在右上角或 **全局设置 → 界面语言** 选择 English，重启后仍使用上次选择。界面语言与游戏译文的目标语言分开设置。

主窗口需要 Microsoft Edge WebView2 Runtime。重建 Flash 游戏还需要 Java。首次打开时项目列表和翻译服务配置均为空。

### 从一条对白开始

1. 在 **项目中心** 拖入游戏 EXE、SWF 或游戏文件夹。核对识别出的游戏与引擎，进入项目。下次从 **最近项目** 继续。
2. 在项目内选择 **提取与导入** 或当前引擎的提取入口。等待提取完成，查看条目数量。已有条目可以直接打开 **翻译编辑**。
3. 搜索一条能在游戏中找到的短句，核对来源、说话人和位置。在译文框输入译文。保留变量、格式标签和必要的换行。
4. 点击 **保存**。在 MZ 中使用 **确认并保存**，也可按 Enter 确认并进入下一条。如果出现同原文同步预览，先核对受影响的位置。称呼或语境不同的对白应分别处理。
5. 重新搜索该条，确认能读回刚保存的译文。项目提供 **质量校对** 时，先检查控制符和漏译提示，再用 **试玩** 验证这句对白的变量、换行和实际显示效果。

例如，MZ 原文 `Gold: \V[1]` 可以译为 `金币：\V[1]`。保留整个 `\V[1]`，游戏才会按当前变量值显示金币数量。若连接状态提示延迟生效，请再次触发对白检查。

### 可选的批量翻译

在 **全局设置 → 添加接口** 选择服务协议，按服务商要求填写接口地址、模型和密钥，保存设置。回到项目，核对源语言与目标语言，先选少量未翻译条目试译。检查结果后再扩大范围。远程服务会收到所选文本，费用按服务商规则计算。手动编辑可以跳过服务配置。

### 备份和排查

| 遇到的情况 | 操作 |
| --- | --- |
| 准备升级或批量修改 | 用项目内的备份功能生成备份，记下保存位置。升级时解压到新目录，保留旧目录和备份。 |
| 需要恢复 Unity 项目 | 在项目中心选择 **恢复 Unity 项目…**，选择工作台生成的项目备份，按提示校验。恢复后打开项目并抽查一条已保存译文。 |
| 启动后窗口空白 | 确认完整解压，检查 WebView2 Runtime 是否可用，再直接运行上面的 EXE。 |
| 提取结果为空 | 复核游戏根目录、引擎类型和提取日志。Unity 游戏也可能在运行时生成文字。 |
| 保存后游戏仍显示旧文本 | 检查是否启动了正确的试玩副本，核对具体来源位置和游戏回执。需要构建的引擎请更新试玩副本后重试。 |

## English guide

### Download and launch

1. Open the [0.4.4 Beta release](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.4) and download either win64 asset (EXE or ZIP). Back up your data. The automatic Source code archives contain only repository files.
2. Run the EXE and choose a short, writable parent path to create a fresh `LW044Beta` folder. For ZIP, extract everything into a new directory. Use `启动.cmd` for later launches. Keep your old installation.
3. The first launch uses Simplified Chinese. Choose **English** at the top right or under **全局设置 → 界面语言** (Settings → Interface language). Your choice persists across restarts. Set the target language for translations separately in the project.

The main window requires Microsoft Edge WebView2 Runtime. Flash rebuilds also require Java. A fresh installation starts with an empty project list and no translation services configured.

### Translate your first line

1. Drop the game EXE, SWF or folder onto **Projects**. Check the detected title and engine, then open the project. Use the recent projects list to resume later.
2. Open **Extract & Import** or the extraction tool for your engine. Wait for the job to finish and check the entry count. If entries already exist, go straight to **Editor**.
3. Search for a short line you can find in the game. Check its speaker and source location. Enter your translation, preserving variables, formatting tags and required line breaks.
4. Click **Save**. For MZ, choose **Confirm and save** or press Enter to confirm and advance. If a preview offers to sync matching lines, review the affected locations. Keep separate translations where the speaker or context changes the meaning.
5. Find the entry again and verify the saved translation. If **Quality Review** is available, check control codes and untranslated text. Start a **Playtest** and check the line in context, including variable values and line breaks.

For example, translate the MZ line `Gold: \V[1]` as `金币：\V[1]`. Keep the entire `\V[1]` token so the game can display the current amount. If the game reports a deferred update, trigger the dialogue again.

### Optional batch translation

Open **Settings → Add service**. Choose the protocol and enter the endpoint, model and key required by your provider. Save settings. In the project, verify the language pair and try a few untranslated entries before processing a larger batch. Remote services receive the selected text and may charge for usage. Manual editing works without a provider.

### Backups and troubleshooting

| Situation | What to do |
| --- | --- |
| Updating or making bulk edits | Use the project backup action and note the output location. Extract updates to a fresh folder and keep your previous installation and backup. |
| Restoring a Unity project | Under **Projects**, choose **Restore Unity project…** and select a workbench project backup. Follow the verification prompts, reopen the project and check a saved line. |
| Blank window | Check that all files were extracted and WebView2 Runtime is available. Try the EXE directly. |
| No entries after extraction | Check the game root, detected engine and extraction log. Some Unity text is generated at runtime. |
| Old text during playtesting | Check the playtest copy, source location and game response. For engines that require a build, update the playtest copy and try again. |

## 文件校验 · File verification

在下载目录打开 PowerShell，按实际文件选择命令并与发布页的校验文件比对。<br>
Open PowerShell in the download folder, run the command below and compare the hash with the release’s `.sha256` file.

```powershell
Get-FileHash -Algorithm SHA256 .\Localization-Workbench-0.4.4-win64.exe
Get-FileHash -Algorithm SHA256 .\Localization-Workbench-0.4.4-win64.zip
```

**0.4.4 EXE SHA-256**　`37fd02ea38653c2bf4b002bdf0ec5dfe4c63436c4e4c6173d28a80a49ff069f7`<br>
**0.4.4 ZIP SHA-256**　`498bcea4dfa435496abf9d7a78adab2b3e1effd7e9f4a28eb79201fdde025e91`

部分引擎日志和诊断信息保留原文。第三方许可见包内 `ThirdPartyNotices`、`字体` 和 `工具`。  
Some engine logs and diagnostics retain their original language. Third-party notices are included under `ThirdPartyNotices`, `字体` and `工具`.

<details>
<summary>历史版本 · Previous releases</summary>

[0.4.3](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.3) · [0.4.0-dev.1](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.0-dev.1) · [0.4.0 Beta 2](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.0-beta.2) · [0.3.0.1](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.3.0.1-beta) · [全部历史版本 · All releases](https://github.com/1666059026/Localization-Workbench/releases)

</details>
