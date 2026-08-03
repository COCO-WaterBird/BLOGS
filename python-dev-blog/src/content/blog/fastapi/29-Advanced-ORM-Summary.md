---
title: "FastAPI 进阶 ORM 总结"
description: "FastAPI 中 SQLAlchemy ORM 使用的全面总结，涵盖增删改查及最佳实践"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 29
tags: ["Python", "FastAPI", "Backend"]
---

## ORM 使用总结

### 第一步：安装

```bash
pip install sqlalchemy[asyncio] aiomysql
```
- `sqlalchemy[asyncio]` → SQLAlchemy 异步支持
- `aiomysql` → 异步数据库驱动

---

### 第二步：建表

```python
# 1. 创建异步引擎
async_engine = create_async_engine(ASYNC_DATABASE_URL)

# 2. 定义模型基类和模型类
class Base(DeclarativeBase):
    pass

class Book(Base):
    __tablename__ = "book"
    id: Mapped[int] = mapped_column(primary_key=True)
    ...

# 3. 建表
await conn.run_sync(Base.metadata.create_all)
```

---

### 第三步：操作数据

```python
# 1. 路由处理函数注入数据库会话依赖项 Depends
async def get_book(db: AsyncSession = Depends(get_database)):

# 2. 查询数据
result = await db.execute(select(Book))
books = result.scalars().all()

# 3. 增加数据
db.add(book_obj)
await db.commit()

# 4. 更新数据（重新赋值）
db_book.bookname = data.bookname
await db.commit()

# 5. 删除数据
await db.delete(db_book)
await db.commit()
```

---

### 增删改查对比

| 操作 | HTTP 方法 | 核心代码 | 需要先查询 | 需要 commit |
|---|---|---|---|---|
| 查询 | GET | `select()` | 否 | 否 |
| 新增 | POST | `db.add()` | 否 | 是 |
| 更新 | PUT | 重新赋值 | 是 | 是 |
| 删除 | DELETE | `db.delete()` | 是 | 是 |
