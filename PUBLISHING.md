# 上传到 GitHub

这个目录已经是一个可直接发布的仓库内容（包含 `SKILL.md`、DSH 插件源码、测试、截图、`.github/workflows/test.yml` 与 `.gitignore`），**不要**把本地 DSH 数据目录（`project.json`、`assets/`、`custom-templates.json`）放进仓库。

## 方式 A：Git 命令行

在 GitHub 新建一个空仓库（不要勾选初始化 README / .gitignore / License，避免冲突），然后：

```bash
cd xiumi-wechat-studio-skill
git init -b main
git add .
git status                 # 确认没有 project.json / .env / 你的本地稿件
git commit -m "feat: xiumi-wechat-studio skill v1.4.2"
git remote add origin https://github.com/<你的账号>/xiumi-wechat-studio.git
git push -u origin main
```

## 方式 B：GitHub 网页上传

1. GitHub → New repository → 输入仓库名（例如 `xiumi-wechat-studio`）→ Create。
2. 解压发布 zip 后，把 `xiumi-wechat-studio-skill` 目录里的**全部内容**（含 `.gitignore`、`.github`）上传 / 拖入仓库根目录。
3. 确认根目录能看到 `SKILL.md`、`README.md`、`package.json`、`index.mjs`、`client.js`，然后 Commit。

## 建议填写

- Description：`秀米推文工作台：DeepSeek Harness 公众号排版插件 + Agent Skill`
- Topics：`deepseek-harness`, `dsh-plugin`, `agent-skill`, `wechat`, `xiumi`, `typesetting`
- README 会展示 `assets/screenshots/` 里的示例截图；它们只使用公开示例文案，不含个人稿件。

## 发布后

- GitHub Actions 的 `test` workflow 会自动在 Node 20 / 22 上跑 `tests/unit.test.mjs`（不联网，1 项联网用例自动 skip，退出码仍为 0）。
- 在 DSH 中安装：克隆仓库 → 插件页选择本地目录 → 启用 → 刷新页面 → 左栏「秀米排版」。
- 版本标签建议：`v1.4.2`。
