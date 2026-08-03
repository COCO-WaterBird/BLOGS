---
title: "FastAPI 进阶 ORM 分页查询"
description: "使用 SQLAlchemy ORM 实现数据分页查询，介绍 limit、offset 和分页实现方式"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 24
tags: ["Python", "FastAPI", "Backend"]
---


## 数据库操作 - 分页查询

分页查询：`select().offset().limit()`

- `offset` → 跳过的记录数
- `limit` → 返回的记录数

---

### 代码示例

```python
@app.get("/book/page")
async def get_book_page(
    page: int = 1,
    page_size: int = 10,
    db: AsyncSession = Depends(get_database)
):
    offset = (page - 1) * page_size
    result = await db.execute(
        select(Book).offset(offset).limit(page_size)
    )
    books = result.scalars().all()
    return books
```

---

### offset 和 limit 的关系

```
第1页：offset=0,  limit=10  → 取第 1~10  条
第2页：offset=10, limit=10  → 取第 11~20 条
第3页：offset=20, limit=10  → 取第 21~30 条
```

公式：`offset = (页码 - 1) × 每页数量`

---

### 等价 SQL

```sql
-- 第1页，每页10条
SELECT * FROM book LIMIT 10 OFFSET 0;

-- 第2页，每页10条
SELECT * FROM book LIMIT 10 OFFSET 10;
```


## 数据库操作 - 分页查询

分页查询：`select().offset().limit()`

- `offset` → 跳过的记录数
- `limit` → 返回的记录数

---

### 分页计算规律

| 当前页码 | 每页数量（limit） | 跳过数量（offset） |
|---|---|---|
| 1 | 10 | 0 |
| 2 | 10 | 10 |
| 3 | 10 | 20 |
| 4 | 10 | 30 |

**公式：`offset = (页码 - 1) × limit`**

---

### 代码示例

```python
@app.get("/book/page")
async def get_book_page(
    page: int = 1,
    page_size: int = 10,
    db: AsyncSession = Depends(get_database)
):
    offset = (page - 1) * page_size
    result = await db.execute(
        select(Book).offset(offset).limit(page_size)
    )
    books = result.scalars().all()
    return books
```

---

### 等价 SQL

```sql
-- 第1页
SELECT * FROM book LIMIT 10 OFFSET 0;

-- 第2页
SELECT * FROM book LIMIT 10 OFFSET 10;

-- 第3页
SELECT * FROM book LIMIT 10 OFFSET 20;
```

## 分页查询代码示例

```python
@app.get("/book/get_books")
async def get_book_list(
    page: int = 1,
    page_size: int = 3,
    db: AsyncSession = Depends(get_database)
):
    skip = (page - 1) * page_size
    stmt = select(Book).offset(skip).limit(page_size)
    result = await db.execute(stmt)
    books = result.scalars().all()
    return {"books": books}
```

**逐行解释：**

```python
page: int = 1,
page_size: int = 3,
```
- `page` → 当前页码，默认第1页
- `page_size` → 每页返回几条，默认3条
- 两个都是查询参数，访问时可以传：`/book/get_books?page=2&page_size=3`

---

```python
skip = (page - 1) * page_size
```
计算跳过的记录数：
- 第1页：`(1-1) * 3 = 0`，跳过0条
- 第2页：`(2-1) * 3 = 3`，跳过3条
- 第3页：`(3-1) * 3 = 6`，跳过6条

---

```python
stmt = select(Book).offset(skip).limit(page_size)
```
- `stmt` → 变量名，存储 SQL 语句对象（statement 的缩写）
- `select(Book)` → `SELECT * FROM book`
- `.offset(skip)` → 跳过 skip 条记录
- `.limit(page_size)` → 只取 page_size 条记录

等价 SQL（第2页）：
```sql
SELECT * FROM book LIMIT 3 OFFSET 3;
```

---

```python
result = await db.execute(stmt)
```
执行 SQL，`stmt` 单独定义是为了让代码更清晰。

---

```python
return {"books": books}
```
返回包装后的 JSON，比直接 `return books` 多了一层 `books` 键，格式更规范。

**返回示例：**
```json
{
    "books": [
        {"id": 1, "bookname": "Python入门", ...},
        {"id": 2, "bookname": "FastAPI实战", ...},
        {"id": 3, "bookname": "数据库原理", ...}
    ]
}
```




## 分页查询代码逐词解释

```python
@app.get("/book/get_book_list")
```
- `@` → 装饰器符号
- `app` → FastAPI 应用实例
- `.get` → 注册 GET 请求路由
- `"/book/get_book_list"` → 路径字符串

---

```python
async def get_book_list(
```
- `async` → 异步关键字，函数里可以用 `await`
- `def` → 定义函数的关键字
- `get_book_list` → 函数名

---

```python
    page: int = 1,
```
- `page` → 参数名，表示当前页码
- `:` → 类型注解分隔符
- `int` → 整数类型
- `= 1` → 默认值是1，不传时自动用第1页

---

```python
    page_size: int = 3,
```
- `page_size` → 参数名，表示每页返回几条
- `int` → 整数类型
- `= 3` → 默认值是3，不传时每页返回3条

---

```python
    db: AsyncSession = Depends(get_database)
```
- `db` → 参数名，代表数据库会话
- `AsyncSession` → 类型注解，异步会话类型
- `=` → 赋值，设置默认值
- `Depends` → FastAPI 依赖注入工具
- `get_database` → 依赖项函数，FastAPI 自动调用它，把会话注入到 `db`

---

```python
    skip = (page - 1) * page_size
```
- `skip` → 变量名，存储跳过的记录数
- `=` → 赋值
- `(page - 1)` → 页码减1，因为第1页跳过0条
- `*` → 乘法运算符
- `page_size` → 每页数量

计算示例：
```
第1页：(1-1) * 3 = 0   → 跳过0条
第2页：(2-1) * 3 = 3   → 跳过3条
第3页：(3-1) * 3 = 6   → 跳过6条
```

---

```python
    stmt = select(Book).offset(skip).limit(page_size)
```
- `stmt` → 变量名，存储 SQL 语句（statement 缩写）
- `select(Book)` → 生成 `SELECT * FROM book`
- `.offset(skip)` → 跳过 skip 条记录
- `.limit(page_size)` → 只取 page_size 条记录

等价 SQL（第2页）：
```sql
SELECT * FROM book LIMIT 3 OFFSET 3;
```

---

```python
    result = await db.execute(stmt)
```
- `result` → 变量名，存储查询结果
- `await` → 等待异步操作完成
- `db.execute(stmt)` → 执行 stmt 里的 SQL 语句

---

```python
    books = result.scalars().all()
```
- `books` → 变量名，存储书籍列表
- `result.scalars()` → 从结果里提取 Book 对象
- `.all()` → 把所有结果转成列表

---

```python
    return books
```
返回书籍列表，FastAPI 自动转成 JSON。

**访问示例：**
```
/book/get_book_list           → 第1页，每页3条
/book/get_book_list?page=2    → 第2页，每页3条
/book/get_book_list?page=2&page_size=5  → 第2页，每页5条
```
