# Leo的随想

基于 GitHub Pages + Jekyll 的极简个人博客，Markdown 驱动，无需构建工具。

- 线上地址：https://leos-liao.github.io/Leo/
- 仓库：https://github.com/LeoS-Liao/Leo

## 目录结构

```
_config.yml              站点标题、描述等全局配置
index.html               首页文章列表（含置顶逻辑）
_layouts/default.html    全站公共布局（头部、底部、样式引入）
_layouts/post.html       文章页布局
assets/css/style.css     全部样式（含深色模式）
_posts/                  文章目录，所有 Markdown 文章放这里
```

## 写一篇新文章

在 `_posts/` 下新建文件，命名格式为 `YYYY-MM-DD-英文短名.md`，内容示例：

```markdown
---
layout: post
title: 文章标题
---

正文第一段。

正文第二段。
```

提交到 `main` 分支后，GitHub Pages 会在 1-2 分钟内自动构建上线。

## 置顶文章

在文章 front matter（头部 `---` 之间的元信息）中加入 `pin: true`，首页会把它固定在第一位并显示「置顶」标签：

```markdown
---
layout: post
title: 文章标题
pin: true
---
```

通用的 front matter 字段只需写 `title`，其余 `layout`、`pin` 均有默认值或可选。

## 修改站点信息与样式

- 标题、描述：改 `_config.yml` 的 `title`、`description`；描述中可用 `<br>` 换行。
- 样式、颜色、字号：改 `assets/css/style.css` 顶部的 CSS 变量，正文列宽由 `max-width: 680px` 控制，深色模式在 `@media (prefers-color-scheme: dark)` 中。
- 页头/页脚文案：改 `_layouts/default.html`。
- 文章页结构：改 `_layouts/post.html`。

## 本地预览（可选）

需要本机安装 Ruby 和 Jekyll：

```bash
gem install jekyll
jekyll serve
```

然后访问 http://localhost:4000/Leo/ 。不装 Ruby 也可以直接推送到 `main`，等 GitHub Pages 构建后看线上效果。

## 部署说明

- 部署方式：GitHub Pages 原生 Jekyll 构建（`Settings → Pages → Deploy from a branch → main / (root)`），不需要 GitHub Actions。
- 仓库为 public，免费可用；如需自定义域名可在 Pages 设置里绑定。
- 只要往 `_posts/` 放符合格式的 `.md` 文件就会出现在首页，无需改动其他代码。
