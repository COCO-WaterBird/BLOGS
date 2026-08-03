---
title: "FastAPI 进阶 ORM 介绍与安装"
description: "SQLAlchemy  ORM 介绍，讲解如何在 FastAPI 项目中安装和配置 SQLAlchemy"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 17
tags: ["Python", "FastAPI", "Backend"]
---



## ORM 简介

ORM（Object-Relational Mapping，对象关系映射）是一种编程技术，用于在**面向对象编程语言和关系型数据库之间建立映射**。它允许开发者通过**操作对象的方式**与数据库进行交互，而无需直接编写复杂的 SQL 语句。

---

### 优势

- 减少重复的 SQL 代码
- 代码更简洁易读
- 自动处理数据库连接和事务
- 自动防止 SQL 注入攻击

---

### 对比

**不用 ORM（直接写 SQL）：**
```python
cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
user = cursor.fetchone()
```

**用 ORM：**
```python
user = db.query(User).filter(User.id == user_id).first()
```

---

### 常见 ORM 框架

| 语言 | ORM 框架 |
|---|---|
| Python | SQLAlchemy、Tortoise ORM |
| Java | Hibernate、MyBatis |
| JavaScript | Prisma、Sequelize |



## 安装 ORM 依赖

```bash
pip install "sqlalchemy[asyncio]" aiomysql
```

**逐个解释：**

- `pip install` → Python 包管理工具，用来安装依赖
- `"sqlalchemy[asyncio]"` → 安装 SQLAlchemy，并附带异步支持，加引号是因为`[]`在某些终端里有特殊含义
- `aiomysql` → MySQL 的异步驱动，让 SQLAlchemy 能以异步方式连接 MySQL 数据库

---
