# Cursor 简体中文语言包

面向 Windows 版 Cursor 的**补充**语言包扩展：只处理 Cursor 专用扩展和 Cursor 私有硬编码界面；VS Code 基础翻译请使用官方扩展 `MS-CEINTL.vscode-language-pack-zh-hans`。

## 覆盖范围


| 层级            | 目标                          | 说明                           |
| ------------- | --------------------------- | ---------------------------- |
| 扩展 NLS        | `anysphere.cursor-*`        | 通过标准 Language Pack 机制加载      |
| Workbench 硬编码 | `workbench.desktop.main.js` | 主 Cursor 界面（设置、Composer、菜单等） |
| Agents Window | `workbench.glass.main.js`   | 智能体窗口界面及其内置 Settings（与主设置同源） |
| Automations 界面 | `workbench.anysphere-ui-automations.js` | Cursor 私有自动化界面 bundle（存在则自动补丁） |
| Chats 界面 | `workbench.chats.js` | Cursor 私有 Chats bundle（存在则自动补丁） |
| 扩展界面（anysphere-ui） | `workbench.anysphere-ui.js` | Cursor 私有 Cloud Agents / 插件市场 / 应用发布等大包（存在则自动补丁，当前启用安全子集） |
| 充值/账单界面 | `workbench.xai-commerce-prepaid.js` | Cursor 私有充值/额度/账单 bundle（存在则自动补丁，仅启用高置信 UI 子集） |
| NLS 消息表       | `nls.messages.json`         | 未进入扩展包、写入全局消息表的 Cursor 私有文案     |


**不会**生成或打包 `translations/main.i18n.json`，也不会复制 `vscode.`*、*`ms-vscode.` 等官方内置扩展翻译。

标准 Language Pack 资源**不会**修改 Cursor 安装目录。只有在命令面板打开 **Cursor 汉化管理器** 并点击 **应用汉化补丁** 时，才会写入上述 Workbench / NLS 目标文件；写入前会自动备份，并支持从管理器恢复。

建议 Cursor 版本 **≥ 3.4.17**，当前适配版本为 **3.37.9**（本机实际构建号先后为 **3.36.19**、**3.37.7** 与 **3.37.9**）。补丁规则与 NLS 数据已按 3.37.9 原始 bundle 重扫并补齐，在 3.37.9 原始文件上通过括号平衡、受保护关键字、语法（`node --check`）、JSON 对齐、幂等复应用与卸载/恢复回归验证。

### 适配状态

