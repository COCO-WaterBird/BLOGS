# Google Cloud Pub/Sub 入门：Publisher、Topic、Subscriber 到底是什么？

> Pub/Sub 本质上是一个**异步消息系统**。  
> 它让“发送消息的服务”和“处理消息的服务”彼此解耦，不需要直接调用对方，也不需要同时在线。

---

## 1. 为什么需要 Pub/Sub？

假设我们有两个服务：

- **Order Service**：负责创建订单
- **Email Service**：负责发送确认邮件

最直接的做法是：

```text
Order Service
     |
     | HTTP / RPC
     v
Email Service
```

代码可能类似：

```python
create_order()
send_email()
```

这种方式的问题是：

如果 `Email Service` 挂掉了，`Order Service` 可能需要等待、超时，甚至直接报错。

也就是说：

```text
Order Service
     |
     v
Email Service ❌
```

一个服务的问题可能影响另一个服务。

Pub/Sub 就是用来解决这种耦合问题的。

---

## 2. Pub/Sub 是什么？

Pub/Sub 是 **Publish / Subscribe** 的缩写：

- **Publish**：发布
- **Subscribe**：订阅

加入 Pub/Sub 后，系统变成：

```text
Order Service
     |
     | publish
     v
+----------------+
|     Pub/Sub    |
+----------------+
     |
     | deliver
     v
Email Service
```

订单系统不再直接调用邮件服务。

它只需要告诉 Pub/Sub：

```text
Order #123 created
```

然后就可以继续自己的工作。

至于：

- 邮件服务什么时候处理
- 邮件服务现在是否在线
- 邮件服务处理得快还是慢

都不再由订单系统负责。

这就是 Pub/Sub 最重要的设计思想：

> **Decoupling（解耦）**

---

# 3. Pub/Sub 的核心概念

学习 Pub/Sub 时，最重要的是先理解下面几个词：

```text
Publisher
Topic
Subscription
Subscriber
Message
ACK
```

---

## 4. Publisher：消息发布者

**Publisher** 就是负责发送消息的程序或服务。

例如：

```text
Order Service
Shipment Service
Payment Service
IoT Device
Backend Service
```

它们都可能是 Publisher。

例如订单创建后：

```python
publisher.publish(
    topic_path,
    b"Order 123 created"
)
```

这里的 Order Service 就是 Publisher。

Publisher 的职责很简单：

> 有事件发生，就把消息发布出去。

常见事件包括：

```text
Order created
Payment completed
Shipment delivered
User registered
File uploaded
AI analysis completed
```

---

## 5. Topic：消息主题

Topic 可以理解成一个**消息频道**。

例如：

```text
orders-topic
```

Publisher 把所有订单相关事件发布到这里：

```text
Order #123 created
Order #124 created
Order #125 created
```

结构可以理解成：

```text
Publisher
    |
    v
  Topic
```

例如：

```text
Order Service
      |
      v
 orders-topic
```

Publisher 只需要知道：

> 我要把消息发布到哪个 Topic。

它不需要知道最终是谁来处理这些消息。

---

## 6. Subscriber：消息消费者

**Subscriber** 是负责处理消息的程序。

例如：

```text
Email Service
Inventory Service
Analytics Service
Finance Service
```

都可能订阅订单事件。

例如：

```text
                 +--> Email Service
                 |
Order Service --> Topic --> Inventory Service
                 |
                 +--> Analytics Service
```

Order Service 只发送一次：

```text
Order #123 created
```

多个系统都可以收到这个事件。

这就是 Publish / Subscribe 模型的核心。

---

# 7. Subscription：Topic 和 Subscriber 之间的桥梁

在 Google Cloud Pub/Sub 里，Subscriber 通常不是直接从 Topic 获取消息。

中间还有一个重要概念：

> **Subscription**

完整结构是：

```text
Publisher
    |
    v
  Topic
    |
    v
Subscription
    |
    v
Subscriber
```

