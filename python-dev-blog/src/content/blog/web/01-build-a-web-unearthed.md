---
title: "FastAPI 基础"
description: "FastAPI 入门：创建第一个 API 接口"
pubDate: "2026-06-05"
category: "Web"
series: "Web 基础入门"
order: 1
tags: ["Python", "FastAPI", "Backend"]
---



## 🎯 目标

- 使用 Node 和 Express 创建服务器
- 使用 Express 创建路由和请求处理程序
- 通过提供静态 HTML 文档来响应 GET 请求
- 在没有匹配路由的情况下提供相应的文档
- 合理组织服务器文件

## 功能特性

### 必要功能
- 1.Web 应用程序仅使用 HTML、CSS 和 JavaScript，不使用前端框架。
- 2.Web 应用程序显示 Unearthed 的标题和徽标。
- 3.应用程序显示已提交的礼品列表，其中至少包括名称、价格点、受众和图像。
- 4.用户可以点击列表中的每一项以查看其详情视图，包括所有数据库字段。
- 5.当未定义匹配的路由时，Web 应用程序会显示相应的 404 页面。

### 扩展功能
- 该 Web 应用程序已使用 Picocss 进行了适当的样式设计

## Resources 资源

[🔗MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTML)

[🔗MDN Web Docs: CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)


[🔗Picocss](https://picocss.com/)

[🔗 MDN Web Docs：JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

[🔗 Express 路由](https://expressjs.com/en/guide/routing/)

[🔗 Express 基础路由](https://expressjs.com/en/starter/basic-routing/)

## Lab Instructions 实验指南

### 步骤 0：设置 Node.js 项目
#### 初始化 Node.js 项目并安装必要的依赖项。

- 下载并安装最新版本的 [Node.js](https://nodejs.org/en)。

- 为本实验创建一个名为 unearthed 的新 GitHub 仓库。

- 克隆该仓库并在 VS Code 中打开。


#### 在 unearthed 目录下，设置客户端：

- 命令应该是这样：

```bash
cd unearthed
npm create vite@latest
```

然后终端会问你几个问题：

Project name:

你输入：client

然后选择：Vanilla

再选择：JavaScript

<img src="/images/01-buildaweb-unearthed1.png" alt="01-buildaweb-unearthed1" class="blog-image"/>



创建完成后，你的目录大概会变成：
```bash
unearthed/
└── client/
    ├── package.json
    ├── index.html
    ├── src/
    └── ...
```
然后你应该进入 client 文件夹安装依赖：

```bash
cd client
npm install
```
💡 为什么要执行这2步?

因为你用 Vite 创建的是一个新的前端项目文件夹 client。cd client 进入 client 这个前端项目文件夹。npm install, 根据 client/package.json 安装这个项目需要的依赖包。npm install 会创建：package-lock.json.
如果不进入 client，直接在 unearthed 里执行 npm install，可能会报错，因为 unearthed 里面不一定有 package.json。

最后如果要运行前端项目：
```bash
npm run dev
```
#### 接下来，设置服务器

1.在 unearthed 目录中，再创建一个后端项目文件夹，名字叫 server，用来写 Express 后端服务器。。
```bash
unearthed/
├── client/   # 前端 Vite 项目
└── server/   # 后端 Express 项目
```

```bash
cd unearthed
mkdir server
```

2.使用终端，通过 cd server 进入 server 目录。

```bash
cd server
```

3.在 server 目录中，运行命令 npm init -y 。这将初始化项目并创建一个 package.json 文件，使 npm 能够启动您的项目、运行脚本以及安装依赖项。

```bash
npm init -y
```
4.在 server 目录中，运行命令 npm install express nodemon 以安装 express 和 nodemon 软件包。

```bash
npm install express nodemon
```
💡 nodemon 是开发工具。当 express 服务器运行时，我们对代码所做的任何更改都不会自动重启服务器以查看更改。但是，我们可以使用 nodemon 软件包，它会自动监听代码变化, 一保存文件，它就自动重启服务器。。

最后项目结构会像这样：

```bash
unearthed/
├── client/
│   ├── package.json
│   └── ...
└── server/
    ├── package.json
    ├── node_modules/
    └── package-lock.json
```

核心区别是：

client 负责前端页面。

server 负责后端 API / 数据处理 / 服务器逻辑。