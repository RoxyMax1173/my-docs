# 实践项目2：个人实验报告

## 1. 基本信息

- GitHub 登录名：RoxyMax1173
- 个人仓库地址：https://github.com/RoxyMax1173/my-docs
- 最终网站地址：https://roxymax1173.github.io/my-docs/
- 首次成功 Actions 运行：https://github.com/RoxyMax1173/my-docs/actions/runs/49997832518
- 第二次自动部署运行：https://github.com/RoxyMax1173/my-docs/actions/runs/49998087785

## 2. 实践过程与关键截图

### 2.1 仓库创建

在 GitHub 个人账号下创建公开仓库 `my-docs`，默认分支为 `main`。仓库包含文档源码、MkDocs 配置、GitHub Actions 工作流和个人实验报告。

![个人仓库](images/01-repository.png)

### 2.2 项目结构与 MkDocs 配置

项目结构：

```text
my-docs/
├── .github/workflows/deploy.yml
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── report/
│   ├── README.md
│   └── images/
├── mkdocs.yml
├── requirements.txt
└── .gitignore
```

`mkdocs.yml` 使用 `mkdocs-material` 主题，并配置四个导航页面：首页、关于、使用指南和 API 参考。`docs/` 是 Markdown 源文件，`site/` 是 MkDocs 构建出的静态站点，`site/` 不提交到 Git。

### 2.3 本地构建或预览

本地使用以下命令检查站点：

```bash
python -m venv .venv
python -m pip install -r requirements.txt
python -m mkdocs build --strict
python -m mkdocs serve
```

`mkdocs build --strict` 用于把警告当作错误，提前发现导航、链接或配置问题。`mkdocs serve` 用于在浏览器预览四个页面。

### 2.4 Pages 设置

个人仓库 Settings → Pages → Build and deployment → Source 选择 GitHub Actions。站点由工作流中的 `actions/upload-pages-artifact@v4` 和 `actions/deploy-pages@v4` 部署，不需要创建 `gh-pages` 分支。

### 2.5 Actions 首次构建和部署

工作流第一次运行时，由于 Pages 还没有启用，`Configure Pages` 步骤失败；在仓库设置中启用 GitHub Actions 作为 Pages 来源后，重新运行成功。首次成功的运行记录：

![Actions 运行记录](images/02-actions.png)

首次成功运行显示 `build` 和 `deploy` 均成功，网站地址由部署步骤输出。

### 2.6 网站访问与四页导航检查

打开 https://roxymax1173.github.io/my-docs/，检查首页、关于、使用指南和 API 参考四个页面的导航、表格、代码块和链接。

![网站首页](images/03-site.png)

### 2.7 第二次推送与自动更新验证

修改 `docs/index.md`，在页面末尾增加：

```text
自动部署验证：这是我第二次推送后更新的内容。
```

提交后没有手动点击部署，推送自动触发新的 Actions 运行并成功。对应提交：

https://github.com/RoxyMax1173/my-docs/commit/2e44a8b9fe2c0d9e4b99ba341c74a48b6d029a58

对应 Actions 运行：

https://github.com/RoxyMax1173/my-docs/actions/runs/49998087785

![第二次运行](images/04-second-run.png)

刷新网站后可以看到新增文字，说明文档修改、自动构建和部署已经串联。

## 3. 问题与解决

1. 第一次 push 后，`Configure Pages` 步骤失败。查看日志后确认是 Pages 尚未启用；在 Settings → Pages 将 Source 设为 GitHub Actions 后重新运行，`build` 和 `deploy` 均通过。
2. 首次提交是逐个文件上传，多个 push 同时触发工作流时，较早的运行被 concurrency 机制取消。最终以最后一次完整提交的运行（`49997832518`）为准，后续第二次推送（`49998087785`）稳定成功。
3. 修改 `report/README.md` 不会触发工作流，因为工作流 `paths` 只包含 `docs/**`、`mkdocs.yml`、`requirements.txt` 和 `.github/workflows/deploy.yml`，这是预期行为。

## 4. 原理理解

1. `docs/` 和 `site/` 各保存什么？为什么不用手工修改 `site/`？
   - `docs/` 保存 Markdown 源文件、导航内容和配置；`site/` 是 MkDocs 生成的 HTML、CSS、JS 等静态产物。手工修改 `site/` 会在下一次构建时被覆盖，应该修改源文件后重新构建。
2. 本次工作流在什么情况下自动运行？
   - push 到 `main` 且修改 `docs/**`、`mkdocs.yml`、`requirements.txt` 或 `.github/workflows/deploy.yml` 时运行；也支持 `workflow_dispatch` 手动运行。
3. `build` 与 `deploy` 两个任务有什么区别？
   - `build` 检出源码、安装 Python 依赖、执行 `mkdocs build --strict` 并上传 `site/` 产物；`deploy` 依赖 `build`，使用 Pages 权限把产物发布到 `github-pages` 环境。
4. 只修改 `report/README.md` 会触发部署吗？为什么？
   - 不会。工作流的 `paths` 没有包含 `report/**`，报告变更是文档记录，不需要重新部署网站。
5. 本次方案为何无需创建 `gh-pages` 分支？
   - 官方 Pages Actions 使用 `upload-pages-artifact` 上传产物、`deploy-pages` 直接发布到 Pages 环境，不需要把构建结果写入单独的 `gh-pages` 分支。

## 5. 结论

已完成个人公开仓库、MkDocs 四页文档站、GitHub Actions 自动构建部署，以及第二次推送后的自动更新验证。
