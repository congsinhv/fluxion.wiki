# Kiến Trúc Hướng Sự Kiện (Event-Driven Architecture) trong Hệ Thống MDM

> **Issue:** [#10 — Nghiên cứu kiến trúc hướng sự kiện (EDA)](https://github.com/congsinhv/fluxion/issues/10)
> **Tuần:** 2 (31/03 – 06/04/2026)

---

## 2.1 Tổng Quan về Kiến Trúc Hướng Sự Kiện

### 2.1.1 Định Nghĩa

Kiến trúc hướng sự kiện (*Event-Driven Architecture* — EDA) là mô hình kiến trúc phần mềm trong đó các thành phần giao tiếp thông qua việc phát sinh (*produce*) và tiêu thụ (*consume*) các **sự kiện**. Một sự kiện là bản ghi bất biến (*immutable record*) phản ánh một thực tế đã xảy ra tại thời điểm xác định.

Theo Hohpe & Woolf (2003) trong *Enterprise Integration Patterns*, EDA là nền tảng của các hệ thống tích hợp doanh nghiệp hiện đại, cho phép tách biệt hoàn toàn giữa các thành phần thông qua truyền thông điệp bất đồng bộ [1].

Newman (2015) trong *Building Microservices*, Chương 4, nhận định giao tiếp hướng sự kiện là phương pháp tối ưu để kết nối các microservice vì loại bỏ sự phụ thuộc trực tiếp giữa các dịch vụ [11].

### 2.1.2 Các Thành Phần Cốt Lõi

#### 1. Event Producer (Bộ Phát Sinh Sự Kiện)

Thực thể phát hiện thay đổi trạng thái và phát ra thông điệp sự kiện. Producer hoàn toàn không biết về sự tồn tại của Consumer.

**Ví dụ trong Fluxion:**
- AppSync resolver (Lambda) nhận GraphQL mutation và phát sinh sự kiện `action.assigned`
- Scheduler phát sinh `data.sync.scheduled` theo chu kỳ
- Bulk import handler phát sinh `user.action.bulk_import` khi upload dữ liệu

#### 2. Event Channel (Kênh Truyền Sự Kiện)

Hạ tầng trung gian tiếp nhận, buffer, định tuyến, và phân phối sự kiện tới Consumer. Theo Hohpe & Woolf (2003), bao gồm *Message Queue*, *Message Topic*, và *Event Bus* [1].

**Phân loại:**
- **Point-to-Point Queue:** Một sự kiện → một Consumer (AWS SQS)
- **Publish-Subscribe Topic:** Một sự kiện → tất cả Consumer đăng ký (AWS SNS, Kafka topic)

**Trong Fluxion:** SNS + SQS kết hợp theo pattern fan-out — Lambda publish lên SNS topic, SNS phân phối tới một hoặc nhiều SQS queue subscriber. Mỗi queue trigger một Action Lambda xử lý side-effect riêng biệt.

#### 3. Event Consumer (Bộ Tiêu Thụ Sự Kiện)

Thành phần lắng nghe Event Channel và thực thi logic nghiệp vụ khi nhận sự kiện. Phản ứng bất đồng bộ, không block Producer.

**Ví dụ trong Fluxion:**
- Action Lambda tiêu thụ event từ SQS, gửi command tới device-simulator hoặc 1st-party API
- AppSync Subscription tự động notify client real-time khi mutation hoàn tất

---

## 2.2 So Sánh EDA và Kiến Trúc Request-Response

| Tiêu chí | Request-Response (Đồng bộ) | Event-Driven (Bất đồng bộ) |
|---|---|---|
| **Mô hình giao tiếp** | Client chờ phản hồi trực tiếp | Producer phát sự kiện; Consumer phản ứng độc lập |
| **Khớp nối (Coupling)** | Chặt — Producer biết địa chỉ Consumer | Lỏng — Producer không biết Consumer |
| **Khả năng mở rộng** | Giới hạn bởi capacity server đích | Dễ scale ngang; thêm Consumer không cần thay đổi Producer |
| **Độ trễ (Latency)** | Thấp khi tải nhỏ; tăng khi tải lớn | Cao hơn chút do buffering; ổn định hơn dưới tải lớn |
| **Khả năng chịu lỗi** | Server down → pipeline thất bại | Message buffered trong queue; Consumer retry |
| **Trật tự xử lý** | Đảm bảo ngầm định | Cần FIFO queue nếu cần thứ tự |
| **Debug & Tracing** | Dễ trace theo call stack | Cần distributed tracing (X-Ray, OpenTelemetry) |
| **Tính nhất quán** | Strong consistency khả thi | Chủ yếu eventual consistency |
| **Phù hợp với** | CRUD đơn giản, cần ack ngay | Quy trình dài, fan-out, audit trail, high-throughput |

### Ưu Điểm EDA
- **Decoupling:** Producer/Consumer phát triển, triển khai, scale độc lập
- **Resilience:** Consumer down → sự kiện giữ trong queue, xử lý khi phục hồi
- **Elasticity:** Thêm Consumer instance không cần thay đổi hệ thống
- **Audit Trail:** Mỗi sự kiện là bản ghi bất biến → nhật ký lịch sử đầy đủ
- **Long-running Tasks:** Xử lý tác vụ nặng mà không block người dùng

### Hạn Chế EDA
- **Eventual Consistency:** Dữ liệu không nhất quán ngay; cần idempotency
- **Complexity:** Cần thêm infrastructure, distributed tracing, DLQ handling
- **Debug khó:** Luồng phi tuyến tính, khó trace end-to-end
- **Ordering:** Cần FIFO queue hoặc sequence numbering

---

## 2.3 Event Sourcing và Event Store

### 2.3.1 Event Sourcing

Pattern trong đó **trạng thái thực thể được xây dựng lại từ chuỗi sự kiện đã xảy ra**, thay vì lưu current state. Mỗi thay đổi là sự kiện bất biến, lưu theo thứ tự thời gian vào Event Store.

```
# Không dùng Event Sourcing (mutable state)
employee = { id: "E001", name: "Nguyen Van A", dept: "IT" }
# UPDATE → ghi đè, mất lịch sử

# Dùng Event Sourcing (append-only)
Event 1: { type: "EMPLOYEE_CREATED",   id: "E001", name: "Nguyen Van A" }
Event 2: { type: "DEPARTMENT_CHANGED", id: "E001", dept: "IT" }
Event 3: { type: "NAME_UPDATED",       id: "E001", name: "Nguyen Van An" }
# Trạng thái hiện tại = replay Event 1 → 2 → 3
```

### 2.3.2 Event Store

Kho lưu trữ tối ưu cho **append-only writes** và **sequential reads**. Đặc điểm:
- **Immutable writes:** Sự kiện đã ghi không thể sửa, chỉ thêm compensating event
- **Stream-based reads:** Mỗi thực thể có event stream riêng
- **Projection support:** Xây dựng materialized views từ chuỗi sự kiện

### 2.3.3 Liên Quan Đến MDM

1. **Truy vết thay đổi:** Ai thay đổi bản ghi nào, khi nào, giá trị gì — yêu cầu compliance
2. **Đồng bộ đa hệ thống:** Event Store = single source of truth; downstream replay sự kiện
3. **Khôi phục trạng thái:** Rollback bằng cách replay đến thời điểm trước lỗi
4. **Tích hợp EDA:** Sự kiện được lưu *và đồng thời* phát ra cho Consumer qua broker

> **Lưu ý:** Fluxion sử dụng **PostgreSQL** (current state store) + **SNS/SQS event log** — hybrid approach đơn giản hơn pure Event Sourcing, phù hợp nguyên tắc YAGNI.

---

## 2.4 So Sánh Message Broker: SQS, RabbitMQ, Kafka

### 2.4.1 Bảng So Sánh

| Tiêu chí | AWS SQS | RabbitMQ | Apache Kafka |
|---|---|---|---|
| **Loại** | Managed cloud queue | Self-hosted AMQP broker | Distributed streaming platform |
| **Mô hình** | Point-to-point queue | Queue + Exchange routing | Pub-sub, topic partitions |
| **Throughput** | Cao — auto scale | Trung bình–cao | Rất cao (triệu msg/s) |
| **Thứ tự** | FIFO: theo group | Theo queue (single consumer) | Trong partition |
| **Lưu trữ** | Tối đa 14 ngày | Tới khi consumed/TTL | Không giới hạn (configurable) |
| **Replay** | Không | Không | Native support |
| **Lambda integration** | Native Event Source Mapping | Cần extension/polling | Cần MSK + config |
| **Vận hành** | Zero ops — fully managed | Cần quản lý cluster | Phức tạp — ZooKeeper/KRaft |
| **Chi phí** | $0.40/1M msg, pay-per-use | Server + vận hành | Cluster + MSK licensing |
| **DLQ** | Native | Hỗ trợ | DLQ topic |
| **Phù hợp** | Serverless, AWS-native | On-premise, routing phức tạp | Big data, event replay |

### 2.4.2 Lý Do Chọn AWS SNS + SQS

**1. Fan-out với SNS**
SNS Topic cho phép một sự kiện được phân phối đồng thời tới nhiều SQS queue — mỗi queue phục vụ một loại side-effect độc lập (device-simulator, 1st-party API, audit log). Thêm subscriber mới không cần thay đổi Lambda publisher.

**2. Native Lambda Integration (SQS)**
SQS Event Source Mapping — Lambda auto trigger, không cần polling thủ công. AWS quản lý concurrency, batch size, retry, visibility timeout.

**3. Zero Ops**
Fully managed — không provision, upgrade, monitor server. Kafka cần ZooKeeper/KRaft cluster; RabbitMQ cần server management.

**4. Phù Hợp Quy Mô MDM**
CRUD dữ liệu gốc, không phải streaming analytics. Kafka throughput triệu msg/s là overkill. YAGNI — SNS + SQS đủ capability cho MDM workflow.

**5. Chi Phí Tối Ưu**
SNS: $0.50/1M notification. SQS: $0.40/1M msg. Free tier đủ cho giai đoạn đầu.

---

## 2.5 EDA Trong Bối Cảnh MDM

### 2.5.1 Ưu Điểm

| Ưu điểm | Giải thích |
|---|---|
| **Source-Target Decoupling** | Hệ thống nguồn (ERP, CRM, HRM) chỉ đẩy event vào queue, không cần kết nối trực tiếp |
| **Audit Trail** | Mỗi thay đổi = event với metadata (timestamp, actor, payload diff) — đáp ứng GDPR, SOX |
| **Async Processing** | Side-effects (device commands, API calls) xử lý nền; không block mutation response |
| **High Resilience** | Downstream down → event giữ trong SQS (14 ngày) → xử lý khi phục hồi |
| **Real-time Updates** | AppSync Subscription tự động push mutation result tới client qua WebSocket managed |

### 2.5.2 Hạn Chế

**Eventual Consistency**
Vogels (2009): storage system guarantees eventually all accesses return last updated value [9]. Trong MDM: sau khi action được assign vào device trong PostgreSQL, các side-effect (device command) được xử lý bất đồng bộ — trạng thái device có thể chưa phản ánh ngay.

Biện pháp giảm thiểu Fluxion:
- **Idempotent handlers:** `event_id` duy nhất, Lambda kiểm tra trùng trước khi gửi command
- **PostgreSQL transactions:** ACID guarantee khi ghi master data, ngăn partial write
- **AppSync Subscription:** Notify client ngay khi mutation hoàn tất, trước khi async side-effects xong

**Phức Tạp Debug**
Luồng phi tuyến tính → cần distributed tracing (AWS X-Ray) + structured logging với correlation ID.

**Idempotency Bắt Buộc**
SQS = at-least-once delivery → message có thể nhận nhiều lần → Action Lambda phải idempotent (kiểm tra trạng thái device trước khi gửi command).

**Strong Consistency Exceptions**
Một số thao tác cần strong consistency (kiểm tra trùng mã device) → xử lý đồng bộ trong PostgreSQL transaction tại resolver Lambda, trước khi publish event.

---

## 2.6 Luồng Sự Kiện Của Hệ Thống Fluxion

### 2.6.1 Kiến Trúc Tổng Quan

Mô hình: **GraphQL Mutation → Resolver Lambda → PostgreSQL + SNS → SQS → Action Lambda → Side Effects**

Real-time notification: **AppSync Subscription (WebSocket managed by AppSync)**

```
┌──────────────────────────────────────────────────────────────────┐
│  CLIENT                                                          │
│  GraphQL mutations + subscriptions (WebSocket)                   │
└────────────────────┬─────────────────────────────────────────────┘
                     │ JWT (Cognito)
                     ▼
┌──────────────────────────────────────────────────────────────────┐
│  AWS COGNITO          →       AWS APPSYNC (GraphQL API)          │
│  Authenticate user             Verify JWT                        │
│  Issue JWT token               Inject identity vào resolver      │
│                                Native WebSocket subscriptions    │
└────────────────────┬─────────────────────────────────────────────┘
                     │ Invoke resolver
                     ▼
┌──────────────────────────────────────────────────────────────────┐
│  RESOLVER LAMBDA (per domain)  e.g. assignAction                 │
│  1. Validate identity (từ AppSync context)                       │
│  2. Write PostgreSQL (master data — ACID transaction)            │
│  3. Publish event → SNS Topic                                    │
└──────────┬───────────────────────────────────────────────────────┘
           │                           │
           ▼                           ▼
  ┌─────────────────┐        ┌──────────────────┐
  │   PostgreSQL     │        │   AWS SNS Topic  │
  │   (Master Data) │        │   (fan-out)      │
  └─────────────────┘        └────────┬─────────┘
                                       │ fan-out
                        ┌──────────────┼──────────────┐
                        ▼              ▼              ▼
                ┌──────────┐   ┌──────────┐   ┌──────────┐
                │  SQS     │   │  SQS     │   │  SQS     │
                │ (device  │   │ (audit   │   │  (...)   │
                │  cmd)    │   │  log)    │   │          │
                └────┬─────┘   └────┬─────┘   └──────────┘
                     │              │
                     ▼              ▼
              ┌──────────┐   ┌──────────────┐
              │  Action  │   │  Audit       │
              │  Lambda  │   │  Lambda      │
              │          │   │              │
              │ device-  │   │ write audit  │
              │ simulator│   │ log          │
              │ 1st-party│   └──────────────┘
              │ API      │
              └──────────┘
                     │
                     ▼ AppSync Subscription
              ┌──────────────┐
              │   CLIENT     │
              │  (real-time  │
              │   update)    │
              └──────────────┘
```

### 2.6.2 Chi Tiết Từng Bước

**Bước 1 — Authentication (Cognito)**
- Client authenticate với Cognito User Pool
- Cognito trả về JWT (ID token + Access token)
- Client include JWT trong mọi AppSync request

**Bước 2 — GraphQL Mutation (AppSync)**
- Client gửi mutation: `assignAction(deviceId, actionId)`
- AppSync verify JWT với Cognito
- AppSync inject identity (`sub`, `email`, `groups`) vào resolver context
- Invoke Resolver Lambda với đầy đủ identity context

**Bước 3 — Business Logic (Resolver Lambda)**
- Validate identity: user có quyền assign action cho device này?
- Synchronous check: strong-consistency constraints trong PostgreSQL (e.g., action chưa được assign cho device khác)
- Write PostgreSQL: ghi `action_id → device_id` mapping trong transaction
- Publish SNS: `{ event_id, action_id, device_id, actor, timestamp, payload }`
- Return mutation result → AppSync → Client

**Bước 4 — Fan-out (SNS → SQS)**
- SNS nhận event, phân phối đồng thời tới tất cả SQS subscriber
- Mỗi SQS queue phục vụ một loại processing độc lập
- Messages được buffer tối đa 14 ngày; retry tự động nếu consumer lỗi

**Bước 5 — Side Effects (Action Lambda)**
- SQS trigger Action Lambda (Event Source Mapping)
- Idempotency check: kiểm tra `event_id` đã xử lý chưa
- Gửi command tới device-simulator hoặc 1st-party API
- Cập nhật device status nếu cần

**Bước 6 — Real-time Notification (AppSync Subscription)**
- AppSync natively quản lý WebSocket connection
- Khi mutation hoàn tất (Bước 3), AppSync tự động push result tới tất cả clients đang subscribe
- Không cần Lambda riêng cho notification — AppSync xử lý toàn bộ

### 2.6.3 Sequence Diagram

```
Client        Cognito      AppSync       Resolver λ    PostgreSQL    SNS/SQS      Action λ
  │               │             │               │             │           │              │
  │── login ─────▶│             │               │             │           │              │
  │◀── JWT ───────│             │               │             │           │              │
  │               │             │               │             │           │              │
  │── mutation ──────────────▶  │               │             │           │              │
  │               │  verify JWT │               │             │           │              │
  │               │◀───────────▶│               │             │           │              │
  │               │             │── invoke ────▶│             │           │              │
  │               │             │               │── SELECT ──▶│           │              │
  │               │             │               │── INSERT ──▶│           │              │
  │               │             │               │── publish ───────────▶  │              │
  │               │             │               │             │           │── trigger ──▶│
  │◀── result ───────────────── │               │             │           │              │
  │  (subscription push)        │               │             │           │◀── ack ──────│
```

### 2.6.4 Xử Lý Lỗi

| Tình huống | Hành vi |
|---|---|
| Resolver Lambda lỗi | AppSync trả error → client nhận GraphQL error response |
| PostgreSQL transaction fail | Lambda rollback, throw exception, không publish SNS |
| SNS delivery fail | SNS retry theo policy; sau max retries → SQS DLQ |
| Action Lambda timeout | SQS visibility timeout hết → message trở lại queue → retry |
| N lần retry thất bại | Message → DLQ → CloudWatch alarm → manual review |
| Device API unreachable | Action Lambda exception → SQS retry với exponential backoff |

---

## 2.7 Tổng Kết

EDA cung cấp nền tảng kiến trúc phù hợp cho MDM hiện đại. Fluxion kết hợp:
- **AppSync + Cognito** — GraphQL API với auth managed, native real-time subscription
- **Lambda per domain** — resolver tách biệt theo domain, dễ scale và maintain
- **PostgreSQL** — ACID transactions đảm bảo tính toàn vẹn master data
- **SNS + SQS** — fan-out pattern cho side-effects bất đồng bộ, loosely coupled

Nhược điểm chính — eventual consistency giữa master data (PostgreSQL) và device state — được chấp nhận trong MDM context: mutation result được confirm ngay lập tức qua AppSync subscription, còn device command execution là async side-effect không block user workflow.

---

## Tài Liệu Tham Khảo

### Sách & Bài Báo Học Thuật

[1] Hohpe, G., & Woolf, B. (2003). *Enterprise Integration Patterns: Designing, Building, and Deploying Messaging Solutions*. Addison-Wesley Professional. ISBN: 0321200683.
→ https://www.enterpriseintegrationpatterns.com

[9] Vogels, W. (2009). Eventually Consistent. *Communications of the ACM*, 52(1), 40–44.
→ https://dl.acm.org/doi/10.1145/1435417.1435432

[11] Newman, S. (2015). *Building Microservices: Designing Fine-Grained Systems* (Ch. 4: Integration). O'Reilly Media.
→ https://www.oreilly.com/library/view/building-microservices/9781491950340/

### Tài Liệu AWS

[A1] AWS. (2024). *What is AWS AppSync?* AWS AppSync Developer Guide.
→ https://docs.aws.amazon.com/appsync/latest/devguide/what-is-appsync.html

[A2] AWS. (2024). *Real-time data with AWS AppSync subscriptions*. AWS AppSync Developer Guide.
→ https://docs.aws.amazon.com/appsync/latest/devguide/aws-appsync-real-time-data.html

[A3] AWS. (2024). *What is Amazon Cognito?* Amazon Cognito Developer Guide.
→ https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html

[A4] AWS. (2024). *What is Amazon SNS?* Amazon SNS Developer Guide.
→ https://docs.aws.amazon.com/sns/latest/dg/welcome.html

[A5] AWS. (2024). *Using Lambda with Amazon SQS*. AWS Lambda Developer Guide.
→ https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html

[A6] AWS. (2024). *Amazon Aurora PostgreSQL*. Amazon Aurora User Guide.
→ https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.AuroraPostgreSQL.html
