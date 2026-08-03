---
title: "FastAPI 进阶中间件"
description: "FastAPI 中间件的使用，介绍中间件的概念、如何编写自定义中间件以及常见中间件的应用场景"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 15
tags: ["Python", "FastAPI", "Backend"]
---


## 中间件

使用中间件为每个请求前后添加统一的处理逻辑。

---

### 使用场景

| | 场景 |
|---|---|
| 01 | 多个接口都需要**验证用户身份** |
| 02 | 多个接口都需要**记录日志、性能数据** |

---

### 类比

中间件就像公司的门禁：

```
每个人进门（请求）→ 先刷卡验证身份（中间件）→ 才能进入办公室（接口逻辑）
每个人出门（响应）→ 记录离开时间（中间件）→ 才能离开
```

不需要每个接口都单独写验证逻辑，中间件统一处理。

---

### 代码示例

```python
from fastapi import FastAPI, Request
import time

app = FastAPI()

@app.middleware("http")
async def log_requests(request: Request, call_next):
    start_time = time.time()          # 请求前：记录开始时间
    response = await call_next(request)  # 执行接口逻辑
    duration = time.time() - start_time  # 请求后：计算耗时
    print(f"请求耗时：{duration:.2f}s")
    return response
```



## 中间件（Middleware）

中间件是一个在**每次请求进入 FastAPI 应用时**都会被执行的函数。

它在请求到达实际的路径操作（路由处理函数）之前运行，并且在响应返回给客户端之前再运行一次。



### 请求流程

```
客户端
  ↓ 请求进入
中间件 A        ← 先处理请求
  ↓ 传递请求
中间件 B        ← 再处理请求
  ↓ 传递请求
路由处理函数    ← 执行业务逻辑
  ↓ 返回响应
中间件 B        ← 先处理响应
  ↓ 传递响应
中间件 A        ← 再处理响应
  ↓ 返回响应
客户端
```



### 关键特点

- 每次请求都会经过中间件，**不需要在每个接口单独写**
- 中间件执行两次：**请求进来时**一次，**响应返回时**一次
- 多个中间件按顺序执行，像洋葱一样层层包裹




## 中间件 - 代码示例

中间件：函数的顶部使用装饰器 `@app.middleware("http")`

```python
@app.middleware("http")
async def middleware(request, call_next):
    print('中间件开始处理 -- start')
    response = await call_next(request)
    print('中间件处理完成 -- end')
    return response
```

**逐行解释：**

- `@app.middleware("http")` → 注册中间件，`"http"` 表示拦截所有 HTTP 请求
- `request` → 当前请求对象，包含请求方法、URL、请求头等信息
- `call_next` → 把请求传递给下一个中间件或路由处理函数
- `print('中间件开始处理 -- start')` → 请求进来时执行，在路由处理函数之前
- `response = await call_next(request)` → 传递请求，等待路由处理函数执行完毕，拿到响应
- `print('中间件处理完成 -- end')` → 响应返回时执行，在路由处理函数之后
- `return response` → 把响应返回给客户端

---

### 执行顺序

```
请求进入
  ↓
print('start')         ← 路由执行前
  ↓
call_next(request)     ← 执行路由处理函数
  ↓
print('end')           ← 路由执行后
  ↓
返回响应
```



## 中间件执行顺序

```python
from fastapi import FastAPI

app = FastAPI()

@app.middleware("http")
async def middleware1(request, call_next):
    print("中间件1 start")
    response = await call_next(request)
    print("中间件1 end")
    return response

@app.middleware("http")
async def middleware2(request, call_next):
    print("中间件2 start")
    response = await call_next(request)
    print("中间件2 end")
    return response

@app.get("/")
async def root():
    return {"message": "Hello World"}
```



### 执行顺序

**请求进入：自下而上（后注册的先执行）**

**响应返回：自上而下**

```
请求进入
  ↓
中间件2 start    ← 后注册，先执行
  ↓
中间件1 start
  ↓
路由处理函数     ← 执行 root()
  ↓
中间件1 end
  ↓
中间件2 end      ← 后注册，最后结束
  ↓
响应返回客户端
```

---

### 打印结果

```
中间件2 start
中间件1 start
中间件1 end
中间件2 end
```



## 中间件 - 总结

### 中间件作用是什么？

为每个请求添加统一的处理逻辑（记录日志、身份认证、跨域、设置响应头、性能监控等）

---

### 中间件怎么定义？

函数的顶部使用装饰器 `@app.middleware("http")`

```python
@app.middleware("http")
async def middleware(request, call_next):
    print('中间件开始处理 -- start')
    response = await call_next(request)
    print('中间件处理完成 -- end')
    return response
```

---

### 多个中间件的执行顺序是？

- 请求进入：**自下而上**（后注册的先执行）
- 响应返回：**自上而下**

```
请求进入
  ↓
middleware2 start    ← 后注册，先执行
  ↓
middleware1 start
  ↓
路由处理函数
  ↓
middleware1 end
  ↓
middleware2 end
  ↓
响应返回
```
