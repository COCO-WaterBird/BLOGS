---
title: "FastAPI JSON 响应"
description: "FastAPI 默认返回 JSON 格式响应，支持通过 Pydantic 模型定义响应结构、状态码和数据验证"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 9
tags: ["Python", "FastAPI", "Backend"]
---

## 请求体参数 - Field 示例

```python
class User(BaseModel):
    username: str = Field(default="张三", min_length=2, max_length=10, description="用户名, 长度要求2-10个字")
    password: str = Field(min_length=3, max_length=20)

@app.post("/register")
async def register(user: User):
    return user
```

**逐行解释：**

- `default="张三"` → 用户名默认值是张三，不传时自动用张三
- `min_length=2, max_length=10` → 用户名长度限制2~10个字
- `description="用户名, 长度要求2-10个字"` → 显示在API文档里的说明
- `password: str = Field(min_length=3, max_length=20)` → 密码没有默认值，所以必填，长度限制3~20

**请求示例：**

```json
POST /register
{
    "username": "李四",
    "password": "abc123"
}
```


## 请求体参数 - 总结

### 问题与解答

**请求体参数的作用是什么？**

创建、更新资源



**如何定义、使用请求体参数？**

第一步：定义数据模型

```python
from pydantic import BaseModel

class User(BaseModel):
    username: str
    password: str
```

第二步：在接口中使用

```python
@app.post("/register")
async def register(user: User):
    return user
```



**如何为请求体参数添加类型注解？**

两种方式：

**Python 原生注解**（简单，只能指定类型）
```python
class User(BaseModel):
    username: str
    password: str
```

**Field 注解**（推荐，可以添加校验和描述）
```python
from pydantic import BaseModel, Field

class User(BaseModel):
    username: str = Field(default="张三", min_length=2, max_length=10, description="用户名")
    password: str = Field(min_length=3, max_length=20)
```

## 练习：请求体参数

### 需求
设计接口新增图书，图书信息包含：书名、作者、出版社、售价

**参数要求：**
- 书名：不能为空，长度 2 ~ 20
- 作者：长度 2 ~ 10
- 出版社：默认值"黑马出版社"
- 售价：不能为空，价格大于 0



### 解答

```python
from pydantic import BaseModel, Field

class Book(BaseModel):
    title: str = Field(..., min_length=2, max_length=20, description="书名")
    author: str = Field(..., min_length=2, max_length=10, description="作者")
    publisher: str = Field(default="黑马出版社", description="出版社")
    price: float = Field(..., gt=0, description="售价")

@app.post("/books")
async def add_book(book: Book):
    return book
```

**关键点：**

- `Field(...)` → `...` 表示必填，不能为空
- `min_length=2, max_length=20` → 长度限制
- `default="黑马出版社"` → 有默认值，可以不传
- `gt=0` → 价格必须大于0
- `price: float` → 售价用 `float` 支持小数，比如 99.9

**请求示例：**

```json
POST /books
{
    "title": "Python入门",
    "author": "张三",
    "price": 99.9
}
```



## ORM 分类

| 排名 | ORM 工具 | 特点 | 适应场景 |
|---|---|---|---|
| 🥇 1 | SQLAlchemy ORM | 功能最强、最灵活、企业级 | 各类 API、微服务、数据应用 |
| 🥈 2 | Django ORM | 封装好、上手快 | Django 项目、管理后台 |
| 🥉 3 | Tortoise ORM | 全异步 | 异步 Web 服务、高并发 API |
