# eng-practices 工程实践

## Small CLs 小型 CL

### Why Write Small CLs? 为什么要编写小型 CL？

Small, simple CLs are:
小型、简单的 CL 具有以下特点：

* **Reviewed more quickly. 审查速度更快。** It’s easier for a reviewer to find five minutes several times to review small CLs than to set aside a 30 minute block to review one large CL. (审查者更容易抽出几次五分钟的时间来审查小型 CL，而不是专门腾出 30 分钟来审查一个大型 CL。)
* **Reviewed more thoroughly. 审查更彻底。** With large changes, reviewers and authors tend to get frustrated by large volumes of detailed commentary shifting back and forth—sometimes to the point where important points get missed or dropped. (面对大型变更，审查者和作者往往会被来回往复的大量详细评论搞得焦头烂额——有时甚至导致重要意见被遗漏或忽略。)
* **Less likely to introduce bugs. 降低引入缺陷的风险。** Since you’re making fewer changes, it’s easier for you and your reviewer to reason effectively about the impact of the CL and see if a bug has been introduced. (由于改动范围较小，你和审核者都能更有效地评估变更列表的影响，并判断是否引入了缺陷。)
* **Less wasted work if they are rejected. 降低被拒后的返工成本。** If you write a huge CL and then your reviewer says that the overall direction is wrong, you’ve wasted a lot of work. (如果编写一个庞大的变更列表，而审核者指出整体方向有误，你将浪费大量工作。)
* **Easier to merge. 更易合并。** Working on a large CL takes a long time, so you will have lots of conflicts when you merge, and you will have to merge frequently. (处理大型变更列表耗时较长，合并时会产生大量冲突，且需要频繁进行合并操作。)
* **Easier to design well. 更易设计完善。** It’s a lot easier to polish the design and code health of a small change than it is to refine all the details of a large change. (打磨一个小型变更的设计与代码健康度，远比完善大型变更的所有细节要容易得多。)
* **Less blocking on reviews. 减少审核阻塞。** Sending self-contained portions of your overall change allows you to continue coding while you wait for your current CL in review. (将整体变更拆分为独立的部分提交，这样在等待当前变更列表审核期间，你仍可继续编码。)
* **Simpler to roll back. 更易回滚。** A large CL will more likely touch files that get updated between the initial CL submission and a rollback CL, complicating the rollback (the intermediate CLs will probably need to be rolled back too). (大型 CL 更可能涉及在初始 CL 提交与回滚 CL 之间被更新的文件，从而增加回滚的复杂性——中间的其他 CL 可能也需要一并回滚。)

> **Note:** Reviewers have discretion to reject your change outright for the sole reason of it being too large. Usually they will thank you for your contribution but request that you somehow make it into a series of smaller changes. It can be a lot of work to split up a change after you’ve already written it, or require lots of time arguing about why the reviewer should accept your large change. It’s easier to just write small CLs in the first place.
> **注意：**审阅者有权仅因你的变更过大而直接拒绝。通常他们会感谢你的贡献，但要求你将其拆分为一系列较小的变更。在写完变更后再拆分可能工作量巨大，或者需要花费大量时间争论为何审阅者应接受你的大型变更。因此，最省力的方式就是从一开始就编写小型 CL。

---

### What is Small? 何为小型？

In general, the right size for a CL is one self-contained change. This means that:
通常，CL 的合理规模应为一个自包含的变更。这意味着：

* **Minimal change addressing one thing:** The CL makes a minimal change that addresses just one thing. This is usually just one part of a feature, rather than a whole feature at once. In general it’s better to err on the side of writing CLs that are too small vs. CLs that are too large. Work with your reviewer to find out what an acceptable size is. (该 CL 仅针对单一事项进行最小化修改。通常这仅涉及某个功能的一部分，而非一次性完成整个功能。总体而言，CL 偏小比偏大更稳妥。请与评审者协商确定可接受的规模。)
* **Include test code:** The CL should include related test code. (CL 应包含相关的测试代码。)
* **Complete context:** Everything the reviewer needs to understand about the CL (except future development) is in the CL, the CL’s description, the existing codebase, or a CL they’ve already reviewed. (评审者需要了解该 CL 的所有内容（除未来开发外），都包含在 CL 本身、CL 描述、现有代码库或已评审过的 CL 中。)
* **System stability:** The system will continue to work well for its users and for the developers after the CL is checked in. (该 CL 提交后，系统将继续为用户和开发者良好运行。)
* **Clear implications:** The CL is not so small that its implications are difficult to understand. If you add a new API, you should include a usage of the API in the same CL so that reviewers can better understand how the API will be used. This also prevents checking in unused APIs. (CL 的规模不应小到让人难以理解其影响。如果新增 API，应在同一 CL 中包含该 API 的使用示例，以便评审者更好地理解 API 的用法。这也能避免提交未使用的 API。)

