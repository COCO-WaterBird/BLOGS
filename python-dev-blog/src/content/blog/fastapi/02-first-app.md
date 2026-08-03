---
title: "FastAPI 第一个应用"
description: "从零开始创建 FastAPI 项目，包括虚拟环境搭建、安装依赖、编写 main.py 入口文件、使用 Uvicorn 运行服务"
pubDate: "2026-06-05"
category: "FastAPI"
series: "FastAPI 基础入门"
order: 2
tags: ["Python", "FastAPI", "Backend"]
---

#启动程序

* `FastAPI_first`：项目文件夹
* `venv`：Python 虚拟环境
* `main.py`：FastAPI 后端代码
* `test_main.http`：用来测试接口的请求文件



## 方法 1：用终端创建，推荐

创建项目文件夹：

```bash
mkdir FastAPI_first
cd FastAPI_first
```

创建虚拟环境：

```bash
python3 -m venv venv
```

python3  -m  venv  venv
  ①       ②   ③    ④

- ① python3：告诉电脑：“呼叫我系统里的 Python 3 解释器。”

- ② -m：它是 Module（模块） 的缩写。意思是：“请帮我运行 Python 自带的某一个功能模块。”

- ③ venv：这就是那个功能模块的名字。合起来 python3 -m venv 就是告诉电脑：“请帮我启动‘虚拟环境创建器’这个内置工具。”

- ④ 最后一个 venv：这是你给你建出来的“专属（文件夹）”起的名字。

这是一个业界约定俗成的规范，大家都习惯叫它 venv。当你按下回车后，你会发现你的项目目录里多出了一个叫 venv 的新文件夹。
激活虚拟环境：

```bash
source venv/bin/activate
```

激活后终端前面会出现类似：

```bash
(venv)
```
想回到系统大环境，只需要在终端随时输入一行：

```bash
deactivate
```
然后安装 FastAPI：

```bash
pip install fastapi uvicorn
```

- pip install：Python 界的采购员（相当于 Node.js 里的 npm install）。

- fastapi：你的后端核心框架。

- uvicorn：配合 FastAPI 工作的超高速 Web 服务器驱动。

- pydantic:做账号密码安检的那个表格工具。

创建 `main.py`：

```bash
touch main.py
```

创建 `test_main.http`：

```bash
touch test_main.http
```

最后你的结构就是：

```text
FastAPI_first/
├── venv/
├── main.py
└── test_main.http
```

---

## main.py 里面写这个

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"Hello": "World"}
```

- 从 fastapi 里，把 FastAPI 这个核心类拿出来准备用。
- 实例化一个 FastAPI 对象,起名叫 app。
- 立下路由规矩:
    - @app.get 是一个装饰器。它告诉总管 app：“盯紧了！如果有人用 GET 方式（也就是最普通的查阅网址）来敲我们的正大门 "/"（也就是网址后面什么都不加的根目录），立马启动下面的函数伺候！”
- 定义一个名叫 read_root（读取根目录）的函数
- 后端大功告成，把这一串标准的 JSON 键值对 {"Hello": "World"} 打包，空运送回给前端的浏览器或者你的 test_main.http 测试文件。
- 然后运行：

```bash
uvicorn main:app --reload
```

uvicorn  main : app  --reload
   ①      ②     ③       ④

- ① uvicorn：呼叫发动机（ASGI 服务器）。

    - 没有它，main.py 只是一个普通的文本文件；有了它，电脑才会真正拨出网络端口，开始监听来自外界的请求。

- ② main：指定目标文件名。

    - 告诉 Uvicorn：“去帮我找一个叫 main.py 的文件，里面的逻辑是今天的核心。”

- ③ :app：指定文件里的“后厨总管”变量名。

    - 告诉 Uvicorn：“进了 main.py 之后，去找那个被赋值为 FastAPI() 的变量。我给它起名叫 app（即 app = FastAPI()），你就听它指挥！”

- ④ --reload：开启“无限复活/自动重启”外挂。

    - 这是开发时最爽的参数！它就相当于 Node.js 宇宙里的 nodemon。只要这个参数在，你以后修改了 main.py 里的任何字（比如把 "World" 改成 "My Portfolio"）并按下保存，Uvicorn 会零延迟自动熄火并重新点火。你不需要手动去终端里按 Ctrl+C 重启，刷新网页就能看到最新效果。

- 📺 启动成功后的终端“字幕”长啥样？
按下回车后，你的终端会吐出几行带有 INFO（通知）字样的帅气日志，我们来看看它们都在汇报什么：


    - INFO:     Will watch for changes in these - -directories: ['/Users/yourname/FastAPI_first']
    📢 系统汇报：我已经帮你看管好 FastAPI_first 这个文件夹了，里面任何代码有变动，我立马重启（这归功于 --reload）。


    - INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
    - 📢 系统汇报：正式点火成功！ 我现在已经在 http://127.0.0.1:8000（也就是你本地电脑的 8000 端口）站好岗了。如果你想让我熄火歇着，在终端里随时按下键盘上的 CTRL + C 即可。


    - INFO:     Started reloader process [12345] using StatReload
    - 📢 系统汇报：自动监听引擎已就位。

- 🏁 现在该干嘛？
    - 把终端晾在一边让它保持运行（千万不要关闭这个终端窗口，也不要在里面敲别的命令了），现在立刻去完成你刚才规划的最后一步：

    - 打开你的 test_main.http 文件。

    - 点击那个 GET http://127.0.0.1:8000/ 上方的运行小按钮。

    - 睁大眼睛，见证右侧弹窗里吐出的 {"Hello": "World"} 吧！
    如果成功，会看到类似：

    ```text
    Uvicorn running on http://127.0.0.1:8000
    ```

    浏览器打开：

    ```text
    http://127.0.0.1:8000
    ```

    会看到：

    ```json
    {"Hello":"World"}
    ```

---

## test_main.http 里面写这个

```http
GET http://127.0.0.1:8000/
```

- 在 VS Code 里安装了 REST Client 插件（或者直接在 PyCharm 专业版里打开），这行字的上方就会自动出现一个超酷的 Send Request（发送请求） 绿色小按钮。

- 点击它，编辑器右侧会立刻像弹窗一样弹出后端返回的 {"Hello": "World"} 结果。这样你连浏览器都不用开，写完代码顺手就能在编辑器里点一下测试，效率直接起飞！

