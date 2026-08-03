---
title: "FastAPI 介绍与优势"
description: "FastAPI 是一个现代高性能的 Python Web 框架，支持异步、内置数据验证、自动生成 API 文档，适用于快速构建 API"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 1
tags: ["Python", "FastAPI", "Backend"]
---


# 应用场景

- 自然语言处理（NLP）
  - 情感分析
  - 文本归类
  - 信息抽取
  - 数学问题
  - 角色扮演
  - 编程问题
  - 创作问题

- 语音处理（SLP）

- 图像视频处理


# Gradio是什么

- Hugging Face发布的开源Python包，可以为机器学习模型、API或任意Python函数快速构建demo或web应用，并且通过Gradio的内置共享功能可以快速生成对应的链接，而无需任何编程基础

- 官方网站：https://www.gradio.app/

- 官方文档 - 快速开始：https://www.gradio.app/guides/quickstart



# 为什么要学习Gradio

- 直观演示你的模型、API、函数：需要图形化的界面，但又不太需要过多关心界面

- 快速部署和分享：只需要多添加一个参数 `share=True`，就会生成一个公共URL（72小时后过期），世界各地的人都可以访问

- 公共URL格式示例：https://a23dsf231adb.gradio.live

# 快速入门

```python
import gradio as gr

def reverse_text(text):
    return text[::-1]

demo = gr.Interface(fn=reverse_text, inputs="text", outputs="text")

demo.launch(share=True)
```