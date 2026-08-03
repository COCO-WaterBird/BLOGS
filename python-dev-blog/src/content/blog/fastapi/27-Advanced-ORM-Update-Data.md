---
title: "FastAPI 进阶 ORM 更新数据"
description: "使用 SQLAlchemy ORM 更新数据库中的数据，介绍 update 方法和批量更新操作"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 27
tags: ["Python", "FastAPI", "Backend"]
---


## 数据库操作 - 更新书籍代码逐词解释

---

### 数据模型部分

```python
class BookUpdate(BaseModel):
```
- `class` → Python 定义类的关键字
- `BookUpdate` → 类名，Update 表示用于更新操作
- `(BaseModel)` → 继承 Pydantic 的 BaseModel，让 FastAPI 能自动解析请求体 JSON

---

```python
    bookname: str
    author: str
    publisher: str
```
- 字段名 + `:` + 类型，必填字符串字段

---

```python
    price: float
```
- `float` → 浮点数类型，支持小数

---

### 路由部分

```python
@app.put("/book/update_book/{book_id}")
```
- `@` → 装饰器符号
- `app.put` → 注册 PUT 路由，PUT 专门用于**更新**资源
- `"/book/update_book/{book_id}"` → 路径，`{book_id}` 是路径参数

---

```python
async def update_book(book_id: int, data: BookUpdate, db: AsyncSession = Depends(get_database)):
```
- `async def` → 定义异步函数
- `update_book` → 函数名
- `book_id: int` → 路径参数，要更新的书籍 id，整数类型
- `data: BookUpdate` → 请求体参数，包含要更新的字段
- `db: AsyncSession` → 数据库会话，异步类型
- `Depends(get_database)` → 依赖注入，自动获取会话

---

### 第一步：查询

```python
    db_book = await db.get(Book, book_id)
```
- `db_book` → 变量名，存储查询到的书籍 ORM 对象
- `await` → 等待异步操作完成
- `db.get(Book, book_id)` → 按主键查询
  - `Book` → 模型类
  - `book_id` → 主键值

等价 SQL：
```sql
SELECT * FROM book WHERE id = book_id;
```

---

```python
    if db_book is None:
        raise HTTPException(
            status_code=404,
            detail="查无此书"
        )
```
- `if` → 条件判断
- `db_book is None` → 判断书籍是否存在，`is None` 比 `== None` 更准确
- `raise` → 抛出异常，中断后续代码
- `HTTPException` → FastAPI 的 HTTP 异常类
- `status_code=404` → HTTP 状态码，资源未找到
- `detail="查无此书"` → 返回给客户端的错误信息

---

### 第二步：修改属性

```python
    db_book.bookname = data.bookname
    db_book.author = data.author
    db_book.price = data.price
    db_book.publisher = data.publisher
```
- `db_book.bookname` → ORM 对象的 bookname 属性
- `=` → 赋值，把新值覆盖旧值
- `data.bookname` → 请求体里传入的新书名

SQLAlchemy 会自动追踪这些属性变化，`commit` 时自动生成 UPDATE SQL。

等价 SQL：
```sql
UPDATE book 
SET bookname=?, author=?, price=?, publisher=? 
WHERE id=book_id;
```

---

### 第三步：提交

```python
    await db.commit()
```
- `db.commit()` → 提交事务，把修改**真正写入数据库**
- `await` → 等待提交完成

---

```python
    await db.refresh(db_book)
```
- `db.refresh(db_book)` → 从数据库重新加载最新数据，确保返回的是数据库里真实的值
- 不加这行，返回的可能是内存里的旧值

---

### 返回结果

```python
    return {
        "msg": "更新成功",
        "data": {
            "bookname": db_book.bookname,
            "author": db_book.author,
            "price": db_book.price,
            "publisher": db_book.publisher
        }
    }
```
- `"msg": "更新成功"` → 操作结果消息，前端可以用来显示提示
- `"data": {...}` → 返回更新后的书籍数据
- `db_book.bookname` → 从刷新后的 ORM 对象取最新值

**返回示例：**
```json
{
    "msg": "更新成功",
    "data": {
        "bookname": "Python进阶",
        "author": "李四",
        "price": 128.0,
        "publisher": "清华出版社"
    }
}
```

---

### 完整流程

```
前端发送 PUT 请求，携带 book_id 和新数据
    ↓
db.get(Book, book_id) 查询书籍
    ↓
book is None → 返回404
    ↓
修改 ORM 对象属性
    ↓
db.commit() 提交到数据库
    ↓
db.refresh() 重新加载最新数据
    ↓
return 返回更新结果
```
