---
title: "FastAPI 介绍与优势"
description: "FastAPI 是一个现代高性能的 Python Web 框架，支持异步、内置数据验证、自动生成 API 文档，适用于快速构建 API"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 1
tags: ["Python", "FastAPI", "Backend"]
---

# FastAPI 基础

Python基础 + 服务化能力 + AI开发

##  FastAPI优点
异步支持(内置)async/await



```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}