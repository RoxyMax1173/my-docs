# 我的技术文档

马轩（RoxyMax1173）的 MkDocs Material 文档站，用于练习 Markdown 文档编写、GitHub Actions 自动构建和 GitHub Pages 部署。

- 网站地址：https://RoxyMax1173.github.io/my-docs/
- 个人实验报告：[report/README.md](report/README.md)
- 仓库地址：https://github.com/RoxyMax1173/my-docs

## 本地预览

```bash
python -m venv .venv
python -m pip install -r requirements.txt
python -m mkdocs serve
```

本地构建并严格检查：

```bash
python -m mkdocs build --strict
```

## 自动部署

推送到 `main` 且修改 `docs/`、`mkdocs.yml`、`requirements.txt` 或工作流时，GitHub Actions 自动构建并部署到 GitHub Pages。
