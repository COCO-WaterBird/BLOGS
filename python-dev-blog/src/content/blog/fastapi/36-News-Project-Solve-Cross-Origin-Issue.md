---
title: "头条新闻项目解决跨域问题"
description: "解决前端与后端分离架构中的跨域资源共享（CORS）问题，配置 FastAPI 跨域中间件"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 头条新闻项目实战"
order: 36
tags: ["Python", "FastAPI", "Backend"]
---


## 跨域资源共享 CORS

跨域资源共享（CORS）是一种**浏览器安全机制**，用于允许运行在一个源（Origin）的 Web 应用，通过浏览器向另一个源的服务器发起跨域 HTTP 请求，并在**服务器授权**的前提下获取资源。

---

### 同源的三个条件

三个条件必须**同时满足**才算同源，任意一个不同就是跨域：

- 协议（如 `http` vs `https`）
- 域名（如 `example.com` vs `api.example.com`）
- 端口（如 `:5173` vs `:8000`）

---

### 跨域判断示例

| 前端 | 后端 | 是否跨域 |
|---|---|---|
| `http://localhost:5173` | `http://localhost:8000` | ✅ 跨域（端口不同） |
| `http://example.com` | `http://api.example.com` | ✅ 跨域（域名不同） |
| `http://example.com` | `http://example.com` | ❌ 不跨域（完全相同） |

---

### 在 FastAPI 中解决跨域

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],  # 允许的前端地址
    allow_credentials=True,
    allow_methods=["*"],   # 允许所有 HTTP 方法
    allow_headers=["*"],   # 允许所有请求头
)
```

---

### 一句话总结

前端和后端地址的**协议、域名、端口**只要有一个不同，浏览器就会拦截请求，需要后端配置 CORS 来允许跨域访问。


## 跨域资源共享 CORS - 实际场景

### 前后端分离的跨域问题

| | 前端 Vue | 后端 FastAPI |
|---|---|---|
| **地址** | `http://localhost:5173` | `http://127.0.0.1:8000` |
| **端口** | 5173 | 8000 |

端口不同 → **跨域** ✅

---

### 为什么会跨域？

```
前端地址：http://localhost:5173
后端地址：http://127.0.0.1:8000
                              ↑
                         端口不同，跨域！
```

浏览器发现端口不同，会**拦截请求**，导致前端拿不到数据。

---

### 解决方案：在 FastAPI 配置 CORS

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],  # 允许前端地址访问
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

配置完成后，FastAPI 会在响应头里加上授权信息，浏览器就不再拦截了。


## CORS 中间件

CORS：让后端主动告诉浏览器：这个前端"允许访问"。

```python
from fastapi.middleware.cors import CORSMiddleware

# 允许的来源（可以是域名列表）
origins = [
    "http://localhost",
    "http://localhost:3000",
    "https://your-frontend-domain.com"
]

# 添加 CORS 中间件
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],        # 允许访问的源
    allow_credentials=True,     # 允许携带 Cookie
    allow_methods=["*"],        # 允许所有请求方法
    allow_headers=["*"],        # 允许所有请求头
)
```

**逐行解释：**

```python
from fastapi.middleware.cors import CORSMiddleware
```
从 FastAPI 的中间件模块导入 CORS 中间件类。

---

```python
origins = ["http://localhost", "http://localhost:3000", "https://your-frontend-domain.com"]
```
定义允许访问的前端地址列表，只有列表里的地址才能跨域访问后端。

---

```python
app.add_middleware(CORSMiddleware, ...)
```
- `add_middleware` → 给应用添加中间件
- `CORSMiddleware` → 指定使用 CORS 中间件

---

```python
allow_origins=["*"]
```
- `["*"]` → 允许所有来源，开发时方便，**生产环境建议改成具体地址列表**

---

```python
allow_credentials=True
```
允许前端携带 Cookie，登录验证时需要开启。

---

```python
allow_methods=["*"]
```
允许所有 HTTP 方法：GET、POST、PUT、DELETE 等。

---

```python
allow_headers=["*"]
```
允许所有请求头，包括自定义请求头（如 Authorization token）。

---

### 生产环境推荐写法

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://your-frontend-domain.com"],  # 指定具体地址
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["*"],
)
```


# CORS 跨域问题详解

## 1. 分析报错原因

错误信息：
```
Access to XMLHttpRequest at 'http://127.0.0.1:8000/api/news/...' from origin 
'http://localhost:5173' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' 
header is present on the requested resource.
```

**原因：** 前端页面运行在 `http://localhost:5173`（Vite 开发服务器），却向 `http://127.0.0.1:8000`（后端 API）发起了 HTTP 请求。虽然都是本机，但浏览器认为这是**跨域请求**，因为两者的**端口不同、host 写法也不同**（`localhost` vs `127.0.0.1`）。

服务器响应中没有返回 `Access-Control-Allow-Origin` 响应头，浏览器的同源策略就直接拦截了这个请求。

> 注意：这个拦截发生在**浏览器端**，请求实际上已经到达服务器，只是响应被浏览器挡住了。

---

## 2. 同源的三个条件

两个 URL 必须**同时满足以下三点**才算同源：

| 条件 | 说明 | 示例（以 `http://localhost:5173` 为基准） |
|------|------|------------------------------------------|
| **协议相同** | http vs https | `https://localhost:5173` ❌ |
| **域名相同** | host 必须一致 | `http://127.0.0.1:5173` ❌ |
| **端口相同** | 端口号必须一致 | `http://localhost:8000` ❌ |

三者**缺一不可**，任何一个不同就是跨域。

---

## 3. 如何解决跨域问题

### 方法一：后端配置 CORS 响应头（最常用 ✅）

让服务器在响应中加上允许跨域的 header：

```
Access-Control-Allow-Origin: *
# 或者指定具体来源（更安全）
Access-Control-Allow-Origin: http://localhost:5173
```

**FastAPI 示例：**
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**Spring Boot 示例：**
```java
@CrossOrigin(origins = "http://localhost:5173")
@RestController
public class NewsController { ... }
```

---

### 方法二：前端开发服务器配置反向代理

让前端的请求先打到自己的开发服务器，再由开发服务器转发给后端，绕开浏览器的跨域检查。

**Vite `vite.config.js` 示例：**
```js
export default {
  server: {
    proxy: {
      '/api': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true,
      }
    }
  }
}
```

这样前端请求 `/api/news/...` 时，浏览器看到的是同源请求，由 Vite 悄悄代理转发。

---

### 方法三：Nginx 反向代理（生产环境）

在 Nginx 中统一处理，前后端都走同一个域名/端口，彻底消除跨域：

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:8000/api/;
}
```

---

### 总结对比

| 方法 | 适用场景 | 推荐度 |
|------|----------|--------|
| 后端配置 CORS | 开发 & 生产均可 | ⭐⭐⭐ |
| 前端 dev proxy | 仅开发环境 | ⭐⭐⭐ |
| Nginx 反向代理 | 生产环境标准做法 | ⭐⭐⭐ |