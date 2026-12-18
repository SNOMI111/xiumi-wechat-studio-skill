---
name: xiumi-wechat-studio
description: 安装、使用、排障或修改 DeepSeek Harness 的「秀米推文工作台」插件：在 DSH 三栏界面编辑公众号推文、套用 31 套内置或 HTML 自动适配的「我的模板」（可删原模板图）、导入 Word + 图片 zip、自动分节、排版微调、18 项体检、导出，并用排版桥把富文本送进空白秀米图文。也适用于 Edge 拦截新标签、排版桥书签缺 javascript:、window.name 被清空、Ctrl+V 剪贴板提示等问题的排查。
---

# 秀米推文工作台 · Xiumi WeChat Studio

本仓库同时是：

1. 一个 **DeepSeek Harness（DSH）本地插件 bundle**（`package.json`、`cordis.patch.yml`、`index.mjs`、`client.js`、`host/`）；
2. 一个 **Agent Skill**（本文件 + `references/`）。

功能、安装与数据目录见 `README.md`；完整历史验证在 `docs/DEVELOPMENT_LOG.md`。需要改动代码、定位接口或判断回归风险时，先读 `references/ARCHITECTURE.md`。

## 适用场景

- 用户要制作 / 修改公众号推文、套模板、导入 Word 和图片包、分节、调字号、体检。
- 用户说「送入秀米」「排版桥」「秀米排版桥」「点书签报错」「新标签被拦截」「剪贴板里没有排版」。
- 用户要添加自己的 HTML 模板，或要删去原模板的图片。
- 用户要审查、修复、测试或发布这个 DSH 插件 / Skill。

## 硬约束（先看）

- **不要重置用户的稿件。** 作品存于 `%USERPROFILE%\.dsh\xiumi-wechat-studio\project.json`（可用 `XIUMI_WECHAT_HOME` 改）。除非用户明确要求「新建空白推文」，不要调用 `POST /wechat-layout/api/new`、不要覆盖 `project.json`、不要清空 `assets/`。
- 动笔前先读当前状态；界面通过 `GET /wechat-layout/api/state` 取得 `project`、`templates`、`checks`、`previewHtml` 等。界面与 10 个 `wechat_layout_*` 工具共用同一份项目文件。
- 不猜测秀米账号密码、Cookie、Token；不绕过登录、人机验证或访问控制。不把用户稿件 / 图片上传到第三方；唯一主动联网是秀米公开的免费模板目录。
- 修改后必须：`node --check client.js` 与每个改过的 host 模块 → 跑完整单测 → 如改到 Host / 客户端还要重新加载插件并实际看页面与状态。测试使用临时 home（`XIUMI_WECHAT_HOME`），不要对真实项目做破坏性测试；**不要用真实稿件做「新建」类测试**。
- 排版桥的 `javascript:` 前缀、剪贴板通道、弹窗拦截兜底是用户反复踩过的坑。改这些代码前读 `references/BRIDGE_TROUBLESHOOTING.md`，不要凭直觉简化掉。

## 安装 / 启用（DSH）

1. 克隆仓库到本机；仓库根目录就是可加载的 DSH bundle。
2. 在 DSH 的插件页选择「添加插件」并指向该目录（或按 DSH 文档安装本地 bundle）；启用 `xiumi-wechat-studio`。
3. 刷新 DSH 页面；左侧栏出现 **秀米排版** 即成功。数据目录自动建于 `~/.dsh/xiumi-wechat-studio/`。

给支持 `SKILL.md` 的 Agent 使用时，把仓库目录放进 skills 搜索路径；但要实际显示三栏工作台，仍需上面的 DSH 插件启用步骤。

## 日常操作（界面）

