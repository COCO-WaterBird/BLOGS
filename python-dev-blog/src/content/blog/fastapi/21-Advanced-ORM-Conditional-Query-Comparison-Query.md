---
title: "FastAPI 进阶 ORM 条件查询与比较查询"
description: "使用 SQLAlchemy ORM 实现条件查询，包括等于、大于、小于、范围等比较操作"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 21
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
# 查询 id 等于 1 的书
select(Book).where(Book.id == 1)

# 查询价格大于 50 的书
select(Book).where(Book.price > 50)

# 查询价格在 50~100 之间
select(Book).where(Book.price >= 50, Book.price <= 100)
```

---

**模糊查询：`like()`**

```python
# 查询书名包含"Python"的书
select(Book).where(Book.bookname.like("%Python%"))
```
- `%` → 通配符，表示任意字符
- `%Python%` → 包含 Python
- `Python%` → 以 Python 开头

---

**与非查询：`&`、`|`、`~`**

```python
# 与（AND）：价格大于50 且 作者是张三
select(Book).where((Book.price > 50) & (Book.author == "张三"))

# 或（OR）：价格大于50 或 作者是张三
select(Book).where((Book.price > 50) | (Book.author == "张三"))

# 非（NOT）：价格不大于50
select(Book).where(~(Book.price > 50))
```

---

**包含查询：`in_()`**

```python
# 查询 id 在列表里的书
select(Book).where(Book.id.in_([1, 2, 3]))
```
等价 SQL：`SELECT * FROM book WHERE id IN (1, 2, 3)`

---

### 对比 SQL

| ORM 写法 | 等价 SQL |
|---|---|
| `Book.id == 1` | `WHERE id = 1` |
| `Book.bookname.like("%Python%")` | `WHERE bookname LIKE '%Python%'` |
| `(A) & (B)` | `WHERE A AND B` |
| `(A) \| (B)` | `WHERE A OR B` |
| `Book.id.in_([1,2,3])` | `WHERE id IN (1,2,3)` |



## 查询条件 - 比较判断

比较判断：`==`、`>`、`<`、`>=`、`<=` 等

```python
@app.get("/book/{book_id}")
async def get_book_list(book_id: int, db: AsyncSession = Depends(get_database)):
    result = await db.execute(select(Book).where(Book.id == book_id))
    book = result.scalar_one_or_none()
    return book
```

**逐行解释：**

```python
@app.get("/book/{book_id}")
```
路由，`{book_id}` 是路径参数，访问 `/book/1` 时 `book_id=1`。

---

```python
async def get_book_list(book_id: int, db: AsyncSession = Depends(get_database)):
```
- `book_id: int` → 路径参数，整数类型
- `db: AsyncSession = Depends(get_database)` → 依赖注入，获取数据库会话

---

```python
result = await db.execute(select(Book).where(Book.id == book_id))
```
- `select(Book)` → `SELECT * FROM book`
- `.where(Book.id == book_id)` → 加上 `WHERE id = book_id` 条件
- 注意：ORM 里用 `==` 不是 `=`，因为 `=` 是 Python 赋值符号

等价 SQL：
```sql
SELECT * FROM book WHERE id = 1
```

---

```python
book = result.scalar_one_or_none()
```
- `scalar_one_or_none()` → 取一条结果
  - 有数据 → 返回 Book 对象
  - 没有数据 → 返回 `None`
  - 有多条数据 → 报错

和 `scalars().first()` 的区别：

| 方法 | 有数据 | 无数据 | 多条数据 |
|---|---|---|---|
| `scalar_one_or_none()` | 返回对象 | 返回 None | 报错 |
| `scalars().first()` | 返回第一条 | 返回 None | 返回第一条 |



## 查询条件代码逐词解释

---

### 第一个路由：按 ID 查询书籍

```python
@app.get("/book/get_book/{book_id}")
```
- `@` → 装饰器符号
- `app.get` → 注册 GET 路由
- `"/book/get_book/{book_id}"` → 路径，`{book_id}` 是路径参数，访问 `/book/get_book/1` 时 `book_id=1`

---

```python
async def get_book_list(book_id: int, db: AsyncSession = Depends(get_database)):
```
- `async def` → 定义异步函数
- `get_book_list` → 函数名
- `book_id: int` → 路径参数，类型是整数
- `db` → 变量名，代表数据库会话
- `AsyncSession` → 类型注解，db 是异步会话类型
- `=` → 赋值，设置默认值
- `Depends(get_database)` → FastAPI 自动调用 `get_database`，把会话注入到 `db`

---

```python
    result = await db.execute(select(Book).where(Book.id == book_id))
```
- `result` → 变量名，存储查询结果
- `await` → 等待异步操作完成
- `db.execute(...)` → 执行 SQL 语句
- `select(Book)` → 生成 `SELECT * FROM book`
- `.where(...)` → 添加 WHERE 条件
- `Book.id` → Book 模型的 id 字段
- `==` → ORM 里的等于判断，不是赋值
- `book_id` → 传入的路径参数值

等价 SQL：
```sql
SELECT * FROM book WHERE id = 1
```

---

```python
    book = result.scalar_one_or_none()
```
- `book` → 变量名，存储单条结果
- `result.scalar_one_or_none()` → 取一条结果
  - 有数据 → 返回 Book 对象
  - 无数据 → 返回 `None`
  - 多条数据 → 报错

---

```python
    return book
```
返回单条书籍数据，FastAPI 自动转成 JSON。

---

### 第二个路由：按价格查询书籍

```python
@app.get("/book/{search_book}")
```
- `{search_book}` → 路径参数，但注意这个路由目前没有用到这个参数

---

```python
async def get_search_book(search_book: str, db: AsyncSession = Depends(get_database)):
```
- `search_book: str` → 路径参数，字符串类型
- 其余和上面一样

---

```python
    result = await db.execute(select(Book).where(Book.price >= 200))
```
- `Book.price` → Book 模型的 price 字段
- `>=` → 大于等于
- `200` → 写死的价格条件

等价 SQL：
```sql
SELECT * FROM book WHERE price >= 200
```

---

```python
    books = result.scalars().all()
```
- `books` → 变量名，存储多条结果
- `result.scalars()` → 提取每行的 Book 对象
- `.all()` → 转成列表，返回所有数据

---

```python
    return books
```
返回书籍列表，FastAPI 自动转成 JSON。

---

### ⚠️ 注意

第二个路由的 `search_book` 参数**没有被使用**，价格写死为 `200`。
建议改成查询参数：

```python
@app.get("/book/search/price")
async def get_search_book(price: float, db: AsyncSession = Depends(get_database)):
    result = await db.execute(select(Book).where(Book.price >= price))
    books = result.scalars().all()
    return books
```
访问：`/book/search/price?price=200`
