---
title: "FastAPI 进阶 ORM 在路由中使用"
description: "在 FastAPI 路由中集成 SQLAlchemy ORM，实现数据库操作的路由封装"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 19
tags: ["Python", "FastAPI", "Backend"]
---


## ORM - 路由匹配中使用 ORM

```python


##Day19  ORM - 路由匹配中使用 ORM
from fastapi import FastAPI, Depends
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from sqlalchemy import String, Float, DateTime, select, func
import datetime

app = FastAPI()

# 数据库连接
ASYNC_DATABASE_URL = "mysql+aiomysql://root:12345678@localhost:3306/fastapi_first?charset=utf8"

async_engine = create_async_engine(
    ASYNC_DATABASE_URL,
    echo=True,
    pool_size=10,
    max_overflow=20
)

# 基类
class Base(DeclarativeBase):
    pass


# 模型
class Book(Base):
    __tablename__ = "book"

    id: Mapped[int] = mapped_column(primary_key=True, comment="书籍id")
    bookname: Mapped[str] = mapped_column(String(255))
    author: Mapped[str] = mapped_column(String(255))
    price: Mapped[float] = mapped_column(Float)
    publisher: Mapped[str] = mapped_column(String(255))

    create_time: Mapped[datetime.datetime] = mapped_column(
        DateTime,
        server_default=func.now()
    )

    update_time: Mapped[datetime.datetime] = mapped_column(
        DateTime,
        server_default=func.now(),
        onupdate=func.now()
    )


# 创建 session
AsyncSessionLocal = async_sessionmaker(
    bind=async_engine,
    class_=AsyncSession,
    expire_on_commit=False
)


# 依赖注入
async def get_database():
    async with AsyncSessionLocal() as session:
        try:
            yield session
        except Exception:
            await session.rollback()
            raise


# 建表
async def create_tables():
    async with async_engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)


@app.on_event("startup")
async def startup():
    await create_tables()


@app.get("/")
async def root():
    return {"message": "Hello World"}


@app.get("/book/books")
async def get_book_list(db: AsyncSession = Depends(get_database)):
    result = await db.execute(select(Book))
    books = result.scalars().all()
    return books
```

核心：创建依赖项，使用 `Depends` 注入到处理函数

```python
# 创建异步会话工厂
AsyncSessionLocal = async_sessionmaker(
    bind=async_engine,        # 绑定数据库引擎
    class_=AsyncSession,      # 指定会话类
    expire_on_commit=False    # 会话对象不过期，不重新查询数据库
)

# 依赖项，用于获取数据库会话
async def get_database():
    async with AsyncSessionLocal() as session:
        try:
            yield session               # 返回数据库会话给路由处理函数
            await session.commit()      # 无异常，提交事务
        except Exception:
            await session.rollback()    # 有异常则回滚
            raise
        finally:
            await session.close()       # 关闭会话
```

---

**逐行解释：**

**`AsyncSessionLocal = async_sessionmaker(...)`**

创建一个会话工厂，相当于一个"造会话的机器"，每次调用 `AsyncSessionLocal()` 就生产一个新的数据库会话。

- `bind=async_engine` → 绑定之前创建的数据库引擎
- `class_=AsyncSession` → 指定生产的会话是异步会话类型
- `expire_on_commit=False` → 提交事务后，对象数据不过期，不需要重新查询数据库

---

**`async def get_database()`**

依赖项函数，负责创建、管理、关闭数据库会话：

- `async with AsyncSessionLocal() as session` → 创建一个新会话
- `yield session` → 把会话交给路由处理函数使用，路由函数执行完后继续往下走
- `await session.commit()` → 没有异常就提交事务，数据真正写入数据库
- `await session.rollback()` → 有异常就回滚，撤销所有操作
- `raise` → 重新抛出异常，让 FastAPI 处理
- `await session.close()` → 不管成功失败，最后都关闭会话，释放资源

---

**`yield` 和 `return` 的区别：**

```
return → 函数执行完直接结束
yield  → 函数暂停，把值交出去，等对方用完再继续执行
```

这里 `yield session` 把会话交给路由函数，路由函数执行完后，再回来执行 `commit` 或 `rollback`。

---

**使用方式：**

```python
@app.get("/books")
async def get_books(db = Depends(get_database)):
    # db 就是 yield 出来的 session
    result = await db.execute(select(Book))
    return result.scalars().all()
```


## ORM - 路由中查询数据

