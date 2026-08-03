---
title: "头条新闻项目获取新闻列表"
description: "实现新闻列表接口，支持分页查询、按分类筛选等功能的新闻列表接口开发"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 头条新闻项目实战"
order: 37
tags: ["Python", "FastAPI", "Backend"]
---

# 获取新闻列表接口详解

## 接口概览

| 项目 | 内容 |
|------|------|
| 接口地址 | `GET /api/news/list` |
| 功能 | 分页获取某分类下的新闻列表 |

---

## 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `categoryId` | integer | ✅ 是 | 分类 ID |
| `page` | integer | ❌ 否 | 页码，默认为 1 |
| `pageSize` | integer | ❌ 否 | 每页条数，最大 100，默认 10 |

---

## FastAPI 代码逐行解析

```python
@router.get("/list")
async def get_news(
    category_id: int = Query(..., alias="categoryId"),
    # Query(...) 中的 ... 表示必填（没有默认值）
    # alias="categoryId" 表示前端传的是驼峰 categoryId，
    # 但 Python 内部变量名用下划线 category_id

    page: int = 1,
    # 普通默认值写法，page 默认为 1，非必填

    page_size: int = Query(10, le=100, alias="pageSize")
    # 默认值 10，le=100 表示最大不能超过 100（less than or equal）
    # alias="pageSize" 同样做驼峰 → 下划线的映射
):
```

> **关键点：** FastAPI 用 `Query()` 来给查询参数加约束，`alias` 解决了前端驼峰命名和 Python 下划线命名的转换问题。

---

## 请求示例

```
# 只传必填参数
GET /api/news/list?categoryId=1

# 完整分页请求
GET /api/news/list?categoryId=1&page=2&pageSize=20
```

---

## 响应结构

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "category": null,
        "title": "新闻标题",
        "description": "新闻简介",
        "content": "新闻内容"
      }
    ],
    "total": 100,
    "hasMore": true
  }
}
```

| 字段 | 说明 |
|------|------|
| `data.list` | 当前页的新闻数组 |
| `data.total` | 该分类下新闻总数 |
| `data.hasMore` | 是否还有下一页（用于前端"加载更多"判断） |

---

## 理解 hasMore 的计算逻辑

```python
# 后端通常这样计算 hasMore
has_more = (page * page_size) < total_count
```

比如：total=100，page=2，pageSize=20 → 已加载 40 条 < 100，所以 `hasMore=true`。

# 获取新闻列表 — 查询功能详解

## 完整处理流程

```
进入请求 → 处理分页规则 → 按分类ID查询新闻 → 获取新闻总数量 → 计算是否有更多新闻
```

---

## 各步骤详解

### Step 1：进入请求

接收三个参数：

| 参数 | 含义 |
|------|------|
| `categoryId` | 分类 ID，用于过滤新闻 |
| `page` | 当前页码，默认 1 |
| `pageSize` | 每页条数，默认 10 |

---

### Step 2：处理分页规则 — 计算 offset

```python
offset = (page - 1) * pageSize
```

| page | pageSize | offset（跳过条数） |
|------|----------|--------------------|
| 1 | 10 | 0（从头开始） |
| 2 | 10 | 10（跳过第1页） |
| 3 | 20 | 40（跳过前2页） |

> **理解：** offset 告诉数据库"从第几条开始取"，这是所有分页查询的核心公式。

---

### Step 3：按分类 ID 查询当前页新闻

```python
# SQLAlchemy 写法
select().offset(offset).limit(pageSize)

# 等价的 SQL
SELECT * FROM news
WHERE category_id = :categoryId
LIMIT :pageSize OFFSET :offset
```

- `offset(offset)`：跳过前面的记录
- `limit(pageSize)`：只取这一页的数量

---

### Step 4：获取新闻总数量

```python
# SQLAlchemy 聚合计数
select(func.count())

# 等价 SQL
SELECT COUNT(*) FROM news WHERE category_id = :categoryId
```

这一步单独发一条 COUNT 查询，得到该分类下**所有新闻的总条数** `total`。

---

### Step 5：计算 hasMore（是否还有更多新闻）

```python
has_more = (offset + len(news_list)) < total

# 展开写：
has_more = ((page - 1) * pageSize + 当前页实际条数) < total
```

**举例：**

| total | page | pageSize | offset | 当前页条数 | hasMore |
|-------|------|----------|--------|------------|---------|
| 100 | 1 | 10 | 0 | 10 | `0+10=10 < 100` → ✅ true |
| 100 | 10 | 10 | 90 | 10 | `90+10=100 < 100` → ❌ false |
| 100 | 5 | 20 | 80 | 20 | `80+20=100 < 100` → ❌ false |

---

## 完整逻辑伪代码

```python
async def get_news(category_id, page=1, page_size=10):
    # Step 2: 计算 offset
    offset = (page - 1) * page_size

    # Step 3: 分页查询当前页新闻
    news_list = await db.query(News)
        .filter(News.category_id == category_id)
        .offset(offset)
        .limit(page_size)
        .all()

    # Step 4: 查询总数
    total = await db.query(func.count(News.id))
        .filter(News.category_id == category_id)
        .scalar()

    # Step 5: 计算 hasMore
    has_more = (offset + len(news_list)) < total

    return {
        "list": news_list,
        "total": total,
        "hasMore": has_more
    }
```

这张图和上一张基本一致，只是多了最右边的**"响应结果"**这一步，把完整的返回 JSON 展示出来了。补充这最后一环：

---

## Step 6：组装响应结果

把前面几步的产出统一打包返回：

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [
      {
        "id": 1,
        "category": null,
        "title": "新闻标题",
        "description": "新闻简介",
        "content": "新闻内容"
      }
    ],
    "total": 100,
    "hasMore": true
  }
}
```

| 字段 | 来源 |
|------|------|
| `data.list` | Step 3 分页查询结果 |
| `data.total` | Step 4 `COUNT(*)` 结果 |
| `data.hasMore` | Step 5 `(offset + len(list)) < total` 计算结果 |

---

## 完整流程一图流

```
进入请求
  ↓ categoryId / page / pageSize
处理分页规则
  ↓ offset = (page-1) * pageSize
按分类ID查询新闻
  ↓ SELECT ... OFFSET offset LIMIT pageSize
获取新闻总数量
  ↓ SELECT COUNT(*)
计算 hasMore
  ↓ (offset + len(list)) < total
响应结果
  ↓ { list, total, hasMore }
```

这张图相当于把整个分页接口的**数据流**从头到尾串起来了，上一张笔记已经完整覆盖了所有步骤，内容上没有新增知识点。