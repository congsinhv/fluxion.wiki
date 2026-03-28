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
- REST API endpoint phát sinh sự kiện `employee.profile.updated`
- Scheduler phát sinh `data.sync.scheduled` theo chu kỳ
- UI dashboard phát sinh `user.action.bulk_import` khi upload CSV

#### 2. Event Channel (Kênh Truyền Sự Kiện)

Hạ tầng trung gian tiếp nhận, buffer, định tuyến, và phân phối sự kiện tới Consumer. Theo Hohpe & Woolf (2003), bao gồm *Message Queue*, *Message Topic*, và *Event Bus* [1].

**Phân loại:**
- **Point-to-Point Queue:** Một sự kiện → một Consumer (AWS SQS)
- **Publish-Subscribe Topic:** Một sự kiện → tất cả Consumer đăng ký (AWS SNS, Kafka topic)

**Trong Fluxion:** AWS SQS đóng vai trò Event Channel, đảm bảo at-least-once delivery từ API layer tới Lambda processor.

#### 3. Event Consumer (Bộ Tiêu Thụ Sự Kiện)

Thành phần lắng nghe Event Channel và thực thi logic nghiệp vụ khi nhận sự kiện. Phản ứng bất đồng bộ, không block Producer.

**Ví dụ trong Fluxion:**
- Lambda function xử lý nghiệp vụ và ghi vào DynamoDB
- WebSocket notification service đẩy thông báo real-time tới client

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

> **Lưu ý:** Fluxion sử dụng **DynamoDB** (current state store) + **SQS event log** — hybrid approach đơn giản hơn pure Event Sourcing, phù hợp nguyên tắc YAGNI.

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

### 2.4.2 Lý Do Chọn AWS SQS

**1. Native Lambda Integration**
SQS Event Source Mapping — Lambda auto polling/invocation, không cần code polling thủ công. AWS quản lý concurrency, batch size, retry, visibility timeout.

**2. Zero Ops**
Fully managed — không provision, upgrade, monitor server. Kafka cần ZooKeeper/KRaft cluster; RabbitMQ cần server management.

**3. Phù Hợp Quy Mô MDM**
CRUD dữ liệu gốc, không phải streaming analytics. Kafka throughput triệu msg/s là overkill. YAGNI — SQS đủ capability.

**4. FIFO Ordering**
SQS FIFO Queue: exactly-once processing + ordering theo Message Group ID. Thay đổi trên cùng `entity_id` xử lý tuần tự, entity khác nhau song song.

**5. Chi Phí Tối Ưu**
$0.40/triệu msg. Free tier: 1 triệu msg/tháng. Không minimum fee, không chi phí idle.

---

## 2.5 EDA Trong Bối Cảnh MDM

### 2.5.1 Ưu Điểm

| Ưu điểm | Giải thích |
|---|---|
| **Source-Target Decoupling** | Hệ thống nguồn (ERP, CRM, HRM) chỉ đẩy event vào queue, không cần kết nối trực tiếp |
| **Audit Trail** | Mỗi thay đổi = event với metadata (timestamp, actor, payload diff) — đáp ứng GDPR, SOX |
| **Async Processing** | Validation, deduplication, enrichment xử lý nền; không block user |
| **High Resilience** | Downstream down → event giữ trong SQS (14 ngày) → xử lý khi phục hồi |
| **Real-time Updates** | WebSocket push trạng thái tới client ngay khi data persist |

### 2.5.2 Hạn Chế

**Eventual Consistency**
Vogels (2009): storage system guarantees eventually all accesses return last updated value [9]. Trong MDM: sau update, một số thành phần có thể đọc giá trị cũ trong thời gian ngắn.

Biện pháp giảm thiểu Fluxion:
- **Idempotent handlers:** `event_id` duy nhất, kiểm tra trùng trước khi ghi
- **DynamoDB Conditional Writes:** `ConditionExpression` ngăn race condition
- **WebSocket notification:** Thông báo ngay khi persist, giảm inconsistency window

**Phức Tạp Debug**
Luồng phi tuyến tính → cần distributed tracing (AWS X-Ray) + structured logging với correlation ID.

**Idempotency Bắt Buộc**
SQS Standard = at-least-once delivery → message có thể nhận nhiều lần → handler phải idempotent.

**Strong Consistency Exceptions**
Một số thao tác cần strong consistency (kiểm tra trùng mã nhân viên) → xử lý đồng bộ tại API layer trước khi phát event.

---

## 2.6 Luồng Sự Kiện Của Hệ Thống Fluxion

### 2.6.1 Kiến Trúc Tổng Quan

Mô hình: **Command → Queue → Process → Notify**
Stack: **AWS SQS → Lambda → DynamoDB → WebSocket (API Gateway)**

