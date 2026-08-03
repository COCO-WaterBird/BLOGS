---
title: "FastAPI 参数简介"
description: "FastAPI 中的参数分为路径参数和查询参数两类，用于让同一个接口根据不同的输入返回不同的输出，实现动态交互"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 4
tags: ["Python", "FastAPI", "Backend"]
---

## 同一段接口逻辑,根据参数不同返回不同的数据

<img src="/images/05-fastapi-basics-parameters-and-path-parameters1.png" alt="fastapi basics parameters-and-path-parameters1" class="blog-image"/>

- 参数就是客户端发送请求时附带的额外信息和指令
- 参数的作用:
    - 让同一个接口能根据不同的输入,返回不同的输出,实现动态交互

## 参数分类
<img src="/images/05-fastapi-basics-parameters-and-path-parameters2.png" alt="fastapi basics parameters-and-path-parameters2" class="blog-image"/>

## 路径参数

```python
@app.get("/book/{id}")
async def get_book(id:int):
    return {"id":id,"titile":f"这是第{id}本书"}
```
- get_book(id:int) 参数类型的注解
<img src="/images/05-fastapi-basics-parameters-and-path-parameters3.png" alt="fastapi basics parameters-and-path-parameters3" class="blog-image"/>

### 练习题: 以用户id为路径参数设计URL,要求响应结果包含用户id和名称(普通用户id)

```python
@app.get("/book/{id}")
async def get_id(id:int):
    return {'id':id, "name":f"{name}"}
```

## 路径参数-类型注解Path
导入FastAPI的Path函数

```python
@app.get("/book/{id}")
async def get_book(id: int = Path()):
    return {"id":id, "title":f"这是第{id}本书"}
```

| Path 参数 | 说明 |
|---|---|
| `...` | 必填 |
| `gt/ge`<br>`lt/le` | 大于/大于等于<br>小于/小于等于 |
| `description` | 描述 |
| `min_length`<br>`max_length` | 长度限制 |