- Workbench 补丁规则共 **3732** 条，运行时策略过滤后全部 active：
  - 3.37.9 原始文件：desktop 命中 2145 条规则 / 2621 处（变更 228 行），glass 3098 / 4092（313 行），automations 87 / 91（6 行），chats 2 / 2，anysphere-ui 237 / 258（10 行），xai-commerce 127 / 180（3 行）
  - 第七轮以 3.37.9 为基线清零设置→模型页 API Key 区段英文、逐页核对设置页与主界面/glass 残留英文并补齐 NLS 可见项：
    - **设置→模型页 API Key 区段（P1）**：新增 OpenAI / Anthropic / Google / Azure / AWS Bedrock 五个 API Key 区段的标题、说明、占位符与按钮规则（如 “Anthropic API Key”“to use Claude at cost…”“AWS Bedrock team configuration” 等全部中文化）；“Show 46 more” 等折叠按钮同步翻译
    - **设置页与主界面逐页核对（P2）**：新增 `workbench.zh37.models.*`、`workbench.zh37.settings.*`、`workbench.zh37.diag.*`、`workbench.zh37.status.*`、`workbench.zh37.commands.*` 规则，覆盖网络诊断协议列表与日志行、云端智能体空状态提示、状态栏 “尚未统计提交”、命令面板 “Open Chat in 计划 Mode” 以及文件/编辑/查看/终端/帮助菜单、资源管理器侧栏；共新增 236 条规则（批次 A 53、B 122、C 68、D 4，清理冗余/被遮蔽 11 条）
    - **充值/账单界面复核（P3）**：`workbench.xai-commerce-prepaid.js` 保持 127 条规则 / 180 处命中；静态扫描剩余 42 条英文均为 i18next/react-query 内部日志、地址数据（俄罗斯州名）与代码片段，无安全可译用户界面文案；免费账户设置窗未暴露应用内充值/用量入口，未进入升级或支付流程
    - **NLS 剩余可见项（P4）**：新增 59 条规则（资源管理器空状态 `noFolderButEditorsHelp`、Help 菜单 `toggleDevTools`/`openProcessExplorer`/`miOpenProcessExplorerer`、inline diff 按钮、canvas 起始页、locale、trust、vsix 安装策略、扩展加载错误、菜单助记符等）；`data/nls-exact-translations.json` 同步至 2452 条
  - 第六轮以 3.37.9 为基线补齐扩展设置描述、设置长尾与 NLS 可见项：
    - **扩展设置描述清零（P1）**：`data/settings-schema-zh.json` 新增 `descriptions`（**760** 条，覆盖全部当前以英文显示的扩展设置描述，含 rust-analyzer 220、Dart 141、redhat.java 136、sqlite3 57、eslint 40、cursorpyright 34、claude-code 32、remote-ssh 26、LiveServer 22、gradle 13 等）；在设置解析层新增 `settings.schema.descriptions` 规则，按设置 key 在 `parseSettings` 注入中文描述（不修改第三方扩展目录或 manifest），保留 markdown 代码块/链接与 `#设置#` 引用
    - **设置页长尾（P2）**：新增 `enumDescriptions` **74** 组（268 条选项说明，覆盖 rust-analyzer、Dart、redhat.java、eslint、claude-code、cursorpyright、sqlite3、gradle、Vue、mintlify 等）与 `settings.schema.enum-descriptions` 注入规则；`enums` 枚举标签扩充至 **484** 条（新增 202 条，覆盖扩展设置下拉值如 `error`/`warning`/`openFilesOnly`/`standard`/`strict` 等）；扩展分组/子分类标题映射扩充至 **75** 项（新增 Symbols、NDJSON Ingest、Cursor Retrieval、Cursor Agent Host、Markdown Math、Remote - SSH、Remote - WSL），并在 `P6d` 增加 `categorySegments` 分段回退映射（248 项），使 `Rust-analyzer › 导入 › 粒度` 等复合分类路径也中文化
    - **充值/账单界面长尾（P3）**：`workbench.xai-commerce-prepaid.js` 规则由 115 条扩充至 **127** 条（新增 12 条高置信错误提示，如“此操作需要经过身份验证的账单账户”“服务器返回了此适配器无法识别的充值状态”等）；Stripe、地址/州名、i18next 内部 key 与支付逻辑字符串继续保留原文
    - **NLS 剩余可见项（P4）**：新增 hooks 未加载/未保存提示、聊天迁移磁盘空间不足提示、智能体执行超时提示、远程扩展宿主连接错误、Prompt Quality 上传确认说明以及 Airlock 连接/容器/钩子/配置校验文案等 89 条规则；`data/nls-exact-translations.json` 同步至 2403 条
  - 第五轮以 3.37.9 为基线补齐主界面残留、扩展设置与充值/账单界面：
    - **主界面残留清零（P1）**：新增 81 条规则与 76 个安全前缀，覆盖 desktop/glass 标题栏升级按钮、悬停提示、Automations 升级卡片、用量上限 / Get More Usage / 按需额度 / 套餐说明 / 锁定模型选择器 / 通用账户升级入口，以及 glass 云智能体 CTA 变体（Grant Repo Access、Connect Repo、Connect Your Repos、Grant Access、Connect GitHub to join 等加入项目文案）；保留作为逻辑比较值的 switch key 英文
    - **扩展设置标题与子分类（P2）**：`data/settings-schema-zh.json` 标题扩充至 **2601** 条（覆盖全部 1516 个扩展设置 key，含 git、typescript-language-features、css、html、markdown、json、emmet、npm、js-debug、python、eslint、rust-analyzer、Dart、redhat.java、claude-code、volar、sqlite3 等）；在设置解析层新增扩展分组/子分类标题映射（Assist、Cache Priming、Code Completion、Query Editor 等 68 个 manifest `configuration.title` 直译项）；新增 5 个扩展 i18n 翻译文件（TypeScriptTeam.native-preview、ms-python.isort、ms-python.black-formatter、vscjava.vscode-java-debug、vscjava.vscode-java-dependency）
    - **充值/账单界面（P3）**：`workbench.xai-commerce-prepaid.js` 正式纳入补丁目标（定位、备份前缀、目标注册、管理器面板与扫描/提取脚本同步），追加 115 条高置信规则（充值/额度页面按钮、标题、错误提示等）；Stripe、地址/州名、i18next 内部 key 与支付逻辑字符串保持原文
    - **NLS 剩余可见项（P4）**：新增 processExplorerMain、replAccessibilityHelp、inlineDiffAccessibilityHelp、debugExtensionHostAction、extensionHostInspectorRelaunch、extensionMonitor.contribution、extensionProfileService、runtimeExtensionsEditor、startupProfiler、airlockHostTerminals 以及扩展缓存/启用提示等文案；`data/nls-exact-translations.json` 同步至 2321 条
