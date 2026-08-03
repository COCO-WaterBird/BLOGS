---
title: "FastAPI 进阶 ORM 删除数据"
description: "使用 SQLAlchemy ORM 删除数据库中的数据，介绍 delete 方法和软删除概念"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 28
tags: ["Python", "FastAPI", "Backend"]
---


## 数据库操作 - 删除书籍代码逐词解释

---

```python
@app.delete("/book/delete_book/{book_id}")
```
- `@` → 装饰器符号
- `app` → FastAPI 应用实例
- `.delete` → 注册 DELETE 路由，HTTP 方法专门用于**删除**资源
- `"/book/delete_book/{book_id}"` → 路径，`{book_id}` 是路径参数，指定要删除哪本书

---

```python
async def delete_book(book_id: int, db: AsyncSession = Depends(get_database)):
```
- `async` → 异步关键字
- `def` → 定义函数
- `delete_book` → 函数名
- `book_id: int` → 路径参数，要删除的书籍 id，整数类型
- `db` → 参数名，代表数据库会话
- `AsyncSession` → 类型注解，异步会话类型
- `Depends(get_database)` → 依赖注入，FastAPI 自动调用 `get_database` 获取会话

---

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
```
- `if` → 条件判断
- `db_book` → 查询结果
- `is` → 身份判断运算符，专门用来判断是否为 `None`
- `None` → Python 的空值，表示没有查到数据

---

```python
        raise HTTPException(
            status_code=404,
            detail="查无此书"
        )
```
- `raise` → 抛出异常，中断后续代码执行
- `HTTPException` → FastAPI 的 HTTP 异常类
- `status_code=404` → HTTP 状态码，表示资源未找到
- `detail="查无此书"` → 返回给客户端的错误信息

---

```python
    await db.delete(db_book)
```
- `await` → 等待异步操作完成
- `db.delete(db_book)` → 把 db_book 标记为待删除，此时**还没真正删除**，需要 commit 才生效

等价 SQL：
```sql
DELETE FROM book WHERE id = book_id;
```

---

```python
    await db.commit()
```
- `db.commit()` → 提交事务，数据**真正从数据库删除**
- `await` → 等待提交完成

---

```python
    return {
        "msg": "删除成功"
    }
```
- `return` → 返回响应
- `{"msg": "删除成功"}` → 字典，FastAPI 自动转成 JSON
- 因为数据已删除，没有数据可以返回，所以只返回提示信息

**返回示例：**
```json
{
    "msg": "删除成功"
}
```

---

### 完整流程

```
前端发送 DELETE 请求，携带 book_id
    ↓
db.get(Book, book_id) 查询书籍
    ↓
db_book is None → 返回404 "查无此书"
    ↓
db.delete(db_book) 标记为待删除
    ↓
db.commit() 提交，真正从数据库删除
    ↓
return {"msg": "删除成功"}
```
