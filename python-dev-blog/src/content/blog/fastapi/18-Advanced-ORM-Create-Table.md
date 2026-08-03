---
title: "FastAPI 进阶 ORM 创建表"
description: "使用 SQLAlchemy 在 FastAPI 中定义数据模型和创建数据库表"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 18
tags: ["Python", "FastAPI", "Backend"]
---



## ORM - 建表流程

```
创建数据库引擎 → 定义模型类 → 启动应用时建表
```

---

### 第一步：创建数据库引擎

```python
from sqlalchemy.ext.asyncio import create_async_engine

engine = create_async_engine(
    "mysql+aiomysql://user:password@localhost/dbname"
)
```

---

### 第二步：定义模型类

```python
from sqlalchemy.orm import DeclarativeBase
from sqlalchemy import Column, Integer, String

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    username = Column(String(50))
    password = Column(String(100))
```

---

### 第三步：启动应用时建表

```python
@app.on_event("startup")
async def startup():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
```

---

### 流程总结

| 步骤 | 作用 |
|---|---|
| 创建数据库引擎 | 建立和数据库的连接配置 |
| 定义模型类 | 用 Python 类描述数据库表结构 |
| 启动应用时建表 | 应用启动时自动在数据库里创建表 |


## ORM - 创建数据库引擎

使用 `create_async_engine` 创建异步引擎

```python
from sqlalchemy.ext.asyncio import create_async_engine

ASYNC_DATABASE_URL = "mysql+aiomysql://root:123456@localhost:3306/fastapi_test?charset=utf8"

# 创建异步引擎
async_engine = create_async_engine(
    ASYNC_DATABASE_URL,
    echo=True,          # 可选：输出 SQL 日志
    pool_size=10,       # 设置连接池中保持的持久连接数
    max_overflow=20     # 设置连接池允许创建的额外连接数
)
```

**逐行解释：**

- `from sqlalchemy.ext.asyncio import create_async_engine` → 导入异步引擎创建函数
- `ASYNC_DATABASE_URL` → 数据库连接字符串，格式为：

```
mysql+aiomysql://用户名:密码@主机:端口/数据库名?charset=utf8
```

- `echo=True` → 打印每条执行的 SQL 语句，方便调试，生产环境建议改为 `False`
- `pool_size=10` → 连接池保持10个常驻连接，避免每次请求都重新建立连接
- `max_overflow=20` → 高并发时可以额外再创建20个连接，超过后排队等待

---

### 连接字符串格式说明

```
mysql+aiomysql://root:123456@localhost:3306/fastapi_test?charset=utf8
│     │         │    │      │         │    │            │
│     │         │    │      │         │    数据库名      编码
│     │         │    │      主机       端口
│     │         用户名 密码
│     异步驱动
数据库类型
```


## ORM - 定义模型类

1. 基类，继承 `DeclarativeBase`（包含通用属性和字段的映射）
2. 定义数据库表对应的模型类

```python
class Base(DeclarativeBase):
    create_time: Mapped[datetime] = mapped_column(
        DateTime, insert_default=func.now(), default=datetime.now, comment="创建时间"
    )
    update_time: Mapped[datetime] = mapped_column(
        DateTime, insert_default=func.now(), onupdate=func.now(), default=datetime.now, comment="修改时间"
    )

class Book(Base):
    __tablename__ = "book"

    id: Mapped[int] = mapped_column(primary_key=True)
    bookname: Mapped[str] = mapped_column(String(255))
    author: Mapped[str] = mapped_column(String(255))
    ......
```

**逐行解释：**

- `class Base(DeclarativeBase)` → 所有模型类的基类，继承它才能被 ORM 识别
- `create_time` → 所有子类自动继承创建时间字段，插入时自动填入当前时间
- `update_time` → 所有子类自动继承修改时间字段，`onupdate=func.now()` 表示每次更新时自动刷新
- `class Book(Base)` → 定义 Book 模型，继承 Base，对应数据库里的 `book` 表
- `__tablename__ = "book"` → 指定对应的数据库表名
- `id: Mapped[int]` → id 字段，整数类型，`primary_key=True` 表示主键
- `Mapped[str]` → 字段类型注解，告诉 ORM 这个字段是字符串类型
- `mapped_column(String(255))` → 对应数据库里的 `VARCHAR(255)`

