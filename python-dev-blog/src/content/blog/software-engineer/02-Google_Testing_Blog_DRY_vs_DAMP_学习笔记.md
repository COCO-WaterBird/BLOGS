# Google Testing Blog 学习笔记：Tests Too DRY? Make Them DAMP!

> 原文：Google Testing Blog -- **Tests Too DRY? Make Them DAMP!**

## 一句话总结

**编写单元测试时，可读性通常比消除重复代码更重要。**

生产代码应该遵循 **DRY（Don't Repeat
Yourself）**，而测试代码在很多情况下应该更偏向 **DAMP（Descriptive And
Meaningful Phrases）**。

------------------------------------------------------------------------

# 什么是 DRY？

DRY（Don't Repeat Yourself）强调：

-   不重复代码
-   提高复用性
-   降低维护成本

例如：

``` python
users = [alice, bob]

for user in users:
    forum.Register(user)
```

或者：

``` python
RegisterAllUsers()
```

在生产代码中，这是非常推荐的做法。

------------------------------------------------------------------------

# 为什么 Google 不建议测试过于 DRY？

来看下面这种测试：

``` python
def setUp(self):
    self.users = [User("alice"), User("bob")]

def testCanRegisterMultipleUsers(self):
    self._RegisterAllUsers()

    for user in self.users:
        self.assertTrue(self.forum.HasRegisteredUser(user))
```

第一次阅读时，需要不断跳转：

    test()
     ↓
    setUp()
     ↓
    _RegisterAllUsers()
     ↓
    for-loop
     ↓
    assert

读者必须花时间推理：

-   users 是哪里来的？
-   RegisterAllUsers() 做了什么？
-   for-loop 里面到底有几个用户？

虽然代码更短，但理解成本更高。

------------------------------------------------------------------------

# Google 的核心观点

> **Tests don't have tests.**

测试代码本身不会再被其他测试验证，因此：

> **测试必须让人一眼就能判断是否正确。**

如果测试需要大量跳转、推理，说明可读性已经下降。

------------------------------------------------------------------------

# 什么是 DAMP？

DAMP：

**Descriptive And Meaningful Phrases**

强调：

-   描述清晰
-   表达直接
-   可读性优先

Google 推荐写成：

``` python
user1 = User("alice")
user2 = User("bob")

forum.Register(user1)
forum.Register(user2)

assertTrue(forum.HasRegisteredUser(user1))
assertTrue(forum.HasRegisteredUser(user2))
```

虽然存在重复代码，但阅读过程非常顺畅：

    创建用户
     ↓
    注册
     ↓
    验证

任何人都可以快速理解测试逻辑。

------------------------------------------------------------------------

# 为什么不推荐使用 for-loop？

例如：

``` python
for user in users:
    assertTrue(...)
```

循环隐藏了信息：

-   测试几个用户？
-   用户是谁？
-   是否每个用户都有特殊意义？

相比之下：

``` python
assertTrue(user1)
assertTrue(user2)
```

更容易直接理解测试覆盖了哪些对象。

------------------------------------------------------------------------

# 为什么 Helper Function 也可能降低可读性？

例如：

``` python
RegisterAllUsers()
```

函数名虽然清晰，但隐藏了很多细节：

-   注册了几个用户？
-   注册顺序是什么？
-   有没有特殊处理？

读者仍然需要跳转到 Helper Function 才能确认。

Google 更希望：

重要的业务步骤直接写在测试中。

------------------------------------------------------------------------

# DAMP 不代表可以随意复制代码

Google 在文章最后特别强调：

> **DRY principle is still relevant in tests.**

例如：

复杂对象创建：

``` python
invoice = CreateInvoice()
```

这样的 Helper 能隐藏无关细节，提高测试可读性。

真正应该避免封装的是：

**会隐藏测试意图的业务流程。**

------------------------------------------------------------------------

# 什么时候用 DRY？

适合抽取：

-   CreateUser()
-   CreateInvoice()
-   CreateCustomer()

这些属于测试数据准备，不影响理解测试逻辑。

------------------------------------------------------------------------

# 什么时候用 DAMP？

对于业务流程，建议直接展开：

``` python
Login()

AddItem()

Checkout()

Pay()

VerifyOrder()
```

不要全部隐藏到：

``` python
ExecuteCheckout()
```

这样读者无需跳转即可理解完整流程。

------------------------------------------------------------------------

# Google 的设计理念

测试不仅是验证程序是否正确，更是：

> **Executable Documentation（可执行文档）**

优秀的测试应该像讲故事一样：

1.  准备数据（Arrange）
2.  执行业务（Act）
3.  验证结果（Assert）

读者无需推理，就能理解测试目的。

------------------------------------------------------------------------

# 面试中的应用

如果面试官问：

> What makes a good unit test?

可以回答：

> A good unit test should be easy to understand at a glance. While
> production code usually follows the DRY principle, unit tests often
> benefit from the DAMP principle. Small amounts of duplication are
> acceptable if they make the test's intent and behavior obvious. Tests
> serve as executable documentation, so readability is often matters
> more than minimizing repeated code.

------------------------------------------------------------------------

# 我的总结

-   **生产代码：优先 DRY**
-   **测试代码：优先 DAMP**
-   测试首先是给人看的，其次才是给机器执行的。
-   少量重复代码是可以接受的，只要能提升可读性。
-   一个优秀的单元测试应该让阅读者几乎不用跳转，就能理解整个业务流程。

------------------------------------------------------------------------

## 推荐阅读

-   Google Testing Blog：https://testing.googleblog.com/
-   DAMP
    Principle：https://stackoverflow.com/questions/6453235/what-does-damp-not-dry-mean-when-talking-about-unit-tests
-   DRY Principle：https://en.wikipedia.org/wiki/Don't_repeat_yourself
