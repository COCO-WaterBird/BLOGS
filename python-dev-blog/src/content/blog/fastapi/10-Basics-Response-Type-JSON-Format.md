---
title: "FastAPI 响应类型 JSON 格式"
description: "FastAPI 默认返回 JSON 格式响应，介绍 ResponseModel、response_model 参数的使用方式"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 10
tags: ["Python", "FastAPI", "Backend"]
---

## 响应类型

默认情况下，FastAPI 会自动将路径操作函数返回的 Python 对象（字典、列表、Pydantic 模型等），经由 `jsonable_encoder` 转换为 JSON 兼容格式，并包装为 `JSONResponse` 返回。这省去了手动序列化的步骤，让开发者能更专注于业务逻辑。

如果需要返回非 JSON 数据（如 HTML、文件流），FastAPI 提供了丰富的响应类型来返回不同数据。



### 响应类型一览

| 响应类型 | 用途 | 示例 |
|---|---|---|
| `JSONResponse` | 默认响应，返回 JSON 数据 | `return {"key": "value"}` |
| `HTMLResponse` | 返回 HTML 内容 | `return HTMLResponse(html_content)` |
| `PlainTextResponse` | 返回纯文本 | `return PlainTextResponse("text")` |
| `FileResponse` | 返回文件下载 | `return FileResponse(path)` |
| `StreamingResponse` | 流式响应 | 生成器函数返回数据 |
| `RedirectResponse` | 重定向 | `return RedirectResponse(url)` |