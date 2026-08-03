---
title: "FastAPI 进阶 ORM 模糊查询"
description: "使用 SQLAlchemy ORM 实现模糊查询，包括 like、ilike、contains、startswith 等查询方式"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 22
tags: ["Python", "FastAPI", "Backend"]
---


## 数据库操作 - 查询条件

```python
select(Book).where(条件, 条件2, ...)
```

---

### 条件类型

**比较判断：`==`、`>`、`<`、`>=`、`<=`**

```python
select(Book).where(Book.id == 1)        # 等于
select(Book).where(Book.price > 50)     # 大于
select(Book).where(Book.price >= 50)    # 大于等于
select(Book).where(Book.price < 100)    # 小于
select(Book).where(Book.price <= 100)   # 小于等于
```

---

**模糊查询：`like()`**

```python
select(Book).where(Book.bookname.like("%Python%"))  # 包含Python
select(Book).where(Book.bookname.like("Python%"))   # 以Python开头
select(Book).where(Book.bookname.like("%Python"))   # 以Python结尾
```

---

**与非查询：`&`、`|`、`~`**

```python
# & 与（AND）：两个条件同时满足
select(Book).where((Book.price > 50) & (Book.author == "张三"))

# | 或（OR）：满足其中一个条件
select(Book).where((Book.price > 50) | (Book.author == "张三"))

# ~ 非（NOT）：不满足条件
select(Book).where(~(Book.price > 50))
```

---

**包含查询：`in_()`**

```python
select(Book).where(Book.id.in_([1, 2, 3]))
```

---

### 对比 SQL

| ORM 写法 | 等价 SQL |
|---|---|
| `Book.id == 1` | `WHERE id = 1` |
| `Book.price >= 50` | `WHERE price >= 50` |
| `Book.bookname.like("%Python%")` | `WHERE bookname LIKE '%Python%'` |
| `(A) & (B)` | `WHERE A AND B` |
| `(A) \| (B)` | `WHERE A OR B` |
| `~(A)` | `WHERE NOT A` |
| `Book.id.in_([1,2,3])` | `WHERE id IN (1,2,3)` |



## 查询条件 - 模糊查询 + 或查询

需求：作者以"曹"开头，或价格大于100

```python
@app.get("/book/search_book")
async def get_search_book(db: AsyncSession = Depends(get_database)):
    # 只查作者以曹开头（注释掉的版本）
    # result = await db.execute(select(Book).where(Book.author.like("曹_")))

    # 作者以曹开头 或 价格大于100
    result = await db.execute(
        select(Book).where(
            (Book.author.like("曹%")) | (Book.price > 100)
        )
    )
    book = result.scalars().all()
    return book
```

**逐行解释：**

```python
Book.author.like("曹%")
```
- `Book.author` → Book 模型的 author 字段
- `.like(...)` → 模糊匹配
- `"曹%"` → 以"曹"开头，`%` 表示后面任意字符

---

```python
(Book.author.like("曹%")) | (Book.price > 100)
```
- `|` → 或（OR），满足其中一个条件即可
- 两个条件都要加括号，否则运算符优先级会出错

等价 SQL：
```sql
SELECT * FROM book 
WHERE author LIKE '曹%' OR price > 100
```

---

**`%` 和 `_` 的区别：**

| 通配符 | 含义 | 例子 |
|---|---|---|
| `%` | 任意多个字符 | `曹%` → 曹操、曹雪芹、曹植 |
| `_` | 只匹配一个字符 | `曹_` → 曹操、曹植（只有两个字的名字） |




## 查询条件 - 包含查询 in_()

需求：书籍 id 列表，数据库里的 id 如果在书籍 id 列表里面就返回

```python
@app.get("/book/search_book")
async def get_search_book(db: AsyncSession = Depends(get_database)):
    id_list = [1, 3, 5, 7]
    result = await db.execute(select(Book).where(Book.id.in_(id_list)))
    book = result.scalars().all()
    return book
```

**逐行解释：**

```python
id_list = [1, 3, 5, 7]
```
定义一个列表，存储要查询的 id 值。

---

```python
Book.id.in_(id_list)
```
- `Book.id` → Book 模型的 id 字段
- `.in_(...)` → 包含查询，判断 id 是否在列表里
- `in_` 末尾加下划线，因为 `in` 是 Python 关键字

等价 SQL：
```sql
SELECT * FROM book WHERE id IN (1, 3, 5, 7)
```

---

### 三种查询方式对比

```python
# 模糊查询：作者以曹开头
select(Book).where(Book.author.like("曹_"))

# 或查询：作者以曹开头 或 价格大于100
select(Book).where((Book.author.like("曹%")) | (Book.price > 100))

# 包含查询：id 在列表里
select(Book).where(Book.id.in_([1, 3, 5, 7]))
```

| 查询类型 | ORM 写法 | 等价 SQL |
|---|---|---|
| 模糊查询 | `Book.author.like("曹%")` | `WHERE author LIKE '曹%'` |
| 或查询 | `(条件A) \| (条件B)` | `WHERE A OR B` |
| 包含查询 | `Book.id.in_([1,3,5,7])` | `WHERE id IN (1,3,5,7)` |
