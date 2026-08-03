---
title: "FastAPI 进阶依赖注入"
description: "FastAPI 依赖注入系统详解，介绍 Depends 的用法、依赖的复用、有依赖和无依赖的混合使用"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 进阶"
order: 16
tags: ["Python", "FastAPI", "Backend"]
---


## 依赖注入

使用依赖注入系统来共享通用逻辑，减少代码重复。

---

### 问题：代码重复

三个接口都有相同的分页参数，代码完全重复：

```python
@app.get('/news/news_list')
async def get_news_list(
    skip: int = Query(0, ge=0),
    limit: int = Query(10, le=60)
):
    # 分页逻辑...
    return {"list": "新闻列表"}

@app.get("/users/user_list")
async def get_user_list(
    skip: int = Query(0, ge=0),
    limit: int = Query(10, le=60)
):
    # 分页逻辑...
    return {"users": "用户列表"}

@app.get("/news/category")
async def get_category(
    skip: int = Query(0, ge=0),
    limit: int = Query(10, le=60)
):
    # 分页逻辑...
    return {"category": "新闻分类"}
```

---

### 问题所在

- `skip` 和 `limit` 的定义在三个接口里**完全一样**
- 如果要修改分页规则，需要改三个地方
- 违反了 **DRY 原则**（Don't Repeat Yourself，不要重复自己）

---

### 解决方案：依赖注入

把公共逻辑抽出来，用 `Depends` 注入：

```python
from fastapi import Depends

def pagination(skip: int = Query(0, ge=0), limit: int = Query(10, le=60)):
    return {"skip": skip, "limit": limit}

@app.get('/news/news_list')
async def get_news_list(params: dict = Depends(pagination)):
    return {"list": "新闻列表", **params}

@app.get("/users/user_list")
async def get_user_list(params: dict = Depends(pagination)):
    return {"users": "用户列表", **params}

@app.get("/news/category")
async def get_category(params: dict = Depends(pagination)):
    return {"category": "新闻分类", **params}
```

这样分页逻辑只写一次，三个接口共享。



## 中间件 vs 依赖注入

| | 中间件 | 依赖注入 |
|---|---|---|
| **控制范围** | Everyone（所有请求） | 我说了算（指定接口） |
| **使用场景** | 全局统一处理 | 部分接口共享逻辑 |
| **例子** | 记录所有请求日志 | 只有部分接口需要分页参数 |

---

### 一句话区别

**中间件：** 所有请求都经过，不管你想不想。

**依赖注入：** 只有你主动声明 `Depends(xxx)` 的接口才会用到。



## 依赖注入 - 概念与优点

使用依赖注入系统来共享通用逻辑，避免代码重复。



### 核心概念

- **依赖项：** 可重用的组件（函数/类），负责提供某种功能或数据
- **注入：** FastAPI 自动帮你调用依赖项，并将结果"注入"到路径操作函数中



### 优点

- **代码复用：** 一次编写，多处使用
- **解耦：** 业务逻辑与基础设施代码分离
- **易于测试：** 轻松地用模拟依赖替换真实依赖进行测试



### 类比

就像餐厅的备料师傅（依赖项）和厨师（路径操作函数）：

- 备料师傅负责洗菜、切菜（通用逻辑）
- 厨师直接拿到处理好的食材（注入结果）开始炒菜
- 多个厨师都可以用同一个备料师傅，不需要每个厨师自己备料



## 依赖注入应用场景

| 场景 | 说明 |
|---|---|
| **处理请求参数** | 从请求中提取和验证参数（路径参数、查询参数、请求体） |
| **共享业务逻辑** | 抽取封装多个路由公用的逻辑代码 |
| **共享数据库连接** | 管理数据库会话的创建、使用、关闭 |
| **安全和认证** | 验证用户身份、检查权限和角色要求等 |

---

### 代码示例

**处理请求参数：**
```python
def pagination(skip: int = Query(0, ge=0), limit: int = Query(10, le=60)):
    return {"skip": skip, "limit": limit}
```

**共享数据库连接：**
```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.get("/users")
async def get_users(db = Depends(get_db)):
    return db.query(User).all()
```

