
---
title: "写完每篇Blog如何自动生成网页?"
description: "这个文件是 Astro 框架中实现“动态路由”和“文章详情页自动化生成”的核心"
pubDate: "2026-06-11"
category: "Astro"
series: "Astro 基础入门"
order: 4
tags: ["Astro", "FastAPI", "Backend"]
draft: false
---

## 文件名里的神秘符号：[...slug].astro

在 Astro 中，方括号加上三个点 [...slug] 叫做全匹配动态路由（Catch-all Dynamic Route）。

它是一个“变形金刚”文件名。它能把自己变成任意长度的路径。

比如文件路径是 fastapi/05-path-params.md，那这里的 slug 变量就会自动变成 fastapi/05-path-params。Astro 就会据此生成 /blog/fastapi/05-path-params/ 网页。

## 🔍 第一部分：引入工具

```typescript
import { getCollection, render } from "astro:content";
import BlogLayout from "../../layouts/Layout.astro";
```

getCollection：从 Astro 的“大仓库”里调取你在 content.config.ts 里定义的 blog 集合（也就是拿到所有的文章基本信息）。

render：我们在上一课学过的“图书翻译官”，负责把单篇文章的 Markdown 文本解析成可以渲染的 HTML 组件。

Layout：你的公共博客皮肤/布局组件（包含导航栏、页脚、右侧目录栏等）。

## 第二部分：静态路由生成器（核心高能）
因为 Astro 默认是静态网站生成器（SSG），它在打包时必须提前知道：“我到底要生成多少个网页？” getStaticPaths() 就是专门用来告诉 Astro 生产线生成哪些页面的。

```typescript
export async function getStaticPaths() {
  // 1. 从大仓库里把所有 blog 文章捞出来
  const posts = await getCollection("blog", ({ data }) => {
    // 过滤掉草稿：只有当 data.draft 不等于 true 的时候才收录（即：只发布正式文章）
    return data.draft !== true;
  });
```

```typescript
  // 2. 把每一篇文章映射（Map）成 Astro 要求的固定路由格式
  return posts.map((post) => ({
    params: {
      slug: post.id, // 告诉 Astro，这个网页的 URL 路径长什么样（例如 'fastapi/05-path-params'）
    },
    props: {
      post,          // 把整篇文章的所有数据（正文、元数据等）当成传家宝（Props）传给后面的页面
    },
  }));
}
```

💡 大白话总结 getStaticPaths：

Astro 在打包时会大喊：“请问 [...slug].astro 厂长，我今天要建多少个车间？”

这个函数回答：“今天有 100 篇非草稿文章。你看，这是它们的网页名字（params）和建车间要用的原材料（props），拿去建吧！”

## 第三部分：接收数据与正文翻译

当用户访问具体的某一个网页时，上面的 getStaticPaths 已经针对该网页把对应的“原材料”分发过来了。

```typescript
const { post } = Astro.props;
```
从 Astro 给当前页面准备的“原材料”里，把这一篇特定文章的数据（post）拿出来。

```typescript
const { Content, headings } = await render(post);
```
召唤“翻译官” render 登场！

作用：当场把这篇 post 翻译。吐出 Content（正文组件）和 headings（文章里的所有 ##, ### 标题数组，用来做右侧目录）。

结尾的 --- 表示服务器端准备工作全部就绪，下面开始渲染 HTML。

## 第四部分：HTML 页面渲染
```typescript
<BlogLayout frontmatter={post.data} headings={headings}>
  <Content />
</BlogLayout>
```
<BlogLayout>：穿上博客的“公共皮肤”。同时把文章头部的元数据（post.data，如标题、日期）和刚提取出来的目录（headings）像发快递一样传给皮肤组件，让它去渲染网页标题和右侧导航栏。

<Content />：在布局组件的肚子（Slot插槽）里，直接把翻译好的文章正文 HTML 吐出来。

## 🏃‍♂️ 终极联动：以 fastapi/05-path-params.md 为例
Astro 扫描到文件 src/content/blog/fastapi/05-path-params.md，它的 post.id 是 fastapi/05-path-params。

getStaticPaths 把这个 id 塞进 params.slug 中。

Astro 自动在打包时创建 /blog/fastapi/05-path-params/index.html 网页。

当有人打开这个网页，render() 启动，把 Markdown 里的正文塞进 <Content />，网页完美呈现！

有了这个文件，以后你写博客只需要专心在 content/blog 里面新建 .md 文件就够了，网页和路由都是全自动生成的。感觉这个自动化流程酷不酷？你的 BlogLayout 组件里有成功把 headings 渲染成右侧目录吗？


## 如果想增加上一个Blog下一个Blog的链接怎么操作?



## Astro 博客文章页面逐词解释

---

### 导入部分

```js
import { getCollection, render } from "astro:content";
```
- `import` → 导入关键字，从某个模块取出东西来用
- `getCollection` → 获取内容集合的函数，用来读取 `src/content/` 下的文章
- `render` → 把 Markdown 文章渲染成 HTML 的函数
- `from` → 指定从哪里导入
- `"astro:content"` → Astro 内置的内容模块

