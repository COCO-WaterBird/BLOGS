---
title: "如何让表格更加美观?"
description: "FastAPI 入门：创建第一个 API 接口"
pubDate: "2026-06-05"
category: "HTML"
series: "HTML 基础入门"
order: 3
tags: ["HTML", "CSS", "Backend"]
---

```css
  :global(.article-content table) {
    width: 80%;
    border-collapse: separate !important;
    border-spacing: 0 !important;
    margin: 28px 0;
    font-size: 18px;
    background: #fbf7ed;
    border: 1px solid #d8c99f !important;
    border-radius: 10px;
    overflow: hidden;
  }

  :global(.article-content th),
  :global(.article-content td) {
    border: 1px solid #e3d7b8 !important;;
    padding: 14px 20px;
    vertical-align: middle;
  }

  :global(.article-content th) {
    background: #f3ecd9;
    color: #202020;
    font-size: 22px;
    font-weight: 800;
    text-align: center;
  }

  :global(.article-content td) {
    color: #333;
  }

  :global(.article-content th:first-child),
  :global(.article-content td:first-child) {
    width: 1%;
    white-space: nowrap;
  }

  :global(.article-content th:nth-child(2)),
  :global(.article-content td:nth-child(2)) {
    padding-left: 10px;
    padding-right: 10px;
  }

  :global(.article-content table code) {
    background: #f5eadb;
    color: #b83280;
    font-size: 18px;
    padding: 4px 8px;
    border-radius: 8px;
    border: none;
    text-decoration: underline dotted;
    text-underline-offset: 4px;
  }

  ```
  # 这段 CSS 代码专门用来美化 Markdown 文章正文里的表格

  ## global()语法
  打破组件样式的隔离，强制让这些样式全局生效。因为 Markdown 渲染出来的 HTML 标签是动态插入的，普通的局部样式管不到它，必须用 :global() 才能精准命中。

  ## 1. 表格整体外框（table）
  ```css
  :global(.article-content table) {
    width: 80%;
    border-collapse: separate !important;
    border-spacing: 0 !important;
    margin: 28px 0;
    font-size: 18px;
    background: #fbf7ed;
    border: 1px solid #d8c99f !important;
    border-radius: 10px;
    overflow: hidden;
  }
```
:global(.article-content table) → 选中 .article-content 里所有的 <table> 元素，:global 表示这个样式作用于全局，不受CSS模块作用域限制。

width: 80% → 表格宽度是父容器的80%。

border-collapse: separate !important → 表格边框分开显示，每个单元格有独立边框。!important 强制覆盖其他样式。

border-spacing: 0 !important → 单元格之间的间距为0。

margin: 28px 0 → 表格上下外边距28px，左右0。

font-size: 18px → 表格内字体大小18px。

background: #fbf7ed → 表格背景色，米黄色。

border: 1px solid #d8c99f !important → 表格外边框，1px实线，浅金色。
border-radius: 10px → 表格四个角圆角10px。

overflow: hidden → 超出表格范围的内容隐藏，配合 border-radius 让圆角生效，否则内容会溢出圆角边框。

## 🍱 2. 单元格通用样式（th 和 td）
```css
  :global(.article-content th),
  :global(.article-content td) {
    border: 1px solid #e3d7b8 !important;
    padding: 14px 20px;
    vertical-align: middle;
  }
```

逐行解释：

- th → table header，表格的表头单元格，默认加粗居中
- td → table data，表格的普通数据单元格

`:global(.article-content th)` 和 `:global(.article-content td)` → 同时选中 `.article-content` 里所有的表头单元格 `<th>` 和普通单元格 `<td>`，两个选择器用逗号隔开表示"都应用同样的样式"。

`border: 1px solid #e3d7b8 !important` → 每个单元格边框，1px实线，浅米金色。`;;` 是笔误，两个分号，不影响运行。

`padding: 14px 20px` → 单元格内边距，上下14px，左右20px，让文字不贴着边框。

`vertical-align: middle` → 单元格内容垂直居中对齐。

## 🤠 3. 表头专属样式（th）

```css
  :global(.article-content th) {
    background: #f3ecd9;
    color: #202020;
    font-size: 22px;
    font-weight: 800;
    text-align: center;
  }
```

:global(.article-content th) → 只选中表头单元格。

background: #f3ecd9 → 表头背景色，比表格整体背景稍深一点的米黄色。

color: #202020 → 文字颜色，接近黑色。

font-size: 22px → 表头字体比普通单元格（18px）更大。