- NLS 消息表规则 **2578** 条：3.37.9 原始文件上 **2578/2578 匹配**、命中 2685 处（14911/14911 对齐）。已支持同一 `module+key` 的**多位置同步替换**。
- 语言包内置翻译资源共 24 个（含本轮新增 5 个扩展 i18n 文件）；内置 Cursor 专用扩展翻译 19 个（3 个含 `package.nls.json` + 16 个从 `package.json` manifest 提取 displayName/description/命令标题/配置说明），46/48 条已翻译（剩余为 `{productName}` 占位符与 `Cursor Agent Host` 技术名）。
- 已纳入补丁目标：`workbench.desktop.main.js`、`workbench.glass.main.js`、`workbench.anysphere-ui-automations.js`、`workbench.chats.js`、`workbench.anysphere-ui.js`（安全子集）、`workbench.xai-commerce-prepaid.js`（安全子集）与 `nls.messages.json`。
- 3.37.9 应用结果：7 份原始备份保留（desktop/glass/automations/chats/anysphere-ui/nls 为 `*.cursor-zh-cn-pack.bak.3.37.9.2026-12-31T02-20-37-565Z`，xai-commerce 为 `*.cursor-zh-cn-pack.bak.3.37.9.2026-12-31T04-01-51-227Z`）；Workbench 应用 3658 条规则 / 7244 处（应用后 target 命中 8027 处、source 命中为 0），NLS 应用 2578 条规则 / 2685 处，应用后 source 命中为 0、幂等复应用无变更。
  - 应用后 SHA-256：desktop `bfc75470fcf3e9437a399931255f76ae34d442bee0f7e2c53900aa10a2aa8540`，glass `d8cb1ebb5003e0d871564b56f7621e94a079b86d29df48035409d1d9fc20eed7`，anysphere-ui-automations `eb7e0adfe8a3cbcd3db796ec061d50a239c9c81efb01282c156fe6ccf0b3991f`，chats `f7676b7fd5042fca54f836ded504be296c11bce6535e0803659f41225139e38b`，anysphere-ui `a551322f623ed0ea0b669e72bd43c27c1fafda70baa700ace52f71e8e31b23af`，xai-commerce `94d21cb5404934e25a8cd011fb66a651e38703f46e944a0e87a5fdeb43910094`，nls.messages.json `375ee10a08abc0e8ea39021bd4cfd9153cf8dcea0ac322acc25d0a3342f2c6cf`

## 基础中文语言包

请先安装官方 VS Code 简体中文语言包

> 注意：同时安装官方简体中文语言包时，Cursor 会把 `out/nls.messages.json` 与语言包合并后缓存到 `%APPDATA%/Cursor/clp/<hash>.zh-cn/`。应用 NLS 补丁后必须清理该 zh-cn 缓存并重启，否则仍会显示旧的合并结果。管理器的 **一键重启并清理 Cursor** 会自动备份并清理 `clp` 下的 zh-cn 缓存；若手动应用补丁，请先关闭 Cursor，再把 `clp` 下的 `*zh-cn*` 目录改名备份后重新启动。

## 安装和启用

下载 `cursor-zh-cn-pack-x.x.x.vsix` 文件在cursor进行安装。