There are no hard and fast rules about how large is “too large.” 100 lines is usually a reasonable size for a CL, and 1000 lines is usually too large, but it’s up to the judgment of your reviewer. The number of files that a change is spread across also affects its “size.” A 200-line change in one file might be okay, but spread across 50 files it would usually be too large.
关于“过大”的具体标准并无硬性规定。通常 100 行左右的 CL 是合理规模，而 1000 行通常就过大了，但这取决于评审者的判断。变更涉及的文件数量也会影响其“规模”。单个文件中 200 行的改动可能尚可接受，但分散在 50 个文件中通常就过大了。

Keep in mind that although you have been intimately involved with your code from the moment you started to write it, the reviewer often has no context. What seems like an acceptably-sized CL to you might be overwhelming to your reviewer. When in doubt, write CLs that are smaller than you think you need to write. Reviewers rarely complain about getting CLs that are too small.
请记住，尽管你从开始编写代码起就对其了如指掌，但审阅者往往缺乏上下文。在你看来大小合适的 CL，对审阅者来说可能过于庞大。如有疑问，请编写比你认为需要的更小的 CL。审阅者很少会抱怨 CL 太小。

---

### When are Large CLs Okay? 何时可以提交大型 CL？

There are a few situations in which large changes aren’t as bad:
在少数情况下，大型变更并不那么糟糕：

* **File Deletions:** You can usually count deletion of an entire file as being just one line of change, because it doesn’t take the reviewer very long to review. (通常，你可以将整个文件的删除计为仅一行变更，因为这不会花费审阅者太多时间。)
* **Automated Refactoring:** Sometimes a large CL has been generated by an automatic refactoring tool that you trust completely, and the reviewer’s job is just to verify and say that they really do want the change. These CLs can be larger, although some of the caveats from above (such as merging and testing) still apply. (有时，一个大型变更列表是由你完全信任的自动重构工具生成的，审阅者的工作仅仅是验证并确认他们确实需要这个变更。这类 CL 可以更大，但上述的一些注意事项（如合并和测试）仍然适用。)

---

### Writing Small CLs Efficiently 高效编写小型 CL

If you write a small CL and then you wait for your reviewer to approve it before you write your next CL, then you’re going to waste a lot of time. So you want to find some way to work that won’t block you while you’re waiting for review. This could involve having multiple projects to work on simultaneously, finding reviewers who agree to be immediately available, doing in-person reviews, pair programming, or splitting your CLs in a way that allows you to continue working immediately.
如果你编写一个小型 CL 后，必须等待审核者批准才能编写下一个 CL，那么你会浪费大量时间。因此，你需要找到一种在等待审核期间不会阻碍你继续工作的方式。这可能包括：同时处理多个项目、寻找能立即响应的审核者、进行面对面审核、结对编程，或者以允许你立即继续工作的方式拆分 CL。

---

### Splitting CLs 拆分 CL

When starting work that will have multiple CLs with potential dependencies among each other, it’s often useful to think about how to split and organize those CLs at a high level before diving into coding.
在开始处理包含多个可能相互依赖的变更列表（CL）的工作时，通常建议在编码前先从宏观层面思考如何拆分和组织这些 CL。

Besides making things easier for you as an author to manage and organize your CLs, it also makes things easier for your code reviewers, which in turn makes your code reviews more efficient.
这种做法不仅能让作者更轻松地管理和组织自己的 CL，还能简化代码审查者的工作，从而提升代码审查的整体效率。

Here are some strategies for splitting work into different CLs.
以下是将工作拆分为不同 CL 的几种策略。

#### Stacking Multiple Changes on Top of Each Other 将多个变更堆叠在一起

One way to split up a CL without blocking yourself is to write one small CL, send it off for review, and then immediately start writing another CL based on the first CL. Most version control systems allow you to do this somehow.
一种在不阻塞自身进度的前提下拆分变更列表（CL）的方法是：先编写一个小型 CL 并提交审核，随后立即基于该 CL 开始编写下一个 CL。大多数版本控制系统都支持以某种方式实现这一操作。

