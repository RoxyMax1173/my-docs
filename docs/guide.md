# 使用指南

1. 修改 `docs/` 目录中的 Markdown 文件。
2. 在本地预览并检查页面及链接。
3. 提交修改并推送到 `main` 分支。
4. 在 Actions 页面查看构建与部署状态。
5. 打开网站检查内容是否更新。

## 常用命令

```bash
python -m mkdocs serve
python -m mkdocs build --strict
```

## 本地预览

| 步骤 | 命令或操作 | 目的 |
| --- | --- | --- |
| 创建环境 | `python -m venv .venv` | 隔离依赖 |
| 安装依赖 | `python -m pip install -r requirements.txt` | 安装 MkDocs Material |
| 本地预览 | `python -m mkdocs serve` | 检查页面和链接 |
| 严格构建 | `python -m mkdocs build --strict` | 提前发现警告 |

更多说明见[关于本项目](about.md)和[API 参考](api.md)。
