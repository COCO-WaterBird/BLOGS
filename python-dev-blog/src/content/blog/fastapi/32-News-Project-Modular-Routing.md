---
title: "头条新闻项目模块化路由"
description: "在头条新闻项目中实现模块化路由，将不同功能模块的路由拆分到独立文件"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 头条新闻项目实战"
order: 32
tags: ["Python", "FastAPI", "Backend"]
---


## 工程结构

```
toutiao_backend/
├── crud/               ← 数据库增删改查逻辑（封装数据库操作）
│   ├── news.py
│   └── users.py
│
├── models/             ← 数据库模型（SQLAlchemy ORM）
│   ├── news.py
│   └── users.py
│
├── routers/            ← 路由层（按模块划分）
│   ├── news.py
│   └── users.py
│
├── schemas/            ← 数据验证模型（Pydantic）
│   ├── news.py
│   └── users.py
│
├── utils/              ← 工具函数
│
├── config/             ← 配置相关
│   └── db_conf.py
│
├── main.py
└── test_main.http
```

---

### 各层职责说明

| 文件夹 | 作用 | 技术 |
|---|---|---|
| `crud/` | 封装数据库增删改查逻辑 | SQLAlchemy |
| `models/` | 定义数据库表结构 | SQLAlchemy ORM |
| `routers/` | 定义路由和接口，按模块划分 | FastAPI |
| `schemas/` | 定义请求体和响应体的数据格式 | Pydantic |
| `utils/` | 工具函数，如加密、时间处理等 | Python |
| `config/` | 数据库连接等配置信息 | Python |
| `main.py` | 应用入口，注册路由 | FastAPI |
| `test_main.http` | 接口测试文件 | HTTP |

---

### 请求流程

```
前端请求
    ↓
routers/    ← 接收请求，调用 crud
    ↓
crud/       ← 执行数据库操作
    ↓
models/     ← ORM 模型映射数据库表
    ↓
返回数据
    ↓
schemas/    ← 验证和格式化响应数据
    ↓
前端收到响应
```


## 模块化路由 - 实现步骤

```
模块化目录结构 → 编写独立路由模块 → 在 main.py 中挂载路由
```

---

### 第一步：模块化目录结构

```
app/
└── routers/
    ├── news.py
    └── users.py
```

---

### 第二步：编写独立路由模块

```python
# routers/news.py
from fastapi import APIRouter

router = APIRouter()

@router.get("/list")
async def get_news_list():
    return {"msg": "新闻列表"}

@router.get("/{news_id}")
async def get_news(news_id: int):
    return {"msg": f"新闻{news_id}"}
```

```python
# routers/users.py
from fastapi import APIRouter

router = APIRouter()

@router.post("/login")
async def login():
    return {"msg": "登录成功"}

@router.post("/register")
async def register():
    return {"msg": "注册成功"}
```

---

### 第三步：在 main.py 中挂载路由

```python
# main.py
from fastapi import FastAPI
from routers import news, users

app = FastAPI()

app.include_router(news.router, prefix="/news")
app.include_router(users.router, prefix="/users")
```

- `include_router` → 把路由模块挂载到主应用
- `prefix="/news"` → 路由前缀，访问时自动加上

**最终路径：**

| 路由文件 | 路由路径 | 完整路径 |
|---|---|---|
| news.py | `/list` | `/news/list` |
| news.py | `/{id}` | `/news/{id}` |
| users.py | `/login` | `/users/login` |
| users.py | `/register` | `/users/register` |



## 模块化路由代码解释

```python
from fastapi import APIRouter
```
从 FastAPI 导入 `APIRouter`，用于创建独立的路由模块。

---

```python
router = APIRouter(prefix="/api/news", tags=["news"])
```
- `router` → 变量名，存储路由实例
- `APIRouter()` → 创建路由实例，和 `FastAPI()` 类似，但只管理一个模块的路由
- `prefix="/api/news"` → 路由前缀，这个文件里所有路由自动加上 `/api/news`
- `tags=["news"]` → 标签，在 API 文档里把这个模块的接口归类到 `news` 分组下

---

```python
@router.get("/categories")
```
- `@router.get` → 注册 GET 路由，注意是 `router` 不是 `app`
- `"/categories"` → 路径，加上前缀后完整路径是 `/api/news/categories`

---

```python
def get_categories():
    return {"msg": "获取分类成功"}
```
- 普通函数（没有 `async`），FastAPI 支持同步和异步两种写法
- `return {"msg": "获取分类成功"}` → 返回 JSON

---

### 在 main.py 里挂载

```python
# main.py
from fastapi import FastAPI
from routers import news

app = FastAPI()
app.include_router(news.router)
```

**访问路径：**
```
GET /api/news/categories
```

---

### `app` vs `router` 区别

| | `FastAPI()` | `APIRouter()` |
|---|---|---|
| 用途 | 创建整个应用 | 创建单个模块的路由 |
| 使用位置 | `main.py` | `routers/xxx.py` |
| 注册路由 | `@app.get(...)` | `@router.get(...)` |
| 挂载方式 | 主应用本身 | `app.include_router(router)` |




## 模块化路由 - 总结

### 什么是模块化路由？有什么优势？

模块化路由就是把每个业务功能的接口**拆分**到独立文件里，再统一**挂载**到主应用中。

优势：项目结构更清晰、项目更易维护

---

### 代码含义

```python
from fastapi import APIRouter

# 创建 APIRouter 实例
router = APIRouter(prefix="/api/news", tags=["news"])

@router.get("/categories")
async def get_categories():
    return {"msg": "获取分类成功"}
```

- `APIRouter` → 创建独立路由模块，不是整个应用
- `prefix="/api/news"` → 所有路由自动加上这个前缀
- `tags=["news"]` → API 文档里归类到 news 分组
- `@router.get` → 注册路由到 router，不是 app
- 完整访问路径：`GET /api/news/categories`

---

### 如何注册路由？

在 `main.py` 中添加 `app.include_router()`：

```python
# main.py
from fastapi import FastAPI
from routers import news

app = FastAPI()

app.include_router(news.router)
```

- `include_router(news.router)` → 把 news 模块的路由挂载到主应用
- 挂载后 `/api/news/categories` 才能被访问到