```python
@app.get("/book/books")
async def get_book_list(
    db: AsyncSession = Depends(get_database)
):
    # 查询所有书籍
    result = await db.execute(select(Book))  # Book 模型类
    user = result.scalars().all()
    return user
```

**逐行解释：**

```python
db: AsyncSession = Depends(get_database)
```
通过依赖注入获取数据库会话：
- `db` → 变量名，代表数据库会话
- `AsyncSession` → 类型注解，说明 db 是异步会话类型
- `Depends(get_database)` → FastAPI 自动调用 `get_database`，把 `yield` 出来的 session 注入到 db

---

```python
result = await db.execute(select(Book))
```
执行 SQL 查询：
- `select(Book)` → 生成 `SELECT * FROM book` 的 SQL 语句
- `db.execute(...)` → 执行这条 SQL
- `await` → 等待数据库返回结果
- `result` → 原始查询结果对象，还不是 Python 列表

---

```python
user = result.scalars().all()
```
把原始结果转成 Python 列表：
- `result.scalars()` → 提取每行的第一列（即 Book 对象）
- `.all()` → 把所有结果转成列表

---

```python
return user
```
返回书籍列表，FastAPI 自动转成 JSON。

---

**等价的 SQL：**

```sql
SELECT * FROM book;
```

**返回示例：**

```json
[
    {"id": 1, "bookname": "Python入门", "author": "张三", "price": 99.9, "publisher": "黑马出版社"},
    {"id": 2, "bookname": "FastAPI实战", "author": "李四", "price": 89.9, "publisher": "清华出版社"}
]
```



## ORM 完整代码逐词解释

---

### 导入部分

```python
from fastapi import FastAPI, Depends
```
- `from ... import` → Python 导入语法，从某个包里取出东西
- `FastAPI` → 创建应用的类
- `Depends` → 依赖注入工具

---

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
```
- `sqlalchemy.ext.asyncio` → SQLAlchemy 的异步子模块
- `create_async_engine` → 创建异步数据库引擎的函数
- `AsyncSession` → 异步数据库会话类
- `async_sessionmaker` → 创建异步会话工厂的函数

---

```python
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
```
- `DeclarativeBase` → 所有模型类的基类
- `Mapped` → 字段类型注解，写法：`Mapped[int]`、`Mapped[str]`
- `mapped_column` → 定义字段的具体属性

---

```python
from sqlalchemy import String, Float, DateTime, select, func
```
- `String` → 数据库 `VARCHAR` 类型
- `Float` → 数据库 `FLOAT` 类型
- `DateTime` → 数据库 `DATETIME` 类型
- `select` → 生成 SELECT 查询语句的函数
- `func` → SQL 函数集合，`func.now()` 表示当前时间

---

```python
import datetime
```
- `import` → 导入整个模块
- `datetime` → Python 内置的日期时间模块，用法：`datetime.datetime`

---

### 创建应用

```python
app = FastAPI()
```
- `app` → 变量名，存储应用实例
- `=` → 赋值符号
- `FastAPI()` → 调用 FastAPI 类，创建一个应用实例

---

### 数据库连接

```python
ASYNC_DATABASE_URL = "mysql+aiomysql://root:12345678@localhost:3306/fastapi_first?charset=utf8"
```
- `ASYNC_DATABASE_URL` → 全大写表示常量，存储数据库连接字符串
- `mysql` → 数据库类型
- `+aiomysql` → 异步驱动名称
- `root` → 数据库用户名
- `12345678` → 数据库密码
- `localhost` → 主机地址，本机
- `3306` → MySQL 默认端口
- `fastapi_first` → 数据库名
- `charset=utf8` → 字符编码

---

```python
async_engine = create_async_engine(
    ASYNC_DATABASE_URL,
    echo=True,
    pool_size=10,
    max_overflow=20
)
```
- `async_engine` → 变量名，存储引擎实例
- `create_async_engine(...)` → 调用函数创建异步引擎
- `echo=True` → 打印每条执行的 SQL，方便调试
- `pool_size=10` → 连接池保持10个常驻连接
- `max_overflow=20` → 高并发时额外最多创建20个连接

---

### 基类

```python
class Base(DeclarativeBase):
    pass
```
- `class` → Python 定义类的关键字
- `Base` → 类名
- `(DeclarativeBase)` → 继承 DeclarativeBase，拥有 ORM 的所有功能
- `pass` → 空语句，表示类体为空，什么都不加

---

### 模型类

```python
class Book(Base):
    __tablename__ = "book"
