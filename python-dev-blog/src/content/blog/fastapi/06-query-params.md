---
title: "FastAPI 查询参数"
description: "声明的参数不是路径参数时，路径操作函数会把该参数**自动解释为查询参数**"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 6
tags: ["Python", "FastAPI", "Backend"]
---



## 查询参数

声明的参数**不是路径参数**时，路径操作函数会把该参数**自动解释为查询参数**。

### 查询参数特点

- **位置：** URL `?` 之后，格式为 `k1=v1&k2=v2`
- **作用：** 对资源集合进行过滤、排序、分页等操作
- **方法：** GET

### 代码示例

```python
@app.get("/news/news_list")
async def get_news_list(skip: int, limit: int = 10):
    return {"skip": skip, "limit": limit}
```

**逐行解释：**

- `@app.get("/news/news_list")` → 定义GET路由，路径里没有 `{skip}` 或 `{limit}`，所以它们是查询参数
- `skip: int` → 必填查询参数，没有默认值，访问时必须传
- `limit: int = 10` → 可选查询参数，默认值是10，不传时自动用10
- `return {"skip": skip, "limit": limit}` → 返回JSON

**访问示例：**

- `/news/news_list?skip=0&limit=10` → 从第0条开始，取10条
- `/news/news_list?skip=20` → 从第20条开始，limit默认用1



### 代码示例

```python
# 需求：查询新闻 → 分页，skip：跳过的记录数，limit：返回的记录数，默认10
@app.get("/news/news_list")
async def get_news_list(
    skip: int = Query(0, description="跳过的记录数", lt=100),
    limit: int = Query(10, description="返回的记录数")
):
    return {"skip": skip, "limit": limit}
```

**逐行解释：**

- `Query(0, ...)` → 声明这是查询参数，`0` 是默认值，不传时自动用0
- `description="跳过的记录数"` → 参数说明，显示在API文档里
- `lt=100` → skip必须小于100
- `Query(10, ...)` → limit默认值是10

**访问示例：**

- `/news/news_list` → skip=0，limit=10（都用默认值）
- `/news/news_list?skip=20&limit=5` → 从第20条开始，取5条



### 问题解答

**1.查询参数出现在什么位置？**

URL 中 `?` 之后，多个参数用 `&` 连接：
/news/news_list?skip=0&limit=10
↑
? 之后


**2.如何为查询参数添加类型注解？**

使用 `Query()` 显式声明，可以添加默认值、校验规则、描述：

```python
# 不加类型注解（简单写法，只有默认值）
async def get_news_list(skip: int = 0, limit: int = 10):

# 加类型注解（推荐写法，可以加校验和描述）
async def get_news_list(
    skip: int = Query(0, description="跳过的记录数", lt=100),
    limit: int = Query(10, description="返回的记录数")
):
```

两种写法都能工作，`Query()` 的好处是可以添加更多约束，比如 `lt`、`gt`、`min_length` 等。





### 练习:查询参数

设计接口查询图书，要求携带两个查询参数：图书分类和价格

**参数要求：**
- 图书分类：默认值为 `Python开发`，长度限制 5 ~ 255
- 价格：限制大小范围 50 ~ 100



### 解答

```python
@app.get("/books")
async def get_books(
    categories: str = Query("Python开发", min_length=5, max_length=255),
    price: int = Query(..., ge=50, le=100)
):
    return {"categories": categories, "price": price}
```

**关键点：**

- 路径是 `/books`，不带 `{categories}`，因为是查询参数不是路径参数
- `Query("Python开发", ...)` → 默认值是 `Python开发`
- `min_length=5, max_length=255` → 长度限制
- `Query(..., ge=50, le=100)` → `...` 表示必填，`ge` 大于等于50，`le` 小于等于100

**访问示例：**

- `/books` → categories=Python开发（默认），price必填
- `/books?categories=Python开发&price=80` → 正常返回
- `/books?categories=Python开发&price=200` → 报错，price超出范围
