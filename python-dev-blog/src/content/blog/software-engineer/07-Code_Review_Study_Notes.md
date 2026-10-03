# Code Review / 代码评审

**Based on the article “Code Review” by Tom Manshreck and Caitlin Sadowski, edited by Lisa Carey.**  
**基于 Tom Manshreck 与 Caitlin Sadowski 撰写、Lisa Carey 编辑的《Code Review》文章整理。**

---

## 1. What Is Code Review? / 什么是代码评审？

**English**

Code review is a process in which code is reviewed by someone other than the author, usually before the code is committed to the main codebase.

At Google, essentially every code change is reviewed before it is committed. Every engineer is responsible for both sending changes for review and reviewing other engineers’ changes.

**中文**

Code Review（代码评审）是指：代码在进入正式代码库之前，由代码作者以外的其他工程师进行检查。

在 Google，几乎每一个代码变更在正式提交之前都需要经过 Review。每位工程师既需要发起自己的 Code Review，也需要帮助其他工程师 Review 代码。

### Key Terms / 关键词

- **Author** — the engineer who writes the change  
  **作者** — 编写代码变更的工程师
- **Reviewer** — the engineer who reviews the change  
  **评审人** — 检查代码变更的工程师
- **Diff** — the difference between the new code and the existing code  
  **差异** — 新代码与原有代码之间的变化
- **LGTM** — “Looks Good To Me”  
  **看起来没问题，可以接受**
- **Precommit Review** — review before code is committed  
  **提交前评审**

---

## 2. Code Review Flow / Code Review 流程

A typical Google code review follows these steps:

一个典型的 Google Code Review 流程如下：

### Step 1: Write the Change / 编写代码变更

The author writes code and creates a snapshot of the change.

作者完成代码修改，并生成对应的代码变更版本。

```text
Write code
   ↓
Create change
   ↓
Generate diff
```

```text
编写代码
   ↓
创建变更
   ↓
生成 diff
```

### Step 2: Self-Review / 自我检查

The author reviews the diff, runs automated checks, and confirms that the change is ready for review.

作者自己先检查代码差异，并运行自动化测试、Lint 等工具，确认代码可以交给别人 Review。

### Step 3: Reviewer Comments / Reviewer 提出意见

Reviewers inspect the diff and leave comments.

Reviewer 会检查代码并留下评论，例如：

- Is the logic correct? / 逻辑是否正确？
- Is the code understandable? / 代码是否容易理解？
- Are tests included? / 是否包含测试？
- Could this introduce a bug? / 是否可能引入 Bug？

### Step 4: Author Updates the Change / 作者修改代码

The author modifies the code based on review feedback and uploads a new version.

作者根据 Reviewer 的意见修改代码，然后重新提交新的版本。

```text
Review
  ↓
Comment
  ↓
Modify
  ↓
Review again
```

```text
评审
  ↓
提出意见
  ↓
修改
  ↓
再次评审
```

### Step 5: LGTM / Reviewer 同意

When the reviewer is satisfied, they mark the change as:

```text
LGTM
Looks Good To Me
```

表示：

> The code does what it claims to do and is understandable.

> 代码实现了预期功能，而且能够被其他工程师理解。

### Step 6: Commit / Merge / 提交或合并

After comments are resolved and required approvals are received, the change can be committed or merged into the codebase.

所有评论处理完成，并获得必要批准以后，代码才可以进入正式代码库。

---

## 3. Code Is a Liability / 代码本身也是一种负担

One important idea in the article is:

文章提出了一个非常重要的观点：

> **Code is a liability.**  
> **代码本身也是一种长期维护负担。**

New code creates future work:

新增代码意味着未来需要：

- Maintenance / 维护
- Testing / 测试
- Debugging / 调试
- Refactoring / 重构
- Documentation / 文档
- Future upgrades / 后续升级

Therefore, engineers should avoid adding unnecessary code or duplicating existing functionality.

因此，在开发新功能之前，应先确认：

```text
Does similar code already exist?
Can we reuse an existing service?
Can we reuse an existing utility?
Is this new code really necessary?
```

```text
是否已经存在类似代码？
能否复用已有 Service？
能否复用已有 Utility？
新代码是否真的有必要？
```

---

## 4. Three Types of Approval / 三类 Approval

Google code review can involve three different kinds of approval.