```
- `class Book(Base)` → 定义 Book 模型，继承 Base
- `__tablename__` → 双下划线是 Python 特殊属性，指定对应数据库的表名是 `book`

---

```python
    id: Mapped[int] = mapped_column(primary_key=True, comment="书籍id")
```
- `id` → 字段名
- `Mapped[int]` → 类型注解，Python 层面是整数
- `mapped_column(...)` → 定义字段属性
- `primary_key=True` → 设为主键，自动递增
- `comment="书籍id"` → 字段注释，存在数据库里

---

```python
    bookname: Mapped[str] = mapped_column(String(255))
    author: Mapped[str] = mapped_column(String(255))
    publisher: Mapped[str] = mapped_column(String(255))
```
- `Mapped[str]` → Python 层面是字符串类型
- `String(255)` → 数据库层面是 `VARCHAR(255)`，最多255个字符

---

```python
    price: Mapped[float] = mapped_column(Float)
```
- `Mapped[float]` → Python 层面是浮点数，支持小数，如 `99.9`
- `Float` → 数据库层面是 `FLOAT` 类型

---

```python
    create_time: Mapped[datetime.datetime] = mapped_column(
        DateTime,
        server_default=func.now()
    )
```
- `datetime.datetime` → 模块名.类名，表示日期时间类型
- `server_default=func.now()` → 数据库层面的默认值，插入时数据库自动填入当前时间

---

```python
    update_time: Mapped[datetime.datetime] = mapped_column(
        DateTime,
        server_default=func.now(),
        onupdate=func.now()
    )
```
- `onupdate=func.now()` → 每次更新这条记录时，自动刷新为当前时间

---

### 创建会话工厂

```python
AsyncSessionLocal = async_sessionmaker(
    bind=async_engine,
    class_=AsyncSession,
    expire_on_commit=False
)
```
- `AsyncSessionLocal` → 变量名，存储会话工厂
- `async_sessionmaker(...)` → 创建一个"造会话的机器"
- `bind=async_engine` → 绑定之前创建的数据库引擎
- `class_=AsyncSession` → 指定生产的会话类型，`class_` 加下划线是因为 `class` 是 Python 关键字
- `expire_on_commit=False` → 提交后对象数据不过期，不需要重新查询数据库

---

### 依赖注入

```python
async def get_database():
    async with AsyncSessionLocal() as session:
        try:
            yield session
        except Exception:
            await session.rollback()
            raise
```
- `async def` → 定义异步函数
- `async with AsyncSessionLocal() as session` → 创建一个新会话，赋值给 `session`
- `try` → 尝试执行，有异常跳到 `except`
- `yield session` → 把会话交给路由函数使用，路由函数执行完后继续往下
- `except Exception` → 捕获所有异常
- `await session.rollback()` → 有异常则回滚，撤销所有操作
- `raise` → 重新抛出异常，让 FastAPI 处理错误响应

---

### 建表

```python
async def create_tables():
    async with async_engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
```
- `async_engine.begin()` → 开启一个数据库事务
- `as conn` → 把连接对象赋值给 `conn`
- `await` → 等待异步操作完成
- `conn.run_sync(...)` → 在异步连接里执行同步函数
- `Base.metadata.create_all` → 根据所有模型类自动创建数据库表，已存在则跳过

---

```python
@app.on_event("startup")
async def startup():
    await create_tables()
```
- `@app.on_event("startup")` → 装饰器，FastAPI 启动时自动执行这个函数
- `await create_tables()` → 调用建表函数，等待建表完成

---

### 路由

```python
@app.get("/")
async def root():
    return {"message": "Hello World"}
```
根路由，返回 JSON，测试服务是否正常运行。

---

```python
@app.get("/book/books")
async def get_book_list(db: AsyncSession = Depends(get_database)):
    result = await db.execute(select(Book))
    books = result.scalars().all()
    return books
```
- `db: AsyncSession` → 参数名和类型注解，db 是异步会话
- `Depends(get_database)` → FastAPI 自动调用 `get_database`，把 `yield` 出来的 session 注入到 db
- `db.execute(select(Book))` → 执行 `SELECT * FROM book`
- `result.scalars()` → 从结果里提取 Book 对象
- `.all()` → 转成列表
- `return books` → 返回列表，FastAPI 自动转成 JSON
