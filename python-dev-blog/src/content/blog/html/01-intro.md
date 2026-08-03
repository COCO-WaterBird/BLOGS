---
title: "FastAPI 基础"
description: "FastAPI 入门：创建第一个 API 接口"
pubDate: "2026-06-05"
category: "HTML"
series: "HTML 基础入门"
order: 1
tags: ["Python", "FastAPI", "Backend"]
---

这个 blogs.html 页面同样使用了 PicoCSS 框架。它的整体结构非常干净，是一个典型的“列表流”布局。

# 🧱 顶层配置与走廊：页头和导航栏

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Blogs</title>

  <link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css"
  />
  <link rel="stylesheet" href="style.css" />
</head>
```
- <title>Blogs</title>：把浏览器标签页上的名字改成了“Blogs”。

# 全局统一导航栏

```html
<body>
  <nav class="container">
    <ul>
      <li><strong>My Portfolio</strong></li>
    </ul>
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/about.html">About</a></li>
      <li><a href="/blogs.html">Blogs</a></li>
      <li><a href="/projects.html">Projects</a></li>
      <li><a href="/contact.html">Contact</a></li>
    </ul>
  </nav>
```
- 左边是加粗的招牌 My Portfolio，右边是 5 个传送门。
- 在编写单独的 HTML 文件，所以每个页面都要复制一遍这个 <nav>。这就是为什么我们后面要用 Astro 框架或者后端模版——因为在那些框架里，导航栏只需要写一次，就能像“换肤”一样自动套用到所有页面，不用痛苦地复制粘贴了。

# 垂直排列的博客卡片流
```html
  <main class="container">
    <h1>Blogs</h1>
    <p>Here are some blog posts about my web development learning journey.</p>
```
- 用大号字 <h1> 写上页面主题“Blogs”，下面跟着一句温馨的列表介绍语

## 第 1 篇博客卡片（关于 Express 后端）
```html
    <article>
      <h2>How I Built My First Express Server</h2>
      <p><strong>Category:</strong> Backend Development</p>
      <p>
        In this post, I explain how a Node and Express server works and how it
        serves static HTML files to the browser.
      </p>
      <a href="#">Read more</a>
    </article>
```
- 这里没有使用 class="grid" 盒子包裹。

- PicoCSS 的排版魔法：没有 grid 的时候，多个 <article> 卡片默认会像砌砖头一样，从上到下一辆接一辆地垂直排成一列（堆叠布局）。这非常符合我们日常刷博客、刷新闻列表的习惯。

- 卡片内部结构：<h2> 文章标题 -> <strong> 加粗的分类标签 -> <p> 摘要简介 -> <a> 阅读更多链接。

## 第 2 篇和第 3 篇博客卡片

- 它们老老实实地排在第一张卡片的正下方。随着你以后写的技术笔记越来越多，你只需要在下面继续复制 <article> 盒子，列表就会优雅地向下滑动延伸。

```html
    <article>
      <h2>Frontend vs Backend Responsibilities</h2>
      <p><strong>Category:</strong> Fullstack Development</p>
      <p>
        This post explains the difference between what the client handles and
        what the server handles in a web application.
      </p>
      <a href="#">Read more</a>
    </article>

    <article>
      <h2>Why Static HTML Still Matters</h2>
      <p><strong>Category:</strong> Web Fundamentals</p>
      <p>
        Static HTML is the foundation of the web. Before using frameworks like
        React, it is important to understand how basic pages are served.
      </p>
      <a href="#">Read more</a>
    </article>
```

```html
  </main>
</body>
</html>
```

整张设计图收尾