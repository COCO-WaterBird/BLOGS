---
title: "FastAPI 进阶 ORM 创建数据"
description: "使用 SQLAlchemy ORM 向数据库插入数据，介绍 add、add_all 和批量插入方法"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 26
tags: ["Python", "FastAPI", "Backend"]
---


## 数据库操作 - 新增

核心步骤：定义 ORM 对象 → 添加对象到事务：`add(对象)` → `commit` 提交到数据库

```python
@app.post("/book/add_book")
async def add_book(book: BookBase, db: AsyncSession = Depends(get_database)):
    # 获取 book 参数，创建图书对象（__dict__ 返回 book 对象的属性字典）
    book_obj = Book(**book.__dict__)
    db.add(book_obj)
    await db.commit()
    return book
```

**逐行解释：**

```python
@app.post("/book/add_book")
```
注册 POST 路由，新增数据用 POST 不用 GET。

---

```python
async def add_book(book: BookBase, db: AsyncSession = Depends(get_database)):
```
- `book: BookBase` → 请求体参数，`BookBase` 是 Pydantic 模型，定义新增书籍的字段
- `db` → 数据库会话，依赖注入获取

---

```python
book_obj = Book(**book.__dict__)
```
- `book.__dict__` → 把 Pydantic 对象转成字典，如 `{"bookname": "Python", "price": 99.9, ...}`
- `**` → 解包字典，把键值对展开为关键字参数
- `Book(...)` → 用字典里的数据创建一个 Book ORM 对象

等价写法：
```python
book_obj = Book(bookname=book.bookname, author=book.author, price=book.price, ...)
```

---

```python
db.add(book_obj)
```
- `db.add(...)` → 把 book_obj 加入事务，此时**还没写入数据库**，只是放入待提交队列

---

```python
await db.commit()
```
- `commit()` → 提交事务，数据**真正写入数据库**
- `await` → 等待提交完成

---

```python
return book
```
返回新增的书籍数据。

---

### 新增流程

```
创建 Book ORM 对象
    ↓
db.add(book_obj)    ← 加入事务队列
    ↓
await db.commit()   ← 提交，真正写入数据库
    ↓
return book
```

---

### BookBase 定义示例

```python
class BookBase(BaseModel):
    bookname: str
    author: str
    price: float
    publisher: str
```


## 新增书籍代码逐词解释

---

### 数据模型部分

```python
class BookBase(BaseModel):
```
- `class` → Python 定义类的关键字
- `BookBase` → 类名，Base 表示基础数据结构
- `(BaseModel)` → 继承 Pydantic 的 BaseModel，让 FastAPI 能自动解析请求体 JSON

---

```python
    bookname: str
    author: str
    publisher: str
```
- `bookname` / `author` / `publisher` → 字段名
- `:` → 类型注解分隔符
- `str` → 字符串类型，必填，不能为空

---

```python
    price: float
```
- `price` → 字段名
- `float` → 浮点数类型，支持小数，如 `99.9`

---

### 路由部分

```python
@app.post("/book/add_book")
```
- `@` → 装饰器符号
- `app` → FastAPI 应用实例
- `.post` → 注册 POST 路由，新增数据用 POST
- `"/book/add_book"` → 路径字符串

---

```python
async def add_book(book: BookBase, db: AsyncSession = Depends(get_database)):
```
- `async` → 异步关键字
- `def` → 定义函数
- `add_book` → 函数名
- `book` → 参数名，接收请求体数据
- `BookBase` → 类型注解，FastAPI 自动把请求体 JSON 转成 BookBase 对象
- `db` → 参数名，代表数据库会话
- `AsyncSession` → 类型注解，异步会话类型
- `Depends(get_database)` → 依赖注入，FastAPI 自动调用 `get_database` 获取会话

---

```python
    book_obj = Book(**book.__dict__)
```
- `book_obj` → 变量名，存储 ORM 对象
- `Book(...)` → 创建 Book ORM 模型实例
- `**` → 字典解包符号，把字典展开为关键字参数
- `book.__dict__` → 把 BookBase 对象转成字典

展开过程：
```python
book.__dict__ 
# → {"bookname": "Python入门", "author": "张三", "price": 99.9, "publisher": "黑马"}

Book(**book.__dict__)
# 等价于
Book(bookname="Python入门", author="张三", price=99.9, publisher="黑马")
```

---

```python
    db.add(book_obj)
```
- `db` → 数据库会话
- `.add(...)` → 把 book_obj 加入事务队列，此时**还没写入数据库**

---

```python
    await db.commit()
```
- `await` → 等待异步操作完成
- `db.commit()` → 提交事务，数据**真正写入数据库**

---

```python
    return book
```
返回新增的书籍数据，FastAPI 自动转成 JSON。

---

### 完整流程

```
前端发送 POST 请求，携带 JSON 数据
    ↓
FastAPI 自动解析为 BookBase 对象
    ↓
Book(**book.__dict__) 创建 ORM 对象
    ↓
db.add(book_obj) 加入事务队列
    ↓
await db.commit() 提交，写入数据库
    ↓
return book 返回数据
```
