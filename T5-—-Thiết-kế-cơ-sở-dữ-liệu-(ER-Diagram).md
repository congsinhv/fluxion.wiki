# Thiết Kế Cơ Sở Dữ Liệu (ER Diagram)

> **Issue:** [#26 — Thiết kế cơ sở dữ liệu (ER Diagram)](https://github.com/congsinhv/fluxion/issues/26)
> **Tuần:** 5 | **21/04 – 27/04/2026**

---

## 3.22 ER Diagram

```mermaid
erDiagram
    services ||--o{ policies : "service_type_id"
    services ||--o{ actions : "service_type_id"
    states ||--o{ policies : "state_id"
    states ||--o{ actions : "from_state_id"
    policies ||--o{ actions : "apply_policy_id"
    policies ||--o{ devices : "current_policy_id"
    policies ||--o{ milestones : "policy_id"

    devices ||--o{ action_executions : "device_id"
    devices ||--o{ milestones : "device_id"
    devices ||--o{ device_profiles : "device_id"
    actions ||--o{ devices : "assigned_action_id"
    actions ||--o{ milestones : "assigned_action_id"
    actions ||--o{ action_executions : "action_id"

    profiles ||--o{ device_profiles : "profile_id"

    users ||--o{ chat_sessions : "user_id"
    chat_sessions ||--o{ chat_messages : "session_id"

    services {
        smallint id PK
        varchar name UK
        bool is_enabled
    }

    states {
        smallint id PK
        varchar name UK
    }

    policies {
        smallint id PK
        varchar name
        smallint service_type_id FK
        smallint state_id FK
        varchar color
    }

    actions {
        uuid id PK
        varchar name
        smallint action_type_id
        smallint from_state_id FK
        smallint service_type_id FK
        smallint apply_policy_id FK
        jsonb configuration
        jsonb ext_fields
    }

    devices {
        uuid id PK
        varchar serial_number UK
        varchar udid UK
        varchar name
        varchar model
        varchar os_version
        smallint state_id FK
        smallint current_policy_id FK
        uuid assigned_action_id FK
        varchar apns_token
        timestamptz last_checkin_at
        timestamptz created_at
        timestamptz updated_at
        jsonb ext_fields
    }

    action_executions {
        uuid id PK
        uuid device_id FK
        uuid action_id FK
        varchar status
        timestamptz created_at
        timestamptz updated_at
        jsonb ext_fields
    }

    milestones {
        uuid id PK
        uuid device_id FK
        uuid assigned_action_id FK
        smallint policy_id FK
        timestamptz created_at
        jsonb ext_fields
    }

    profiles {
        uuid id PK
        varchar name
        varchar profile_type
        jsonb payload
        timestamptz created_at
        timestamptz updated_at
    }

    device_profiles {
        uuid device_id FK
        uuid profile_id FK
        timestamptz assigned_at
    }

    users {
        uuid id PK
        varchar email UK
        varchar name
        varchar role
        varchar cognito_sub UK
        bool is_active
        timestamptz created_at
        timestamptz updated_at
    }

    chat_sessions {
        uuid id PK
        uuid user_id FK
        timestamptz created_at
        timestamptz updated_at
    }

    chat_messages {
        uuid id PK
        uuid session_id FK
        varchar role
        text content
        jsonb tool_calls
        jsonb tool_result
        timestamptz created_at
    }
```

---

## 3.23 Table Definitions

### 3.23.1 FSM Tables (state/policy/action)

Đã định nghĩa chi tiết trong [T5 — DeviceFSM](https://github.com/congsinhv/fluxion/wiki/T5-—-Thiết-kế-DeviceFSM) mục 3.18. Tóm tắt:

| Table | Rows | Mô tả |
|-------|------|-------|
| `services` | ~3 | Service types: Inventory, Supply Chain, Postpaid |
| `states` | 6 | FSM states: Idle → Registered → Enrolled → Active ⇄ Locked → Released |
| `policies` | ~6 | Mỗi policy gắn với 1 state + 1 service |
| `actions` | ~12 | Transitions implicit: `from_state_id` → `apply_policy_id` |
| `milestones` | Growing | Device history — mỗi state change tạo 1 record |

### 3.23.2 devices

```sql
CREATE TABLE devices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    serial_number   VARCHAR(50) UNIQUE NOT NULL,
    udid            VARCHAR(50) UNIQUE NOT NULL,
    name            VARCHAR(200),
    model           VARCHAR(100),                   -- iPhone 15 Pro, iPad Air M2, etc.
    os_version      VARCHAR(20),                    -- 17.4.1, 18.0, etc.
    state_id        SMALLINT NOT NULL REFERENCES states(id) DEFAULT 1,
    current_policy_id SMALLINT REFERENCES policies(id),
    assigned_action_id UUID REFERENCES actions(id), -- NULL = not busy, NOT NULL = action in progress
    apns_token      VARCHAR(200),                   -- Device push token for APNS
    last_checkin_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ext_fields      JSONB                           -- { "enrolled_via": "DEP", "managed_by": "...", ... }
);
```

**Key fields:**
- `state_id`: current FSM state (redundant with `current_policy_id → policy.state_id`, dùng để query nhanh)
- `current_policy_id`: policy hiện tại — IS the device state
- `assigned_action_id`: action đang thực thi. `NOT NULL` = device busy, reject new actions

### 3.23.3 action_executions

```sql
CREATE TABLE action_executions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id       UUID NOT NULL REFERENCES devices(id),
    action_id       UUID NOT NULL REFERENCES actions(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'ACTION_PENDING',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ext_fields      JSONB       -- { "failed_reason": "device_timeout", "apns_message_id": "...", "retry_count": 0 }
);
-- status values: ACTION_PENDING, ACTION_SENT, ACTION_COMPLETED, ACTION_FAILED
```

### 3.23.4 profiles & device_profiles

```sql
CREATE TABLE profiles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(200) NOT NULL,
    profile_type    VARCHAR(50) NOT NULL,            -- wifi, vpn, restriction, passcode, etc.
    payload         JSONB NOT NULL,                  -- MDM profile payload
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE device_profiles (
    device_id       UUID NOT NULL REFERENCES devices(id) ON DELETE CASCADE,
    profile_id      UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (device_id, profile_id)
);
```

### 3.23.5 users

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) UNIQUE NOT NULL,
    name            VARCHAR(200) NOT NULL,
    role            VARCHAR(20) NOT NULL DEFAULT 'operator',  -- admin, operator
    cognito_sub     VARCHAR(100) UNIQUE NOT NULL,             -- Cognito user sub (external ID)
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

> **Lưu ý:** Authentication/authorization xử lý bởi AWS Cognito + JWT. Table `users` chỉ lưu profile và role mapping — không lưu password.

### 3.23.6 chat_sessions & chat_messages

```sql
CREATE TABLE chat_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE chat_messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL REFERENCES chat_sessions(id) ON DELETE CASCADE,
    role            VARCHAR(20) NOT NULL,            -- user, assistant, tool
    content         TEXT,                            -- message text (NULL nếu tool_calls only)
    tool_calls      JSONB,                           -- LLM tool call request: [{id, name, arguments}]
    tool_result     JSONB,                           -- tool execution result
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Chat context window:** Chatbot load 10 messages gần nhất từ session khi xử lý request mới (FR4.5).

---

## 3.24 Indexes

```sql
-- devices: query by state, policy, serial
CREATE INDEX idx_devices_state_id ON devices(state_id);
CREATE INDEX idx_devices_current_policy_id ON devices(current_policy_id);
CREATE INDEX idx_devices_assigned_action_id ON devices(assigned_action_id) WHERE assigned_action_id IS NOT NULL;

-- action_executions: query by device, active executions
CREATE INDEX idx_ae_device_id ON action_executions(device_id);
CREATE INDEX idx_ae_action_id ON action_executions(action_id);
CREATE INDEX idx_ae_active ON action_executions(status) WHERE status NOT IN ('ACTION_COMPLETED', 'ACTION_FAILED');

-- milestones: device history timeline
CREATE INDEX idx_milestones_device_id ON milestones(device_id);
CREATE INDEX idx_milestones_created_at ON milestones(created_at);

-- device_profiles: lookup by device
CREATE INDEX idx_dp_device_id ON device_profiles(device_id);

-- chat: session lookup, message timeline
CREATE INDEX idx_chat_sessions_user_id ON chat_sessions(user_id);
CREATE INDEX idx_chat_messages_session_id ON chat_messages(session_id);
CREATE INDEX idx_chat_messages_created_at ON chat_messages(session_id, created_at);
```

**Index strategy:**
- Partial index cho `assigned_action_id` (`WHERE NOT NULL`) — chỉ index devices đang busy
- Partial index cho `action_executions.status` (`WHERE NOT IN terminal`) — chỉ index active executions
- Composite index cho `chat_messages(session_id, created_at)` — hỗ trợ query 10 messages gần nhất

---

## 3.25 Table Summary

| Table | Type | Est. Rows | Growth |
|-------|------|-----------|--------|
| `services` | Config | ~3 | Static |
| `states` | Config | 6 | Static |
| `policies` | Config | ~6 | Static |
| `actions` | Config | ~12 | Rare |
| `devices` | Core | 100–10K | Slow |
| `action_executions` | Transactional | 10K–100K | Medium |
| `milestones` | History | 10K–100K | Medium |
| `profiles` | Config | ~20 | Rare |
| `device_profiles` | Junction | ~devices×3 | Slow |
| `users` | Core | ~50 | Rare |
| `chat_sessions` | Transactional | ~500 | Slow |
| `chat_messages` | Transactional | ~5K | Medium |

> **Scale note:** Fluxion là ĐATN (graduation thesis project), estimated scale ~100–1000 devices. Schema thiết kế đủ cho production nhỏ, không over-engineer cho enterprise scale.
