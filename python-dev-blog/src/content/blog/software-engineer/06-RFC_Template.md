# RFC - <Service/Feature/Process Name> / RFC - <服务/功能/流程名称>

**Last revised / 最后修订日期:** Nov 11, 2025 / 2025年11月11日

---

## Instructions / 使用说明

1. **Keep it concise. Try to keep it within 5 pages.**  
   **保持简洁，尽量控制在 5 页以内。**

2. **This document is used as a template for any RFC doc. To create an RFC, select File → Make a copy…, create a copy of this template, and update the copied document accordingly.**  
   **本文档作为所有 RFC 文档的模板。创建 RFC 时，请选择 File → Make a copy…，复制本模板后再进行修改。**

3. **Please update the body of the RFC as you work through comments.**  
   **在处理评审意见的过程中，请同步更新 RFC 正文内容。**

4. **Proofread the entire document yourself before asking for reviews. Make sure your document meets the following requirements:**  
   **在请求评审之前，请先自行完整校对文档，并确保满足以下要求：**

   1. **No typos, grammar, or logical errors. Make sure your wording is consistent and all links work properly.**  
      **不要有拼写、语法或逻辑错误。确保全文用词一致，并确认所有链接均可正常访问。**

   2. **Include all necessary sections. Avoid vague wording. If you mention something is fast, add a measurable number when possible.**  
      **包含所有必要章节，避免只使用模糊表述。如果提到某项性能“很快”，尽量加入可量化指标。**

   3. **Understand your audience. Make sure the document makes sense to someone who has little background knowledge of the topic.**  
      **理解你的目标读者。确保即使对该主题背景知识较少的人，也能理解这份文档。**

---

## Author(s) / 作者

- Your name here / 在此填写姓名

---

## Reviewers / 评审人

| Reviewer / 评审人 | Status / 状态 | Role / 角色 |
|---|---|---|
| Reviewer A | Not started / 未开始 | Approver / 审批人 |
| Reviewer B | Not started / 未开始 | Reviewer / 评审人 |
| Reviewer C | Not started / 未开始 | Reviewer / 评审人 |

---

## Problem Statement / Background / 问题描述与背景

**What are we trying to achieve?**  
**我们希望实现什么？**

Consider explaining the following:  
建议说明以下内容：

- **Why:** Why should this problem be solved?  
  **为什么：为什么需要解决这个问题？**

- **What:** What is the current problem?  
  **是什么：当前具体存在什么问题？**

- **Goal:** What is the desired outcome?  
  **目标：最终希望达到什么结果？**

Example / 示例：

```text
Current process / 当前流程:
Manual operation → Spreadsheet → Manual validation
人工操作 → Excel 表格 → 人工校验

Target process / 目标流程:
Automated input → Validation → System processing → Output
自动输入 → 校验 → 系统处理 → 输出
```

---

## Architecture / Solution / 架构与解决方案

Document the proposed solution in this section.  
在本章节中描述拟采用的解决方案。

Consider using a flowchart to explain the detailed logic from the client to the database.  
建议使用流程图说明从客户端到数据库的完整处理逻辑。

Example / 示例：

```text
Client / 客户端
      ↓
API / Controller / 控制器
      ↓
Service Layer / 服务层
      ↓
DAO / Persistence Layer / 数据访问与持久化层
      ↓
Database / 数据库
```

---

### Database Schema Layer / 数据库模式层

This section contains the actual schema of the resources used in the service.  
本章节描述服务中实际使用的数据表结构。

Consider documenting:  
建议包含：

- Table names / 表名
- Column names / 字段名
- Data types / 数据类型
- Primary keys / 主键
- Foreign keys / 外键
- Relationships / 表关系
- Indexes / 索引
- Constraints / 约束

Example / 示例：

```text
orders
-------------------------
order_id        VARCHAR PRIMARY KEY
status          VARCHAR
total_amount    DECIMAL
created_at      TIMESTAMP
completed_at    TIMESTAMP
```

---

### API Interface / API 接口

This section serves as the formal contract between frontend and backend teams.  
本章节作为前端与后端之间的正式接口契约。

It should clearly define how clients communicate with the service, including:  
应清楚说明客户端如何与服务通信，包括：

- Endpoint / 接口地址
- HTTP method / HTTP 方法
- Request parameters / 请求参数
- Request body / 请求体
- Response format / 响应格式
- HTTP status codes / HTTP 状态码
- Error handling / 错误处理
- Authentication / authorization requirements / 身份认证与权限要求

This allows frontend and backend teams to work in parallel using the same API definition and provides a single source of truth for implementation, testing, maintenance, and future changes.  
这样可以让前端和后端基于同一份 API 定义并行开发，并为实现、测试、维护及后续迭代提供统一标准。

#### Example / 示例

**Endpoint / 接口**

```http
GET /api/profiles
```

This API returns the detailed profile information of a user.  
该 API 用于返回用户的详细资料信息。

**Request / 请求**

```bash
curl -X GET http://localhost:5000/api/profiles
```

**Response / 响应**

```json
{
  "user_id": "123",
  "name": "Example User"
}
```

---

### Service Layer / 服务层

This section contains the core business logic.  
本章节描述核心业务逻辑。

Service methods may be used by:  
Service 方法可能被以下模块调用：

- API endpoints / API 接口
- Background jobs / 后台任务
- Other services / 其他服务
- Event consumers / 事件消费者

#### Example / 示例

```text
XXService

Methods / 方法:
getProfile(user_id) -> Profile
```

Describe:  
建议说明：

- What the method does / 方法做什么
- What input it receives / 接收什么输入
- What it returns / 返回什么
- What business rules it applies / 应用哪些业务规则
- What errors it can raise / 可能抛出哪些异常

---

### DAO / Persistence Layer / DAO 数据访问层 / 持久化层

This section covers interactions between the Service Layer and the database.  
本章节描述 Service Layer 与数据库之间的交互。

Methods in this layer contain actual database queries or ORM operations.  
该层的方法通常包含实际数据库查询或 ORM 操作。

Typical responsibilities include:  
常见职责包括：

```text
create()
get_by_id()
update()
delete()
list()
```

Example architecture / 示例架构：

```text
Controller / 控制器
      ↓
Service / 服务层
      ↓
DAO / Persistence Layer / 数据访问层
      ↓
Database / 数据库
```

Simple explanation / 简单理解：

```text
Service decides WHAT to do.
Service 决定“业务上要做什么”。

DAO decides HOW to read/write data.
DAO 决定“数据库里怎么查、怎么存”。
```

---

## Appendix / 附录

Add any additional information or links as needed.  
可在此补充其他相关信息或链接。

Examples / 示例：

- Related RFCs / 相关 RFC
- Jira tickets / Jira 工单
- Pull Requests / PR
- API documentation / API 文档
- Database diagrams / 数据库结构图
- Architecture diagrams / 架构图
- External documentation / 外部参考文档
- Testing notes / 测试说明
