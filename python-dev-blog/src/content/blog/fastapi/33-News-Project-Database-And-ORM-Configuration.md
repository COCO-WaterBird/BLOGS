---
title: "头条新闻项目数据库与 ORM 配置"
description: "头条新闻项目的数据库连接配置和 SQLAlchemy ORM 初始化设置"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 头条新闻项目实战"
order: 33
tags: ["Python", "FastAPI", "Backend"]
---


## 项目开发流程

```
建库 → 配置 ORM → 操作数据
```

---

### 路由模块模板

```python
from fastapi import APIRouter

router = APIRouter(prefix="/api/news", tags=["news"])

@router.get("/xx")
async def xx_xx():
    # 1. 数据库操作：增、删、改、查
    # 2. 响应结果
    pass
```

---

### 每个接口的固定步骤

```
1. 数据库操作（增删改查）
        ↓
2. 响应结果（return）
```

---

### 完整开发流程

**第一步：建库**
```sql
CREATE DATABASE toutiao;
```

**第二步：配置 ORM**
```python
# config/db_conf.py
async_engine = create_async_engine(ASYNC_DATABASE_URL)
AsyncSessionLocal = async_sessionmaker(bind=async_engine)
```

**第三步：操作数据**
```python
# routers/news.py
@router.get("/categories")
async def get_categories(db: AsyncSession = Depends(get_database)):
    # 查询
    result = await db.execute(select(Category))
    categories = result.scalars().all()
    return categories
```

## 配置 ORM

---

### 第一步：安装

```bash
pip install sqlalchemy[asyncio] aiomysql
```
- `sqlalchemy[asyncio]` → SQLAlchemy 异步支持
- `aiomysql` → 异步数据库驱动

---

### 第二步：建表

```python
# 1. create_async_engine 创建异步引擎
async_engine = create_async_engine(ASYNC_DATABASE_URL)

# 2. 定义模型基类（继承 DeclarativeBase）和模型类
class Base(DeclarativeBase):
    pass

class News(Base):
    __tablename__ = "news"
    id: Mapped[int] = mapped_column(primary_key=True)
    ...

# 3. run_sync(Base.metadata.create_all) 建表
async with async_engine.begin() as conn:
    await conn.run_sync(Base.metadata.create_all)
```

---

### 第三步：操作数据

```python
# 1. 路由处理函数注入数据库会话依赖项 Depends
async def get_data(db: AsyncSession = Depends(get_database)):

# 2. 查询数据
result = await db.execute(select(News))

# 3. 增加数据
db.add(news_obj)
await db.commit()

# 4. 更新数据（重新赋值）
db_news.title = data.title
await db.commit()

# 5. 删除数据
await db.delete(db_news)
await db.commit()
```

---

### 流程总结

```
安装依赖
    ↓
创建引擎 → 定义模型类 → 建表
    ↓
依赖注入获取会话 → 增删改查 → 返回结果
```

Config逐行逐词解释：

---

**第一行**
```python
from sqlalchemy.ext.asyncio import async_sessionmaker, AsyncSession, create_async_engine
```

- `from` — 从哪里来
- `sqlalchemy.ext.asyncio` — SQLAlchemy 库里专门处理异步的模块
- `import` — 导入以下东西
- `async_sessionmaker` — 会话工厂（用来批量生产 session 的模具）
- `AsyncSession` — 异步会话类（session 的类型）
- `create_async_engine` — 创建异步引擎的函数

---

**第二行 数据库URL**
```python
ASYNC_DATABASE_URL = "mysql+aiomysql://root:123456@localhost:3306/news_app?charset=utf8mb4"
```

- `ASYNC_DATABASE_URL` — 自定义变量名，全大写表示常量
- `mysql` — 数据库类型是 MySQL
- `aiomysql` — 异步驱动，专门让 Python 异步连 MySQL
- `root` — 数据库用户名
- `123456` — 数据库密码
- `localhost` — 数据库在本机
- `3306` — MySQL 默认端口号
- `news_app` — 数据库名称
- `charset=utf8mb4` — 字符集，支持中文和 emoji

---

**第三块 创建异步引擎**
```python
async_engine = create_async_engine(
    ASYNC_DATABASE_URL,
    echo=True,
    pool_size=10,
    max_overflow=20
)
```

- `async_engine` — 自定义变量名，存储引擎对象
- `create_async_engine` — 调用这个函数来创建引擎
- `ASYNC_DATABASE_URL` — 把上面的连接地址传进去
- `echo=True` — 每次执行 SQL 都打印到控制台，方便调试
- `pool_size=10` — 连接池常驻保持 10 条数据库连接
- `max_overflow=20` — 连接池满了之后最多再临时多开 20 条

---

**第四块 创建异步会话工厂**
```python
AsyncSessionLocal = async_sessionmaker(
    bind=async_engine,
    class_=AsyncSession,
    expire_on_commit=False
)
```

- `AsyncSessionLocal` — 自定义变量名，存储这个会话工厂
- `async_sessionmaker` — 调用这个函数创建工厂
- `bind=async_engine` — 把上面造好的引擎绑定进来
- `class_=AsyncSession` — 指定生产出来的 session 类型是异步的
- `expire_on_commit=False` — 提交事务后对象不过期，还能继续读数据

---

**第五块 依赖项,用于获取数据库会话**
```python
async def get_db():
    async with AsyncSessionLocal() as session:
        try:
            yield session
```

- `async` — 这是一个异步函数
- `def` — 定义函数
- `get_db` — 函数名，意思是"获取数据库连接"
- `async with` — 异步的 with 语句，用完自动关闭资源
- `AsyncSessionLocal()` — 调用工厂，生产一个 session 出来
- `as session` — 把这个 session 起名叫 session
- `try` — 开始捕获异常
- `yield session` — 把 session 借出去给调用方用，用完再回来执行后续清理

---

一句话总结每个部分的关系：

> **URL** 告诉去哪 → **engine** 建立连接 → **sessionmaker** 造模具 → **get_db** 每次借一个 session 出去用