#### Splitting by Files 按文件拆分

Another way to split up a CL is by groupings of files that will require different reviewers but are otherwise self-contained changes.
另一种拆分变更列表（CL）的方式是按文件分组，这些文件需要不同的审查者，但本身是独立的变更。

> **Example 1:** You send off one CL for modifications to a protocol buffer and another CL for changes to the code that uses that proto. You have to submit the proto CL before the code CL, but they can both be reviewed simultaneously. If you do this, you might want to inform both sets of reviewers about the other CL that you wrote, so that they have context for your changes.
> **示例 1：** 你提交一个变更列表（CL）用于修改协议缓冲区，再提交另一个用于修改使用该协议的代码。你必须先提交协议缓冲区变更列表（CL），再提交代码变更列表（CL），但两者可以同时进行审查。如果这样做，你可能需要告知两组审查者你编写的另一个变更列表（CL），以便他们了解你的修改背景。

> **Example 2:** You send one CL for a code change and another for the configuration or experiment that uses that code; this is easier to roll back too, if necessary, as configuration/experiment files are sometimes pushed to production faster than code changes.
> **示例 2：** 你提交一个变更列表（CL）用于代码修改，再提交另一个用于使用该代码的配置或实验；这样做在必要时也更容易回滚，因为配置/实验文件有时比代码变更更快推送到生产环境。

#### Splitting Horizontally 水平拆分

Consider creating shared code or stubs that help isolate changes between layers of the tech stack. This not only helps expedite development but also encourages abstraction between layers.
考虑创建共享代码或桩代码，以帮助隔离技术栈各层之间的变更。这不仅有助于加快开发速度，还能促进各层之间的抽象化。

> **Example:** You created a calculator app with client, API, service, and data model layers. A shared proto signature can abstract the service and data model layers from each other. Similarly, an API stub can split the implementation of client code from service code and enable them to move forward independently. Similar ideas can also be applied to more granular function or class level abstractions.
> **示例：** 你创建了一个包含客户端、API、服务层和数据模型层的计算器应用。一个共享的 proto 签名可以将服务层和数据模型层相互抽象开来。同样，一个 API 桩代码可以将客户端代码的实现与服务代码分离，使它们能够独立推进。类似的想法也可以应用于更细粒度的函数或类级别的抽象。

#### Splitting Vertically 垂直拆分

Orthogonal to the layered, horizontal approach, you can instead break down your code into smaller, full-stack, vertical features. Each of these features can be independent parallel implementation tracks. This enables some tracks to move forward while other tracks are awaiting review or feedback.
与分层的水平方法正交，你可以将代码拆分为更小的、全栈的垂直功能。每个功能都可以作为独立的并行实施轨道。这使得某些轨道可以在其他轨道等待审查或反馈时继续推进。

> **Example:** Back to our calculator example from Splitting Horizontally. You now want to support new operators, like multiplication and division. You could split this up by implementing multiplication and division as separate verticals or sub-features, even though they may have some overlap such as shared button styling or shared validation logic.
> **示例：** 回到我们之前“水平拆分”示例中的计算器。现在你需要支持新的运算符，比如乘法和除法。你可以通过将乘法和除法作为独立的垂直功能或子功能来实现拆分，即使它们可能存在一些重叠，例如共享的按钮样式或共享的验证逻辑。

#### Splitting Horizontally & Vertically 水平与垂直拆分

To take this a step further, you could combine these approaches and chart out an implementation plan like this, where each cell is its own standalone CL. Starting from the model (at the bottom) and working up to the client:
更进一步，你可以将这些方法结合起来，制定一个如下所示的实施计划，其中每个单元格都是一个独立的 CL。从模型层（底部）开始，逐步向上到客户端：

| Layer 层 | Feature: Multiplication 功能：乘法 | Feature: Division 功能：除法 |
| :--- | :--- | :--- |
| **Client 客户端** | Add button 添加按钮 | Add button 添加按钮 |
| **API** | Add endpoint 添加端点 | Add endpoint 添加端点 |
| **Service 服务** | Implement transformations 实现转换逻辑 | Share transformation logic with multiplication 与乘法共享转换逻辑 |
| **Model 模型** | Add proto definition 添加 proto 定义 | Add proto definition 添加 proto 定义 |

---

### Separate Out Refactorings 分离重构操作

