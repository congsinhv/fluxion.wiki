# Thiết Kế DeviceFSM (State Machine Diagram)

> **Issue:** [#24 — Thiết kế DeviceFSM](https://github.com/congsinhv/fluxion/issues/24)
> **Tuần:** 5 | **21/04 – 27/04/2026**

---

## 3.14 State Machine Diagram

```mermaid
stateDiagram-v2
    [*] --> idle: device created

    idle --> registered: register_complete
    idle --> active: enroll_complete
    idle --> released: release

    registered --> enrolled: enroll_start
    registered --> active: enroll_complete
    registered --> released: release

    enrolled --> active: enroll_complete
    enrolled --> released: release

    active --> locked: lock
    active --> locked: lock_message
    active --> active: send_message [internal]
    active --> released: release

    locked --> active: unlock
    locked --> locked: lock_message [internal]
    locked --> released: release

    released --> [*]

    note right of idle
        Initial state
        Device record created in DB
    end note

    note right of active
        Normal operation
        Actions: lock, send_message, release
    end note

    note right of locked
        Admin-locked (lost/stolen/violation)
        Actions: unlock, lock_message, release
    end note

    note right of released
        Terminal state
        No outgoing transitions
    end note
```



---

## 3.15 Transition Table


| #   | Trigger             | Source                     | Destination         | Guard Condition                                                          | Action                                                           |
| --- | ------------------- | -------------------------- | ------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| T1  | `register_complete` | idle                       | registered          | Device có valid UDID + serial                                            | INSERT device record, log transition                             |
| T2  | `enroll_start`      | registered                 | enrolled            | MDM profile uploaded                                                     | Update state, log transition                                     |
| T3  | `enroll_complete`   | idle, registered, enrolled | active              | Device có valid certificate + enrollment complete                        | Update state, notify dashboard via subscription                  |
| T4  | `lock`              | active                     | locked              | `role ∈ {admin, operator}` AND `action.from_state_id == device.state_id` | Send APNS lock command, update state, log audit                  |
| T5  | `unlock`            | locked                     | active              | `role ∈ {admin, operator}` AND `action.from_state_id == device.state_id` | Send APNS unlock command, update state, log audit                |
| T6  | `send_message`      | active                     | active *(internal)* | `action.from_state_id == device.state_id`                                | Send APNS push message, **không đổi state**, log                 |
| T7  | `lock_message`      | locked                     | locked *(internal)* | `action.from_state_id == device.state_id`                                | Send message hiển thị trên lock screen, **không đổi state**, log |
| T8  | `release`           | * *(any)*                  | released            | `role == admin`                                                          | Unenroll device, clear profiles, update state, log audit         |


> **Lưu ý:** Transitions không hardcode trong code. Chúng được biểu diễn thông qua quan hệ giữa các bảng `state`, `action`, và `policy` trong database — xem mục 3.18.

---

## 3.16 Guard Conditions


| Guard                  | Áp dụng cho                              | Logic                                                                             |
| ---------------------- | ---------------------------------------- | --------------------------------------------------------------------------------- |
| `is_not_busy`          | tất cả actions                           | `device.assigned_action_id IS NULL` — reject nếu device đang có action pending    |
| `is_valid_transition`  | tất cả actions                           | `action.from_state_id == device.state_id` — action chỉ valid từ đúng source state |
| `is_admin`             | release                                  | `jwt.role == 'admin'`                                                             |
| `is_admin_or_operator` | lock, unlock, send_message, lock_message | `jwt.role IN ('admin', 'operator')`                                               |
| `has_valid_cert`       | enroll_complete                          | Device certificate validated by SCEP                                              |
| `not_released`         | tất cả (trừ từ released)                 | `device.state != 'released'`                                                      |


**Invalid transition handling:** Nếu trigger không hợp lệ cho state hiện tại (ví dụ: `lock` khi device đang `idle`), hệ thống:

1. `action.from_state_id != device.state_id` → reject `INVALID_TRANSITION`
2. Log attempted transition: `{device_id, current_state, attempted_trigger, timestamp}`
3. Return error response qua AppSync

---

## 3.17 Actions (On-Enter / On-Exit)

### On-Enter Actions


| State      | Action                                                   | Mô tả                                                   |
| ---------- | -------------------------------------------------------- | ------------------------------------------------------- |
| registered | `log_transition`                                         | Ghi device_events: type=state_change                    |
| enrolled   | `log_transition`                                         | Ghi device_events                                       |
| active     | `log_transition`, `notify_dashboard`                     | Ghi event + push AppSync subscription                   |
| locked     | `log_transition`, `notify_dashboard`                     | Ghi event + push subscription + update action_execution |
| released   | `log_transition`, `notify_dashboard`, `cleanup_profiles` | Ghi event + clear assigned profiles + unenroll          |


### Internal Transition Actions


| Trigger      | Action                                | Mô tả                                         |
| ------------ | ------------------------------------- | --------------------------------------------- |
| send_message | `dispatch_apns_push`, `log_event`     | Gửi APNS notification + log vào device_events |
| lock_message | `dispatch_apns_lock_msg`, `log_event` | Gửi message tới lock screen + log             |


---

## 3.18 FSM Implementation — Implicit DB-Driven

Theo wiki nghiên cứu ([T3 — FSM](https://github.com/congsinhv/fluxion/wiki/T3-—-Finite-State-Machine-và-Harel-Statechart)), Fluxion dùng **DB-driven FSM** — transitions được biểu diễn qua quan hệ giữa 3 bảng: `state`, `policy`, `action`. **Không có FSM class hay transition table riêng.**

### FSM = DB Schema

```
┌──────────┐     from_state_id     ┌──────────┐
│  state   │◄─────────────────────│  action   │
│          │                       │          │
│ id       │     apply_policy_id   │ id       │
│ name     │       ┌──────────┐   │ name     │
└──────────┘       │  policy   │◄──│ from_... │
      ▲            │          │   │ apply_.. │
      │            │ id       │   │ config   │
      │            │ name     │   └──────────┘
      │ state_id   │ state_id─┼───────┘
      └────────────│ color    │
                   └──────────┘
```

**Cách đọc:**

- `action.from_state_id` = **source state** (device phải đang ở state này)
- `action.apply_policy_id` → `policy.state_id` = **destination state** (state mới sau transition)
- Không cần bảng transitions riêng — quan hệ `action → policy → state` IS the transition

### DB Schema

```sql
-- Các trạng thái hợp lệ
CREATE TABLE services (
    id SMALLINT PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL,       -- Postpaid, Supply Chain
    is_enabled BOOL
);

CREATE TABLE states (
    id SMALLINT PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL,       -- Idle, Registered, Enrolled, Active, Locked, Released
);

-- Policy: quy tắc áp dụng cho device (mỗi policy gắn với 1 state)
CREATE TABLE policies (
    id SMALLINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,             -- Idle, Registered, Enrolled, Active, Locked, Released
    service_type_id SMALLINT REFERENCES services(id),               -- loại dịch vụ (Postpaid, etc.)
    state_id SMALLINT REFERENCES states(id), -- state mà policy này đại diện
    color VARCHAR(6)                        -- hex color
);

-- Action: hành động kích hoạt transition
CREATE TABLE actions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,             -- "Lock", "Unlock", "Register", "Send Message", "Lock Message", "Release".
    action_type_id SMALLINT NOT NULL,
    from_state_id SMALLINT REFERENCES states(id),       -- source state (NULL = wildcard)
    service_type_id SMALLINT REFERENCES services(id),
    apply_policy_id SMALLINT REFERENCES policies(id),   -- destination policy → state
    configuration JSONB,                     -- tham số cho action (message text, etc.)
    ext_fields JSONB                         -- metadata mở rộng
);

-- Milestone: lịch sử thực thi (device history)
CREATE TABLE milestones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id UUID NOT NULL REFERENCES devices(id),
    assigned_action_id UUID REFERENCES actions(id),
    policy_id SMALLINT REFERENCES policies(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ext_fields JSONB
);

-- Seed states
INSERT INTO services (id, name, is_enabled) VALUES
    (1, 'Inventory', True),
    (2, 'Supply Chain', False),
    (3, 'Postpaid', True);

INSERT INTO states (id, name) VALUES
    (1, 'Idle'),
    (2, 'Registered'),
    (3, 'Enrolled'),
    (4, 'Active'),
    (5, 'Locked'),
    (6, 'Released');

-- Seed policies (mỗi policy → 1 state)
INSERT INTO policies (id, name, state_id, service_type_id) VALUES
    (1, 'Idle', 1, 1),
    (2, 'Registered', 2, 3),
    (3, 'Enrolled', 3, 3),
    (4, 'Active', 4, 3),
    (5, 'Locked', 5, 3),
    (6, 'Released', 6, 3);

-- Seed actions (transitions implicit qua from_state_id → apply_policy_id)
INSERT INTO actions (name, action_type_id, from_state_id, apply_policy_id, service_type_id) VALUES
    ('Upload', 1, NULL, 1, NULL),
    ('Register', 2, 1, 2, 1),
    ('Checkin', 3, 2, 3, 3),
    ('Activate', 4, 3, 4, 3),
    ('Lock', 5, 4, 5, 3),
    ('Unlock', 6, 5, 4, 3),
    ('Send Message', 7, 4, 4, 3),
    ('Lock Message', 8, 5, 5, 3),
    ('Release', 9, 4, 6, 3),
    ('Release', 9, 5, 6, 3),
    ('Deregister', 10, 4, 1, 3),
    ('Deregister', 10, 5, 1, 3);
```

### FSM Validation Logic (trong action-resolver)

```python
def validate_action(device, action_id):
    # Guard 1: Device đang pending?
    if device.assigned_action_id is not None:
        raise DevicePendingError(device.id)

    # Query action từ DB
    action = db.query(f"SELECT * FROM {schema}.actions ta WHERE ta.id = :action_id", {'action_id': action_id})

    # Guard 2: Transition hợp lệ?
    if action.from_state_id != device.state_id:
        raise InvalidTransitionError(device.state_id, action.name)

    return action  # Valid — proceed to pipeline
```

### Lợi ích so với transition table riêng


| Lợi ích                    | Mô tả                                                             |
| -------------------------- | ----------------------------------------------------------------- |
| **Simpler schema**         | 3 tables thay vì 5 (không cần device_states + device_transitions) |
| **Policy-centric**         | Device state gắn với policy — dễ mở rộng policy-based management  |
| **Single source of truth** | `action` table vừa define transition vừa define command type      |
| **Configurable**           | Thêm/sửa actions bằng INSERT/UPDATE, không cần deploy lại code    |
| **Auditable**              | `milestones` table ghi lịch sử mọi state change                   |


---

## 3.19 Action Execution Flow (Command Pipeline)

### Full Flow

```mermaid
sequenceDiagram
    participant User as Người Dùng
    participant API as AppSync
    participant AR as action-resolver
    participant AT as action-trigger
    participant RDS as RDS PostgreSQL
    participant IPA as ios-process-action
    participant APNS as APNS
    participant Device as iOS Device
    participant ECS as checkin-ecs

    User->>API: mutation executeAction(deviceId, actionId)
    API->>AR: resolve

    Note over AR: Guard checks
    AR->>RDS: SELECT device WHERE id=deviceId
    AR->>AR: Check: assigned_action_id IS NULL?
    AR->>RDS: SELECT action WHERE id=actionId
    AR->>AR: Check: action.from_state_id == device.state_id?
    AR->>AT: enqueue (deviceId, actionId)
    AR-->>API: return executionId (async)

    Note over AT: Create execution record
    AT->>RDS: INSERT action_executions (status=ACTION_PENDING)
    AT->>RDS: UPDATE devices SET assigned_action_id
    AT->>IPA: publish event (action_type_id)

    Note over IPA: Send APNS command
    IPA->>APNS: POST /3/device/{token}
    APNS-->>IPA: 200 OK
    IPA->>ECS: publish event (APNS sent)

    Note over ECS: Mark APNS sent
    ECS->>RDS: UPDATE action_executions SET status=ACTION_SENT

    Note over Device: Apply action
    Device->>ECS: POST /checkin {execId, status}

    Note over ECS: Complete transition
    ECS->>RDS: SELECT action.apply_policy_id FROM device.assigned_action_id
    ECS->>RDS: UPDATE devices SET current_policy_id=policy.id, assigned_action_id=NULL
    ECS->>RDS: INSERT milestones (device history)
    ECS->>RDS: UPDATE action_executions SET status=ACTION_COMPLETED
```



### Step-by-Step Breakdown


| Step | Component              | Actions                               | DB Changes                                                                                                                  |
| ---- | ---------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| 1    | **action-resolver**    | Validate busy + transition + role     | SELECT only (read)                                                                                                          |
| 2    | **action-trigger**     | Create execution, assign to device    | INSERT action_executions, UPDATE devices.assigned_action_id                                                                 |
| 3    | **ios-process-action** | Send APNS command to device           | —                                                                                                                           |
| 4    | **checkin-ecs**        | Receive APNS-sent event               | UPDATE action_executions.status → ACTION_SENT                                                                               |
| 5    | **iOS Device**         | Apply action, send callback           | —                                                                                                                           |
| 6    | **checkin-ecs**        | Process callback, complete transition | UPDATE devices (current_policy_id, assigned_action_id=NULL), INSERT milestones, UPDATE action_executions → ACTION_COMPLETED |


### Hai FSM Liên Kết

```
action_executions FSM:  ACTION_PENDING → ACTION_SENT → ACTION_COMPLETED
                                                            ↓ (trigger)
Device state:           policy_A (active)  ──────────→  policy_B (locked)
                        via device.current_policy_id = action.apply_policy_id
```

- **action_executions FSM**: theo dõi trạng thái **lệnh** (3 states + 1 fail)
- **Device state**: theo dõi trạng thái **thiết bị** (implicit qua `current_policy_id → policy.state_id`)
- Khi action_executions đạt `ACTION_COMPLETED` → `checkin-ecs` cập nhật `device.current_policy_id`

### Error Handling


| Scenario           | Component          | Action                                                            |
| ------------------ | ------------------ | ----------------------------------------------------------------- |
| Device đang busy   | action-resolver    | Reject: `assigned_action_id IS NOT NULL`                          |
| Invalid transition | action-resolver    | Reject: `action.from_state_id != device.state_id`                 |
| APNS failure       | ios-process-action | UPDATE action_executions → ACTION_FAILED                          |
| Device timeout     | checkin-ecs (DLQ)  | UPDATE action_executions → ACTION_FAILED, device state giữ nguyên |
| Device báo lỗi     | checkin-ecs        | UPDATE action_executions → ACTION_FAILED, device state giữ nguyên |


> **Nguyên tắc:** Khi action thất bại, device state **giữ nguyên** — chỉ cập nhật khi ACTION_COMPLETED.

