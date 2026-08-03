---
title: "FastAPI 响应类型 HTML 格式"
description: "使用 FastAPI 返回 HTML 页面或 HTML 片段，通过 HTMLResponse 或模板引擎实现"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 11
tags: ["Python", "FastAPI", "Backend"]
---


## 响应类型设置方式

### 两种方式对比

| | 装饰器中指定响应类 | 返回响应对象 |
|---|---|---|
| **场景** | 固定返回类型（HTML、纯文本等） | 文件下载、图片、流式响应 |

---

### 1. 装饰器中指定响应类

```python
from fastapi.response imort HTMLResponse

@app.get("/html", response_class=HTMLResponse)
async def get_html():
    return "<h1>Hello World</h1>"
```


## 响应类型详解

### 1. `@app.get("/html")`

这是一个路由装饰器，意思是：当浏览器访问以下地址，并且请求方式是 `GET` 时，就执行下面对应的函数。

```
http://127.0.0.1:8000/html
```

例如：

```python
@app.get("/html", response_class=HTMLResponse)
async def get_html():
    return "<h1>Hello FastAPI</h1>"
```

访问 `/html` 时，就会执行 `get_html()`。


### 2. `response_class=HTMLResponse`

这个参数的作用是：指定响应类型为 HTML。

FastAPI 默认返回 JSON，比如：

```python
@app.get("/")
async def root():
    return {"msg": "hello"}
```

浏览器拿到的是 JSON：

```json
{"msg": "hello"}
```


