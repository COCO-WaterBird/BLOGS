---
title: "头条新闻项目获取新闻分类模块化路由"
description: "实现获取新闻分类接口的模块化路由设计"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 头条新闻项目实战"
order: 34
tags: ["Python", "FastAPI", "Backend"]
---


## 接口实现流程

```
模块化路由 → 定义模型类 → 数据库 CRUD → 路由调用逻辑
```

---

### 第一步：模块化路由

- 定义 `APIRouter` 实例
- 注册路由 `include_router()`
- 参照接口规范文档

```python
router = APIRouter(prefix="/api/news", tags=["news"])
app.include_router(router)
```

---

### 第二步：定义模型类

- 参照数据库表

```python
class Base(DeclarativeBase):
    pass

class Category(Base):
    __tablename__ = "news_category"
    ......
```

---

### 第三步：数据库 CRUD

- `select(模型类)` → 查询
- `add()` → 新增
- `update()` → 更新
- `delete()` → 删除

---

### 第四步：路由调用逻辑

- `Depends` 注入数据库依赖
- 调用逻辑（增删改查）
- 响应结果

```python
@router.get("/categories")
async def get_categories(db: AsyncSession = Depends(get_database)):
    result = await db.execute(select(Category))
    return result.scalars().all()
```

---

### 完整流程总结

| 步骤 | 内容 | 关键代码 |
|---|---|---|
| 模块化路由 | 拆分接口到独立文件 | `APIRouter` / `include_router` |
| 定义模型类 | 映射数据库表 | `class Model(Base)` |
| 数据库 CRUD | 封装增删改查 | `select` / `add` / `delete` |
| 路由调用逻辑 | 接收请求，返回结果 | `Depends` / `return` |


## 获取新闻分类列表

### 接口规范

**接口地址：** `GET /api/news/categories`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| skip | integer | 否 | 跳过的记录数，默认为0 |
| limit | integer | 否 | 返回的记录数限制，默认为100 |

**请求示例：**
```
GET /api/news/categories
GET /api/news/categories?skip=0&limit=10
```

**响应示例：**
```json
{
    "code": 200,
    "message": "success",
    "data": [
        {
            "id": 1,
            "created_at": "2222-02-02T00:00:00",
            "updated_at": "2222-02-02T00:00:00",
            "name": "科技",
            "sort_order": 0
        }
    ]
}
```

---

### 代码实现

```python
router = APIRouter(prefix="/api/news", tags=["news"])

@router.get("/categories")
async def get_categories(skip: int = 0, limit: int = 100):
    return {
        "code": 200,
        "message": "success",
        "data": "新闻分类列表"
    }
```

**逐行解释：**

- `prefix="/api/news"` → 路由前缀，所有接口自动加上 `/api/news`
- `@router.get("/categories")` → 完整路径是 `/api/news/categories`
- `skip: int = 0` → 分页参数，默认跳过0条
- `limit: int = 100` → 分页参数，默认返回100条
- `"code": 200` → 状态码，200表示成功
- `"message": "success"` → 操作结果描述
- `"data": "新闻分类列表"` → 占位符，后续替换为真实数据库查询结果
