# Infra Notes · 拆解基础设施

用通俗的语言拆解 AI 与计算基础设施，从 GPU、推理系统到网络与存储；通过 Markdown 和 Pull Request 共建知识。

GitHub 仓库：[sharkgreeenpepper/infra-notes](https://github.com/sharkgreeenpepper/infra-notes)。本地目录为 `D:\git\myblog`。

## 本地启动

使用 Node.js 24 LTS 和 npm：

```sh
npm install
npm run dev
```

打开终端显示的地址（默认 http://127.0.0.1:4321）。保存 Markdown 后页面自动更新。

```sh
npm run build    # 输出静态文件到 dist/
npm run preview  # 预览构建结果
```

## 添加文章

1. 从 `main` 创建分支。
2. 复制 `templates/article.md` 到 `src/content/articles/your-topic.md`。
3. 修改头部 YAML 元信息并撰写正文。文件名使用小写英文和短横线，它决定网址 `/articles/your-topic/`。
4. 将 `draft` 设置为 `false`。草稿不出现在列表，也不会生成文章页。
5. 本地预览并执行 `npm run build`，提交 PR。
6. PR 会运行 GitHub Actions 构建检查。合并后，下一次构建自动生成文章页面，无需修改路由或首页。

```yaml
---
title: "KV Cache：用空间换计算"
description: "从自回归生成理解 KV Cache 的作用与代价。"
date: 2026-11-12
category: "推理系统"
tags: ["LLM", "KV Cache"]
author: "你的名字"
draft: false
---
```

标题、摘要、日期和分类必填；作者、标签与草稿字段有默认值。日期使用 `YYYY-MM-DD`，按日期降序展示；未来日期不会自动延迟发布，请使用 `draft: true`。

分类从已发布文章自动汇总，可自由新增。首页支持分类和标题、摘要、标签搜索（不索引正文）。二、三级标题自动生成目录，代码块支持语法高亮。

图片放到 `public/images/`，正文写 `![图的说明](/images/example.png)`。支持标准 Markdown 和 GFM 表格；目前不配置数学公式或 Mermaid 插件。

## 项目结构

```text
src/content/articles/   Markdown 文章
src/content.config.ts  文章元信息定义
src/layouts/           公共页面布局
src/pages/             首页、文章路由、投稿说明、404
src/styles/            网站样式
public/images/         文章图片
templates/article.md   投稿模板
.github/               PR 模板与构建检查
```

采用 Astro 静态生成，没有数据库或后台。浏览器只为搜索和筛选运行少量 JavaScript。随附三篇入门示例，可直接修改或删除。

## GitHub 协作

所有代码和文章更新均通过工作分支与 PR 提交；由仓库负责人合并。克隆后启用本地推送拦截：

```sh
git config core.hooksPath .githooks
git switch main
git pull --ff-only
git switch -c feat/your-topic
# 编辑文章或代码后：
git add .
git commit -m "docs: 添加文章"
git push -u origin feat/your-topic
gh pr create --base main
```

`.githooks/pre-push` 拦截向 `main` 的推送（包括删除和强推）。`guard-main` 在收到 main 推送后检查关联的已合并 PR；未找到匹配合并提交时开 Issue 供负责人核查，不会阻止或回滚推送。这些机制不能替代服务端分支保护。

仓库初始为私有。公开接收投稿前，选择适合代码和文章的许可，并在 GitHub 分支规则中将 `Build site / build` 配置为合并前必需检查；当前工作流本身不强制阻止合并。

## 后续部署到 Cloudflare Pages

连接 GitHub 仓库后，使用以下构建设置：

| 设置 | 值 |
| --- | --- |
| 生产分支 | `main` |
| 构建命令 | `npm run build` |
| 输出目录 | `dist` |
| Node.js | `24`（可设置 `NODE_VERSION=24`） |

本项目是纯静态站点，不需要 Cloudflare 服务端适配器。接入 Pages 的 Git 集成后，由 Cloudflare 构建并发布；当前 GitHub Actions 只负责构建检查，不部署。确定正式域名后，可在 `astro.config.mjs` 中添加 `site`，再按需要接入 sitemap 等功能。

参考：[Astro 内容集合](https://docs.astro.build/en/guides/content-collections/) · [Cloudflare Pages 部署 Astro](https://developers.cloudflare.com/pages/framework-guides/deploy-an-astro-site/)
