# 关于本项目

## 项目目标

实现从 Markdown 文档到公开网站的自动化发布，理解源码、构建产物、工作流和托管网站之间的关系。

## 技术组成

| 工具 | 作用 |
| --- | --- |
| Markdown | 编写文档内容 |
| MkDocs Material | 将文档构建成静态网站 |
| GitHub Actions | 自动执行安装、构建和部署 |
| GitHub Pages | 托管并提供网站访问地址 |

## 工作流程

1. 修改 `docs/` 目录中的 Markdown 文件。
2. 提交并推送到 `main` 分支。
3. GitHub Actions 自动构建 `site/` 并部署到 GitHub Pages。
4. 在浏览器访问网站，确认内容已经更新。

返回[首页](index.md)。
