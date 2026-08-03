---
title: "FastAPI 异常响应处理"
description: "FastAPI 中的 HTTPException 和自定义异常处理，统一捕获并返回友好的错误信息"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 14
tags: ["Python", "FastAPI", "Backend"]
---

## 异常处理 - HTTPException 示例

对于**客户端**引发的错误（4xx，如资源未找到、认证失败），应使用 `fastapi.HTTPException` 来中断正常处理流程，并返回标准错误响应。

---

### 代码示例

```python
from fastapi import FastAPI, HTTPException

@app.get('/news/{id}')
async def get_news(id: int):
    id_list = [1, 2, 3, 4, 5, 6]
    if id not in id_list:
        raise HTTPException(status_code=404, detail="当前id不存在")
    return {"id": id}
```

**逐行解释：**

- `from fastapi import FastAPI, HTTPException` → 导入 `HTTPException`，需要单独导入
- `id_list = [1, 2, 3, 4, 5, 6]` → 模拟数据库里存在的 id 列表
- `if id not in id_list` → 如果传入的 id 不在列表里
- `raise HTTPException(status_code=404, detail="当前id不存在")` → 抛出异常，返回404错误，`raise` 之后的代码不会执行
- `return {"id": id}` → id 存在时正常返回

---

### 返回结果对比

**id 存在时（`/news/1`）：**
```json
{"id": 1}
```

**id 不存在时（`/news/99`）：**
```json
{
    "detail": "当前id不存在"
}
```


## 异常处理练习

### 代码

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

@app.get("/")
async def root():
    return {"msg": "hello world"}

@app.get("/new/{id}")
async def get_news(id: int):
    id_list = [1, 2, 3, 4, 5, 6]
    if id not in id_list:
        raise HTTPException(status_code=404, detail="您查找的新闻不存在")
    return {"id": id}
```

**逐行解释：**

- `from fastapi import FastAPI, HTTPException` → 导入 FastAPI 框架和异常处理类
- `from pydantic import BaseModel` → 导入数据模型基类（本代码暂未用到，备用）
- `app = FastAPI()` → 创建 FastAPI 应用实例
- `@app.get("/")` → 根路由，访问 `http://127.0.0.1:8000/` 时执行
- `return {"msg": "hello world"}` → 返回 JSON
- `id_list = [1, 2, 3, 4, 5, 6]` → 模拟数据库中存在的 id
- `if id not in id_list` → id 不存在时抛出异常
- `raise HTTPException(status_code=404, detail="您查找的新闻不存在")` → 返回404错误

---

### 访问结果

**`/new/1`（id 存在）：**
```json
{"id": 1}
```

**`/new/99`（id 不存在）：**
```json
{"detail": "您查找的新闻不存在"}
```


## ORM 使用流程

### 第一步：安装

```bash
pip install sqlalchemy[asyncio]
pip install aiomysql  # 异步数据库驱动
```

---

### 第二步：建库、建表

```python
run_sync(Base.metadata.create_all)
```

---

### 第三步：操作数据

- 查询
- 新增
- 修改
- 删除

---

### 流程总结

```
安装依赖
  ↓
定义数据模型（映射数据库表）
  ↓
创建数据库连接
  ↓
建表
  ↓
增删改查
```