**安全和认证：**
```python
def verify_token(token: str = Header(...)):
    if token != "valid_token":
        raise HTTPException(status_code=401, detail="无效token")
    return token

@app.get("/admin")
async def admin(token = Depends(verify_token)):
    return {"msg": "管理员页面"}
```



## 依赖注入 - 使用步骤

使用依赖注入系统来共享通用逻辑，避免代码重复。

---

### 三个步骤

**第一步：创建依赖项**

```python
async def common_parameters(
    skip: int = Query(0, ge=0),
    limit: int = Query(10, le=60)
):
    return {
        "skip": skip,
        "limit": limit
    }
```

**第二步：导入 Depends**

```python
from fastapi import Depends
```

**第三步：声明依赖项**

```python
@app.get("news/news_list")
async def get_news_list(
    commons = Depends(common_parameters)
):
    return commons
```

---

### 完整代码

```python
from fastapi import FastAPI, Depends, Query

app = FastAPI()

# 第一步：创建依赖项
async def common_parameters(
    skip: int = Query(0, ge=0),
    limit: int = Query(10, le=60)
):
    return {"skip": skip, "limit": limit}

# 第三步：声明依赖项
@app.get("/news/news_list")
async def get_news_list(commons = Depends(common_parameters)):
    return commons
```

---

### 执行流程

```
请求进入 /news/news_list?skip=0&limit=10
  ↓
FastAPI 自动调用 common_parameters()
  ↓
返回 {"skip": 0, "limit": 10}
  ↓
注入到 commons 变量
  ↓
get_news_list() 直接使用 commons
```



## 依赖注入完整代码解释

```python
from fastapi import FastAPI, Query, Depends
```
导入三个模块：`FastAPI` 框架、`Query` 查询参数校验、`Depends` 依赖注入。

---

```python
app = FastAPI()
```
创建 FastAPI 应用实例。

---

```python
@app.get("/")
async def root():
    return {"message": "Hello World"}
```
根路由，访问 `http://127.0.0.1:8000/` 返回 JSON。

---

```python
async def common_parameters(
    skip: int = Query(default=0, ge=0),
    limit: int = Query(default=10, le=60)
):
    return {"skip": skip, "limit": limit}
```
定义依赖项函数，封装公共分页逻辑：
- `skip` → 跳过的记录数，默认0，必须大于等于0
- `limit` → 返回的记录数，默认10，必须小于等于60
- `return {"skip": skip, "limit": limit}` → 返回分页参数字典

---

```python
@app.get("/news/news_list")
async def get_news_list(common = Depends(common_parameters)):
    return common
```
新闻列表接口：
- `Depends(common_parameters)` → FastAPI 自动调用 `common_parameters`，把结果注入到 `common`
- `return common` → 返回分页参数

---

```python
@app.get("/user/user_list")
async def get_user_list(common = Depends(common_parameters)):
    return common
```
用户列表接口，和新闻列表接口逻辑完全一样，共用同一个依赖项。

---

### 访问示例

**`/news/news_list?skip=0&limit=10`：**
```json
{"skip": 0, "limit": 10}
```

**`/user/user_list?skip=20`：**
```json
{"skip": 20, "limit": 10}
```



## 依赖注入 - 总结

### FastAPI 中，依赖注入系统有什么用？

抽取可复用的组件，实现代码复用、解耦且可轻松替换依赖项进行测试

---

### 怎么使用依赖注入系统？

**创建依赖项 → 导入 Depends → 声明依赖项**

```python
from fastapi import Depends

# 第一步：创建依赖项
async def common_parameters(
    skip: int = Query(0, ge=0),
    limit: int = Query(10, le=60)
):
    return {"skip": skip, "limit": limit}

# 第二步：导入 Depends（已在第一行导入）

# 第三步：声明依赖项
@app.get("news/news_list")
async def get_news_list(
    commons = Depends(common_parameters)
):
    return commons
```

---

### 三步总结

| 步骤 | 说明 |
|---|---|
| 创建依赖项 | 定义一个普通函数，封装公共逻辑 |
| 导入 Depends | `from fastapi import Depends` |
| 声明依赖项 | 在接口参数里写 `Depends(函数名)` |
