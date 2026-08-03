
# Astro 博客搭建教程：Astro + GitHub + Vercel

本文记录如何从零开始搭建一个适合 Python Developer 展示技术文章的个人博客。
参考网址:https://www.taniarascia.com/

当前仓库项目名：`python-dev-blog`（创建时可按需修改）。

技术方案：

```text
Astro 博客模板 + GitHub + Vercel
```

---

## 一、项目目标

这个博客主要用于展示 Python Developer 方向的学习和项目内容，例如：

```text
Python
FastAPI
Django
Database
Docker
AWS
System Design
LeetCode
```

博客本身使用 Astro 快速搭建，不需要从零写复杂前端。

**本项目采用 Markdown 方式写文章**（`src/pages/blog/*.md`），首页链到 `/blog/...` 路径。

---

## 二、准备工作

### 1. 准备账号

```text
1. GitHub 账号
2. Vercel 账号
```
---

### 2. 安装本地工具

本地电脑需要安装：

```text
1. Node.js（>= 22.12.0）
2. Git
3. VS Code
```
---

### 3. 检查 Node、npm 和 Git

打开终端，运行：

```bash
node -v
npm -v
git --version
```

如果能看到版本号，且 Node 不低于 22.12.0，说明环境就绪。

---

## 三、创建 Astro 项目

### 1. 创建项目

在你想放项目的目录下运行：

```bash
npm create astro@latest
```

也可以直接指定项目名：

```bash
npm create astro@latest python-dev-blog
```

---

### 2. 选择项目模板

创建过程中会出现一些问题，可以这样选择：

```text
Where should we create your new project?
输入：python-dev-blog

How would you like to start your new project?
选择：A basic, minimal starter

Install dependencies?
选择：Yes

Initialize a new git repository?
选择：Yes
```

---

### 3. 进入项目目录

```bash
cd python-dev-blog
```

---

## 四、启动本地开发环境

### 1. 启动 Astro 开发服务器

在项目根目录运行：

```bash
npm run dev
```

---

### 2. 在浏览器中预览项目

打开浏览器访问：

```text
http://localhost:4321
```

如果能看到 Astro 页面，说明项目创建成功。

---

## 五、了解 Astro 项目结构

当前仓库的实际结构如下：

```text
/
├── public/
│   └── favicon.svg
├── src/
│   ├── assets/
│   │   ├── astro.svg
│   │   └── background.svg
│   ├── components/
│   │   └── Welcome.astro
│   ├── layouts/
│   │   └── Layout.astro
│   └── pages/
│       ├── index.astro
│       └── blog/
│           └── fastapi-basics.md
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

常用目录说明：

```text
public/          静态资源目录，比如图片、favicon
src/pages/       页面目录，文件路径会自动变成网页 URL
src/pages/blog/  Markdown 文章目录（本项目使用）
src/components/  组件目录
src/layouts/     页面布局目录
package.json     项目依赖和命令配置
```

---

## 六、常用命令

所有命令都需要在项目根目录运行。

| Command                   | Action                           |
| :------------------------ | :------------------------------- |
| `npm install`             | 安装依赖                             |
| `npm run dev`             | 启动本地开发服务器，默认地址是 `localhost:4321` |
| `npm run build`           | 构建生产环境文件，输出到 `./dist/`           |
| `npm run preview`         | 本地预览构建后的站点                       |
| `npm run astro ...`       | 运行 Astro CLI 命令                  |
| `npm run astro -- --help` | 查看 Astro CLI 帮助                  |

---

## 七、修改默认首页

### 1. 打开首页文件

找到并打开：

```text
src/pages/index.astro
```

这个文件就是网站首页，对应访问地址：

```text
http://localhost:4321/
```

---

### 2. 替换默认首页内容

把 `src/pages/index.astro` 里原来的内容全部删除（包括顶部的 `import Welcome`、`import Layout` 以及注释），替换成下面这个博客首页：

```astro
---
---

<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Ke's Python Blog</title>
  </head>

  <body>
    <main>
      <h1>Ke's Python Blog</h1>
      <p>Python, FastAPI, Backend, and System Design Notes.</p>

      <h2>Posts</h2>
      <ul>
        <li>
          <a href="/blog/fastapi-basics/">FastAPI 基础</a>
        </li>
      </ul>
    </main>
  </body>
</html>

<style>
  body {
    font-family: Arial, sans-serif;
    background: #0b1020;
    color: white;
    margin: 0;
    padding: 80px 20px;
  }

  main {
    max-width: 800px;
    margin: 0 auto;
  }

  h1 {
    font-size: 48px;
  }

  a {
    color: #38bdf8;
    font-size: 20px;
  }

  p {
    color: #cbd5e1;
    font-size: 18px;
  }