安装后在 Cursor 中：

1. 打开命令面板，运行 `Configure Display Language`
2. 选择 `zh-cn` / `简体中文`
3. 重启 Cursor
4. 打开 **Cursor 汉化管理器**，识别安装目录并 **应用汉化补丁**
5. 使用 **一键重启并清理 Cursor**，然后会自动重新打开（如未重新打开请手动打开）。



## Cursor 汉化管理器

命令面板运行 `Cursor 汉化管理器`，提供一站式流程：

- 自动 / 手动识别 Cursor 安装目录
- 扫描 Workbench（desktop + glass + automations + chats + anysphere-ui）、NLS 消息表、运行时 UI 缓存状态
- **应用汉化补丁**（Workbench + NLS 一并处理）
- **卸载补丁**、分别恢复 Workbench / NLS 备份
- **清理运行时 UI 状态**（`state.vscdb` 中英文界面缓存）
- **一键重启并清理 Cursor**（独立助手：关闭进程 → 清理缓存 → 重启）
- 操作日志与备份列表



### 补丁目标（一次应用，多文件写入）


| 文件            | 路径（相对 `resources/app`）                              |
| ------------- | --------------------------------------------------- |
| 主 Workbench   | `out/vs/workbench/workbench.desktop.main.js`        |
| Agents Window | `out/vs/workbench/workbench.glass.main.js`（存在则自动补丁） |
| Automations 界面 | `out/vs/workbench/workbench.anysphere-ui-automations.js`（存在则自动补丁） |
| Chats 界面 | `out/vs/workbench/workbench.chats.js`（存在则自动补丁） |
| 扩展界面（anysphere-ui） | `out/vs/workbench/workbench.anysphere-ui.js`（存在则自动补丁，安全子集） |
| NLS 消息表       | `out/nls.messages.json`（依赖 `out/nls.keys.json` 索引）  |


若安装目录中不存在 `workbench.glass.main.js`、`workbench.anysphere-ui-automations.js`、`workbench.chats.js` 或 `workbench.anysphere-ui.js`（较旧版本），扩展会跳过对应目标，仅处理存在的 bundle。

### 目录校验

有效 Cursor 根目录需包含：

- `resources/app/package.json`
- `resources/app/out/nls.keys.json`
- `resources/app/out/nls.messages.json`
- `resources/app/out/vs/workbench/workbench.desktop.main.js`

自动识别顺序：已保存配置 → 运行中的 `Cursor.exe` → `PATH` → 注册表 → 常见安装路径。



## 补丁说明

补丁针对 Cursor 私有界面中**未走标准 NLS** 的硬编码文案，例如设置页（General、Models、Indexing、Network、Beta 等）、Composer / Agent 菜单、Agents Window 菜单栏与侧栏、完整性提示改写等。



### 策略要点

- 修改前计算目标文件 SHA-256；首次应用在同目录生成带版本与时间戳的备份
- desktop、glass、automations、chats、anysphere-ui **各自独立备份**（前缀分别为 `workbench.desktop.main.js.cursor-zh-cn-pack.`*、`workbench.glass.main.js.cursor-zh-cn-pack.`*、`workbench.anysphere-ui-automations.js.cursor-zh-cn-pack.`*、`workbench.chats.js.cursor-zh-cn-pack.`* 与 `workbench.anysphere-ui.js.cursor-zh-cn-pack.`*）；NLS 消息表同样独立备份
- 规则按**模块上下文前缀**匹配（如 `label:`、`description:`、`children:` 等 UI 键，或 `settings.`* 上下文块），不做裸词全局替换
- 3.36.4 起对失效的旧规则按新 bundle 重新锚定，并改用最小化的 UI 键值规则，降低压缩符号变化带来的失效率
- 加载时校验每条规则 `source` / `target` **括号结构一致**，避免破坏 bundle 语法
- 应用前校验命中数、变更行数与受保护运行时关键字
- 汉化后会触发 Cursor 完整性校验；扩展会替换相关提示文案，并在可能时抑制误导性的 “installation corrupt” 弹窗

Cursor 升级后 bundle 可能被覆盖或压缩符号变化，需重新扫描并应用补丁。若状态为 **未知** 或 **部分应用**，先确认版本与路径，勿盲目重复写入。