It’s usually best to do refactorings in a separate CL from feature changes or bug fixes. For example, moving and renaming a class should be in a different CL from fixing a bug in that class. It is much easier for reviewers to understand the changes introduced by each CL when they are separate.
通常，最好将重构与功能变更或错误修复分开放在不同的 CL 中。例如，移动和重命名一个类，应与修复该类中的错误放在不同的 CL 中。当这些变更分开时，审查者更容易理解每个 CL 引入的改动。

Small cleanups such as fixing a local variable name can be included inside of a feature change or bug fix CL, though. It’s up to the judgment of developers and reviewers to decide when a refactoring is so large that it will make the review more difficult if included in your current CL.
不过，像修正局部变量名这样的小型清理工作，可以包含在功能变更或错误修复的 CL 中。至于重构规模是否过大，以至于若包含在当前 CL 中会增加审查难度，这需要由开发者和审查者自行判断决定。

---

### Keep Related Test Code in the Same CL 将相关的测试代码放在同一个 CL 中

CLs should include related test code. Remember that smallness here refers the conceptual idea that the CL should be focused and is not a simplistic function on line count.
CL 应包含相关的测试代码。请记住，这里的“小”指的是概念上的聚焦，而非简单的代码行数少。

Tests are expected for all Google changes. A CL that adds or changes logic should be accompanied by new or updated tests for the new behavior. Pure refactoring CLs (that aren’t intended to change behavior) should also be covered by tests; ideally, these tests already exist, but if they don’t, you should add them.
所有谷歌变更都应有相应的测试。一个添加或修改逻辑的 CL，应当附带针对新行为的新增或更新测试。纯重构型 CL（不旨在改变行为）也应当有测试覆盖；理想情况下这些测试已经存在，但如果不存在，你应当添加它们。

Independent test modifications can go into separate CLs first, similar to the refactorings guidelines. That includes:
独立的测试修改可以像重构指南那样，先放入单独的 CL 中。这包括：

* **Validating pre-existing, submitted code with new tests. 使用新测试验证已有的已提交代码。** Ensures that important logic is covered by tests. Increases confidence in subsequent refactorings on affected code. For example, if you want to refactor code that isn’t already covered by tests, submitting test CLs before submitting refactoring CLs can validate that the tested behavior is unchanged before and after the refactoring. (确保重要逻辑已被测试覆盖。增强后续对受影响代码进行重构时的信心。例如，若需重构尚未被测试覆盖的代码，在提交重构变更列表前先提交测试变更列表，可验证重构前后被测行为保持不变。)
* **Refactoring the test code. 重构测试代码。** (e.g. introduce helper functions 例如引入辅助函数)
* **Introducing larger test framework code. 引入更大的测试框架代码。** (e.g. an integration test 例如集成测试)

---

### Don’t Break the Build 不要破坏构建

If you have several CLs that depend on each other, you need to find a way to make sure the whole system keeps working after each CL is submitted. Otherwise you might break the build for all your fellow developers for a few minutes between your CL submissions (or even longer if something goes wrong unexpectedly with your later CL submissions).
如果你有多个相互依赖的变更列表（CL），需要确保在提交每个 CL 后整个系统仍能正常运行。否则，在提交 CL 的间隙（甚至因后续 CL 提交出现意外问题而持续更长时间），可能会破坏所有同事的开发环境。

---

### Can’t Make it Small Enough 无法做到足够小

Sometimes you will encounter situations where it seems like your CL has to be large. This is very rarely true. Authors who practice writing small CLs can almost always find a way to decompose functionality into a series of small changes.
有时你会遇到看似必须提交大型 CL 的情况。但这种情况极为罕见。擅长编写小型 CL 的开发者几乎总能找到方法，将功能拆解为一系列小型变更。

Before writing a large CL, consider whether preceding it with a refactoring-only CL could pave the way for a cleaner implementation. Talk to your teammates and see if anybody has thoughts on how to implement the functionality in small CLs instead.
在编写大型变更列表（CL）之前，请考虑是否可以先提交一个仅涉及重构的 CL，为后续更清晰的实现铺平道路。与团队成员沟通，了解是否有人对如何通过小型 CL 实现功能有想法。

If all of these options fail (which should be extremely rare) then get consent from your reviewers in advance to review a large CL, so they are warned about what is coming. In this situation, expect to be going through the review process for a long time, be vigilant about not introducing bugs, and be extra diligent about writing tests.
如果上述方法均不可行（这种情况应极为罕见），请提前征得评审者的同意，告知他们即将审查一个大型 CL。在这种情况下，请做好长时间审查的准备，警惕避免引入错误，并格外认真地编写测试。