</style>
```

保存后，浏览器会自动刷新。

> 注意：如果保留了 `import Welcome` 或 `import Layout` 却没有在页面中使用，虽然不影响运行，但属于无用代码，建议一并删除。

---

### 3. 首页链接的作用

这段代码：

```astro
<a href="/blog/fastapi-basics/">FastAPI 基础</a>
```

作用是让首页可以点击进入文章页面。

对应关系：

```text
index.astro              → 首页（/）
blog/fastapi-basics.md     → 文章详情页（/blog/fastapi-basics/）
```

如果不在首页加链接，文章页面仍然存在，但访客从首页看不到入口。

---

## 八、使用 Markdown 写文章

本项目采用 Markdown 方式创建文章。

---

### 1. 新建 Markdown 文章目录

在 `src/pages/` 下面新建：

```text
src/pages/blog/
```

---

### 2. 新建 Markdown 文件

在 `src/pages/blog/` 下面新建：

```text
src/pages/blog/fastapi-basics.md
```



---

### 3. 写入 Markdown 内容

当前仓库中第一篇文章的内容如下：

````markdown
---
title: "FastAPI 基础"
description: "FastAPI 入门：创建第一个 API 接口"
pubDate: "2026-06-05"
tags: ["Python", "FastAPI", "Backend"]
---

# FastAPI 基础

FastAPI 是一个用于构建 Python Web API 的框架。

## 最简单的 FastAPI 接口

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}
```
````



---

### 4. 访问 Markdown 文章页面

文章放在：

```text
src/pages/blog/fastapi-basics.md
```

对应访问地址：

```text
http://localhost:4321/blog/fastapi-basics/
```

---

## 九、文章路径和访问地址的关系

Astro 会根据 `src/pages/` 下面的文件路径自动生成 URL。

| 文件路径 | 访问地址 |
| :------- | :------- |
| `src/pages/index.astro` | `/` |
| `src/pages/blog/fastapi-basics.md` | `/blog/fastapi-basics/` |

记住：

```text
文件放在哪个文件夹，URL 里就会出现哪个路径。
```

---

## 十、（可选）使用 Astro 页面写文章

除了 Markdown，也可以用 `.astro` 文件手写文章页面。本项目未采用此方式，但了解规则有助于扩展。

如果选择在 `src/pages/posts/` 下创建 `fastapi-basics.astro`，访问地址将是 `/posts/fastapi-basics/`。此时首页链接也需要对应修改为 `/posts/fastapi-basics/`。

**两种方式二选一即可**，不要混用路径，否则首页链接和实际文章位置会对不上。

---



## 十一、上传项目到 GitHub

### 1. 创建 GitHub 仓库

先在 GitHub 创建一个新仓库，比如：

```text
python-dev-blog
```

---

### 2. 提交本地代码

在本地项目根目录执行：

```bash
git add .
git commit -m "Initial blog setup"
```

---

### 3. 设置 main 分支

```bash
git branch -M main
```

---

### 4. 连接远程仓库

把下面命令里的 `你的用户名` 换成你的 GitHub 用户名：

```bash
git remote add origin https://github.com/你的用户名/python-dev-blog.git
```

---

### 5. 推送到 GitHub

```bash
git push -u origin main
```


---

## 十三、部署到 Vercel

### 1. 导入 GitHub 仓库

打开 Vercel，登录后：

```text
Add New Project
↓
Import Git Repository
↓
选择 python-dev-blog
```

---

### 2. 检查构建配置

Vercel 通常会自动识别 Astro 项目。

一般配置如下：

```text
Framework Preset: Astro
Build Command: npm run build
Output Directory: dist
```

---

### 3. 完成部署

点击：

```text
Deploy
```

部署完成后，会得到一个网址，

```text
https://python-dev-blog.vercel.app

```

---

## 十四、以后如何更新博客

以后每写一篇新文章：

```text
1. 在 src/pages/blog/ 下新建 .md 文件
2. 写文章内容
3. 在首页 index.astro 添加文章链接
4. 本地运行 npm run dev 检查
5. 提交代码并推送到 GitHub
6. Vercel 自动重新部署
```

常用命令：

```bash
git add .
git commit -m "Add new blog post"
git push
```

推送到 GitHub 后，Vercel 会自动重新部署。等几十秒后，线上博客就会更新。

---

## 十五、Python Developer 博客内容规划

### 1. 推荐分类

目标是 Python Developer，博客分类设计：

```text
Python
FastAPI
Django
Database
Docker
AWS
System Design
LeetCode
```

---

### 2. 第一批文章选题

第一批文章建议：

```text
1. FastAPI 基础
2. FastAPI Path / Query / Body 参数
3. FastAPI + PostgreSQL CRUD
4. Python dict / list / set 复杂度总结
5. LeetCode 回溯模板：排列、组合、子集
6. Docker 部署 FastAPI
7. Redis 缓存怎么用
8. JWT 登录认证流程
```

---

## 十六、最小流程总结

创建项目：

```bash
npm create astro@latest python-dev-blog
cd python-dev-blog
npm run dev
```

创建文章：

```text
src/pages/blog/fastapi-basics.md
```

在首页添加链接：

```astro
<a href="/blog/fastapi-basics/">FastAPI 基础</a>
```

提交代码：

```bash
git add .
git commit -m "Initial blog setup"
git push
```

部署：

```text
GitHub → Vercel → Deploy
```

一句话总结：

```text
Astro 负责博客页面
GitHub 负责保存代码
Vercel 负责自动部署上线
Markdown 负责写文章（src/pages/blog/）
```