Google 的 Code Review 可能涉及三种不同的批准。

### 4.1 Correctness and Comprehension / 正确性与可理解性

Another engineer verifies that:

另一个工程师需要确认：

- The code works correctly. / 代码逻辑正确。
- The code does what the author claims. / 实现了作者声明的功能。
- The code is understandable. / 代码容易理解。

This is typically represented by:

通常会通过下面的方式表示：

```text
LGTM
```

---

### 4.2 Ownership Approval / 代码所有权批准

Certain engineers are responsible for specific parts of the codebase.

某些工程师负责特定代码目录或模块。

They are called:

他们被称为：

```text
Owners
```

An owner checks whether the change is appropriate for that area of the codebase.

Owner 重点关注：

- Is this change appropriate here? / 这个变更是否适合放在这里？
- Can the team maintain it? / 团队是否能够长期维护？
- Does it add unnecessary technical debt? / 是否增加不必要的技术债务？

---

### 4.3 Readability Approval / 代码规范批准

“Readability” at Google means more than simply being easy to read.

Google 所说的 Readability 不只是“代码看起来容易读”。

It also means the code follows language-specific:

还包括代码是否符合对应编程语言的：

- Style guidelines / 风格规范
- Best practices / 最佳实践
- Maintainability expectations / 可维护性要求
- Consistency rules / 一致性要求

For example, Python code may be reviewed for:

例如 Python 代码可能关注：

```text
snake_case
typing
logging
exception handling
code structure
```

---

## 5. Benefits of Code Review / Code Review 的好处

The article identifies several major benefits.

文章总结了 Code Review 的多个重要价值。

### 5.1 Code Correctness / 代码正确性

A second engineer can identify bugs or incorrect assumptions before the change enters production.

第二个工程师可以在代码进入正式环境之前发现：

- Bugs / Bug
- Missing tests / 测试缺失
- Incorrect assumptions / 错误假设
- Performance issues / 性能问题

This supports the idea of:

这也是一种：

```text
Shift Left
```

思想，也就是：

> Find problems as early as possible.

> 尽量在开发流程更早的阶段发现问题。

---

### 5.2 Code Comprehension / 代码可理解性

Code is usually read far more often than it is written.

代码被阅读的次数，通常远高于被编写的次数。

A reviewer provides the first external test of whether the code makes sense to someone other than the author.

Reviewer 是第一个从“作者以外视角”判断代码是否容易理解的人。

If a reviewer asks:

如果 Reviewer 问：

```text
Why is this written this way?
```

这并不一定意味着代码错误。

It may mean:

它可能意味着：

> The code needs a clearer structure, naming, or explanation.

> 代码结构、命名或说明需要更加清楚。

---

### 5.3 Code Consistency / 代码一致性

Code should follow common patterns so that other engineers can understand and maintain it.

代码应该遵循统一规范，使其他工程师更容易：

- Read it / 阅读
- Maintain it / 维护
- Refactor it / 重构
- Automate changes / 自动化修改

Simple and consistent code improves long-term code health.

简单、一致的代码更有利于长期维护。

---

### 5.4 Psychological and Cultural Benefits / 心理与团队文化价值

Code review reinforces the idea that:

Code Review 强调：

```text
The code belongs to the team,
not just to the individual author.
```

```text
代码属于团队，
而不是只属于作者个人。
```

Reviewer feedback should focus on the code, not the person.

评审应该针对：

```text
Code
```

而不是针对：

```text
Person
```

正确理解是：

```text
Review the code ≠ Review the person
```

```text
评审代码 ≠ 评价个人
```

---

### 5.5 Knowledge Sharing / 知识共享

Code review is an important way for engineers to teach and learn from one another.

Code Review 也是非常重要的知识共享方式。

Example:

例如 Reviewer 说：

```text
Use GoogleAPICallError instead of catching generic Exception.
```

The author learns a new engineering pattern while improving the code.

作者不仅修改了代码，还学习到了新的工程实践。

Code review therefore helps spread:

因此 Code Review 能帮助团队传播：

- Domain knowledge / 业务知识
- Coding patterns / 编程模式
- Best practices / 最佳实践
- New techniques / 新技术
- Historical context / 历史背景

---

### 5.6 Historical Record / 历史记录

A code review creates a record of:

