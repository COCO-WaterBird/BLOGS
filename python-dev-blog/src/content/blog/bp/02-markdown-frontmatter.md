---
title: "Markdown Front Matter"
description: "Markdown 文件开头的 YAML 元数据，用于定义文章标题、描述、发布日期等"
pubDate: "2026-06-10"
category: "Astro"
series: "Astro 基础入门"
order: 2
tags: ["Astro", "Markdown"]
draft: false
---

# Front Matter（前置元数据）

Front Matter 是写在 Markdown 文件顶部的 YAML 元数据，用来描述这篇文章的属性。

## 常用字段

```yaml
---
title: "文章标题"
description: "文章简介"
pubDate: "2026-06-10"
category: "分类"
tags: ["标签1", "标签2"]
draft: false
---
```

### title
文章的标题，会显示在页面顶部和博客列表中。

### description
文章简介，显示在列表页的文章卡片下方，也会用于 SEO。

### pubDate
发布日期，`z.coerce.date()` 会自动将字符串转为 Date 对象。

### category
文章所属分类，用于博客列表页分组展示。

### tags
标签数组，用于文章分类和筛选。

### draft
草稿标记，设为 `true` 时文章不会在生产环境显示。

### order
排序序号，同一分类内按此字段升序排列。