---

### Base 和 Book 的关系

```
Base（基类）
  ↓ 继承
Book（模型类）→ 对应数据库 book 表
User（模型类）→ 对应数据库 user 表
News（模型类）→ 对应数据库 news 表
```

所有模型类都继承 Base，自动拥有 `create_time` 和 `update_time` 字段。




## ORM 建表完整代码详细解释

```python
from fastapi import FastAPI, Query, Depends
from sqlalchemy.ext.asyncio import create_async_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from sqlalchemy import DateTime, String, Float, func   # ← 补上
from datetime import datetime                          # ← 补上

app = FastAPI()

# 1. 创建异步引擎
ASYNC_DATABASE_URL = "mysql+aiomysql://root:12345@localhost:3306/FastAPI_first?charset=utf8"
async_engine = create_async_engine(
    ASYNC_DATABASE_URL,
    echo=True,
    pool_size=10,
    max_overflow=20
)

# 2. 定义模型类
class Base(DeclarativeBase):
    create_time: Mapped[datetime] = mapped_column(
        DateTime, insert_default=func.now(), default=func.now, comment="创建时间"
    )
    update_time: Mapped[datetime] = mapped_column(
        DateTime, insert_default=func.now(), default=func.now, comment="修改时间"
    )

class Book(Base):
    __tablename__ = "book"
    id: Mapped[int] = mapped_column(primary_key=True, comment="书籍id")
    bookname: Mapped[str] = mapped_column(String(255), comment="书名")
    author: Mapped[str] = mapped_column(String(255), comment="作者")
    price: Mapped[float] = mapped_column(Float, comment="价格")
    publisher: Mapped[str] = mapped_column(String(255), comment="出版社")

# 3. 建表
async def create_tables():
    async with async_engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)

@app.on_event("startup")
async def startup_events():
    await create_tables()

@app.get("/")
async def root():
    return {"message": "Hello World"}
```


---

### 第一部分：导入

```python
from fastapi import FastAPI, Query, Depends
```
`from ... import ...` 是 Python 的导入语法，意思是"从某个包里取出某些东西来用"。
- `FastAPI` → 创建应用的类
- `Query` → 校验查询参数
- `Depends` → 依赖注入

---

```python
from sqlalchemy.ext.asyncio import create_async_engine
```
从 SQLAlchemy 的异步扩展模块里，导入 `create_async_engine` 函数。
- `sqlalchemy.ext.asyncio` → SQLAlchemy 的异步子模块
- `create_async_engine` → 创建异步数据库引擎的函数

---

```python
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
```
从 SQLAlchemy 的 ORM 模块里导入三个工具：
- `DeclarativeBase` → 所有模型类的基类，继承它才能被 ORM 识别
- `Mapped` → 类型注解，告诉 ORM 字段的 Python 类型，写法：`Mapped[int]`、`Mapped[str]`
- `mapped_column` → 定义字段的具体属性，比如长度、是否主键、注释等

---

```python
from sqlalchemy import DateTime, String, Float, func
```
从 SQLAlchemy 核心模块导入数据库字段类型：
- `DateTime` → 对应数据库的 `DATETIME` 类型
- `String` → 对应数据库的 `VARCHAR` 类型
- `Float` → 对应数据库的 `FLOAT` 类型
- `func` → SQL 函数集合，`func.now()` 表示数据库的当前时间函数

---

```python
from datetime import datetime
```
从 Python 内置的 `datetime` 模块导入 `datetime` 类，用于字段类型注解 `Mapped[datetime]`。

---

### 第二部分：创建应用

```python
app = FastAPI()
```
`=` 是赋值符号，`FastAPI()` 是调用 FastAPI 类创建一个实例，赋值给变量 `app`。之后所有路由都注册在 `app` 上。

---

### 第三部分：创建数据库引擎

```python
ASYNC_DATABASE_URL = "mysql+aiomysql://root:12345@localhost:3306/FastAPI_first?charset=utf8"
```
定义一个字符串变量，存储数据库连接信息，格式拆解：