1. **导入**：顶栏「导入图文」或左栏按钮 → 选 `.docx`，可同时选图片 `.zip`（`图一.jpg`、`图二.png`… 会替换正文的 `（图~）` / `（图2）` 占位）。读取文首投稿信息表时自动略过；没有署名会留橙色【请人工署名】提示；旧二维码不沿用。
2. **内容**：左栏改标题 / 多条副标题（最多 6）/ 块文字 / 图片。顶栏「自动分节」会给无标题文章加「第 X 部分 · …」，已有标题会升级短标题；行为说明在 `README.md`。
3. **版式**：右栏「模板」31 套：6 套原创 + 25 套 md-wechat（MIT）开源主题。点卡片即切换，不改文案。
4. **我的模板**：右栏「模板」→「添加模板」→ 粘贴 HTML 或选择 `.html`（≤3MB）→ 填名字 → 默认勾选「删去原模板中的图片」→「解析并添加模板」。自动识别主色、底色、居中 / 左对齐和骨架（红→朱砂、橙→晨光、绿→青瓷、蓝→墨蓝、粉→绯桃、黑白→松烟），生成并套用 `group:'custom'` 卡片。最多 50 个；删除正在使用会切回朱砂；文件是本机 `custom-templates.json`，不保存原 HTML / 图片。
5. **微调 / 体检**：排版微调 8 个滑杆 + 2 个圆角输入（titleSize、bodySize、lineHeight、headingSize、captionSize、signatureSize、blankGap、boxPadding、boxRadius、imageRadius）；体检 18 项，待完善排在前面，点待办会定位。二维码可选；人工署名和缺少图注等仍必须处理。
6. **导出**：`导出 HTML`（内联样式、data URL 图片）、`复制排版`（富文本 + 纯文本）、`复制纯文案`（秀米模板逐格填字用）。

## 送入秀米的正确顺序（1.4.2）

1. 点顶栏 **送入秀米**。**每次** 都会先弹出「把排版送进秀米」窗口（顶栏 ⓘ 也可打开）；不要以为窗口消失是 bug。
2. 第一次：把弹窗里的 **秀米排版桥** 拖到书签栏；或点「下载书签文件（.html）」后在 Edge 收藏夹管理器（`Ctrl+Shift+O`）→ 导入收藏夹 → 选它；或点「复制书签代码（含 javascript:）」在书签管理器新建书签，把整段放进 **网址 / URL** 栏（不是顶部地址栏！）。浏览器会把地址栏里的 `javascript:` 删掉并当搜索词。
3. 点窗口里的 **复制排版并打开秀米**：工作台先 `ensureLatestSaved()` → `/export?mode=copy` → **`writeRichClipboard`**（4 秒超时保护）；再尝试 `window.open('about:blank')`，被拦或异常就 `window.location.href = XIUMI_NEW_URL` 同标签打开。**必须保留“先写剪贴板、后导航”的顺序**：新版 Chrome / Edge 会在跨站导航时清空 `window.name`。
4. 到秀米新图文页（空白正文）点书签。
   - 若 `window.name` 里的 `{xwpBridge:1, html, text, title, at}` 还在，直接写入并成功条出现。
   - 若被浏览器清空，书签底部显示「秀米排版桥：请按一次 Ctrl+V」；**按一次 Ctrl+V**，`onPaste` 会从 `clipboardData.getData('text/html')` 读出 `data-xwp-root="1"` 的排版写入。剪贴板已经在第 3 步写好。
   - 若弹出「剪贴板里没有…」：回 DSH 点「复制排版」（或「仅复制富文本」），回秀米点书签、按 `Ctrl+V`。在另一个标签页手动打开秀米也会走这条。
   - 若「没有找到可写入的空白正文格」：先新建空白图文（不要套模板），或用「复制纯文案」去秀米模板逐格填字。
5. 成功时底部条为「✓ 排版已送入秀米编辑器 / 撤销本次送入 / 关闭」。提示按 Ctrl+V 时**不要再指望**同标签自动带入；如果仍失败，查 `references/BRIDGE_TROUBLESHOOTING.md`。

当前常量与标记：`XIUMI_NEW_URL = 'https://xiumi.us/studio/v5/paper'`；`BRIDGE_HREF = 'javascript:' + encodeURIComponent(BRIDGE_SOURCE)`（约 9,417 字符）；标记是 `data-xwp-root="1"`；排版对象是 `window.name` 的 JSON `{xwpBridge:1,html,text,title,at}`。`window.name` 在成功写入后清空。

## 关键实现点（修改前读）