Code Review 还会留下记录，包括：

```text
What changed?
Why was it changed?
Who reviewed it?
What questions were discussed?
```

```text
改了什么？
为什么改？
谁 Review 了？
讨论过哪些问题？
```

This becomes useful when future engineers need to understand old code.

未来工程师排查问题时，这些历史记录非常有价值。

---

## 6. Code Review Best Practices / Code Review 最佳实践

---

### 6.1 Be Polite and Professional / 保持专业和礼貌

Reviewer comments should be objective and professional.

Reviewer 的评论应该：

- Polite / 礼貌
- Professional / 专业
- Specific / 具体
- Focused on the code / 聚焦代码

Instead of:

不要直接说：

```text
This is wrong.
```

A better approach is:

更好的方式：

```text
Could you explain why this approach was chosen?
```

---

### 6.2 Treat Comments as TODOs / 把评论当作待处理事项

Every reviewer comment should be addressed.

每一个 Reviewer Comment 都应该处理。

That does not mean the author must accept every suggestion.

但“处理”并不等于“必须接受”。

If you disagree:

如果不同意，可以：

```text
Explain your reasoning
Offer an alternative
Ask the reviewer to PTAL
```

其中：

```text
PTAL = Please Take Another Look
```

意思是：

> 请再看一下我修改后的版本。

---

### 6.3 Write Small Changes / 保持 PR 较小

One of the most important practices is:

最重要的实践之一是：

> **Keep changes small.**  
> **保持代码变更尽量小。**

The article suggests that a small change is generally around:

文章提到一个较小的 Change 通常大约：

```text
200 lines of code
```

Smaller changes are:

小变更的优点：

- Easier to review / 更容易 Review
- Faster to understand / 更快理解
- Easier to debug / 更容易 Debug
- Easier to roll back / 更容易回滚
- Less risky / 风险更低

Example:

例如不要一次 PR 包含：

```text
Subscriber
Publisher
Database
Frontend
Refactor
Logging
```

可以拆分为：

```text
PR 1: Add subscriber models
PR 2: Add subscriber service
PR 3: Add error handling
PR 4: Add controller tests
```

---

### 6.4 Write Good Change Descriptions / 写好 Change Description

The first line should summarize the change clearly.

第一行应该清楚概括代码变更。

Bad:

不推荐：

```text
Fix bug
```

Better:

推荐：

```text
[IN-482] Add Pub/Sub subscriber API
```

A good description should explain:

一个好的 Change Description 应该回答：

```text
What changed?
Why was it changed?
How was it tested?
```

```text
改了什么？
为什么改？
如何测试？
```

---

### 6.5 Keep Reviewers to a Minimum / Reviewer 不宜过多

The article notes that many Google changes are reviewed by one primary reviewer.

文章提到，Google 很多 Change 只需要一个主要 Reviewer。

Too many reviewers can:

Reviewer 太多可能：

- Slow down the process / 降低速度
- Create duplicated comments / 产生重复意见
- Increase coordination cost / 增加沟通成本

The first useful LGTM often provides most of the value.

通常第一个有效 LGTM 已经提供了大部分价值。

---

### 6.6 Automate Where Possible / 尽可能自动化

Mechanical checks should be automated.

机械性的检查应该尽量自动完成，例如：

```text
Formatting
Lint
Unit tests
Static analysis
```

Google uses automated checks called:

Google 会使用：

```text
Presubmits
```

These checks run before human review so reviewers can focus on:

这些自动检查可以让 Reviewer 把注意力放在：

```text
Logic
Design
Correctness
Maintainability
```

而不是：

```text
Formatting
Basic syntax
Simple style issues
```

---

## 7. Types of Code Reviews / Code Review 类型

---

### 7.1 Greenfield Reviews / 全新项目评审

A greenfield review covers entirely new code or a new project.

Greenfield 指：

> 完全新的项目或新功能。

Reviewers should pay special attention to:

Reviewer 重点关注：

- Is the new code necessary? / 是否真的需要新增代码？
- Does it follow the agreed design? / 是否符合已确认的设计？
- Are APIs fully tested? / API 是否有完整测试？
- Is ownership clear? / Ownership 是否清楚？
- Is documentation sufficient? / 文档是否充分？

---

### 7.2 Behavioral Changes and Improvements / 行为修改与优化

