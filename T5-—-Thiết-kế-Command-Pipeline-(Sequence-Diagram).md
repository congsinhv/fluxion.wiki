# Thiết Kế Command Pipeline (Sequence Diagram)

> **Issue:** [#25 — Thiết kế Command Pipeline (Sequence Diagram)](https://github.com/congsinhv/fluxion/issues/25)
> **Tuần:** 5 | **21/04 – 27/04/2026**

---

## 3.26 Overview

Command Pipeline là chuỗi xử lý lệnh phân tán theo **Choreography Saga** pattern. Mỗi service chỉ biết phần việc của mình, giao tiếp qua SNS/SQS events.

**Pipeline participants:**

| Component | Type | Vai trò |
|-----------|------|---------|
| `action-resolver` | Lambda (AppSync resolver) | Validate action + enqueue |
| `action-trigger` | Lambda (SQS consumer) | Create execution record, assign to device |
| `ios-process-action` | Lambda (SQS consumer) | Send APNS command |
| `checkin-ecs` | ECS Fargate (long-running) | Receive events + device callbacks, update state |

**Event flow:**
```
AppSync → action-resolver → action-trigger-sqs → action-trigger
    → device-event-sns → ios-process-action-sqs → ios-process-action
        → APNS → Device → checkin-ecs (callback)
```

---

## 3.27 Happy Path — Single Device Command

```mermaid
sequenceDiagram
    participant User as Admin/Operator
    participant API as AppSync
    participant AR as action-resolver
    participant ATSQS as action-trigger-sqs
    participant AT as action-trigger
    participant RDS as RDS PostgreSQL
    participant SNS as device-event-sns
    participant IPASQS as ios-process-action-sqs
    participant IPA as ios-process-action
    participant APNS as APNS
    participant Device as iOS Device
    participant ECS as checkin-ecs

    User->>API: mutation executeAction(deviceId, actionId)
    API->>AR: resolve

    rect rgb(240, 248, 255)
        Note over AR: Step 1 — Validate
        AR->>RDS: SELECT device, action
        AR->>AR: Guard: assigned_action_id IS NULL?
        AR->>AR: Guard: action.from_state_id == device.state_id?
        AR->>ATSQS: enqueue {deviceId, actionId}
        AR-->>API: return { executionId, status: "PENDING" }
    end

    rect rgb(240, 255, 240)
        Note over AT: Step 2 — Create Execution
        ATSQS->>AT: trigger
        AT->>RDS: INSERT action_executions (status=ACTION_PENDING)
        AT->>RDS: UPDATE devices SET assigned_action_id
        AT->>SNS: publish CommandCreated {execId, deviceId, action_type_id}
    end

    rect rgb(255, 248, 240)
        Note over IPA: Step 3 — Send APNS
        SNS->>IPASQS: fan-out
        IPASQS->>IPA: trigger
        IPA->>APNS: POST /3/device/{token} {action_type_id, execId}
        APNS-->>IPA: 200 OK (accepted)
        IPA->>SNS: publish APNSSent {execId}
    end

    rect rgb(248, 240, 255)
        Note over ECS: Step 4 — Mark Sent
        SNS->>ECS: receive APNSSent event
        ECS->>RDS: UPDATE action_executions SET status=ACTION_SENT
    end

    rect rgb(240, 255, 248)
        Note over Device: Step 5 — Device Applies
        APNS->>Device: push notification
        Device->>Device: apply action (e.g. DeviceLock)
        Device->>ECS: POST /checkin {execId, status: "completed"}
    end

    rect rgb(255, 255, 240)
        Note over ECS: Step 6 — Complete Transition
        ECS->>RDS: SELECT action.apply_policy_id via device.assigned_action_id
        ECS->>RDS: UPDATE devices SET current_policy_id=policy.id, assigned_action_id=NULL
        ECS->>RDS: INSERT milestones
        ECS->>RDS: UPDATE action_executions SET status=ACTION_COMPLETED
        ECS-->>API: AppSync subscription: deviceStateChanged
    end

    API-->>User: subscription update: device locked ✓
```

---

## 3.28 Failure Path — Device Timeout

Khi device không phản hồi callback sau khoảng thời gian timeout:

```mermaid
sequenceDiagram
    participant AT as action-trigger
    participant RDS as RDS PostgreSQL
    participant SNS as device-event-sns
    participant IPA as ios-process-action
    participant APNS as APNS
    participant Device as iOS Device
    participant ECS as checkin-ecs
    participant TH as timeout-handler

    Note over AT: Steps 1-2: normal (ACTION_PENDING)
    AT->>RDS: INSERT action_executions (ACTION_PENDING)
    AT->>SNS: publish CommandCreated

    Note over IPA: Step 3: APNS sent OK
    IPA->>APNS: POST /3/device/{token}
    APNS-->>IPA: 200 OK
    IPA->>SNS: publish APNSSent

    Note over ECS: Step 4: mark sent
    ECS->>RDS: UPDATE status=ACTION_SENT

    Note over Device: Step 5: Device OFFLINE — no callback
    APNS->>Device: push (device offline, queued by APNS)

    Note over TH: Step 6: Timeout detected
    Note right of TH: SQS visibility timeout<br/>hoặc scheduled check
    TH->>RDS: SELECT action_executions WHERE status='ACTION_SENT' AND updated_at < NOW() - INTERVAL '30s'
    TH->>RDS: UPDATE action_executions SET status='ACTION_FAILED', ext_fields.failed_reason='device_timeout'
    TH->>RDS: UPDATE devices SET assigned_action_id=NULL

    Note over RDS: Device state giữ nguyên<br/>assigned_action_id cleared → device not busy
```

**Timeout strategy:**
- `action_executions` ở `ACTION_SENT` quá 30 giây → timeout
- `timeout-handler` chạy periodic (CloudWatch Events / EventBridge rule)
- Device state **không đổi** — chỉ clear `assigned_action_id` để unblock device

---

## 3.29 Failure Path — APNS Error

Khi APNS reject push (BadDeviceToken, Unregistered, etc.):

```mermaid
sequenceDiagram
    participant AT as action-trigger
    participant RDS as RDS PostgreSQL
    participant SNS as device-event-sns
    participant IPA as ios-process-action
    participant APNS as APNS

    Note over AT: Steps 1-2: normal
    AT->>RDS: INSERT action_executions (ACTION_PENDING)
    AT->>SNS: publish CommandCreated

    Note over IPA: Step 3: APNS error
    IPA->>APNS: POST /3/device/{token}
    APNS-->>IPA: 400 BadDeviceToken

    IPA->>RDS: UPDATE action_executions SET status='ACTION_FAILED', ext_fields='{"failed_reason":"apns_bad_token"}'
    IPA->>RDS: UPDATE devices SET assigned_action_id=NULL

    Note over RDS: Device state giữ nguyên<br/>Token cần refresh khi device checkin lại
```

**APNS error codes xử lý:**

| APNS Status | Meaning | Fluxion Action |
|-------------|---------|----------------|
| 200 | Success | Proceed → ACTION_SENT |
| 400 | Bad request | ACTION_FAILED, log error |
| 403 | Certificate error | ACTION_FAILED, alert ops |
| 410 | Unregistered | ACTION_FAILED, mark token invalid |
| 429 | Too many requests | Re-enqueue to SQS (retry) |
| 500/503 | APNS server error | Re-enqueue to SQS (retry) |

---

## 3.30 Failure Path — DLQ (Dead Letter Queue)

Khi Lambda xử lý thất bại liên tục:

```mermaid
sequenceDiagram
    participant SQS as action-trigger-sqs
    participant AT as action-trigger
    participant DLQ as action-trigger-dlq
    participant DH as dlq-handler Lambda
    participant RDS as RDS PostgreSQL

    SQS->>AT: attempt 1
    AT--xAT: exception (DB connection error)
    Note over SQS: message returns to queue

    SQS->>AT: attempt 2
    AT--xAT: exception (DB connection error)

    SQS->>AT: attempt 3
    AT--xAT: exception (DB connection error)
    Note over SQS: maxReceiveCount=3 reached

    SQS->>DLQ: move to Dead Letter Queue
    DLQ->>DH: trigger dlq-handler

    alt Recoverable error
        DH->>DH: classify error
        DH->>SQS: re-enqueue with delay (exponential backoff)
    else Non-recoverable error
        DH->>RDS: UPDATE action_executions SET status='ACTION_FAILED'
        DH->>RDS: UPDATE devices SET assigned_action_id=NULL
        Note over DH: Alert ops team via CloudWatch Alarm
    end
```

---

## 3.31 Bulk Command Flow

Admin gửi lệnh cho N devices cùng lúc (FR2.6):

```mermaid
sequenceDiagram
    participant User as Admin
    participant API as AppSync
    participant AR as action-resolver
    participant ATSQS as action-trigger-sqs
    participant AT as action-trigger
    participant RDS as RDS PostgreSQL
    participant SNS as device-event-sns

    User->>API: mutation executeBulkAction(deviceIds[], actionId)
    API->>AR: resolve

    Note over AR: Validate mỗi device
    loop for each deviceId in deviceIds[]
        AR->>RDS: SELECT device WHERE id=deviceId
        AR->>AR: Guard checks (busy? valid transition?)
        alt Valid
            AR->>ATSQS: enqueue {deviceId, actionId}
        else Invalid
            AR->>AR: collect error {deviceId, reason}
        end
    end
    AR-->>API: return { valid: [...executionIds], failed: [...errors] }

    Note over AT: Mỗi SQS message xử lý độc lập
    loop for each message in SQS
        ATSQS->>AT: trigger
        AT->>RDS: INSERT action_executions (ACTION_PENDING)
        AT->>RDS: UPDATE devices SET assigned_action_id
        AT->>SNS: publish CommandCreated
    end

    Note over SNS: Fan-out → ios-process-action<br/>Mỗi device nhận APNS riêng
```

**Bulk design:**
- action-resolver validate **synchronously** (loop), reject invalid devices ngay
- Mỗi valid device → 1 SQS message → pipeline xử lý **song song, độc lập**
- Không có "bulk transaction" — mỗi device là 1 saga riêng
- Response trả ngay danh sách valid/failed, không chờ pipeline hoàn thành

---

## 3.32 SQS Configuration

### Queue Definitions

| Queue | Consumer | Visibility Timeout | DLQ | maxReceiveCount |
|-------|----------|-------------------|-----|-----------------|
| `action-trigger-sqs` | action-trigger Lambda | 30s | `action-trigger-dlq` | 3 |
| `ios-process-action-sqs` | ios-process-action Lambda | 30s | `ios-process-action-dlq` | 3 |
| `action-trigger-dlq` | dlq-handler Lambda | 60s | — | — |
| `ios-process-action-dlq` | dlq-handler Lambda | 60s | — | — |

### SNS Topic

| Topic | Subscribers | Filter |
|-------|------------|--------|
| `device-event-sns` | `ios-process-action-sqs`, `checkin-ecs` | Message attribute: `event_type` |

### Message Format

```json
{
  "event_type": "CommandCreated",
  "exec_id": "uuid",
  "device_id": "uuid",
  "action_id": "uuid",
  "action_type_id": 5,
  "timestamp": "2026-04-21T10:00:00Z"
}
```

### Retry Strategy

```
Attempt 1: immediate
Attempt 2: after visibility timeout (30s)
Attempt 3: after visibility timeout (30s)
→ DLQ after 3 failures
→ dlq-handler: classify → retry with backoff OR mark failed
```

---

## 3.33 Command Type → Handler Mapping

| action_type_id | Action Name | APNS Command | MDM Protocol |
|----------------|-------------|--------------|-------------|
| 1 | Upload | — | — (DB only) |
| 2 | Register | — | — (DB only) |
| 3 | Checkin | — | — (enrollment) |
| 4 | Activate | — | — (enrollment complete) |
| 5 | Lock | `DeviceLock` | MDM protocol command |
| 6 | Unlock | `ClearPasscode` | MDM protocol command |
| 7 | Send Message | Push Notification | APNS payload |
| 8 | Lock Message | `DeviceLock` + Message | MDM protocol command + message |
| 9 | Release | `RemoveProfile` | MDM unenroll |
| 10 | Deregister | — | DB only (return to Idle) |

**Lưu ý:**
- action_type_id 1–4, 10: **không gửi APNS** — chỉ DB operations (enrollment flow, deregister)
- action_type_id 5–9: **gửi APNS** — đi qua full pipeline (ios-process-action → APNS → device callback)
- `Lock Message` (8): dùng cùng APNS `DeviceLock` command nhưng kèm message text trong payload

---

## 3.34 Enrollment Flow (Non-Command Pipeline)

Enrollment không đi qua command pipeline (không có APNS command). Thay vào đó, enrollment là quá trình giữa device và checkin-ecs:

```mermaid
sequenceDiagram
    participant ABM as Apple Business Manager
    participant Device as iOS Device
    participant ECS as checkin-ecs
    participant RDS as RDS PostgreSQL
    participant API as AppSync

    Note over ABM: Device assigned to Fluxion MDM server

    ABM->>Device: DEP profile (auto-enrollment)
    Device->>ECS: POST /checkin (enrollment request)

    ECS->>RDS: SELECT device WHERE udid=...
    alt Device exists (Idle/Registered)
        ECS->>RDS: UPDATE devices SET current_policy_id=Enrolled, state_id=3
        ECS->>RDS: INSERT milestones
    else Device not found
        ECS->>RDS: INSERT devices (state=Idle)
        ECS->>RDS: UPDATE devices SET current_policy_id=Enrolled, state_id=3
        ECS->>RDS: INSERT milestones
    end

    ECS-->>Device: MDM enrollment payload (SCEP cert, config)
    Device->>Device: install MDM profile + certificate

    Device->>ECS: POST /checkin (enrollment complete)
    ECS->>RDS: UPDATE devices SET current_policy_id=Active, state_id=4
    ECS->>RDS: INSERT milestones
    ECS-->>API: subscription: deviceStateChanged

    API-->>ABM: Dashboard shows device Active ✓
```

**Enrollment steps:**
1. Apple Business Manager assigns device to Fluxion MDM server URL
2. Device auto-enrolls via DEP (zero-touch)
3. checkin-ecs xử lý enrollment trực tiếp — không qua command pipeline
4. Device transitions: Idle → Registered → Enrolled → Active (hoặc fast-path Idle → Active)
