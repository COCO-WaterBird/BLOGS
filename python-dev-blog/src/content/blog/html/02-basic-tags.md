---
title: "FastAPI 基础"
description: "FastAPI 入门：创建第一个 API 接口"
pubDate: "2026-06-05"
category: "HTML"
series: "HTML 基础入门"
order: 2
tags: ["Python", "FastAPI", "Backend"]
---

# 核心框架思想：服务器端渲染（SSR）与动态路由

- 1.临时数据库（内存仓储）：通常网站的数据应该存在独立的数据库（如 PostgreSQL）中。但你现在用了更轻量的方法，直接在代码里写了两个巨大的对象 blogs 和 projects。它们就像两个存货仓库。

- 2.动态路由参数（:id）：这是 Express 的核心魔法。你不需要为 5 篇博客写 5 个独立的 HTML 文件。你只写了一个通用的 HTML 骨架。当用户访问不同的网址时，Express 充当“快递员”，去仓库里把对应的文章捞出来，塞进这个骨架里，拼好一个完整的网页发给浏览器。

- 3. 三层防线（中间件流向）：

    - 第一层：检查是不是静态文件（如 style.css、图片）。如果是，直接给。

    - 第二层：检查网址是不是匹配 /blogs/:id 或 /projects/:id。如果匹配且有货，动态拼好网页给用户；如果找不到货，给一个精致的分类 404 页面。

    - 第三层（兜底）：如果前面的关卡都没对上号，说明用户在乱敲网址，直接扔出全局 404 页面。

## 基础设施配置
``````javascript
const express = require("express"); // 引入 express 框架，这是搭建的基本材料
const app = express(); // 实例化一个 express 对象，起名叫 app，它是后厨的总管
const port = 3000; // 设定服务器在 3000 端口听候差遣

app.use(express.static("public")); // 托管 public 文件夹。里面的 css、js、图片可以直接被浏览器访问
```

## 内存仓库（临时数据库）

```javascript
// 博客文章大仓库
const blogs = {
  "express-server": { // 钥匙（Key）：用于动态路由配对
    title: "How I Built My First Express Server", // 数据（Value）：标题
    category: "Backend Development", // 分类
    description: "In this post, I explain..." // 简介
  },
  "frontend-backend": { ... },
  "static-html": { ... },
  "css-styling": { ... },
  "javascript-interactive": { ... }
};

// 项目作品大仓库
const projects = {
  "personal-portfolio": {
    title: "Personal Portfolio Website",
    techStack: "HTML, CSS, JavaScript, Node.js, Express", // 技术栈
    description: "A personal portfolio website..."
  },
  "gift-recommendation": { ... },
  "fullstack-blog": { ... },
  "todo-list": { ... },
  "weather-app": { ... }
};
```

## 博客详情页路由（动态拔河）

```javascript
app.get("/blogs/:id", (req, res) => { // 监听 /blogs/后面带尾巴的网址。:id 是个占位符
  const blogId = req.params.id; // 抓取网址最后的那个尾巴。比如用户访问 /blogs/static-html，blogId 就是 "static-html"
  const blog = blogs[blogId]; // 拿着这个尾巴去 blogs 仓库里配对，把对应的文章对象捞出来

  if (!blog) { // 【防错】如果在仓库里没配对成功（比如用户输入了 /blogs/haha）
    return res.status(404).send(` // 立即返回 404 状态码，并喷出下面这个 404 HTML 网页
      <!DOCTYPE html>
      ... （此处省略了高颜值的 404 HTML 结构）
      <h1>404 - Blog Not Found</h1>
      ...
    `);
  }

  // 【成功】如果仓库里有货，利用 JavaScript 的反引号模板字符串（${}），把数据动态填进 HTML 模版里
  res.send(`
    <!DOCTYPE html>
    <html lang="en">
    <head>
      ...
      <title>${blog.title}</title> ...
    </head>
    <body>
      <main class="container">
        <h1>${blog.title}</h1> <p><strong>Category:</strong> ${blog.category}</p> <p>${blog.description}</p> <a href="/blogs.html">Back to Blogs</a>
      </main>
    </body>
    </html>
  `);
});
```

## 项目详情页路由（复制克隆逻辑）

```javascript
app.get("/projects/:id", (req, res) => { // 监听 /projects/后面带尾巴的网址
  const projectId = req.params.id; // 抓取项目 ID 的尾巴
  const project = projects[projectId]; // 去 projects 仓库里配对捞货

  if (!project) { // 【防错】如果找不到这个项目
    return res.status(404).send(` // 返回项目专属的 404 页面
      <!DOCTYPE html>
      ...
      <h1>404 - Project Not Found</h1>
      ...
    `);
  }

  // 【成功】拼装项目模版，吐给浏览器
  res.send(`
    <!DOCTYPE html>
    ...
      <main class="container">
        <h1>${project.title}</h1>
        <p><strong>Tech Stack:</strong> ${project.techStack}</p> <p>${project.description}</p>
        <a href="/projects.html">Back to Projects</a>
      </main>
    ...
  `);
});
```

## 全局兜底防线与点火

```javascript
// 全局 404 拦截网。如果前面的请求路径（/、/blogs/:id、静态资源）全都没对上，就会撞进这里
app.use((req, res) => {
  res.status(404).send(` // 给出全站通用的“迷路”页面
    <!DOCTYPE html>
    ...
      <h1>404 - Page Not Found</h1>
      <p>Sorry, the page you are looking for does not exist.</p>
      <a href="/">Back to Home</a>
    ...
  `);
});

// 真正的点火开关

app.listen(port, () => {
  console.log(`Server running on http://localhost:${port}`); // 成功启动后在终端留下一行帅气的通知
});
```