---

```js
import Layout from "../../layouts/Layout.astro";
```
- `Layout` → 变量名，存储布局组件
- `"../../layouts/Layout.astro"` → 相对路径，`../` 表示上一级目录

---

### 获取所有文章

```js
const allPosts = await getCollection("blog");
```
- `const` → 声明常量
- `allPosts` → 变量名，存储所有文章
- `await` → 等待异步操作完成
- `getCollection("blog")` → 读取 `src/content/blog/` 下的所有文章

---

### getStaticPaths 函数

```js
export async function getStaticPaths() {
```
- `export` → 导出，让 Astro 能找到这个函数
- `async` → 异步函数
- `function` → 定义函数的关键字
- `getStaticPaths` → Astro 规定的特殊函数名，用于静态生成页面路径

---

```js
const posts = await getCollection("blog", ({ data }) => {
  return data.draft !== true;
});
```
- `getCollection("blog", ...)` → 第二个参数是过滤函数
- `({ data })` → 解构参数，取出文章的 `data` 字段
- `data.draft !== true` → 过滤掉草稿，`!==` 表示不等于

---

```js
return posts.map((post) => ({
  params: { slug: post.id },
  props: { post },
}));
```
- `posts.map(...)` → 遍历所有文章，每篇生成一个对象
- `params` → 路由参数，告诉 Astro 生成哪些 URL
- `slug: post.id` → URL 里的动态部分，如 `/blog/my-post`
- `props` → 传给页面的数据
- `{ post }` → 简写，等价于 `{ post: post }`

---

### 当前文章

```js
const { post } = Astro.props;
```
- `{ post }` → 解构，从 `Astro.props` 里取出 `post`
- `Astro.props` → Astro 内置对象，存储从 `getStaticPaths` 传来的数据

---

```js
const { Content, headings } = await render(post);
```
- `Content` → 渲染后的文章正文组件
- `headings` → 文章里所有标题的列表，用于生成目录
- `render(post)` → 把 Markdown 转成 HTML

---

### 上一篇/下一篇逻辑

```js
const seriesPosts = allPosts
  .filter(p => p.data.series === post.data.series)
  .sort((a, b) => a.data.order - b.data.order);
```
- `seriesPosts` → 变量名，存储同系列的文章
- `.filter(...)` → 过滤，只保留同系列的文章
- `p.data.series === post.data.series` → 判断系列名是否相同
- `.sort(...)` → 排序
- `a.data.order - b.data.order` → 按 order 字段升序排列，小的在前

---

```js
const currentIndex = seriesPosts.findIndex(p => p.id === post.id);
```
- `currentIndex` → 当前文章在系列里的位置（从0开始）
- `.findIndex(...)` → 找到满足条件的第一个元素的下标
- `p.id === post.id` → 找到 id 匹配的文章

---

```js
const prevPost =
  currentIndex > 0 ? seriesPosts[currentIndex - 1] : null;
```
- `prevPost` → 上一篇文章
- `currentIndex > 0` → 不是第一篇才有上一篇
- `?` → 三元运算符，条件为真执行 `:` 前，为假执行 `:` 后
- `seriesPosts[currentIndex - 1]` → 取上一个位置的文章
- `null` → 没有上一篇时返回空

---

```js
const nextPost =
  currentIndex < seriesPosts.length - 1
    ? seriesPosts[currentIndex + 1]
    : null;
```
- `nextPost` → 下一篇文章
- `seriesPosts.length - 1` → 最后一篇的下标
- `currentIndex < seriesPosts.length - 1` → 不是最后一篇才有下一篇

---

### 模板部分

```html
<Layout
  title={post.data.title}
  description={post.data.description}
  pubDate={post.data.pubDate}
  tags={post.data.tags}
  headings={headings}
>
```
- `<Layout>` → 使用布局组件，相当于页面的外壳
- `title={...}` → 传入属性，`{}` 里是 JavaScript 表达式
- `post.data.title` → 文章标题
- `headings={headings}` → 把标题列表传给布局，用于生成目录

---

```html
<Content />
```
渲染文章正文，自闭合标签，没有子内容。

---

```html
<nav class="post-navigation">
```
- `<nav>` → HTML 导航标签，语义化标签
- `class="post-navigation"` → CSS 类名，用于样式

---

```html
{prevPost && (
  <a href={`/blog/${prevPost.id}`}>
    ← {prevPost.data.title}
  </a>
)}
```
- `{prevPost && (...)}` → 短路求值，`prevPost` 存在才渲染括号里的内容
- `<a>` → 超链接标签
- `href={...}` → 链接地址
- `` `/blog/${prevPost.id}` `` → 模板字符串，动态生成 URL
- `←` → 左箭头字符
- `{prevPost.data.title}` → 上一篇文章标题

---

```html
{nextPost && (
  <a href={`/blog/${nextPost.id}`}>
    {nextPost.data.title} →
  </a>
)}
```
和上面一样，`→` 是右箭头，指向下一篇文章。
