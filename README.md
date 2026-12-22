# Iranb / Notes

[访问网站](https://iranb.github.io/) · [检查发布状态](https://github.com/Iranb/iranb.github.io/actions)

在 main 分支的 news/ 新增 YYYY-MM-DD-topic.qmd 发布动态，技术文章放在 posts/。可直接使用 GitHub 网页的 Add file → Create new file，复制以下内容并修改日期和标题。

```markdown
---
title: "标题"
date: 2026-12-22
description: "一句话摘要"
---

正文支持 Markdown、行内公式 $x^2$ 和独立公式。

$$
E=mc^2
$$
```

首页按日期倒序展示最近四条动态和五篇文章。日期只影响排序，提交即公开。图片可放在对应目录的子文件夹中并使用相对路径。

本地使用 Quarto 1.6.39，运行 quarto preview 预览。推送 main 后 GitHub Actions 直接构建并部署到 Pages。
