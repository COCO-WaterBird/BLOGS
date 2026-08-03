---
title: "FastAPI 进阶 ORM 查询总结"
description: "FastAPI 中 SQLAlchemy ORM 查询方法的全面总结，涵盖常用查询场景"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 25
tags: ["Python", "FastAPI", "Backend"]
---


## ORM - 查询 - 总结

### 核心思路

```
select() → db.execute() → 从 ORM 对象获取数据 → 响应结果
```

按主键查询的快捷方式：
```python
db.get(模型类, 主键值)
```

---

### 三种查询方式

**条件查询 `where()`**

| 类型 | 写法 |
|---|---|
| 比较判断 | `Book.price > 100` |
| 模糊查询 | `Book.author.like("曹%")` |
| 与非查询 | `(A) & (B)`、`(A) \| (B)`、`~(A)` |
| 包含查询 | `Book.id.in_([1,2,3])` |

---

**聚合查询 `func`**

| 函数 | 作用 |
|---|---|
| `func.count()` | 统计数量 |
| `func.max()` / `func.min()` | 最大值 / 最小值 |
| `func.avg()` | 平均值 |
| `func.sum()` | 求和 |

---

**分页查询**

```python
select(Book).offset(skip).limit(page_size)
```

- `offset值 = (当前页码 - 1) × 每页数量`

| 页码 | offset | limit |
|---|---|---|
| 1 | 0 | 10 |
| 2 | 10 | 10 |
| 3 | 20 | 10 |



## ORM - 查询 - 总结

### 从 ORM 对象获取数据的方式

---

**获取所有数据**

```python
result.scalars().all()
```
返回列表，包含所有匹配的对象。

---

**获取单条数据**

```python
result.scalars().first()
```
提取第一个数据，有多条只取第一条，没有数据返回 `None`。

---

```python
result.scalar_one_or_none()
```
提取一个或 `None`：
- 有一条 → 返回对象
- 没有数据 → 返回 `None`
- 有多条 → 报错

---

```python
result.scalar()
```
提取标量值，配合聚合查询使用，返回单个数字。

---

### 对比总结

| 方法 | 用途 | 返回值 | 无数据 | 多条数据 |
|---|---|---|---|---|
| `scalars().all()` | 获取所有数据 | 列表 | 空列表 `[]` | 全部返回 |
| `scalars().first()` | 获取第一条 | 对象 | `None` | 返回第一条 |
| `scalar_one_or_none()` | 获取单条 | 对象 | `None` | 报错 |
| `scalar()` | 获取聚合结果 | 数字 | `None` | 报错 |

---

### 使用场景

```python
# 查所有书籍
books = result.scalars().all()

# 查第一本书
book = result.scalars().first()

# 按 id 查单本书（期望唯一）
book = result.scalar_one_or_none()

# 查书籍平均价格
avg = result.scalar()
```
