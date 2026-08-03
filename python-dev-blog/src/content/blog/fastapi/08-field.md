---
title: "FastAPI 请求体参数 Field 类型注解"
description: "Field 是 Pydantic 提供的字段验证工具，用于在数据模型中定义字段的校验规则、默认值和描述信息"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 8
tags: ["Python", "FastAPI", "Backend"]
---


## 请求体参数 - 类型注解 Field

导入 pydantic 的 Field 函数

```python
from pydantic import BaseModel, Field

class User(BaseModel):
    username: str = Field(default="张三",min_length=2,max_length=10,description="用户名,长度要求2-10个字")
    password: str = Field(min_length=3,max_length=20)
```



### Field 参数说明

| Field 参数 | 说明 |
|---|---|
| `...` | 必填 |
| `gt` / `ge` | 大于 / 大于等于 |
| `lt` / `le` | 小于 / 小于等于 |
| `default` | 默认值 |
| `description` | 描述 |
| `min_length` / `max_length` | 长度限制 |

---

### 对比 Query 和 Field

- `Query()` → 用于**查询参数**，写在函数参数里
- `Field()` → 用于**请求体参数**，写在 `BaseModel` 类的字段里
- 两者的参数（`gt`、`lt`、`min_length` 等）完全一样