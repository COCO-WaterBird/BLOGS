---
title: "FastAPI 基础"
description: "FastAPI 快速入门：创建第一个 API 接口，支持同步与异步、内置 Pydantic 数据验证、自动生成可交互式文档"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 0
tags: ["Python", "FastAPI", "Backend"]
---

# FastAPI 基础

FastAPI 是一个用于构建 Python Web API 的框架,用于快速构建API
Python基础 + 服务化能力 + AI开发


## 最简单的 FastAPI 接口


```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}
```

## 支持异步
1.同步
```python
@app.get("/sync") 
def func_sync():
    start = time.time()
    for i in range(10):
        time.sleep(1)
    end = time.time()
    return {"time":f'{end-start:.2f}s'}
```
- 只要在网址后面敲了/sync这个后缀,立马执行下面的函数
- 定义fun_sync函数
- time.time()获取当前精确到秒的时间,存到start里
- 循环10次,[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
- time.sleep(1)同步阻塞,每次睡眠1秒,循环10次,睡了10秒
- 再次获取电脑时间,记录成end
- 把结果return给浏览器:
    end - start:中间耗时

    :.2f 只保留小数点后2位

    f'{} f-string（格式化字符串字面量）

- 最终浏览器在屏幕上会看到：{"time": "10.00s"}

<img src="/images/sync.png" alt="Sync image" class="blog-image"/>

2.异步
```python
@app.get("/async") 
async def func_async():
    start = time.time()
    tasks = [asyncio.sleep(1) for i in range(10)]
    await asyncio.gather(*tasks)
    end = time.time()
    return {"time":f'{end-start:.2f}s'}
```
- 只要在网址后面敲了/async这个后缀,立马执行下面的函数
- async声明是一个异步函数
- start = time.time() 开始计时
- [... for i in range(10)] 是 Python 的一句话简写（列表推导式），相当于一口气创建了 10 个小任务。创建了tasks 列表
- await等候/期待 asyncio.gather(*tasks) 这 10 个并发（同时）开始跑！等10个任务跑完,再叫醒我
- end = time.time() 记录终点时间
- 最终浏览器在屏幕上会看到：{"time": "1.00s"}

<img src="/images/async.png" alt="Async image" class="blog-image"/>


## 类型提示与验证

```python
from pydantic import BaseModel
class User(BaseModel):
    username:str
    password:str

@app.post("/register")
async def register(user: User):
    return user
```

- Pydantic 是 Python 里专门用来做数据格式检查的超级神器。BaseModel（基础模型）就是它提供的一张空白表格模版。
- User 继承（套用）了 BaseModel
- 规定第 1 个格子叫 username（用户名），必须是 str（字符串/文本格式）。
- 规定第 2 个格子叫 password（密码），也必须是 str。
- 区别于之前的 @app.get（那是向服务器要网页/要数据），这里使用的是 @app.post。
  - POST 在网页开发里通常代表**“我要向服务器提交/创建新数据”**（比如注册、发帖、上传文件）。这里的意思是：“只要有人向 /register 网址提交数据，立刻触发下面的函数。”
- 定义异步注册动作
    - 括号里的 user: User：它告诉 FastAPI，当有数据提交过来时，请自动对照上面那张叫 User 的安检表进行检查。如果检查通过，就把数据自动打包成一个叫 user 的干净对象，供函数内部随意调用。
- 把收到的数据原封不动地扔回给浏览器。


## 可交互式文档
自动生成可交互式文档,浏览器中直接调用和测试API