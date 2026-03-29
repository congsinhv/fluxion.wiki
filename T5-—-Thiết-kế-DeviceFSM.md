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

## 3.18 FSM Implementation — DB-Driven (Data từ Database)

Theo wiki nghiên cứu ([T3 — FSM](https://github.com/congsinhv/fluxion/wiki/T3-—-Finite-State-Machine-và-Harel-Statechart)), Fluxion dùng **DB-driven FSM** — transitions được lưu trong database tables, **không hardcode** trong application code.

### DB Schema cho FSM

```sql
-- Các trạng thái hợp lệ
CREATE TABLE device_states (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL,       -- idle, registered, enrolled, active, locked, released
    is_terminal BOOLEAN DEFAULT FALSE,       -- released = terminal
    description TEXT
);

-- Các transition hợp lệ (đọc từ DB, không hardcode)
CREATE TABLE device_transitions (
    id SERIAL PRIMARY KEY,
    trigger VARCHAR(50) NOT NULL,            -- lock, unlock, send_message, lock_message, release, ...
    source_state_id INT REFERENCES device_states(id),  -- NULL = wildcard (any state)
    dest_state_id INT REFERENCES device_states(id),
    is_internal BOOLEAN DEFAULT FALSE,       -- TRUE = không đổi state (send_message, lock_message)
    required_role VARCHAR(20),               -- admin, operator, NULL = any
    UNIQUE(trigger, source_state_id)
);

-- Seed data
INSERT INTO device_states (name, is_terminal, description) VALUES
    ('idle', FALSE, 'Device created, not yet registered'),
    ('registered', FALSE, 'MDM registered, enrollment pending'),
    ('enrolled', FALSE, 'Enrollment in progress'),
    ('active', FALSE, 'Fully enrolled, normal operation'),
    ('locked', FALSE, 'Admin-locked'),
    ('released', TRUE, 'Removed from management');

-- Transitions load từ DB khi Lambda cold-start, cache in-memory
INSERT INTO device_transitions (trigger, source_state_id, dest_state_id, is_internal, required_role) VALUES
    ('register_complete', 1, 2, FALSE, NULL),     -- idle → registered
    ('enroll_start',      2, 3, FALSE, NULL),     -- registered → enrolled
    ('enroll_complete',   1, 4, FALSE, NULL),     -- idle → active
    ('enroll_complete',   2, 4, FALSE, NULL),     -- registered → active
    ('enroll_complete',   3, 4, FALSE, NULL),     -- enrolled → active
    ('lock',              4, 5, FALSE, 'operator'), -- active → locked
    ('unlock',            5, 4, FALSE, 'operator'), -- locked → active
    ('send_message',      4, 4, TRUE,  'operator'), -- active → active (internal)
    ('lock_message',      5, 5, TRUE,  'operator'), -- locked → locked (internal)
    ('release',           NULL, 6, FALSE, 'admin'); -- * → released (wildcard: source=NULL)
```

### Transition Engine (đọc từ DB)

```python
class DeviceFSM:
    def __init__(self, db):
        # Load transitions 1 lần khi cold-start, cache in-memory
        self.transitions = db.query("SELECT * FROM device_transitions")
        self.states = {s.id: s for s in db.query("SELECT * FROM device_states")}

    def transition(self, device, trigger, user_role):
        current_state = device.state

        # Tìm transition phù hợp từ cached data
        match = self._find_transition(current_state, trigger)

        if not match:
            raise InvalidTransitionError(current_state, trigger)

        # Check role authorization
        if match.required_role and not self._has_role(user_role, match.required_role):
            raise UnauthorizedError(trigger, match.required_role)

        # Internal transition → không đổi state
        if match.is_internal:
            return current_state

        return self.states[match.dest_state_id].name

    def _find_transition(self, current_state, trigger):
        # Exact match first
        for t in self.transitions:
            if t.trigger == trigger and t.source_state_name == current_state:
                return t

        # Wildcard match (source_state_id = NULL)
        for t in self.transitions:
            if t.trigger == trigger and t.source_state_id is None:
                # Wildcard không áp dụng cho terminal state
                if not self.states_by_name[current_state].is_terminal:
                    return t

        return None
```

### Lợi ích DB-driven (không hardcode)

| Lợi ích | Mô tả |
|---------|-------|
| **Configurable** | Thêm/sửa transitions bằng INSERT/UPDATE, không cần deploy lại code |
| **Auditable** | Transitions table là single source of truth, dễ query và verify |
| **Testable** | Seed data trong migration; test FSM bằng cách query transition table |
| **Admin-manageable** | Tương lai có thể expose qua admin UI để quản lý policy/transitions |
| **Cache-friendly** | Load 1 lần khi Lambda cold-start (~10 rows), cache in-memory cho warm invocations |

---

## 3.19 Mapping FSM → Command Pipeline

| FSM Trigger | Command Pipeline Flow |
|-------------|----------------------|
| `lock` | AppSync mutation → action-resolver → SNS → SQS → action-trigger (INSERT action_execution) → SNS → SQS → ios-process-action (APNS DeviceLock) → device callback → checkin-ecs (UPDATE state=locked) |
| `unlock` | Same pipeline → APNS ClearPasscode → callback → state=active |
| `send_message` | Same pipeline → APNS push notification → callback → state unchanged |
| `lock_message` | Same pipeline → APNS DeviceLock with Message → callback → state unchanged |
| `release` | AppSync mutation → action-resolver → SNS → SQS → action-trigger → direct DB update (no APNS needed for unenroll) |
