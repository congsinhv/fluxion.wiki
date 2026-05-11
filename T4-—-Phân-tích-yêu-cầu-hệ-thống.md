# Phân Tích Yêu Cầu Hệ Thống Fluxion MDM

> **Numbering chính thức:** Mục 3.1 theo Master TOC

> **Issue:** [#20 — Phân tích yêu cầu hệ thống (FR + NFR)](https://github.com/congsinhv/fluxion/issues/20)
> **Tuần:** 4 | **14/04 – 20/04/2026**

> **Scope correction 2026-05-11:** Trang này đã được cập nhật theo active thesis scope là **Android-only**. iOS / APNS / chatbot / anomaly detection không còn là active MVP.

---

## 3.1.1 Actors (Tác Nhân)

| Actor | Vai trò | Hành động chính |
|-------|---------|----------------|
| **Admin** | Quản trị viên cấp cao | Toàn quyền: quản lý user, cấu hình policy, tất cả device actions |
| **Operator** | Quản trị viên vận hành | Lock, unlock, kiosk, release, query devices |
| **Device** | Thiết bị Android được quản lý | Poll / nhận lệnh, áp dụng restriction, báo cáo trạng thái |
| **System** | Hệ thống tự động | Scheduled tasks, DLQ processing |

---

## 3.1.2 Yêu Cầu Chức Năng (Functional Requirements)

### FR1: Quản lý vòng đời thiết bị (Device Lifecycle Management)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| FR1.1 | Enrollment | Đăng ký thiết bị Android ở chế độ Device Owner trên emulator |
| FR1.2 | State Management | Quản lý 6 trạng thái FSM: idle → registered → enrolled → active ↔ locked → released |
| FR1.3 | Remote Lock | Admin/Operator gửi lệnh khóa thiết bị từ xa |
| FR1.4 | Remote Unlock | Admin/Operator gửi lệnh mở khóa thiết bị |
| FR1.5 | Kiosk Mode | Thiết bị có thể vào chế độ kiosk / restricted mode theo lệnh |
| FR1.6 | State Callback | Thiết bị gửi trạng thái thực thi lệnh về backend |
| FR1.7 | Device Release | Khách hoàn tất hợp đồng → Fluxion gỡ ràng buộc quản trị, không factory reset. Trigger từ `active`/`locked` → `released` |
| FR1.8 | Device Query | Truy vấn thông tin thiết bị theo ID, trạng thái, hoặc điều kiện lọc |
| FR1.9 | Device Inventory | Thu thập và hiển thị thông tin: serial, OS version, model, last check-in |

### FR2: Command Pipeline (Xử lý lệnh phân tán)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| FR2.1 | Command Dispatch | Gửi lệnh qua GraphQL mutation → SNS/SQS → Lambda processing |
| FR2.2 | Android Command Delivery | Gửi lệnh tới Android client qua command transport của Fluxion |
| FR2.3 | Command Tracking | Theo dõi trạng thái lệnh theo lifecycle rõ ràng: `REQUESTED` → `DISPATCHED` → `ACKNOWLEDGED` → `SUCCEEDED` / `FAILED` / `TIMED_OUT` |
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

### FR4: Quản lý người dùng và phân quyền (RBAC)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| FR4.1 | Authentication | Xác thực user qua AWS Cognito (email/password) |
| FR4.2 | Role-based Access | 2 roles: Admin (toàn quyền bao gồm quản lý user), Operator (tất cả device actions nhưng không quản lý user) |
| FR4.3 | JWT Authorization | Mỗi API request mang JWT token; Lambda validate role trước thực thi |
| FR4.4 | User Management | Admin tạo, sửa, vô hiệu hoá tài khoản user |

### FR5: Cấu hình hệ thống (Configuration)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| FR5.1 | States Config | Admin cấu hình states theo từng service type |
| FR5.2 | Actions Config | Admin quản lý actions, transitions giữa states |
| FR5.3 | Policy Config | Admin quản lý policies (name, color, state, service) |
| FR5.4 | Service Config | Admin bật/tắt service types |
| FR5.5 | TAC Management | Admin quản lý Type Allocation Codes (tac, provisioning type, brand, model, marketing name) phục vụ device identification |
| FR5.6 | Action Logs | Admin xem batch action execution logs (batchId, status, error count); download pre-signed S3 CSV error report |

---

## 3.1.3 Yêu Cầu Phi Chức Năng (Non-Functional Requirements)

### NFR1: Hiệu năng (Performance)

| ID | Chỉ số | Mục tiêu |
|----|--------|---------|
| NFR1.1 | API response time (GraphQL query) | < 200ms p95 |
| NFR1.2 | Command delivery (dispatch → Android client) | < 5s p95 |
| NFR1.4 | Dashboard load time | < 2s initial load |
| NFR1.5 | Real-time update latency | < 1s (AppSync subscription push) |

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
| NFR3.6 | Device command safety | Chỉ user hợp lệ mới được gửi lệnh; release không được factory reset thiết bị |

### NFR4: Độ tin cậy (Reliability)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| NFR4.1 | Message durability | SQS message retention 4 ngày; DLQ cho failed messages |
| NFR4.2 | Retry policy | 3 retries với exponential backoff trước DLQ |
| NFR4.3 | Data backup | RDS automated backup 7 ngày; point-in-time recovery |
| NFR4.4 | Idempotency | Command execution idempotent (duplicate SQS messages safe) |

### NFR5: Chi phí vận hành (Cost Efficiency)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| NFR5.1 | Pay-per-use | Lambda + SQS + AppSync pay-per-invocation/message/query |
| NFR5.2 | Fixed cost control | RDS db.t3.micro (~$25/tháng) + Lambda/SQS/AppSync |
| NFR5.3 | Emulator-first demo cost | Không cần physical device fleet trong phạm vi đồ án |
| NFR5.4 | Cost target | < $50/tháng cho thesis demo path |

### NFR6: Khả năng bảo trì (Maintainability)

| ID | Yêu cầu | Mô tả |
|----|---------|-------|
| NFR6.1 | Infrastructure as Code | Terraform 9 modules; toàn bộ hạ tầng reproducible |
| NFR6.2 | CI/CD | GitHub Actions: lint → test → deploy |
| NFR6.3 | Code structure | Monorepo; mỗi Lambda handler < 200 LOC |
| NFR6.4 | Logging & Monitoring | CloudWatch Logs cho tất cả Lambda/ECS; CloudWatch Metrics cho alerting |

---

## 3.1.4 Mapping FR → Architecture Components

| FR | Frontend (React) | AppSync | Lambda Resolvers | SNS/SQS | Lambda Workers | RDS | External |
|----|-----------------|---------|-----------------|---------|----------------|-----|----------|
| **FR1** Device Lifecycle | Device list, detail views | Queries, Mutations, Subscriptions | device-resolver, action-resolver | action-trigger-sqs | android-state-ingest | devices, action_executions | Android client |
| **FR2** Command Pipeline | Command status UI | Mutations (sendCommand) | action-resolver → action-trigger | SNS fan-out → SQS | android-command-worker + android-state-ingest | action_executions | Android client |
| **FR3** Dashboard | React + Tailwind | Subscriptions (onStateChange) | All resolvers | — | — | All tables | — |
| **FR4** RBAC | Login, user management | Cognito authorizer | All (JWT validation) | — | — | users | AWS Cognito |
| **FR5** Configuration | Configuration page | Queries, Mutations | platform-resolver, tac-resolver, action-log-resolver | — | — | states, policies, actions, services, brands, tacs, batch_actions, batch_device_actions | S3 (error report CSV) |

---

## 3.1.5 Priority Matrix

| FR | Ưu tiên | Lý do |
|----|---------|-------|
| FR1 Device Lifecycle | **P0 — Critical** | Core MDM functionality; thesis foundation |
| FR2 Command Pipeline | **P0 — Critical** | Demonstrates EDA + Saga patterns |
| FR3 Dashboard | **P1 — High** | Demo requirement; real-time showcase |
| FR4 RBAC | **P1 — High** | Security foundation for command execution |
| FR5 Configuration | **P2 — Medium** | Admin operational tool; enables dynamic FSM config |

---

## 3.1.6 Danh Sách Actions Trong Fluxion

| Action | FSM Trigger | Source State | Dest State | Mô tả |
|--------|------------|-------------|-----------|-------|
| `lock` | lock | active | locked | Khóa thiết bị |
| `unlock` | unlock | locked | active | Mở khóa thiết bị |
| `kiosk_start` | kiosk_start | active | locked | Đưa thiết bị vào restricted / kiosk mode |
| `release` | release | active, locked | released | Khách hoàn tất hợp đồng — gỡ ràng buộc Fluxion, không factory reset |

---

## Kết Luận

Chương phân tích yêu cầu hiện tập trung vào active scope Android-only: vòng đời thiết bị, command pipeline, dashboard, RBAC, và cấu hình vận hành tối thiểu. Ma trận mapping FR → Architecture Component làm rõ trách nhiệm giữa UI, AppSync, Lambda resolvers, SQS workers, Android client, và RDS.

Các NFR ưu tiên hiệu năng, bảo mật, và chi phí vừa đủ cho demo emulator-first. Ma trận ưu tiên xác định FR1 và FR2 là P0-Critical — hai nhóm nền tảng phải chạy ổn định trước mọi phần mở rộng khác.

Kết quả phân tích này tạo cơ sở trực tiếp cho DeviceFSM, Command Pipeline, GraphQL Schema, và kiến trúc Android command loop. Chatbot và anomaly detection không còn là phần active scope của trang này.

## Tài Liệu Tham Khảo

[1] IEEE. IEEE Recommended Practice for Software Requirements Specifications (IEEE 830). 1998.

[2] Sommerville, I. Software Engineering, 10th ed. Pearson, 2015.

[3] OWASP. API Security Top 10. 2023. https://owasp.org/API-Security/

[4] AWS. Well-Architected Framework — Serverless Lens. 2023.