## 维护者：生成与扫描（不一定有用）

默认扫描目录为 `D:\cursor`，可通过环境变量 `CURSOR_ROOT` 或命令行参数覆盖。

### 提取 Cursor 专用扩展翻译

```powershell
npm run extract
# 或
node .\scripts\extract-cursor-nls.mjs D:\cursor
```

产物：

- `translations/extensions/anysphere.cursor-*.i18n.json`、`cursor.cursor-*.i18n.json`、`everysphere.*.i18n.json`
- `reports/untranslated-extensions.json`

对没有 `package.nls.json` 的 Cursor 专用扩展，脚本会从 `package.json` manifest 提取 `displayName`、`description`、命令标题/分类、配置标题与属性说明、视图名称，并写入 `contents.package`（键形如 `displayName`、`commands.<id>.title`、`configuration.<prop>.description`）。运行时会清理旧的 `translations/main.i18n.json` 及非 Cursor 专用扩展翻译，避免与官方语言包冲突。

### 扫描 Workbench 未汉化硬编码

```powershell
npm run scan:workbench
# 或
node .\scripts\scan-workbench-untranslated.mjs D:\cursor
# 扫描其它 bundle（desktop / glass / automations / chats / anysphere-ui）
node .\scripts\scan-workbench-untranslated.mjs D:\cursor --bundle=chats
```

产物（非 desktop bundle 会在文件名后追加 `-glass` / `-automations` / `-chats` / `-anysphere-ui`）：

- `reports/workbench-untranslated.json`
- `reports/workbench-untranslated.md`



### 提取可写入补丁表的 source 候选

```powershell
npm run scan:patch-sources
# 或
node .\scripts\extract-workbench-patch-sources.mjs D:\cursor
# 提取其它 bundle 候选（glass / automations / chats / anysphere-ui）
node .\scripts\extract-workbench-patch-sources.mjs D:\cursor --bundle=anysphere-ui --scope=all --min-confidence=medium
```

产物（非 desktop bundle 会在文件名后追加 `-glass` / `-automations` / `-chats` / `-anysphere-ui`）：

- `reports/workbench-patch-source-candidates.json` / `.md`
- `data/workbench-patches.staging.json`

相关配置：


| 文件                                             | 用途          |
| ---------------------------------------------- | ----------- |
| `data/workbench-untranslated-scan-config.json` | 扫描范围与过滤     |
| `data/workbench-hardcoded-needles.json`        | 重点观察词       |
| `data/workbench-patches.json`                  | 正式补丁替换表     |
| `data/workbench-patch-runtime-policy.json`     | 运行时安全策略     |
| `data/nls-message-patches.json`                | NLS 消息表补丁   |
| `data/nls-exact-translations.json`             | 提取脚本用的精确翻译表 |




## 开发与打包

```powershell
npm install
npm run compile
npm run package
npm run release:build
```


| 命令                      | 说明                                          |
| ----------------------- | ------------------------------------------- |
| `npm run compile`       | 编译 TypeScript 扩展                            |
| `npm run package`       | 生成当前版本 `.vsix`                              |
| `npm run release:build` | 在 `artifacts/release/` 生成 GitHub Release 资产 |
| `npm run build`         | 同步版本 + 提取扩展翻译 + 编译                          |


打包前自动执行 `version:sync`（版本以 `package.json` 为准）。推到 `main` / `master` 时，若提交信息符合发布格式，工作流会自动创建或更新 GitHub Release。

提交信息示例：

```text
v1.2.0
- 支持 Agents Window（workbench.glass.main.js）双 bundle 补丁
- 补充设置页与 NLS 消息表汉化规则
```



## 配置项


| 键                                 | 说明                         | 默认        |
| --------------------------------- | -------------------------- | --------- |
| `cursorZhCn.cursorRoot`           | Cursor 安装根目录，如 `D:\cursor` | 空（由管理器识别） |
| `cursorZhCn.enableWorkbenchPatch` | 是否允许管理器修改 Workbench bundle | `true`    |




## 已知限制

