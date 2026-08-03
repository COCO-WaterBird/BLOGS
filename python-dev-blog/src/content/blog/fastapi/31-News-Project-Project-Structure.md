---
title: "头条新闻项目结构"
description: "头条新闻项目的目录结构设计和各模块功能划分"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 头条新闻项目实战"
order: 31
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