```
┌──────────────┐    HTTP POST     ┌──────────────┐
│   Client     │ ────────────────▶│  REST API    │
│  (Browser)   │                  │  (API GW)    │
└──────────────┘                  └──────┬───────┘
        ▲                                │
        │                                │ SendMessage
        │ WebSocket                      ▼
        │ Notification          ┌──────────────────┐
        │                       │    AWS SQS       │
        │                       │  (FIFO Queue)    │
        │                       └──────┬───────────┘
        │                              │ Event Source
        │                              │ Mapping
        │                              ▼
        │                       ┌──────────────────┐
        │                       │  AWS Lambda      │
        │                       │  (Processor)     │
        │                       └──────┬───────────┘
        │                              │ Write/Read
        │                              ▼
        │                       ┌──────────────────┐
        │                       │   DynamoDB       │
        │                       │  (Master Data)   │
        │                       └──────┬───────────┘
        │                              │ Post-Processing
        │                       ┌──────▼───────────┐
        └───────────────────────│  Notification    │
                                │  Lambda + WS     │
                                └──────────────────┘
```

### 2.6.2 Chi Tiết Từng Bước

**Bước 1 — Command (API Layer)**
- Client gửi `POST /api/employees/{id}/update` tới API Gateway
- Xác thực JWT, validate payload
- Synchronous check: strong-consistency constraints (mã không trùng)
- Tạo `CommandMessage`: `event_id` (UUIDv4), `entity_id`, `actor_id`, `timestamp`, `payload`
- Gửi vào SQS FIFO Queue với `MessageGroupId = entity_id`
- Trả HTTP **202 Accepted** ngay lập tức

**Bước 2 — Buffering (SQS FIFO)**
- Exactly-once processing trong MessageGroupId
- Ordering guarantee: thay đổi trên cùng `entity_id` xử lý đúng thứ tự
- Durability: lưu tối đa 14 ngày
- DLQ: sau N lần retry thất bại → chuyển DLQ → alert → manual review

**Bước 3 — Processing (Lambda)**
- Auto-trigger bởi Event Source Mapping
- Idempotency check: tra cứu `event_id` trong DynamoDB
- Business logic: transformation, enrichment, validation
- Write DynamoDB với `ConditionExpression` (optimistic locking)
- Ghi audit log
- Phát `RECORD_PROCESSED` event

**Bước 4 — Persistence (DynamoDB)**
- Single-table design: partition key = entity type, sort key = entity ID
- DynamoDB Streams: capture write events cho downstream
- PITR: khôi phục tới bất kỳ thời điểm nào trong 35 ngày

**Bước 5 — Notification (WebSocket)**
- Tra cứu `connection_id` của clients theo dõi entity
- Gọi API Gateway WebSocket: `POST /@connections/{connectionId}`
- Client nhận notification, cập nhật UI ngay lập tức

### 2.6.3 Sequence Diagram

```
Client          API GW (REST)     SQS FIFO       Lambda          DynamoDB       API GW (WS)
  │                  │                │               │                │                │
  │── POST update ──▶│                │               │                │                │
  │                  │─ SendMessage ─▶│               │                │                │
  │◀── 202 Accepted ─│                │               │                │                │
  │                  │                │── Trigger ───▶│                │                │
  │                  │                │               │── idempotency ▶│                │
  │                  │                │               │── PutItem ────▶│                │
  │                  │                │               │   (with cond.) │                │
  │                  │                │               │── PostToConnection ────────────▶│
  │                  │                │               │                │                │─▶ Client
```

### 2.6.4 Xử Lý Lỗi

| Tình huống | Hành vi |
|---|---|
| Lambda timeout/crash | Visibility timeout hết → message trở lại queue → retry |
| DynamoDB write conflict | Lambda exception → SQS retry với exponential backoff |
| N lần retry thất bại | Message → DLQ → CloudWatch alert → manual review |
| WebSocket đóng | `GoneException` → xóa `connection_id` → bỏ qua notify |

---

## 2.7 Tổng Kết

EDA cung cấp nền tảng kiến trúc phù hợp cho MDM hiện đại: mở rộng linh hoạt, bền vững dữ liệu, tích hợp đa hệ thống. Sự kết hợp **SQS + Lambda + DynamoDB + WebSocket** trong Fluxion thể hiện EDA serverless: tối giản vận hành, tối ưu chi phí, tận dụng managed services.

Nhược điểm chính — eventual consistency — được xử lý qua: FIFO ordering, idempotent handlers, conditional writes, và WebSocket real-time notification để thu hẹp inconsistency window.

---

## Tài Liệu Tham Khảo

[1] Hohpe, G., & Woolf, B. (2003). *Enterprise Integration Patterns*. Addison-Wesley Professional.

[9] Vogels, W. (2009). Eventually Consistent. *ACM Queue*, 6(6), 14–19.

[11] Newman, S. (2015). *Building Microservices* (Ch. 4: Integration). O'Reilly Media.

---

## Câu Hỏi Chưa Giải Quyết

1. Fluxion dùng DynamoDB Streams trigger notification Lambda, hay notification từ processing Lambda trực tiếp?
2. SQS Standard hay FIFO Queue? Nếu Standard → nhấn mạnh at-least-once + idempotency thay vì exactly-once.
3. Có sử dụng EventBridge/SNS fan-out không, hay toàn bộ routing qua SQS?