可以把它们这样理解：

| 概念 | 类比 |
|---|---|
| Topic | 广播频道 |
| Subscription | 收件箱 |
| Subscriber | 打开收件箱处理消息的人 |

例如：

```text
shipment-events
      |
      +--> finance-subscription --> Finance Service
      |
      +--> email-subscription --> Email Service
      |
      +--> analytics-subscription --> Analytics Service
```

同一个 Topic 可以拥有多个 Subscription。

---

# 8. Pub/Sub 为什么叫异步？

Pub/Sub 最大的特点之一就是：

> **Asynchronous Communication（异步通信）**

先理解同步。

## 同步调用

例如 Service A 调用 Service B：

```text
Service A
   |
   | request
   v
Service B
   |
   | response
   v
Service A continues
```

Service A 必须等待 B 返回。

代码类似：

```python
response = requests.post(...)
```

这就是同步调用。

---

## 异步调用

Pub/Sub 的方式是：

```text
Service A
   |
   | publish
   v
Pub/Sub
```

消息发送成功后，Service A 就可以继续执行。

Subscriber 可以稍后处理：

```text
Service A
   |
   v
Pub/Sub
   |
   v
Service B
```

Service A 不需要一直等待 Service B。

这就是：

> **Asynchronous Messaging**

---

# 9. API / RPC 和 Pub/Sub 有什么区别？

传统 API 调用：

```text
Service A
   |
   | HTTP request
   v
Service B
```

Service A 必须知道：

- Service B 在哪里
- Service B 的 API 是什么
- Service B 是否在线
- Service B 是否能够及时返回结果

例如：

```python
requests.post(
    "https://email-service/send"
)
```

这是一种比较强的依赖关系。

Pub/Sub 则是：

```text
Service A
   |
   v
 Topic
   |
   v
Service B
```

A 不需要知道 B。

A 只需要知道：

```text
我要把消息发送到哪个 Topic
```

所以可以总结为：

> Pub/Sub separates the producer from the consumer.

也就是：

> Pub/Sub 把消息生产者和消息消费者分离。

---

# 10. 用 Shipment Tracking 举例

假设 Shipment Tracking Service 检测到物流状态变化：

```text
In Transit
```

变成：

```text
Delivered
```

如果不使用 Pub/Sub：

```text
Tracking Service
     |
     +--> Finance
     |
     +--> Purchasing
     |
     +--> Warehouse
     |
     +--> Email
     |
     +--> Analytics
```

Tracking Service 可能需要：

```python
update_finance()
update_purchasing()
update_warehouse()
send_email()
update_analytics()
```

这样 Tracking Service 和其他系统之间形成了大量依赖。

如果使用 Pub/Sub：

```text
Tracking Service
       |
       | publish
       v
 shipment-events
       |
       +--> Finance Subscriber
       |
       +--> Purchasing Subscriber
       |
       +--> Warehouse Subscriber
       |
       +--> Email Subscriber
       |
       +--> Analytics Subscriber
```

Tracking Service 只需要发布：

```json
{
  "tracking_number": "1Z999",
  "status": "Delivered"
}
```

至于后面谁处理，由 Pub/Sub 和 Subscriber 自己负责。

这就是事件驱动架构的基本思想。

---

# 11. 为什么企业喜欢 Pub/Sub？

## 11.1 解耦

传统架构：

```text
A --> B --> C --> D
```

任何一个服务出问题，都可能影响整个流程。

Pub/Sub：

```text
       +--> B
       |
A --> Pub/Sub --> C
       |
       +--> D
```

各个服务可以独立运行。

---

## 11.2 应对流量高峰

假设平时系统每秒只有：

```text
100 messages
```

突然流量增加到：

```text
100,000 messages
```

如果所有请求都直接打到下游服务：

```text
100,000 requests
        |
        v
Service ❌
```

可能直接把服务压垮。

