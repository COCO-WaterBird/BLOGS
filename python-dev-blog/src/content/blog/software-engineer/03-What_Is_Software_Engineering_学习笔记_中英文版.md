# 《What Is Software Engineering?》学习笔记（中英文双语）

> 来源：**Software Engineering at Google**\
> Chapter 1: **What Is Software Engineering?**\
> 作者：**Titus Winters**

------------------------------------------------------------------------

# 前言

这是《Software Engineering at Google》的第一章，也是整本书的思想基础。

作者试图回答一个非常经典的问题：

> **What is the difference between Programming and Software
> Engineering?**

> **软件工程（Software
> Engineering）和编程（Programming）到底有什么区别？**

Google 给出的答案非常简洁：

> **Software engineering is programming integrated over time.**

> **软件工程 = 编程 + 时间。**

这句话几乎概括了整本书的核心思想。

------------------------------------------------------------------------

# 一、开篇名言

> **Nothing is built on stone; all is built on sand, but we must build
> as if the sand were stone.**
>
> --- Jorge Luis Borges

### 中文理解

世界上没有任何软件能够永远保持不变。

操作系统会升级；

编程语言会升级；

依赖库会升级；

业务需求也会不断变化。

因此：

> **优秀的软件不是永远不变，而是能够持续适应变化。**

------------------------------------------------------------------------

# 二、Google 对软件工程的定义

原文：

> **We see three critical differences between programming and software
> engineering: time, scale, and the trade-offs at play.**

中文：

Google 认为：

软件工程和编程最大的区别来自三个维度：

-   **Time（时间）**
-   **Scale（规模）**
-   **Trade-offs（权衡）**

后续整本书几乎都围绕这三个关键词展开。

------------------------------------------------------------------------

# 三、第一个关键词：Time（时间）

原文：

> **Software engineering is programming integrated over time.**

中文：

> **软件工程不是写更多代码，而是让代码能够长期演化。**

## Programming（编程）

例如：

``` python
print("Hello World")
```

脚本运行一次。

生命周期可能只有几分钟。

不需要维护。

这属于：

> **Programming**

------------------------------------------------------------------------

## Software Engineering（软件工程）

例如：

-   Google Search
-   Linux Kernel
-   支付系统
-   ERP 系统

这些系统：

-   需要持续维护
-   需要升级依赖
-   需要支持新的业务需求
-   生命周期可能长达十几年甚至几十年

因此：

软件工程真正关心的是：

> **未来还能不能改？**

------------------------------------------------------------------------

# 四、Expected Life Span（代码寿命）

Google 提出一个非常经典的问题：

> **What is the expected life span of your code?**

中文：

> **你的代码准备存在多久？**

不同项目生命周期完全不同：

  项目                生命周期
  ------------------- ----------
  一次性脚本          几分钟
  数据分析 Notebook   几天
  企业后台系统        数年
  Google Search       数十年

Google 指出：

代码生命周期跨度可能达到：

> **100,000 倍。**

因此：

不同生命周期的软件，

最佳实践也完全不同。

------------------------------------------------------------------------

# 五、第二个关键词：Scale（规模）

Scale 并不仅仅指：

-   CPU
-   内存
-   并发

Google 更强调：

> **组织规模（Organization Scale）**

例如：

一个人维护脚本：

    自己写
    自己改
    自己部署

Google：

    数万名工程师

    共同维护

    同一个代码库

因此：

软件工程不仅需要管理代码，

还需要管理：

-   团队
-   流程
-   工具
-   协作

------------------------------------------------------------------------

# 六、第三个关键词：Trade-offs（权衡）

Google 认为：

软件工程几乎没有：

> 唯一正确答案。

真正存在的是：

> **Trade-offs（工程权衡）**

例如：

提高性能：

可能降低可维护性。

提高开发速度：

可能增加技术债。

提高抽象程度：

可能增加理解成本。

优秀的软件工程师，

不是寻找唯一答案，

而是寻找：

> **当前最合适的方案。**

------------------------------------------------------------------------

# 七、Sustainability（可持续性）

Google 定义：

> 软件能够在生命周期内持续适应变化，就是可持续（Sustainable）。

例如：

未来：

-   Python 升级
-   数据库升级
-   云平台迁移
-   API 更新

如果你的系统：

能够快速完成升级，

说明：

具有良好的可持续性。

否则：

技术债会越来越多。

------------------------------------------------------------------------

# 八、Programming vs Software Engineering

  Programming   Software Engineering
  ------------- ----------------------
  写代码        管理代码生命周期
  关注今天      关注未来
  单人完成      团队协作
  完成功能      长期维护
  快速实现      可持续演进

Programming：

> 解决今天的问题。

Software Engineering：

> 确保未来依然能够解决问题。

------------------------------------------------------------------------

# 九、结合实际项目理解

假设正在开发：

**AI-Powered Finance Automation Platform**

如果直接在项目中到处调用：

``` python
client.chat.completions(...)
```

未来：

模型 API 更新，

整个系统都需要修改。

这属于：

> Programming 思维。

如果设计：

    LLMService

    PromptEngine

    ModelAdapter

以后：

只需替换 Adapter，

业务逻辑无需修改。

这就是：

> Software Engineering 思维。

------------------------------------------------------------------------

# 十、我的思考（Learning Reflection）

读完这一章，我最大的收获有三点：

## 1. 软件一定会变化

优秀的软件不是永远正确，

而是能够不断适应变化。

------------------------------------------------------------------------

## 2. 时间决定设计方式

生命周期越长，

越应该重视：

-   可维护性
-   可扩展性
-   自动化
-   测试

------------------------------------------------------------------------

## 3. 软件工程本质是工程

工程意味着：

不断进行：

-   权衡（Trade-offs）
-   决策（Decision Making）
-   长期维护（Maintenance）

而不仅仅是：

写更多代码。

------------------------------------------------------------------------

# 十一、面试高频回答

**Question**

> What is the difference between Programming and Software Engineering?

**Answer**

Programming focuses on producing code that solves an immediate problem.

Software Engineering extends programming by considering the long-term
evolution of software, including maintainability, scalability,
collaboration, and engineering trade-offs. As Google summarizes it:

> **Software engineering is programming integrated over time.**

------------------------------------------------------------------------

# 十二、本章关键词

  English                中文
  ---------------------- ----------
  Programming            编程
  Software Engineering   软件工程
  Time                   时间
  Scale                  规模
  Trade-offs             权衡
  Sustainability         可持续性
  Maintainability        可维护性
  Scalability            可扩展性
  Collaboration          协作

------------------------------------------------------------------------

# 总结

Google 希望传达的核心思想只有一句：

> **Software engineering is not about writing more code. It is about
> writing code that can survive change.**

中文：

> **软件工程不是写更多代码，而是写能够适应未来变化的代码。**

当软件能够在多年之后依然容易维护、升级和演进时，它才真正体现了软件工程的价值。
