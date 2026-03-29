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

| # | Trigger | Source | Destination | Guard Condition | Action |
|---|---------|-------|-------------|----------------|--------|
| T1 | `register_complete` | idle | registered | Device có valid UDID + serial | INSERT device record, log transition |
| T2 | `enroll_start` | registered | enrolled | MDM profile uploaded | Update state, log transition |
| T3 | `enroll_complete` | idle, registered, enrolled | active | Device có valid certificate + enrollment complete | Update state, notify dashboard via subscription |
| T4 | `lock` | active | locked | `role ∈ {admin, operator}` AND `device.state == active` | Send APNS lock command, update state, log audit |
| T5 | `unlock` | locked | active | `role ∈ {admin, operator}` AND `device.state == locked` | Send APNS unlock command, update state, log audit |
| T6 | `send_message` | active | active *(internal)* | `device.state == active` | Send APNS push message, **không đổi state**, log |
| T7 | `lock_message` | locked | locked *(internal)* | `device.state == locked` | Send message hiển thị trên lock screen, **không đổi state**, log |
| T8 | `release` | * *(any)* | released | `role == admin` | Unenroll device, clear profiles, update state, log audit |

---

## 3.16 Guard Conditions

| Guard | Áp dụng cho | Logic |
|-------|-----------|-------|
| `is_active` | lock, send_message | `device.state == 'active'` |
| `is_locked` | unlock, lock_message | `device.state == 'locked'` |
| `is_admin` | release | `jwt.role == 'admin'` |
| `is_admin_or_operator` | lock, unlock, send_message, lock_message | `jwt.role IN ('admin', 'operator')` |
| `has_valid_cert` | enroll_complete | Device certificate validated by SCEP |
| `not_released` | tất cả (trừ từ released) | `device.state != 'released'` |

**Invalid transition handling:** Nếu trigger không hợp lệ cho state hiện tại (ví dụ: `lock` khi device đang `idle`), hệ thống:
1. Reject request với error: `INVALID_TRANSITION`
2. Log attempted transition: `{device_id, current_state, attempted_trigger, timestamp}`
3. Return error response qua AppSync

---

## 3.17 Actions (On-Enter / On-Exit)

### On-Enter Actions

| State | Action | Mô tả |
|-------|--------|-------|
| registered | `log_transition` | Ghi device_events: type=state_change |
| enrolled | `log_transition` | Ghi device_events |
| active | `log_transition`, `notify_dashboard` | Ghi event + push AppSync subscription |
| locked | `log_transition`, `notify_dashboard` | Ghi event + push subscription + update action_execution |
| released | `log_transition`, `notify_dashboard`, `cleanup_profiles` | Ghi event + clear assigned profiles + unenroll |

### Internal Transition Actions

| Trigger | Action | Mô tả |
|---------|--------|-------|
| send_message | `dispatch_apns_push`, `log_event` | Gửi APNS notification + log vào device_events |
| lock_message | `dispatch_apns_lock_msg`, `log_event` | Gửi message tới lock screen + log |

---

## 3.18 FSM Implementation — DB-Driven

Theo wiki nghiên cứu ([T3 — FSM](https://github.com/congsinhv/fluxion/wiki/T3-—-Finite-State-Machine-và-Harel-Statechart)), Fluxion dùng **DB-driven FSM** thay vì library:

```python
# Transition table as data structure
DEVICE_TRANSITIONS = {
    ("idle", "register_complete"): "registered",
    ("idle", "enroll_complete"): "active",
    ("idle", "release"): "released",
    ("registered", "enroll_start"): "enrolled",
    ("registered", "enroll_complete"): "active",
    ("registered", "release"): "released",
    ("enrolled", "enroll_complete"): "active",
    ("enrolled", "release"): "released",
    ("active", "lock"): "locked",
    ("active", "release"): "released",
    ("locked", "unlock"): "active",
    ("locked", "release"): "released",
}

# Internal transitions (no state change)
INTERNAL_TRANSITIONS = {
    ("active", "send_message"),
    ("locked", "lock_message"),
}

# Release wildcard
WILDCARD_TRANSITIONS = {
    "release": "released",  # from any state
}

def transition(device, trigger):
    current = device.state
    key = (current, trigger)

    if key in INTERNAL_TRANSITIONS:
        return current  # no state change

    if key in DEVICE_TRANSITIONS:
        return DEVICE_TRANSITIONS[key]

    if trigger in WILDCARD_TRANSITIONS and current != "released":
        return WILDCARD_TRANSITIONS[trigger]

    raise InvalidTransitionError(current, trigger)
```

**Lý do DB-driven:**
- Transition table dễ đọc, dễ test, dễ audit
- Không phụ thuộc thư viện bên ngoài
- Guard conditions kiểm tra trực tiếp từ DB state
- Deterministic: mỗi (state, trigger) → duy nhất 1 kết quả

---

## 3.19 Mapping FSM → Command Pipeline

| FSM Trigger | Command Pipeline Flow |
|-------------|----------------------|
| `lock` | AppSync mutation → action-resolver → SNS → SQS → action-trigger (INSERT action_execution) → SNS → SQS → ios-process-action (APNS DeviceLock) → device callback → checkin-ecs (UPDATE state=locked) |
| `unlock` | Same pipeline → APNS ClearPasscode → callback → state=active |
| `send_message` | Same pipeline → APNS push notification → callback → state unchanged |
| `lock_message` | Same pipeline → APNS DeviceLock with Message → callback → state unchanged |
| `release` | AppSync mutation → action-resolver → SNS → SQS → action-trigger → direct DB update (no APNS needed for unenroll) |