有 Pub/Sub 后：

```text
Large traffic
     |
     v
  Pub/Sub
     |
     v
Subscribers process gradually
```

Pub/Sub 可以充当缓冲层。

---

## 11.3 并行处理

例如需要处理：

```text
10,000 images
```

如果只有一个 Worker：

```text
Worker 1
  |
  +--> Image 1
  +--> Image 2
  +--> Image 3
  ...
```

速度会很慢。

Pub/Sub 可以让多个 Worker 并行消费消息：

```text
            Pub/Sub
          /    |    \
         v     v     v
      Worker1 Worker2 Worker3
```

这样可以显著提升处理能力。

---

# 12. 一个 Topic 可以让多个系统收到同一条消息

假设：

```text
payment-events
```

发布了一条：

```text
Payment completed
```

系统中可能有：

```text
Accounting
Order Service
Email Service
Analytics
Fraud Detection
```

每个系统可以拥有自己的 Subscription：

```text
                accounting-sub
               /
payment-events
               \
                email-sub
```

同一条消息可以被不同 Subscription 分别接收。

这就是 Pub/Sub 和普通 Queue 很重要的区别之一。

---

# 13. 多个 Worker 共用一个 Subscription

如果多个 Worker 共用一个 Subscription：

```text
orders-topic
      |
      v
orders-subscription
      |
   +--+--+
   |  |  |
   v  v  v
  W1 W2 W3
```

例如有：

```text
Message 1
Message 2
Message 3
```

可能被分配为：

```text
Worker 1 --> Message 1
Worker 2 --> Message 2
Worker 3 --> Message 3
```

这样就实现了：

> **Parallel Processing**

也就是并行处理。

---

# 14. Message 是什么？

Pub/Sub 真正传输的东西叫：

> **Message**

Message 可以包含：

```json
{
  "shipment_id": 123,
  "tracking_number": "1Z999",
  "status": "Delivered"
}
```

整个流程就是：

```text
Publisher
   |
   | publish message
   v
Topic
   |
   v
Subscription
   |
   v
Subscriber
```

---

# 15. ACK 是什么？

Subscriber 收到消息之后，通常需要告诉 Pub/Sub：

> 我已经成功处理这条消息了。

这个动作叫：

> **ACK — Acknowledge**

例如：

```python
message.ack()
```

流程：

```text
Pub/Sub
   |
   v
Message
   |
   v
Subscriber
   |
   | processing success
   v
 ACK
```

ACK 的意思就是：

```text
这条消息处理完成了
不用再发给我
```

如果 Subscriber 在处理过程中崩溃：

```text
Message
   |
   v
Subscriber
   |
   X Crash
```

没有 ACK。

Pub/Sub 之后可能重新投递这条消息。

因此，Subscriber 的业务逻辑通常还需要考虑：

> **同一条消息可能被处理多次。**

这也是为什么实际工程中经常需要设计 **idempotency（幂等性）**。

---

# 16. Kafka、RabbitMQ 和 Pub/Sub

Pub/Sub 并不是唯一的消息系统。

常见技术还有：

```text
Google Cloud Pub/Sub
Apache Kafka
RabbitMQ
Apache Pulsar
```

它们都属于消息或事件系统，但设计重点不同。

| 技术 | 初步理解 |
|---|---|
| Google Cloud Pub/Sub | Google 托管的异步消息服务 |
| Apache Kafka | 强大的分布式事件流平台 |
| RabbitMQ | 经典消息队列 / Message Broker |
| Apache Pulsar | 分布式消息与流平台 |
| Cloud Tasks | 更偏向“安排某个服务执行一个任务” |

对于初学者来说，可以先记住：

> Pub/Sub 最大的优势之一是它是 Fully Managed Service。

也就是说很多基础设施工作由 Google Cloud 负责，例如：

```text
Scaling
Availability
Message delivery
Infrastructure
Monitoring integration
```

