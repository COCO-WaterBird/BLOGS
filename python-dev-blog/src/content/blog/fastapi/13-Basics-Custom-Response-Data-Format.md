---
title: "FastAPI 自定义响应数据格式"
description: "自定义 FastAPI 响应格式，包括统一响应结构、响应状态码、响应头设置等"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 13
tags: ["Python", "FastAPI", "Backend"]
---



## 自定义响应数据格式

```python
@app.get("/news/{id}")
async def get_news(id: int):
    return {
        "id": id,
    }
```

**逐行解释：**

- `@app.get("/news/{id}")` → GET 路由，`{id}` 是路径参数
- `id: int` → id 必须是整数
- `return {"id": id}` → 返回自定义 JSON 格式，只包含 id 字段

---

**实际开发中通常会统一响应格式：**

```python
@app.get("/news/{id}")
async def get_news(id: int):
    return {
        "code": 200,
        "msg": "success",
        "data": {
            "id": id
        }
    }
```

这样前端每次拿到的响应格式都一致，方便处理。


## 自定义响应数据格式 - response_model 示例

`response_model` 是路由操作装饰器（如 `@app.get` 或 `@app.post`）的关键参数，它通过一个 Pydantic 模型来严格定义和约束 API 端点的输出格式。这一机制在提供自动数据验证和序列化的同时，更是保障数据安全性的第一道防线。



### 代码示例

```python
from pydantic import BaseModel

class News(BaseModel):
    id: int
    title: str
    content: str

@app.get("/news/{id}", response_model=News)
async def get_news(id: int):
    return {
        "id": id,
        "title": f"这是第{id}本书",
        "content": "这是一本好书"
    }
```

**逐行解释：**

- `class News(BaseModel)` → 定义响应数据模型，规定返回的字段和类型
- `id: int` → 返回的 id 必须是整数
- `title: str` → 返回的 title 必须是字符串
- `content: str` → 返回的 content 必须是字符串
- `response_model=News` → 告诉 FastAPI 用 `News` 模型来过滤和验证返回数据
- `f"这是第{id}本书"` → 格式化字符串，把 id 插入文字里

**返回示例：**

```json
{
    "id": 1,
    "title": "这是第1本书",
    "content": "这是一本好书"
}
```



## response_model 数据验证

### 错误示例

```python
@app.get("/news/{id}", response_model=News)
async def get_news(id: int):
    return {
        "id": id,
        "title": f"这是第{id}本书"
        # 缺少 content 字段！
    }
```

### 错误信息

```
fastapi.exceptions.ResponseValidationError: 1 validation errors:
{'type': 'missing', 'loc': ('response', 'content'), 'msg': 'Field required', 'input': {'id': 66, 'title': '这是第66本书'}}
```

**错误原因：**

`News` 模型定义了三个必填字段：`id`、`title`、`content`，但返回数据里缺少了 `content`，FastAPI 检测到不符合 `response_model` 的定义，直接报错。

---

### 解决方式

**方式1：补全缺少的字段**

```python
return {
    "id": id,
    "title": f"这是第{id}本书",
    "content": "这是一本好书"  # ← 补上
}
```

**方式2：把字段设为可选**

```python
from typing import Optional

class News(BaseModel):
    id: int
    title: str
    content: Optional[str] = None  # ← 可选，默认None
```


## 总结：FastAPI 中怎么自定义响应数据的格式？

使用 `response_model`

---

### 步骤

**第一步：定义响应模型**

```python
from pydantic import BaseModel

class News(BaseModel):
    id: int
    title: str
    content: str
```

**第二步：在装饰器中指定 response_model**

```python
@app.get("/news/{id}", response_model=News)
async def get_news(id: int):
    return {
        "id": id,
        "title": f"这是第{id}本书",
        "content": "这是一本好书"
    }
```

---

### 作用

| 功能 | 说明 |
|---|---|
| 过滤字段 | 返回数据中多余的字段会被自动去掉 |
| 验证类型 | 返回数据类型不符合模型定义会报错 |
| 保障安全 | 防止敏感字段（如密码）被意外返回 |
| 自动文档 | API 文档中自动显示响应数据格式 |