These changes modify existing code.

这类变更主要修改已有代码，例如：

- API changes / API 修改
- Implementation improvements / 实现优化
- Performance optimization / 性能优化

Important question:

关键问题：

> Does this improve the codebase without breaking existing behavior?

> 是否在不破坏原有功能的前提下改善代码？

---

### 7.3 Bug Fixes and Rollbacks / Bug 修复与回滚

A bug fix should focus only on the bug.

Bug Fix 最好只解决当前 Bug。

Avoid:

避免：

```text
Fix bug
+
Refactor unrelated code
+
Rename many variables
+
Change another API
```

Better:

更好的方式：

```text
Fix the bug
+
Add or update the related test
```

If a change causes problems, it may need to be:

如果某次代码修改导致问题，可以：

```text
Rollback
```

即：

> 回滚到之前已知稳定的版本。

Small changes make rollback much safer.

小变更通常更容易安全回滚。

---

### 7.4 Refactoring and Large-Scale Changes / 重构与大规模修改

Some changes may be automatically generated.

有些大规模修改可能由工具自动生成。

Even machine-generated changes still require review.

即使代码是机器自动生成的，也需要进行 Review。

Reviewers should focus on:

Reviewer 应重点关注：

- Correctness / 正确性
- Applicability / 是否适用于当前代码
- Local risks / 本模块风险

---

## 8. Example Workflow / 实际工作流程示例

For a Pub/Sub Subscriber project:

以 Pub/Sub Subscriber 为例：

```text
1. Write code
   编写代码

2. Run unit tests
   运行单元测试

3. Run lint / Bazel tests
   运行 lint / Bazel 测试

4. git commit
   提交本地变更

5. git push
   推送到远程分支

6. Create PR
   创建 Pull Request

7. Reviewer leaves comments
   Reviewer 提出意见

8. Modify code
   修改代码

9. LGTM / Approve
   Reviewer 同意

10. Merge
    合并代码
```

---

## 9. Important Terms / 常用术语

| Term | Full Meaning | 中文解释 |
|---|---|---|
| PR | Pull Request | 请求将代码合并到主分支 |
| Diff | Difference | 新旧代码之间的差异 |
| Author | Code Author | 代码作者 |
| Reviewer | Reviewer | 代码评审人 |
| LGTM | Looks Good To Me | 看起来没问题 |
| Owner | Code Owner | 某个代码区域的负责人 |
| Readability | Language best-practice approval | 编程语言规范与最佳实践审核 |
| PTAL | Please Take Another Look | 请再看一下 |
| Presubmit | Automated checks before submission | 提交前自动检查 |
| Rollback | Revert a change | 回滚代码 |
| Refactor | Restructure without changing behavior | 在不改变功能的情况下重构代码 |
| Greenfield | Entirely new code/project | 全新项目或功能 |
| CI | Continuous Integration | 持续集成 |
| Static Analysis | Automated code analysis | 静态代码分析 |

---

## 10. Key Takeaways / 核心总结

### English

Code review is not only about finding bugs.

Its long-term value comes from ensuring:

- Correctness
- Comprehension
- Consistency
- Maintainability
- Knowledge sharing
- Team ownership
- Historical traceability

The most important practices are:

1. Keep changes small.
2. Give fast and professional feedback.
3. Optimize code for the reader.
4. Automate mechanical checks.
5. Treat review as a learning process.
6. Keep a clear historical record.

### 中文

Code Review 不只是为了找 Bug。

它更重要的长期价值包括：

- 保证代码正确性
- 确保别人能够理解代码
- 保持代码风格一致
- 提高长期可维护性
- 促进团队知识共享
- 增强团队 Ownership
- 留下清晰的历史记录

最重要的实践包括：

1. **保持 Change / PR 较小**
2. **快速、专业地提供反馈**
3. **从未来阅读者的角度写代码**
4. **能自动化的检查尽量自动化**
5. **把 Code Review 当作学习过程**
6. **保留清楚的代码变更历史**

---

## 11. One-Sentence Summary / 一句话总结

> **Code review ensures that code is not only correct, but also understandable, consistent, maintainable, and owned by the team.**

> **Code Review 的目标不仅是保证代码“能运行”，还要保证代码容易理解、保持一致、能够长期维护，并真正成为团队共同维护的代码。**
