---
title: "FastAPI 路径参数"
description: "路径参数是 URL 路径的一部分，通过大括号 {param} 声明，FastAPI 自动进行类型转换和校验，支持 Path 类型注解"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 5
tags: ["Python", "FastAPI", "Backend"]
---

## FastAPI-Path参数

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
| `min_length`<br>`max_length` | 长度限制 <br> 长度限制 |



## 路径参数示例

### 1. 根据 ID 查找书籍

```python
@app.get("/book/{id}")
async def get_book(id: int = Path(..., gt=0, lt=101, description="书籍id,取值范围1~100")):
    return {"id": id, "title": f"这是第{id}本书"}
```

**逐行解释：**

- `@app.get("/book/{id}")` → 定义GET路由，`{id}` 是路径参数，用户访问 `/book/5` 时，`id=5`
- `id: int` → id必须是整数，传字符串会报错
- `Path(...)` → `...` 表示这个参数必填，不能省略
- `gt=0` → greater than，id必须大于0
- `lt=101` → less than，id必须小于101，所以取值范围是1~100
- `description` → 参数说明，显示在API文档里
- `return {"id": id, "title": f"这是第{id}本书"}` → 返回JSON，`f""` 是格式化字符串，把id插入文字里

---

### 2. 根据名字查找作者

```python
@app.get("/author/{name}")
async def get_name(name: str = Path(..., min_length=2, max_length=10)):
    return {"msg": f"这是{name}的信息"}
```

**逐行解释：**

- `@app.get("/author/{name}")` → 定义GET路由，`{name}` 是路径参数
- `name: str` → name必须是字符串
- `Path(...)` → 必填参数
- `min_length=2` → name最少2个字符
- `max_length=10` → name最多10个字符
- `return {"msg": f"这是{name}的信息"}` → 返回JSON