- 远程 Web 内容、API 动态返回、未纳入规则的低置信度硬编码仍可能显示英文
- `workbench.anysphere-ui.js`（9.7 MB 大包）已作为补丁目标，但当前只启用高置信安全子集（237 条规则命中 / 258 处），其余候选（插件市场/设置长尾、内嵌第三方库文案等）留待后续批次
- `workbench.xai-commerce-prepaid.js`（1.26 MB，支付/充值/Stripe 内嵌组件）当前启用安全子集（127 条规则 / 180 处），翻译高置信 Cursor 自有充值/额度 UI 与错误提示；Stripe 组件、地址/州名、i18next 内部 key、connect-web/i18next/formatjs 内部日志与支付逻辑字符串保留原文，剩余长尾文案需在真实账单页面逐项核对后再补
- 3.37.9 下设置各页（通用/智能体/云端智能体/模型/语音/源代码管理/浏览器与网络/代码智能/Beta 功能/自定义）与主界面已逐页核对（第七轮复核模型页 API Key 区段与主界面/glass 残留英文）；仍保留的英文主要是品牌名与技术标识（Grok Build、GitHub/GitLab、Slack、MCP、HTTP/VPN、PR、Tab、Ctrl+Enter、localhost、模型名、`.cursorignore`/`.gitignore` 等）以及用户自己的技能/规则内容
- 原生 VS Code 设置编辑器：核心设置与扩展设置的标题、分组/子分类标题、描述、选项说明与枚举标签均已通过运行时注入翻译（`data/settings-schema-zh.json` 的 titles 2601 / categories 188 / categorySegments 248 / descriptions 760 / enumDescriptions 74 / enums 484）。**未修改第三方扩展目录或 manifest**；仍保留英文的包括：品牌/技术标识（rust-analyzer、Dart、Git、JS/TS、ESLint、Python、Cargo/Cfg/Lru/Rustc/Rustfmt、SQLite3 Editor 等扩展名前缀与分类名）、语言自名（Deutsch/español/中文(简体) 等语言选择器）、部分技术型枚举原值（如 `crate`、`ES2020`、`npm`、`chrome:PrivateMode`、调试引擎扩展 ID）以及未安装/未激活扩展的设置描述
- 扩展设置子分类（`configuration.title`）采用静态映射表翻译（75 项），未覆盖的自定义/第三方扩展标题仍会显示英文；扩展名称（rust-analyzer、SQLite3 Editor、TypeScript 7 等）作为品牌名保留
- NLS 中仍有约 1.2 万条未纳入规则的英文消息，绝大多数为 VS Code 基础模块（由官方 zh-hans 语言包覆盖）或 Cursor 开发者/测试专用命令、内部日志与错误；仍可见的 Airlock/SpaceX 模式以外的少量长尾可按需继续补
- `nextUpgrade()` 远端文案（Premium 套餐名与说明）本机无缓存且无法在不借助认证 API 的情况下复核，当前本地映射规则仍生效；远端文案变化时需同步更新映射
- 命令面板已隐藏英文原始命令副标题（alias），英文 alias 仍可用于搜索匹配；仍有个别英文命令标题来自扩展或未本地化模块（如扩展命令）
- Grok Build glass 主屏右上角的 `Upgrade` 按钮本轮已定位并翻译（`super(vYn,"Upgrade")` / `super(hZt,"Upgrade")`）；更名引导卡轮播中的 `INP p75`、`x` 为技术指标保留原文
- 部分内置 Cursor 扩展没有 `package.nls.json`，已从 manifest 提取并生成 `contents.package` 翻译；但 Cursor/VS Code 标准 manifest 本地化只替换 `%key%` 占位符，字面量 manifest 文案需后续通过占位符或运行时补丁才能实际生效
- desktop 与 glass 压缩符号不同，部分 UI 需分别维护规则；当前已通过最小化 UI 键值规则减少对压缩符号的依赖
- 补丁依赖当前 Cursor 版本的 bundle 结构，Cursor 升级后需要重新扫描、重锚并应用补丁
- 修改安装目录文件可能触发 Cursor 完整性提示；按管理器流程应用补丁即可，一般可忽略或选择「不再显示」



## 汉化管理器界面展示

![](docs/imges/2.png)