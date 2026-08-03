---
title: "FastAPI 进阶 ORM 聚合查询"
description: "使用 SQLAlchemy ORM 实现聚合查询，包括 count、sum、avg、max、min 等聚合函数"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 23
tags: ["Python", "FastAPI", "Backend"]
---


## 数据库操作 - 聚合查询

聚合计算：`func.方法(模型类.属性)`

---

### 聚合函数

| 函数 | 作用 | 示例 |
|---|---|---|
| `count` | 统计行数量 | `func.count(Book.id)` |
| `avg` | 求平均值 | `func.avg(Book.price)` |
| `max` | 求最大值 | `func.max(Book.price)` |
| `min` | 求最小值 | `func.min(Book.price)` |
| `sum` | 求和 | `func.sum(Book.price)` |

---

### 代码示例

```python
@app.get("/book/stats")
async def get_book_stats(db: AsyncSession = Depends(get_database)):
    # 统计书籍总数
    result = await db.execute(select(func.count(Book.id)))
    count = result.scalar()

    # 求平均价格
    result = await db.execute(select(func.avg(Book.price)))
    avg_price = result.scalar()

    # 求最高价格
    result = await db.execute(select(func.max(Book.price)))
    max_price = result.scalar()

    # 求最低价格
    result = await db.execute(select(func.min(Book.price)))
    min_price = result.scalar()

    # 求价格总和
    result = await db.execute(select(func.sum(Book.price)))
    total = result.scalar()

    return {
        "count": count,
        "avg_price": avg_price,
        "max_price": max_price,
        "min_price": min_price,
        "total": total
    }
```

---

### 对比 SQL

```sql
SELECT COUNT(id) FROM book;
SELECT AVG(price) FROM book;
SELECT MAX(price) FROM book;
SELECT MIN(price) FROM book;
SELECT SUM(price) FROM book;
```


## 数据库操作 - 聚合查询代码示例

```python
@app.get("/book/count")
async def get_count(db: AsyncSession = Depends(get_database)):
    # result = await db.execute(select(func.count(Book.id)))   # 统计数量
    # result = await db.execute(select(func.max(Book.price)))  # 最大价格
    # result = await db.execute(select(func.sum(Book.price)))  # 价格总和
    result = await db.execute(select(func.avg(Book.price)))    # 平均价格
    count = result.scalar()
    return count
```

**逐行解释：**

```python
@app.get("/book/count")
```
GET 路由，路径 `/book/count`。

---

```python
result = await db.execute(select(func.avg(Book.price)))
```
- `func` → SQLAlchemy 的 SQL 函数集合
- `func.avg(...)` → 求平均值函数
- `Book.price` → Book 模型的 price 字段
- `select(func.avg(Book.price))` → 生成 `SELECT AVG(price) FROM book`

等价 SQL：
```sql
SELECT AVG(price) FROM book;
```

---

```python
count = result.scalar()
```
- `result.scalar()` → 取出单个值（一行一列的结果）
- 聚合查询返回的是一个数字，不是对象列表，所以用 `scalar()` 不用 `scalars().all()`

---

### scalar() vs scalars().all() 区别

| 方法 | 用途 | 返回值 |
|---|---|---|
| `scalar()` | 取单个值 | 一个数字或字符串 |
| `scalars().all()` | 取多行数据 | 列表 |
| `scalar_one_or_none()` | 取单条记录 | 一个对象或 None |

---

```python
return count
```
返回平均价格，FastAPI 自动转成 JSON。



## 聚合查询代码

```python
@app.get("/book/count")
async def get_count(db: AsyncSession = Depends(get_database)):
    # result = await db.execute(select(func.count(Book.id)))   # 统计数量
    # result = await db.execute(select(func.max(Book.price)))  # 最大价格
    # result = await db.execute(select(func.sum(Book.price)))  # 价格总和
    result = await db.execute(select(func.avg(Book.price)))    # 平均价格
    num = result.scalar()
    return num
```

**注意：变量名从 `count` 改成了 `num`**，更合适，因为这里求的是平均值，不是数量，叫 `count` 会误导。

---

### 四种聚合查询对比

```python
# 统计书籍总数
select(func.count(Book.id))
# SQL：SELECT COUNT(id) FROM book

# 最大价格
select(func.max(Book.price))
# SQL：SELECT MAX(price) FROM book

# 价格总和
select(func.sum(Book.price))
# SQL：SELECT SUM(price) FROM book

# 平均价格
select(func.avg(Book.price))
# SQL：SELECT AVG(price) FROM book
```

结果都用 `result.scalar()` 取出，因为返回的是单个数字。

