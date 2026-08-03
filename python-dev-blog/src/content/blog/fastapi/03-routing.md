---
title: "FastAPI 路由"
description: "路由是 URL 地址和处理函数之间的映射关系，决定了用户访问某个网址时服务器执行哪段代码并返回结果"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 3
tags: ["Python", "FastAPI", "Backend"]
---

<img src="/images/04-fastapi-basics-routing1.png" alt="fastapi basics routing1" class="blog-image"/>

#路由
- 是URL地址和处理函数之间的映射关系.它决定了当用户访问具体某个网址时,服务器应该执行哪段代码来返回结果.

```python
@app.get("/")
async def root():
    return {"message":"hello world"}
```

- 装饰器
    - app:FastAPI实例
    - .get:请求方法
    - ("/"):请求路径
- 响应结果