# Phân Tích Yêu Cầu Hệ Thống Fluxion MDM

> **Issue:** [#20 — Phân tích yêu cầu hệ thống (FR + NFR)](https://github.com/congsinhv/fluxion/issues/20)
> **Tuần:** 4 | **14/04 – 20/04/2026**

---

## 3.1 Actors (Tác Nhân)

| Actor | Vai trò | Hành động chính |
|-------|---------|----------------|
| **Admin** | Quản trị viên cấp cao | Toàn quyền: wipe, release, quản lý user, cấu hình policy, xem audit log |
| **Operator** | Quản trị viên vận hành | Lock, unlock, restart, query devices, xem dashboard, dùng chatbot |
| **Device** | Thiết bị iOS được quản lý | Check-in định kỳ, nhận lệnh qua APNS, báo cáo trạng thái, gửi callback |
| **System** | Hệ thống tự động | Scheduled tasks, anomaly detection scoring, alert generation, model retraining |

---

## 3.2 Yêu Cầu Chức Năng (Functional Requirements)

### FR1: Quản lý vòng đời thiết bị (Device Lifecycle Management)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| FR1.1 | Enrollment | Đăng ký thiết bị iOS qua ADE/DEP (Apple Business Manager), zero-touch |
| FR1.2 | State Management | Quản lý 6 trạng thái FSM: idle → registered → enrolled → active ↔ locked → released |
| FR1.3 | Remote Lock | Admin/Operator gửi lệnh khóa thiết bị từ xa |
| FR1.4 | Remote Unlock | Admin/Operator gửi lệnh mở khóa thiết bị |
| FR1.5 | Remote Wipe | Admin xóa toàn bộ dữ liệu thiết bị (yêu cầu xác nhận) |
| FR1.6 | Device Release | Admin thu hồi thiết bị khỏi quản lý (yêu cầu xác nhận) |
| FR1.7 | Device Query | Truy vấn thông tin thiết bị theo ID, trạng thái, hoặc điều kiện lọc |
| FR1.8 | Device Inventory | Thu thập và hiển thị thông tin: serial, OS version, model, last check-in |

### FR2: Command Pipeline (Xử lý lệnh phân tán)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| FR2.1 | Command Dispatch | Gửi lệnh qua GraphQL mutation → SNS/SQS → Lambda processing |
| FR2.2 | APNS Delivery | Gửi push notification tới thiết bị qua Apple Push Notification Service |
| FR2.3 | Command Tracking | Theo dõi trạng thái lệnh: pending → sent → acknowledged / failed |
| FR2.4 | Retry Mechanism | Tự động retry lệnh thất bại (SQS maxReceiveCount=3) |
| FR2.5 | DLQ Handling | Lệnh thất bại sau 3 retries → Dead Letter Queue → alert |
| FR2.6 | Bulk Commands | Gửi lệnh đồng thời cho nhiều thiết bị (fan-out qua SNS) |
| FR2.7 | Command History | Xem lịch sử lệnh theo thiết bị hoặc theo thời gian |

### FR3: Dashboard Real-time

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| FR3.1 | Device Overview | Dashboard tổng quan: số thiết bị theo trạng thái, biểu đồ |
| FR3.2 | Real-time Updates | Cập nhật tức thì khi device state thay đổi (AppSync Subscriptions) |
| FR3.3 | Command Status | Hiển thị real-time trạng thái thực thi lệnh |
| FR3.4 | Device Detail | Xem chi tiết từng thiết bị: info, state history, command history |
| FR3.5 | Responsive UI | Dashboard hoạt động trên desktop và tablet browsers |

### FR4: Anomaly Detection (Phát hiện bất thường)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| FR4.1 | Auto Detection | Tự động phát hiện hành vi bất thường từ device check-in events |
| FR4.2 | Feature Extraction | Trích xuất 7 features: checkin_interval_cv, command_success_rate, state_change_frequency, failed_auth_count, app_install_frequency, command_queue_depth, checkin_interval_mean |
| FR4.3 | Anomaly Scoring | Tính anomaly score (0–1) bằng Isolation Forest cho mỗi device |
| FR4.4 | Alert Generation | Tạo alert khi score > threshold (0.75) → real-time notification |
| FR4.5 | Alert Dashboard | Hiển thị danh sách alerts, anomaly score heatmap trên dashboard |
| FR4.6 | Model Retraining | Tự động retrain model hàng tuần trên rolling 30-day window |

### FR5: NLP Chatbot (Trợ lý thông minh)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| FR5.1 | Natural Language | Nhận lệnh bằng ngôn ngữ tự nhiên (tiếng Việt + tiếng Anh) |
| FR5.2 | Intent Recognition | Nhận dạng 13+ intents: lock, unlock, wipe, query, stats, anomaly... |
| FR5.3 | Function Calling | LLM gọi 6 tools qua structured JSON: query_devices, get_device, send_device_command, get_command_history, get_device_stats, query_anomaly_alerts |
| FR5.4 | Safety Confirmation | Lệnh nguy hiểm (wipe, release) yêu cầu xác nhận rõ ràng từ user |
| FR5.5 | Conversation Memory | Giữ 10 messages gần nhất cho multi-turn conversation |
| FR5.6 | Chat History | Lưu trữ và xem lại lịch sử hội thoại |

### FR6: Quản lý người dùng và phân quyền (RBAC)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| FR6.1 | Authentication | Xác thực user qua AWS Cognito (email/password) |
| FR6.2 | Role-based Access | 2 roles: Admin (toàn quyền), Operator (hạn chế wipe/release/user management) |
| FR6.3 | JWT Authorization | Mỗi API request mang JWT token; Lambda validate role trước thực thi |
| FR6.4 | User Management | Admin tạo, sửa, vô hiệu hoá tài khoản user |

### FR7: Audit Log và Compliance

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| FR7.1 | Command Audit | Log mọi lệnh: ai gửi, thiết bị nào, kết quả, timestamp |
| FR7.2 | State Audit | Log mọi FSM state transition: from_state, to_state, trigger, timestamp |
| FR7.3 | Chat Audit | Log mọi chatbot interaction: user, intent, tool calls, response |
| FR7.4 | Anomaly Audit | Log mọi anomaly alert: device, score, features, resolved status |

---

## 3.3 Yêu Cầu Phi Chức Năng (Non-Functional Requirements)

### NFR1: Hiệu năng (Performance)

| ID | Chỉ số | Mục tiêu |
|----|--------|---------|
| NFR1.1 | API response time (GraphQL query) | < 200ms p95 |
| NFR1.2 | Command delivery (dispatch → APNS) | < 5s p95 |
| NFR1.3 | Anomaly scoring latency | < 100ms per device |
| NFR1.4 | Chatbot response time | < 3s (bao gồm LLM API call) |
| NFR1.5 | Dashboard load time | < 2s initial load |
| NFR1.6 | Real-time update latency | < 1s (AppSync subscription push) |

### NFR2: Khả năng mở rộng (Scalability)

| ID | Chỉ số | Mục tiêu |
|----|--------|---------|
| NFR2.1 | Concurrent devices | Hỗ trợ 1.000+ devices (thesis scope: 100–500) |
| NFR2.2 | Lambda concurrency | Auto-scaling, reserved concurrency cho critical paths |
| NFR2.3 | SQS throughput | Xử lý burst 1.000 messages/phút |
| NFR2.4 | Database connections | RDS Proxy connection pooling cho Lambda |

### NFR3: Bảo mật (Security)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| NFR3.1 | Authentication | AWS Cognito + JWT; token expiry 1h, refresh 30 ngày |
| NFR3.2 | Authorization | RBAC enforcement tại Lambda layer (không chỉ frontend) |
| NFR3.3 | Data encryption | TLS 1.2+ in transit; AES-256 at rest (RDS, S3) |
| NFR3.4 | OWASP compliance | Tuân thủ OWASP API Security Top 10 |
| NFR3.5 | Input validation | Validate tất cả input tại API layer; sanitize trước DB query |
| NFR3.6 | Chatbot safety | confirmed=false gate; role check trước command execution |

### NFR4: Độ tin cậy (Reliability)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| NFR4.1 | Message durability | SQS message retention 4 ngày; DLQ cho failed messages |
| NFR4.2 | Retry policy | 3 retries với exponential backoff trước DLQ |
| NFR4.3 | Data backup | RDS automated backup 7 ngày; point-in-time recovery |
| NFR4.4 | Graceful degradation | Anomaly detection failure không block command pipeline |
| NFR4.5 | Idempotency | Command execution idempotent (duplicate SQS messages safe) |

### NFR5: Chi phí vận hành (Cost Efficiency)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| NFR5.1 | Pay-per-use | Lambda + SQS + AppSync pay-per-invocation/message/query |
| NFR5.2 | Fixed cost control | RDS db.t3.micro (~$25/tháng) + ECS Fargate minimal |
| NFR5.3 | LLM cost control | GPT-4o mini ~$0,20–0,50 cho thesis scope (~10K messages) |
| NFR5.4 | Cost target | < $50/tháng cho 100-device fleet (không gồm LLM) |

### NFR6: Khả năng bảo trì (Maintainability)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| NFR6.1 | Infrastructure as Code | Terraform 7 modules; toàn bộ hạ tầng reproducible |
| NFR6.2 | CI/CD | GitHub Actions: lint → test → deploy |
| NFR6.3 | Code structure | Monorepo; mỗi Lambda handler < 200 LOC |
| NFR6.4 | Documentation | API spec (GraphQL schema), wiki pages, inline comments |

---

## 3.4 Mapping FR → Architecture Components

| FR | Frontend (React) | AppSync | Lambda Resolvers | SNS/SQS | ECS | RDS | External |
|----|-----------------|---------|-----------------|---------|-----|-----|----------|
| **FR1** Device Lifecycle | Device list, detail views | Queries, Mutations, Subscriptions | device-resolver, action-resolver | action-trigger-sqs | checkin-ecs | devices, action_executions | APNS |
| **FR2** Command Pipeline | Command status UI | Mutations (sendCommand) | action-resolver → action-trigger | SNS fan-out → SQS | checkin-ecs (callback) | action_executions | APNS |
| **FR3** Dashboard | React + Tailwind | Subscriptions (onStateChange) | All resolvers | — | — | All tables | — |
| **FR4** Anomaly Detection | Alert widgets | Mutation (triggerAlert), Subscription | anomaly-scorer Lambda | SQS trigger | — | device_alerts, device_events | — |
| **FR5** NLP Chatbot | Chat UI component | — (REST API) | chat-handler Lambda | — | — | chat_sessions, chat_messages | LLM API (GPT-4o mini) |
| **FR6** RBAC | Login, user management | Cognito authorizer | All (JWT validation) | — | — | users | AWS Cognito |
| **FR7** Audit | Audit log viewer | Queries | All (log on execute) | — | — | All tables (audit columns) | — |

---

## 3.5 Priority Matrix

| FR | Ưu tiên | Lý do |
|----|---------|-------|
| FR1 Device Lifecycle | **P0 — Critical** | Core MDM functionality; thesis foundation |
| FR2 Command Pipeline | **P0 — Critical** | Demonstrates EDA + Saga patterns |
| FR3 Dashboard | **P1 — High** | Demo requirement; real-time showcase |
| FR6 RBAC | **P1 — High** | Security foundation; enables FR5 safety |
| FR4 Anomaly Detection | **P1 — High** | Thesis differentiator (AI module 1) |
| FR5 NLP Chatbot | **P1 — High** | Thesis differentiator (AI module 2) |
| FR7 Audit | **P2 — Medium** | Nice-to-have for thesis demo; essential for production |
