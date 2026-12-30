# 汉化工作台 · Localization Workbench

让译者在下一款游戏里找回自己确认过的表达，保留每一次修改的出处。  
Find a translation you approved in another project, review its context and keep its attribution when you use it.

**[Windows x64 · 0.4.4 测试版修订](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.4)　2026-12-30 (UTC+8)**

[**下载 EXE**](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.exe)　[**便携 ZIP**](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.zip)　[校验值 / SHA-256](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.sha256)　[版本清单 / Manifest](https://github.com/1666059026/Localization-Workbench/releases/download/v0.4.4/Localization-Workbench-0.4.4-win64.json)　[中英更新日志 / Changelog](CHANGELOG.md)　[操作视频 / Videos](https://1666059026.github.io/Localization-Workbench/#demos)

> **12 月 29 日下载过 0.4.4？请重新下载。** 两次发布的版本号和文件名相同。原包没有本轮的备份去重、清理保护和启动核验修正。解压后，主程序 SHA-256 应以 `6576adc25eca` 开头。若是 `e485c3c6a698`，仍为原包。[核对完整摘要](#verify)
>
> **Downloaded 0.4.4 on December 29? Please download it again.** The filenames and tag are unchanged. The corrected build includes the new backup and cleanup checks. Look for `6576adc25eca` at the start of the installed application hash. [Verify the full digest](#verify)

[中文教程](#中文教程) · [English guide](#english-guide) · [引擎与限制 / Engines](#engines) · [历史版本 / History](#versions) · [反馈 / Feedback](https://github.com/1666059026/Localization-Workbench/issues/new?template=bug.md) · [支持项目 / Support](https://1666059026.github.io/Localization-Workbench/#support)

## 这次修了什么 · What changed

| 场景 | 12 月 30 日修订 | What to expect |
| --- | --- | --- |
| 再次备份 | 先核对已有压缩件和输入内容。未改动时复用，变动后先验证再替换。 | Each backup target retains one verified archive. Unchanged content avoids recompression. |
| 收集文件 | 统一目录、指定文件和内存写入规则，排除旧程序、旧包和运行目录。 | Backup paths now share the same file selection checks. |
| 清理与启动 | 清理前复查保留件和依赖。启动时校验宿主及共享文件，避免混装。 | Cleanup rechecks retained files and dependencies. Startup checks the installation for mixed components. |

修订 EXE 在本机新目录解压后，11,758 个清单文件与 ZIP 一致。运行清单核对了 83 个宿主组件和 116 个共享组件。测试覆盖双端启动、下方两个样例和三套 Ren’Py SDK 文件检查。  
We compared all 11,758 listed files after extraction. We verified 83 host and 116 shared components, opened both modes and checked the three bundled Ren’Py SDKs.

## 从一句译文开始 · Two walkthroughs

| [01　确认、重启与备份 · 44 s](https://1666059026.github.io/Localization-Workbench/edit-and-backup.mp4) | [02　跨项目参考与采用 · 43 s](https://1666059026.github.io/Localization-Workbench/memory.mp4) |
| --- | --- |
| [![在灯塔邮局打开翻译项目 · Open Lighthouse Post](docs/home.png)](https://1666059026.github.io/Localization-Workbench/edit-and-backup.mp4) | [![在潮汐来信中复核采用来源 · Check attribution in Letters on the Tide](docs/memory.png)](https://1666059026.github.io/Localization-Workbench/memory.mp4) |
| 在「灯塔邮局」确认一条对白，重启看历史，再试两次备份。 | 在「潮汐来信」核对同句来源。允许当前位置参考，手动填入并保存。 |
| Confirm an edit, reopen the project and back it up twice. | Review the exact match, grant access for one location and manually save it. |

**实测样例**　“The tide is coming in.” → “涨潮了。” 两个原创 MV 格式样例中，1 条整句经授权和手动采用后，重启仍保留来源。未更改项目时第二次备份复用原文件。视频由修订包的实际操作画面分步剪辑，不含游戏实况。  
**Sample result**　One saved match retained its source after restart. A repeated backup preserved the original file. Both videos use real workbench screens with original sample data, edited into steps. No gameplay footage or private projects are included.

## 功能一览 · Highlights

| 功能 / Feature | 用法 | What you can do |
| --- | --- | --- |
| 智能文本归并 · Shared lines | 在 MZ 查看同句用到的所有位置，预览同步范围，保留语境不同的译法。 | Review matching locations before applying one translation. Keep context-specific variants. |
| 多语言对照 · Parallel text | 在适配的 Unity 原生表里，按键或任意语言检索，同屏核对四语原文。 | Search supported Unity tables by key or text and compare four original versions side by side. |
| 汉化资产中心 · Asset Center | 审核双语候选，跨项目查找术语和已确认的翻译记忆。 | Review bilingual candidates and reuse terms and approved translations across projects. |
| 质量校对 · Quality review | 在 MZ 按术语、控制符、疑似漏译或格式异常定位到条目，人工裁定。 | Jump to flagged MZ entries and review terminology, control codes, possible omissions and formatting. |
| 图片汉化 · Image localization | 在兼容的 MV / MZ 项目中预览标准加密图片、用本地 OCR 提取文字、预览和替换译图。 | Preview supported encrypted images, run local OCR and replace localized images in MV / MZ. |
| 自定义翻译 API · Translation services | 在全局设置添加 OpenAI 兼容、Gemini、DeepL 或微软 Translator 接口。 | Configure your preferred endpoint and service. You can also edit manually. |

<a id="engines"></a>

## 引擎支持 · Engine support

以下能力来自各自已验证的版本和样本。本轮没有重新跑全引擎游戏。  
Capabilities depend on the engine, version and project. The December 30 checks did not include a new in-game test for every engine.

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

### 复用另一项目的整句

1. 在来源项目点 **确认译文**。在目标项目选中原文相同的一处，等当前查询结束，先处理任何未保存草稿。
2. 选择 **记忆 → 核对其他项目的同句记忆 → 查看**。核对语向、版本、人物和事件位置。没有合适的译文时保留原文。可从支持的 TL、RPA、同键 JSON 或 CSV 提取同句，待审候选仍需核实。
3. 选择 **仅供当前条目参考**，填写核对依据，点 **预览 → 确认应用 → 返回原条目并重查本地资产**。此时译文框保持原状。点选参考填入，再手工保存。保存后到 **历史** 核对来源。
4. 本位置参考、离线试玩和向模型发送是不同权限。撤销参考不会抹掉已保存的人工修订。游戏实际显示需在对应场景另行确认。

### 可选的批量翻译

在 **全局设置 → 翻译接口** 中添加接口，选择服务协议，按服务商要求填写接口地址、模型和密钥，保存设置。回到项目，核对源语言与目标语言，先选少量未翻译条目试译。检查结果后再扩大范围。远程服务会收到所选文本，费用按服务商规则计算。手动编辑可以跳过服务配置。

### 备份和排查

| 遇到的情况 | 操作 |
| --- | --- |
| 准备升级或批量修改 | 先在资产管理里备份并核对重要项目。安装到新目录，验证后再迁移。 |
| 再次备份没有增加文件 | 同一用途复用一份已核验压缩件。若提示占用、损坏或来源不符，请保留原件并核对。 |
| 看到程序与组件不一致 | 核对下载摘要，完整解压到新的空目录。请勿单换主程序或跳过校验。 |
| 需要恢复 Unity 项目 | 在项目中心选择 **恢复 Unity 项目…**，选择工作台生成的项目备份，按提示校验。恢复后打开项目并抽查一条已保存译文。 |
| 启动后窗口空白 | 确认完整解压，检查 WebView2 Runtime 是否可用，再直接运行上面的 EXE。 |
| 提取结果为空 | 复核游戏根目录、引擎类型和提取日志。Unity 游戏也可能在运行时生成文字。 |
| 保存后游戏仍显示旧文本 | 检查当前会话、来源位置和游戏回执。若引擎要求重建，请更新独立产物后重试。 |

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

### Reuse an exact match from another project

Confirm the source translation. In the target project, select the same original, resolve any draft and let the current lookup finish. In **Memory**, check other projects for the same line. Inspect the language pair, version, speaker and event. Allow reference for this entry only, enter the reason, preview and confirm. Return to the original entry. Click the reference, then save manually and check its history. A reference grant does not authorize automatic display or sending content to a model.

### Optional batch translation

Open **Translation APIs → Add service**. Choose the protocol and enter the endpoint, model and key required by your provider. Save settings. In the project, verify the language pair and try a few untranslated entries before processing a larger batch. Remote services receive the selected text and may charge for usage. Manual editing works without a provider.

### Backups and troubleshooting

| Situation | What to do |
| --- | --- |
| Updating or making bulk edits | Back up important projects and verify recovery before migrating. Extract the entire update into a fresh folder. |
| No second backup file | An unchanged project reuses its verified archive. Keep the original if verification reports a conflict. |
| Component mismatch | Verify the download and extract the full package to an empty path. Avoid mixing files from different builds. |
| Restoring a Unity project | Under **Projects**, choose **Restore Unity project…** and select a workbench project backup. Follow the verification prompts, reopen the project and check a saved line. |
| Blank window | Check that all files were extracted and WebView2 Runtime is available. Try the EXE directly. |
| No entries after extraction | Check the game root, detected engine and extraction log. Some Unity text is generated at runtime. |
| Old text during playtesting | Check the session, source location and game response. Rebuild the separate output if required. |

<a id="verify"></a>

## 文件校验 · Verify your download

在下载目录按实际文件选择一条命令。主程序校验在解压后的 `LW044Beta` 目录运行。  
Run the matching command in the download folder. Check the installed executable from inside `LW044Beta`.

```powershell
Get-FileHash -Algorithm SHA256 .\Localization-Workbench-0.4.4-win64.exe
Get-FileHash -Algorithm SHA256 .\Localization-Workbench-0.4.4-win64.zip
Get-FileHash -Algorithm SHA256 .\前端\bin\汉化工作台.exe
```

| 2026-12-30 | SHA-256 |
| --- | --- |
| EXE | `5ac8834d6641a2091e5521ddbb72a01c7773fa0bf2d68c1e7412d711139b6929` |
| ZIP | `45bcabfcde6b4f8a608a7c069e478ecdcf52db08102171ab65194a041e909876` |
| 主程序 / Installed app | `6576adc25ecac3cf5ea57903e510b1fee069c44b39329cdbfdb36667c4caf7a1` |

[历次校验对照及更新日志 / Original and replacement checksums](CHANGELOG.md) · [第三方组件 / Third-party materials](THIRD_PARTY.md)

<a id="versions"></a>

## 历史版本 · Release history

| 标签 / Tag | 首发日期 / First published (UTC+8) | 状态 / Status |
| --- | --- | --- |
| [v0.4.4](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.4) | 2026-12-29 | 2026-12-30 原位修订 · Revised in place |
| [v0.4.3](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.3) | 2026-12-27 | 历史预发布 · Archived pre-release |
| [v0.4.0-dev.1](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.0-dev.1) | 2026-12-21 | 历史预发布 · Archived pre-release |
| [v0.4.0-beta.2](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.0-beta.2) | 2026-12-19 | 历史预发布 · Archived pre-release |
| [v0.4.0-beta](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.0-beta) | 2026-12-19 | 历史预发布 · Archived pre-release |
| [v0.3.0.1-beta](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.3.0.1-beta) | 2026-12-15 | 历史预发布 · Archived pre-release |

[全部发布 / All releases](https://github.com/1666059026/Localization-Workbench/releases) · [当前版本说明 / Current release](https://github.com/1666059026/Localization-Workbench/releases/tag/v0.4.4)
