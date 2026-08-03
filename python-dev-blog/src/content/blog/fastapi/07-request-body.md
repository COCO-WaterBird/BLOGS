---
title: "FastAPI 请求体参数"
description: "请求体用于在 POST/PUT 请求中携带大量数据，FastAPI 通过 Pydantic 自动解析 JSON 请求体"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 7
tags: ["Python", "FastAPI", "Backend"]
---

## 请求体参数

### HTTP 请求的三个组成部分

| 部分 | 内容 |
|---|---|
| ① 请求行 | 包含方法、URL、协议版本 |
| ② 请求头 | 元数据信息（Content-Type、Authorization 等） |
| ③ **请求体** | **实际要发送的数据内容** |

---

### 请求体

- **位置：** HTTP 请求的消息体（body）中
- **作用：** 创建、更新资源，携带大量数据，如 JSON
- **方法：** POST、PUT 等



### 1. 定义类型

```python
from pydantic import BaseModel

class User(BaseModel):
    username: str
    password: str
```

- `BaseModel` → pydantic 的基类，继承它才能用于请求体参数
- `username: str` → 字段名和类型，FastAPI 会自动校验传入的数据类型



### 2. 类型注解

```python
@app.post("/register")
async def register(user: User):
    return user
```

- `@app.post` → 注册接口，用 POST 方法，因为要提交数据
- `user: User` → 参数类型是 `User`，FastAPI 自动从请求体里读取 JSON 数据并转成 `User` 对象
- `return user` → 返回用户数据

**请求示例：**

```json
POST /register
{
    "username": "张三",
    "password": "123456"
}
```


## 练习：用户注册接口

### 需求
注册接口，携带用户名和密码，类型为 str


### 代码

```python
from pydantic import BaseModel

# 定义请求体数据模型
class User(BaseModel):
    username: str
    password: str

# 注册接口
@app.post("/register")
async def register(user: User):
    return user
```

**逐行解释：**

- `class User(BaseModel)` → 定义请求体结构，继承 `BaseModel` 才能被 FastAPI 识别为请求体
- `username: str` → 用户名，字符串类型，必填
- `password: str` → 密码，字符串类型，必填
- `@app.post("/register")` → POST 方法，提交数据用 POST 不用 GET
- `user: User` → FastAPI 自动从请求体 JSON 里读取数据，转成 `User` 对象
- `return user` → 返回用户数据

**请求示例：**

```json
POST /register
{
    "username": "张三",
    "password": "123456"
}
```

**返回示例：**

```json
{
    "username": "张三",
    "password": "123456"
}
```