font-weight: 800 → 字体加粗，800是非常粗，普通加粗是400或700。

text-align: center → 表头文字水平居中。

## 📄 4. 表格正文数据（td）

```css
:global(.article-content td) {
    color: #333;                           /* 正文文字颜色：深灰色，比表头柔和，适合阅读 */
  }
```
正文文字颜色：深灰色，比表头柔和，适合阅读

## 第一列的极致压榨（:first-child）

```css
:global(.article-content th:first-child),
:global(.article-content td:first-child) {
    width: 1%;                            /* 【核心技巧】强行把第一列的宽度挤压到最小 */
    white-space: nowrap;                  /* 强行让第一列的文字绝对不换行 */
  }
```

第一列的宽度会完美贴合里面最长的那行字，不多占 1 像素的便宜。把剩下 99% 的剩余空间，全让给第二列及以后的内容，非常适合用来看技术文档里的属性列表。

## 📐 6. 第二列的微调（:nth-child(2)）

```css
:global(.article-content th:nth-child(2)),
:global(.article-content td:nth-child(2)) {
    padding-left: 10px;                   /* 把第二列的左右内边距收窄到 10px */
    padding-right: 10px;                  /* 目的是为了让紧跟在第一列后面的文本排列更紧凑 */
  }
```
:nth-child(2) → 选中第2个子元素，这里表示表格的第2列。

所以这两个选择器合起来：选中表格里第2列的表头和普通单元格。

padding-left: 10px → 第2列左内边距改为10px，比默认的20px更窄。

padding-right: 10px → 第2列右内边距也改为10px。

- 为什么单独设置第2列？

    一般表格第1列是名称（文字较短），第2列可能是描述或说明（文字较长），收窄第2列的padding可以给内容更多空间，让整体排列更紧凑。

## 💻 7. 表格内的代码块小惊喜（table code）
在 Markdown 表格里，我们经常会写类似 `id` 或 `getStaticPaths()` 这样的行内代码。这段代码专门对它们做了美化：

```css
:global(.article-content table code) {
    background: #f5eadb;                  /* 代码背景色：比表格主体更深一点的暗米色 */
    color: #b83280;                       /* 代码文字颜色：优雅的莓果红/玫红色 */
    font-size: 18px;                      /* 保持字号与表格一致 */
    padding: 4px 8px;                     /* 代码胶囊的内边距：上下 4px，左右 8px */
    border-radius: 8px;                   /* 代码小胶囊的圆角 */
    border: none;                         /* 不要边框 */
    text-decoration: underline dotted;    /* 给代码文字加上【点状下划线】 */
    text-underline-offset: 4px;           /* 下划线与文字向下偏移 4px，留出呼吸感 */
  }
```
:global(.article-content table code) → 选中 .article-content 里表格内的 <code> 标签，即表格里的行内代码块。

background: #f5eadb → 代码背景色，比表格背景稍深的米色，让代码块有视觉区分。

color: #b83280 → 代码文字颜色，玫红色，让代码在表格里更突出。

font-size: 18px → 和表格字体大小保持一致。

padding: 4px 8px → 代码块内边距，上下4px左右8px，让文字不贴边，形成"胶囊"效果。

border-radius: 8px → 圆角8px，配合padding形成圆角胶囊形状。

border: none → 去掉边框，因为有背景色已经够区分了。

text-decoration: underline dotted → 点状下划线，underline 是下划线，dotted 是点状虚线样式。

text-underline-offset: 4px → 下划线和文字之间的距离4px，让点状线不贴着文字，更好看。

## 总结

| 效果 | 属性 | 含义 |
|---|---|---|
| 大小 | `width` | 元素宽度 |
| 大小 | `height` | 元素高度 |
| 大小 | `font-size` | 文字大小 |
| 间距 | `margin` | 外边距，元素和其他元素的距离 |
| 间距 | `padding` | 内边距，内容和边框的距离 |
| 颜色 | `color` | 文字颜色 |
| 颜色 | `background` | 背景颜色 |
| 边框 | `border` | 边框，格式：粗细 样式 颜色 |
| 边框 | `border-radius` | 圆角，数值越大越圆 |
| 对齐 | `text-align` | 文字水平对齐：left/center/right |
| 对齐 | `vertical-align` | 文字垂直对齐：top/middle/bottom |
| 布局 | `display: flex` | 弹性布局，子元素横排或竖排 |
| 布局 | `display: grid` | 网格布局，子元素按行列排列 |