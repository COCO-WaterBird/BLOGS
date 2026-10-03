# Testing on the Toilet 学习笔记（中英文双语）

# Change-Detector Tests Considered Harmful

## 《变更检测器测试有害论》

> Source: Google Testing on the Toilet (ToT)

------------------------------------------------------------------------

# 一句话总结 \| TL;DR

> **Tests should detect bugs, not code changes.**

> **测试应该发现缺陷，而不是检测代码是否发生了变化。**

Google
认为，一个优秀的单元测试应该验证**软件的外部行为（Behavior）**，而不是**内部实现（Implementation）**。

------------------------------------------------------------------------

# 一、故事开始 \| The Story

原文：

> You have just finished refactoring some code without modifying its
> behavior...

中文：

你刚完成一次**代码重构（Refactoring）**，并没有改变程序行为。

然而运行测试后：

    100 tests failed.

为什么？

因为很多测试依赖的是**代码如何实现**，而不是**代码做了什么**。

------------------------------------------------------------------------

# 二、什么是 Refactoring？

Refactoring（重构）：

> 改进代码结构，而不改变程序对外行为。

例如：

以前：

``` python
return a + b
```

现在：

``` python
result = a + b
return result
```

功能完全一样。

优秀的测试：

✅ 应该继续通过。

坏测试：

❌ 会全部失败。

------------------------------------------------------------------------

# 三、Google 提出的问题

原文：

> Maybe you introduced a parameter in a method...

例如：

以前：

``` python
process(work)
```

后来：

``` python
process(work, "")
```

于是：

100 个测试全部需要改成：

``` python
process(work, "")
```

Google 问：

> **这些测试真的提供了价值吗？**

如果只是机械地修改调用方式，

说明测试可能并没有真正验证业务逻辑。

------------------------------------------------------------------------

# 四、第一个荒谬例子

生产代码：

``` python
def abs(i):
    return i if i >= 0 else -i
```

测试：

逐行比较源码：

``` python
assert line1 == "def abs(i)"
assert line2 == "return ..."
```

Google 认为：

这种测试只是源码的复制品（Checksum）。

无论程序是否正确，

测试都无法真正验证功能。

------------------------------------------------------------------------

# 五、真正常见的问题

生产代码：

``` python
def process(work):
    part1.process(work)
    part2.process(work)
```

很多人会写：

``` python
verify(part1.process(work))
verify(part2.process(work))
```

为什么？

因为：

-   很容易写
-   Mock 很方便
-   执行速度快

但是：

Google 认为：

这是一个 **Change Detector Test**。

------------------------------------------------------------------------

# 六、什么是 Change Detector？

定义：

> A test that mainly fails because the implementation changes, not
> because the behavior is wrong.

中文：

> **只要内部实现变化就失败，而不是因为程序行为错误才失败的测试。**

例如：

今天：

    part1 → part2

明天：

    part2 → part1

或者：

    helper.process()

如果最终业务结果没有变化，

测试却失败了。

说明：

测试检测的是：

> **Implementation（实现）**

而不是：

> **Behavior（行为）**

------------------------------------------------------------------------

# 七、Behavior vs Implementation

Google 推荐：

测试：

**What（做了什么）**

而不是：

**How（怎么做）**

错误示例：

``` python
verify(openai.chat())
verify(cache.save())
verify(logger.write())
```

正确示例：

``` python
result = classify(invoice)

assert result.category == "Tooling"
```

无论内部：

-   OpenAI
-   Claude
-   Gemini

只要最终分类正确，

测试就应该通过。

------------------------------------------------------------------------

# 八、为什么 Change Detector 有害？

Google 给出的结论：

> **Change detectors provide negative value.**

原因：

## 1. 不能发现真正 Bug

它们通常只检测：

-   调用顺序
-   方法名称
-   参数变化

而不是：

最终结果。

------------------------------------------------------------------------

## 2. 增加维护成本

每次重构：

    改代码

    ↓

    改测试

    ↓

    再改测试

    ↓

    继续改测试

开发者：

修测试的时间，

可能比写功能还多。

------------------------------------------------------------------------

## 3. 阻碍重构

如果每次重构：

都会导致：

100 个测试失败。

工程师：

慢慢就不敢重构了。

这会导致：

技术债不断积累。

------------------------------------------------------------------------

# 九、Google 推荐如何写测试？

测试：

应该验证：

    输入

    ↓

    业务逻辑

    ↓

    最终输出

而不是：

    调用谁

    调用几次

    调用顺序

除非：

调用顺序本身就是业务需求。

------------------------------------------------------------------------

# 十、结合 AI 项目理解

假设：

你的 AI 财务系统：

    AIService

    ↓

    OpenAI

错误测试：

``` python
verify(OpenAI.chat())
```

以后：

换：

Claude。

全部失败。

正确测试：

``` python
result = classify(invoice)

assert result.category == "Tooling"
```

无论底层模型是谁，

只要业务结果正确，

测试就应该通过。

------------------------------------------------------------------------

# 十一、面试回答

**Question**

> What is a Change Detector Test?

**Answer**

A change-detector test verifies implementation details rather than
observable behavior. It tends to fail whenever the internal
implementation changes, even if the software still behaves correctly.
Such tests increase maintenance cost and reduce developers' confidence
in refactoring.

------------------------------------------------------------------------

# 十二、核心关键词

  English               中文
  --------------------- ----------------
  Refactoring           重构
  Behavior              外部行为
  Implementation        内部实现
  Change Detector       变更检测器测试
  Mock                  模拟对象
  Verify                验证调用
  Maintainability       可维护性
  Refactor Confidence   重构信心

------------------------------------------------------------------------

# 我的思考 \| Reflection

Google 并不是反对 Mock。

Google 反对的是：

> **为了验证实现细节而编写测试。**

真正优秀的测试：

-   关注用户能够观察到的结果；
-   能支持安全重构；
-   不会因为实现细节调整而频繁失效；
-   能真正帮助发现缺陷，而不是制造维护成本。

------------------------------------------------------------------------

# 最后的金句

> **Tests should detect bugs, not code changes.**

**测试的价值，在于发现 Bug，而不是阻止重构。**
