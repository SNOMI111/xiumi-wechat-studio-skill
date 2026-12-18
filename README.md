# 秀米推文工作台 · Xiumi WeChat Studio

一个给 DeepSeek Harness（DSH）用的微信公众号推文排版插件，同时也是一个可被 Agent 读取的 Skill：仓库根目录的 [`SKILL.md`](SKILL.md) 说明如何安装、使用和排障，`client.js` / `host/` 则是可运行的全部源码。

左边改文案，中间看手机预览，右边换模板、逐项体检；完成后用「秀米排版桥」把带内联样式和图片的排版写进空白秀米图文。

![工作台主界面](assets/screenshots/main-ui.png)

## 功能

- **三栏工作台**：12 个块级编辑器、手机预览、自动保存（约 0.3 秒防抖）。
- **31 套内置模板**：6 套原创（朱砂、青瓷、墨蓝、晨光、松烟、绯桃）+ 25 套 [md-wechat](https://github.com/laogou717/md-wechat)（MIT）开源主题的自适应版本；可搜索、立即套用，不改文案。
- **「我的模板」**：粘贴 HTML 或选择 `.html` 文件，自动识别主色 / 页面底色 / 对齐 / 版式骨架，可勾选 **删去原模板中的图片**，生成可套用的自定义模板；原模板文字、链接、脚本和图片不会被保存。
- **多条副标题**（最多 6 条）、**排版微调**（字号、行高、段间空行、文本框 / 图片圆角等 10 项）与 **自动分节**（识别短标题；没有标题时按主题生成「第 X 部分 · …」）。
- **Word + 图片 zip 导入**：识别 `（图一）` / `（图2）` 等占位，用 `图一.jpg`… 替换；支持中文数字、GBK 文件名 zip；略过文首投稿信息表。
- **18 项规范体检**：文本框、显式空行、内联字号 / 行距 / 字体、图注、人工署名、可选二维码、错别字除外的提醒等；支持定位到待办。
- **导出与复制**：独立 HTML、带样式的富文本、纯文案。
- **秀米免费模板目录**：搜索秀米公开「风格排版」的免费模板，只记为参考（不代登录、不假装套用）。
- **排版桥送入秀米**：保留字体、颜色、图片、署名占位与末尾标记；失败不会静默假成功。
- **10 个 Agent 工具**：`wechat_layout_state`、`set_template`、`set_block`、`add_block`、`delete_block`、`set_meta`、`auto_sections`、`check`、`free_templates`、`import_docx`。

![多条副标题与排版微调](assets/screenshots/subtitles-tweaks.png)

![自动分节](assets/screenshots/auto-sections.png)

## 安装（DeepSeek Harness）

要求 Node.js **≥ 20**；在 DSH `0.3.0-rc.3` 的 Web GUI 实测。Windows / macOS / Linux 的 DSH 桌面或 Web 版均可尝试，但只在 Windows 上做过完整 UI 与秀米实测。

1. 把本仓库克隆或下载到本地，例如 `git clone https://github.com/<你>/xiumi-wechat-studio.git`。
2. 在 DSH 的 **插件** 页面点 **添加插件**，选择这个仓库目录；或在有插件管理工具的会话里把本地目录安装 / 启用为 bundle。DSH 读出的是仓库根的 `package.json`、`cordis.patch.yml`、`index.mjs` 与 `client.js`。
3. 启用「秀米推文工作台」，刷新 DSH 页面；左侧栏出现 **秀米排版**。
4. 数据默认保存在 `%USERPROFILE%\.dsh\xiumi-wechat-studio\`（可用 `XIUMI_WECHAT_HOME` 改到测试目录）。卸载插件不会删除本机内容。

> 想把它作为 Agent Skill 给其他支持 `SKILL.md` 的 Agent 使用：把仓库目录加入 skills 路径即可读取根目录的 `SKILL.md`；要在 DSH 里真正打开工作台，仍需上面的插件安装步骤。

## 快速开始

1. 左栏先导入你的 Word（可同时选图片 `.zip`），或直接在示例里改文案；所有修改自动保存。
2. 右栏「模板」里选一套版式；想加自己的模板，点 **我的模板 → 添加模板**。
3. 需要的话用「自动分节」「排版微调」；体检页把待完善项排在前面，点待办可跳到对应输入框。
4. 点顶栏 **送入秀米**，弹出「把排版送进秀米」窗口；第一次先按窗口里的方法把 **「秀米排版桥」** 加到浏览器书签（见下）。
5. 在弹窗里点 **复制排版并打开秀米**：工作台先保存、把富文本复制到剪贴板，然后打开空白秀米图文；如果新标签被浏览器拦截，会在当前标签打开（地址栏会变成 `xiumi.us`）。
6. 在秀米页点书签 **秀米排版桥**。如果底部提示 **请按一次 Ctrl+V**，按一次即可（剪贴板里已经有排版）。成功时底部出现「✓ 排版已送入秀米编辑器 / 撤销本次送入 / 关闭」。完成后退回 DSH 即可，内容已保存。

### 排版桥与 `javascript:` 书签

- 把弹窗里的 **秀米排版桥** 按钮拖到浏览器书签栏（看不到书签栏按 `Ctrl+Shift+B`）。拖动时插件会把带 `javascript:` 前缀的完整地址显式写入拖拽数据；**不要**把代码粘到浏览器顶部地址栏，Chrome / Edge 会删掉 `javascript:` 并当搜索词处理。书签可改名，但不要改网址。
- 如果浏览器仍会删 `javascript:`，用弹窗里的 **下载书签文件（.html）**：打开 Edge 收藏夹管理器（`Ctrl+Shift+O`）→ 导入收藏夹 → 选这个文件。书签里会直接带正确代码，无需手输。
- 书签是一个真实 `javascript:` 链接，网址已经过 `encodeURIComponent`；只在秀米编辑页手动点击时运行。也可以点「复制书签代码（含 javascript:）」到书签管理器的「网址 / URL」栏。
- **每次** 点「送入秀米」都会先打开排版桥说明窗口，顶栏的 ⓘ 也随时可重开。
- **新版 Chrome / Edge 会在跨站跳转时清空 `window.name`**，所以从 1.4.2 起，「送入秀米」在导航前会先把富文本写进剪贴板；到秀米后，书签读不到 `window.name` 时会提示按一次 `Ctrl+V`，这时按一次就好。如果仍提示「剪贴板里没有排版」，回 DSH 点「复制排版」再回秀米按 `Ctrl+V` 即可。
- 书签只写入**新建的空白正文**，不会覆盖已套模板或有多个文字格的文章。想在秀米模板里填字，用「复制纯文案」在已套用的模板里逐格替换。

更完整的故障排查见 [`references/BRIDGE_TROUBLESHOOTING.md`](references/BRIDGE_TROUBLESHOOTING.md)。

## 添加自己的模板

打开「模板」→「我的模板 · 添加模板」：

1. 粘贴从秀米 / 135 编辑器 / 网页复制的模板 HTML，或点「选择 .html 文件」；填写名称。
2. 默认勾选 **删去原模板中的图片（推荐）**：解析前先删除 `<img>`、`<picture>` 和 CSS 背景图，避免水印、占位图或原图干扰正文排版。取消勾选时也只提取配色与版式，不会把外部图片复制进新模板。
3. 点 **解析并添加模板**：自动识别主色、底色、居左 / 居中对齐，并按主色色相选一套骨架（红 → 朱砂、橙 → 晨光、绿 → 青瓷、蓝 → 墨蓝、粉 → 绯桃、黑白 → 松烟）。
4. 新模板出现在「我的模板」并自动套用；卡片左上角可删除，删掉正在使用的模板会切回「朱砂」。自定义模板保存在本机 `custom-templates.json`，最多 50 个、单个 HTML 最多 3MB。

自适应得到的是 **配色 + 工作台统一规范（字体、字号、文本框、空行）的版式**，不是原模板复杂 HTML/CSS 的 1:1 复刻；字号等细节仍可在「排版微调」里改。

## 数据、隐私与边界

- 文案、Word、图片只在本机内存与本机数据目录处理；不收集秀米账号、密码、Cookie 或 Token，不向第三方上报内容。
- 唯一主动联网是读取秀米公开的免费模板列表与封面图（结果缓存约 6 小时）；秀米接口不是稳定 API，目录可能不全或改版。
- 排版桥由浏览器书签在本地执行：排版 HTML 先进入本机剪贴板，也可能放在当前 / 新标签页的 `window.name` 里（`{xwpBridge:1, html, text, title, at}`），只交给当前这个秀米标签页，不上传任何第三方。
- 不代做秀米登录、保存、发布；最后仍需在秀米里预览并保存。自动体检不检查错别字、语病、事实与图片清晰度。
- 25 套开源主题来自 md-wechat（MIT），Word / ZIP 解析来自 dsh-xiumi-studio（MIT），详见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。秀米、微信公众号名称与秀米模板的版权归各自权利人。

## 仓库结构

```text
.
├─ SKILL.md                  Agent Skill 入口（适用场景、流程、关键约束）
├─ index.mjs                 DSH Host 入口：/wechat-layout 路由 + 10 个工具
├─ client.js                 DSH Web 主界面（React.createElement；无独立构建）
├─ package.json / cordis.patch.yml / icon.svg / locale/
├─ host/
│  ├─ templates.mjs / open-themes.mjs   31 套模板 + 自定义模板注册表
│  ├─ render.mjs                        唯一渲染源 + 纯文本 / 独立 HTML 导出
│  ├─ checks.mjs                        18 项规范检查
│  ├─ store.mjs                         项目、素材、自定义模板的原子存储
│  ├─ importer.mjs / docx.mjs / zip.mjs / figures.mjs   Word + 图片 zip 导入
│  ├─ sections.mjs                      自动分节启发式
│  ├─ template-import.mjs               HTML 模板自适应
│  ├─ xiumi-free.mjs                    秀米公开免费模板目录
│  ├─ bridge.mjs                        排版桥 bookmarklet 源码
│  ├─ routes.mjs                        同源本机 HTTP API
│  └─ tools.mjs                         wechat_layout_* Agent 工具
├─ seed/                    示例插图
├─ tests/                   Node 内置测试与 docx / zip fixtures
├─ docs/                    完整开发记录（DEVELOPMENT_LOG.md）
├─ references/              Agent 手册、桥排障、架构
└─ assets/screenshots/      README 截图
```

## 测试

```bash
node --test --test-isolation=none tests/unit.test.mjs
```

共 **24 项**（联网的秀米免费目录测试默认跳过；`XIUMI_LIVE_TEST=1 node --test --test-isolation=none tests/unit.test.mjs` 可全部通过）。测试覆盖 31 套模板的规范、18 项体检、块规范化、Word 与图片 zip、模板 HTML 自适应、多副标题、微调、自动分节、HTTP API 同源校验、上传 / 导出 / 导入与排版桥边界。GitHub Actions 会在 push / PR 时跑同样的测试。

更细的历史验证、边界和未验证事项见 [`docs/DEVELOPMENT_LOG.md`](docs/DEVELOPMENT_LOG.md)；修改插件前先读 [`references/ARCHITECTURE.md`](references/ARCHITECTURE.md) 与 [`references/AGENT_PLAYBOOK.md`](references/AGENT_PLAYBOOK.md)。

## 许可

[MIT](LICENSE) © 2026 xiumi-wechat-studio contributors。第三方组件与许可见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
