---
title: "FastAPI 响应类型文件格式"
description: "使用 FastAPI 返回文件下载或文件流，介绍 FileResponse 和 StreamingResponse 的用法"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 12
tags: ["Python", "FastAPI", "Backend"]
---

### 2. 返回响应对象

```python
@app.get("/file")
async def get_file():
    return FileResponse("文件路径")

@app.get("/image")
async def get_image():
    return FileResponse("file_path")
```


## 响应文件格式

`FileResponse` 是 FastAPI 提供的专门用于高效返回文件内容（如图片、PDF、Excel、音视频等）的响应类。它能够智能处理文件路径、媒体类型推断、范围请求和缓存头部，是服务静态文件的推荐方式。


### 代码示例

```python
from fastapi.responses import FileResponse

@app.get("/file")
async def get_file():
    file_path = "./files/1.jpeg"
    return FileResponse(file_path)
```

**逐行解释：**

- `from fastapi.responses import FileResponse` → 导入 `FileResponse`，不是默认内置的，需要单独导入
- `file_path = "./files/1.jpeg"` → 文件路径，`./` 表示当前目录，`files/1.jpeg` 是文件位置
- `return FileResponse(file_path)` → 把文件内容返回给浏览器，FastAPI 自动推断文件类型（jpeg → `image/jpeg`）

---

### 适用场景

| 文件类型 | 示例 |
|---|---|
| 图片 | `.jpeg` `.png` `.gif` |
| 文档 | `.pdf` `.xlsx` `.docx` |
| 音视频 | `.mp3` `.mp4` |
