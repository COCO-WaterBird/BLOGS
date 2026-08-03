---
title: "FastAPI 进阶 ORM 查询数据"
description: "使用 SQLAlchemy ORM 查询数据库数据，介绍 filter、all、first 等查询方法"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 20
tags: ["Python", "FastAPI", "Backend"]
---


## 数据库操作 - 查询

核心语句：`await db.execute(select(模型类))`，返回一个 ORM 对象

---

### 获取所有数据

```python
result = await db.execute(select(Book))
books = result.scalars().all()
```
- `select(Book)` → 生成 `SELECT * FROM book`
- `scalars()` → 提取每行的 Book 对象
- `.all()` → 转成列表，返回所有数据

---

### 获取单条数据

**方式1：`scalars().first()`**

```python
result = await db.execute(select(Book))
book = result.scalars().first()
```
- `.first()` → 只取第一条，没有数据返回 `None`

---

**方式2：`get(模型类, 主键值)`**

```python
book = await db.get(Book, 1)
```
- 直接通过主键查询，`1` 是 id 值
- 找不到返回 `None`
- 比 `execute` 更简洁，推荐用于**按主键查询**

---

### 对比

| 方法 | 用途 | 等价 SQL |
|---|---|---|
| `scalars().all()` | 获取所有数据 | `SELECT * FROM book` |
| `scalars().first()` | 获取第一条 | `SELECT * FROM book LIMIT 1` |
| `db.get(Book, 1)` | 按主键查询 | `SELECT * FROM book WHERE id = 1` |