- **`client.js`**：用 `React.createElement`（无 JSX、无独立构建）。`handleBridge` 是「送入秀米」核心；排版桥弹窗每次由 `requestBridge` 打开（不要重新引入 localStorage 跳过）；`handleBookmarkletDragStart` 把完整 `bridgeHref` 显式写入 `text/uri-list` / `text/plain` / `text/html`；`copyBookmarkletCode` 校验 `/^javascript:/i`；`downloadBookmarkFile` 生成 Netscape 书签文件。
- **`host/bridge.mjs`**：bookmarklet 源码 + `BRIDGE_HREF`。`apply(html)` 只写新建空白正文（`findTarget` 失败时拒绝覆盖）；成功条、撤销、关闭；没有 `window.name` payload 时 `armPaste()` 监听一次捕获阶段 paste，读取 `text/html`。改逻辑需保持自包含、无外部依赖。
- **`host/template-import.mjs`**：`templateFromHtml(rawHtml,{name,removeImages})` 只提取颜色 / 对齐 / motif；不存原文、脚本、链接或图片；`removeImages` 仅在解析前剥离 `<img>` / `<picture>` / 背景图。生成 `id:'custom-…'`、`group:'custom'` 的模板。路由：`POST /wechat-layout/api/templates/import-html`（保存、设置为当前、返回 state）与 `/templates/delete`（删除，必要时切回 zhusha）。
- **`host/store.mjs`**：`project.json` 归一化前 `syncCustomTemplates()`；`custom-templates.json` 存在同一数据目录；`setCustomTemplates()` 注册。读 / 归一化项目时必须保持这条链路，否则重启后自定义模板会被 `normalizeProject` 丢掉。
- **`host/templates.mjs`**：`TEMPLATES` 31 套固定内置；`CUSTOM_TEMPLATES` 动态；`getTemplate` 先内置后自定义；`statePayload.templates` 应为 `[...templateSummaries(), ...customTemplateSummaries()]`。`render.mjs` 的 `motifOf` 支持内置与自定义共用的 6 套 `motif`。
- **`host/routes.mjs`**：只接受 loopback + 同源；接口前缀 `/wechat-layout/api`（`/state`、`/project`、`/export`、`/upload`、`/import-docx`、`/import-package`、`/auto-sections`、`/templates/import-html`、`/templates/delete`、`/xiumi/free` 等）。
- **`host/checks.mjs` / `render.mjs`**：18 项规范检查和唯一渲染源；改动文字块或样式时同时更新单测与样例检查（默认示例应 17/18，只有人工署名待办；不附二维码不算失败）。
- **版本数据**：`package.json`、`README.md`、`locale/*.json`、`docs/DEVELOPMENT_LOG.md` 一起更新；最近已到 **1.4.2**（24 项测试）。

## 验证

```bash
node --check client.js
node --test --test-isolation=none tests/unit.test.mjs
XIUMI_LIVE_TEST=1 node --test --test-isolation=none tests/unit.test.mjs   # 含真实秀米免费目录联网测试
```

预期：**24 tests / 24 pass**（不设 `XIUMI_LIVE_TEST` 时 1 项 skip）。测试在临时 `XIUMI_WECHAT_HOME` 下跑，不会碰真实数据。改完 Host：在 DSH 重新加载插件（`plugin_manager set_plugin` 或插件页开关）、刷新页面，再打开「秀米排版」验证 `project.title`、模板数和 15 块等内容没丢；改客户端后必须刷新页面或由 DSH 重新加载。

## 参考文件

| 需要什么 | 先读 |
|---|---|
| 安装、功能、日常使用、隐私边界、许可 | [`README.md`](README.md) |
| 排版桥 / Edge / 书签 / 剪贴板故障树与改动注意 | [`references/BRIDGE_TROUBLESHOOTING.md`](references/BRIDGE_TROUBLESHOOTING.md) |
| 模块 / 数据 / API / 尺寸与不变量 | [`references/ARCHITECTURE.md`](references/ARCHITECTURE.md) |
| Agent 的任务路由、改代码步骤、验证清单 | [`references/AGENT_PLAYBOOK.md`](references/AGENT_PLAYBOOK.md) |
| 完整需求与历史验收记录（含未验证边界） | [`docs/DEVELOPMENT_LOG.md`](docs/DEVELOPMENT_LOG.md) |
| 第三方来源 / MIT / 版权 | [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) |