```
mysql       → 数据库类型
+aiomysql   → 异步驱动名称
root        → 数据库用户名
12345       → 数据库密码
localhost   → 数据库主机（本机）
3306        → MySQL 默认端口
FastAPI_first → 数据库名
charset=utf8  → 编码格式
```

---

```python
async_engine = create_async_engine(
    ASYNC_DATABASE_URL,
    echo=True,
    pool_size=10,
    max_overflow=20
)
```
调用 `create_async_engine` 函数创建引擎，传入四个参数：
- `ASYNC_DATABASE_URL` → 连接字符串
- `echo=True` → 布尔值，`True` 表示打印每条执行的 SQL 语句，方便调试
- `pool_size=10` → 连接池保持10个常驻连接，避免每次请求都重新建立连接
- `max_overflow=20` → 高并发时最多额外再创建20个连接，超过后排队等待

---

### 第四部分：定义模型类

```python
class Base(DeclarativeBase):
```
`class` 是 Python 定义类的关键字，`Base` 是类名，`(DeclarativeBase)` 表示继承 `DeclarativeBase`。继承的意思是 Base 自动拥有 DeclarativeBase 的所有功能。

```python
    create_time: Mapped[datetime] = mapped_column(
        DateTime, insert_default=func.now(), default=func.now, comment="创建时间"
    )
```
定义 `create_time` 字段：
- `Mapped[datetime]` → 类型注解，Python 层面这个字段是 datetime 类型
- `DateTime` → 数据库层面对应 DATETIME 类型
- `insert_default=func.now()` → 插入数据时，数据库自动填入当前时间
- `default=func.now` → Python 层面的默认值（注意没有括号，传的是函数本身）
- `comment="创建时间"` → 字段注释，存在数据库里

```python
    update_time: Mapped[datetime] = mapped_column(
        DateTime, insert_default=func.now(), default=func.now, comment="修改时间"
    )
```
和 `create_time` 类似，多了 `onupdate=func.now()`，表示每次更新记录时自动刷新这个时间。

---

```python
class Book(Base):
    __tablename__ = "book"
```
定义 Book 模型类，继承 Base：
- `__tablename__` → 双下划线开头和结尾是 Python 特殊属性，这里指定对应数据库里的表名是 `book`

```python
    id: Mapped[int] = mapped_column(primary_key=True, comment="书籍id")
```
- `Mapped[int]` → 整数类型
- `primary_key=True` → 设为主键，数据库自动递增（1,2,3...）

```python
    bookname: Mapped[str] = mapped_column(String(255), comment="书名")
    author: Mapped[str] = mapped_column(String(255), comment="作者")
    publisher: Mapped[str] = mapped_column(String(255), comment="出版社")
```
- `Mapped[str]` → 字符串类型
- `String(255)` → 对应数据库 `VARCHAR(255)`，最多255个字符

```python
    price: Mapped[float] = mapped_column(Float, comment="价格")
```
- `Mapped[float]` → 浮点数类型，支持小数，比如 `99.9`
- `Float` → 对应数据库 `FLOAT` 类型

---

### 第五部分：建表

```python
async def create_tables():
```
`async def` 定义一个异步函数，`async` 表示函数里可以用 `await` 等待异步操作完成。

```python
    async with async_engine.begin() as conn:
```
`async with` 是异步上下文管理器，用来开启数据库事务：
- `async_engine.begin()` → 开始一个数据库事务
- `as conn` → 把连接对象赋值给变量 `conn`
- 代码块结束后自动提交或回滚，不需要手动处理

```python
        await conn.run_sync(Base.metadata.create_all)
```
- `await` → 等待这个异步操作完成再往下走
- `conn.run_sync(...)` → 在异步连接里执行同步函数
- `Base.metadata.create_all` → 根据所有继承 Base 的模型类，自动在数据库里创建对应的表，表已存在则跳过

---

```python
@app.on_event("startup")
async def startup_events():
    await create_tables()
```
- `@app.on_event("startup")` → 装饰器，表示 FastAPI 启动时自动执行这个函数
- `await create_tables()` → 调用建表函数，`await` 等待建表完成

---

```python
@app.get("/")
async def root():
    return {"message": "Hello World"}
```
根路由，返回 JSON，用来测试服务是否正常运行。