开发者可以更多关注业务逻辑。

---

# 17. Per-message Parallelism

Google Pub/Sub 很强调：

> **Per-message parallelism**

也就是：

> 每一条 Message 都可以作为独立单位进行分配和处理。

例如：

```text
Message 1 --> Worker A
Message 2 --> Worker B
Message 3 --> Worker C
Message 4 --> Worker D
```

这样可以获得很高的并行度。

Kafka 则更多依赖：

```text
Partition
```

来实现水平扩展。

例如：

```text
Partition 1
  |
  +--> Message 1
  +--> Message 2
  +--> Message 3
```

现阶段不需要深入 Kafka 的实现，只需要知道：

> Pub/Sub 很适合大量独立事件和并行任务的处理。

---

# 18. Pub/Sub 常见应用场景

Google Cloud Pub/Sub 常见用途包括：

### 用户行为事件

```text
User Click
   |
   v
Pub/Sub
   |
   v
Analytics Pipeline
```

---

### 实时数据分析

```text
Application
   |
   v
Pub/Sub
   |
   v
Dataflow
   |
   v
BigQuery
```

---

### 数据库事件同步

```text
Database Change
      |
      v
   Pub/Sub
      |
      v
Analytics / Data Warehouse
```

---

### AI 任务处理

```text
Upload File
    |
    v
 Pub/Sub
    |
    +--> AI Worker 1
    +--> AI Worker 2
    +--> AI Worker 3
```

---

### Email / Notification

```text
Order Created
     |
     v
   Pub/Sub
     |
     v
Email Worker
```

---

### IoT 数据流

```text
IoT Devices
     |
     v
   Pub/Sub
     |
     v
Data Processing Pipeline
```

---

# 19. 一张图理解整个 Pub/Sub

```text
                 Publisher
                     |
                     | publish()
                     v
              +-------------+
              |    Topic    |
              +-------------+
                /         \
               /           \
              v             v
     Subscription A    Subscription B
              |             |
              v             v
        Subscriber A   Subscriber B
              |             |
              v             v
            ACK           ACK
```

中文理解：

```text
Publisher
发布消息的人

Topic
消息频道

Subscription
消息接收通道

Subscriber
处理消息的程序

ACK
确认消息已经成功处理
```

---

# 20. 最后总结

学习 Pub/Sub，最重要的是先记住下面这条链路：

```text
Publisher
   |
   v
 Topic
   |
   v
Subscription
   |
   v
Subscriber
   |
   v
  ACK
```

对应含义：

| 概念 | 含义 |
|---|---|
| Publisher | 发布消息 |
| Topic | 接收并广播消息 |
| Subscription | 保存某个消费端应该收到的消息 |
| Subscriber | 消费和处理消息 |
| ACK | 确认消息处理完成 |

Pub/Sub 最核心的价值可以概括为三个词：

```text
Asynchronous
Decoupling
Scalability
```

即：

> **异步、解耦、可扩展。**

如果需要一句适合技术面试的定义：

> **Google Cloud Pub/Sub is a managed asynchronous messaging service that decouples message producers from consumers. Publishers send messages to topics, and subscribers consume those messages through subscriptions.**

中文：

> Google Cloud Pub/Sub 是一个托管的异步消息服务，用来把消息生产者和消费者解耦。Publisher 把消息发布到 Topic，Subscriber 通过 Subscription 消费这些消息。

---

## Quick Reference

```text
Publisher = 谁发消息？
Topic = 消息发到哪里？
Subscription = 谁应该收到这批消息？
Subscriber = 谁真正处理消息？
ACK = 是否处理成功？
```

当你能够顺着下面这句话讲清楚 Pub/Sub，就说明基础已经掌握：

> **Publisher publishes a Message to a Topic.  
> A Subscription receives messages from the Topic.  
> A Subscriber processes the Message and sends an ACK when processing succeeds.**
