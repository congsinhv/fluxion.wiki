# Finite State Machine và Harel Statechart trong Device Lifecycle

> **Issue:** [#15 — Nghiên cứu Finite State Machine (Harel Statechart)](https://github.com/congsinhv/fluxion/issues/15)
> **Tuần:** 3 | **07/04 – 13/04/2026**

---

## 2.17 Finite State Machine (FSM)

### 2.17.1 Định Nghĩa

Finite State Machine (FSM) — hay còn gọi là *Finite Automaton* — là mô hình tính toán toán học mô tả hành vi của một hệ thống thông qua một tập hữu hạn các **trạng thái** (*states*), **chuyển đổi** (*transitions*), và **sự kiện kích hoạt** (*triggers/events*).

Một FSM được định nghĩa hình thức bởi bộ 5 thành phần (*quintuple*) [1]:

```
M = (Q, Σ, δ, q₀, F)
```

Trong đó:
- **Q** — tập hữu hạn các trạng thái
- **Σ** — tập bảng chữ cái đầu vào (input alphabet / triggers)
- **δ: Q × Σ → Q** — hàm chuyển đổi trạng thái
- **q₀ ∈ Q** — trạng thái khởi đầu
- **F ⊆ Q** — tập các trạng thái kết thúc (terminal states)

Trong kỹ thuật phần mềm, FSM được sử dụng rộng rãi để mô hình hoá lifecycle của các thực thể có trạng thái rõ ràng — giao thức mạng, quy trình nghiệp vụ, và vòng đời thiết bị trong hệ thống MDM.

**Hai loại FSM chính:**
- **Mealy Machine:** Output phụ thuộc vào cả trạng thái hiện tại *và* input
- **Moore Machine:** Output chỉ phụ thuộc vào trạng thái hiện tại

Fluxion DeviceFSM là **Moore Machine** — trạng thái của thiết bị xác định các hành động có thể thực hiện, không phụ thuộc vào input cụ thể tại thời điểm truy vấn.

### 2.17.2 Ưu Điểm FSM Cho Device Lifecycle

| Thuộc tính | Mô tả | Lợi ích trong Fluxion |
|-----------|-------|----------------------|
| **Deterministic** | Mỗi (state, trigger) → duy nhất một state tiếp theo | Không có trạng thái mơ hồ — device không thể ở "active" và "locked" cùng lúc |
| **Auditable** | Mọi transition đều có thể log lại | Audit trail đầy đủ lịch sử thay đổi trạng thái thiết bị |
| **Visualizable** | State diagram dễ đọc, dễ communicate | Stakeholder không kỹ thuật hiểu được lifecycle |
| **Testable** | Có thể test từng transition độc lập | Unit test cho từng trigger rõ ràng |
| **Guard conditions** | Chỉ cho phép transition khi điều kiện thoả mãn | Tránh `lock` thiết bị chưa `enrolled` |

*Bảng 2.12: Ưu điểm FSM cho device lifecycle management*

---

## 2.18 Harel Statechart

### 2.18.1 Giới Thiệu

David Harel công bố *Statecharts: A Visual Formalism for Complex Systems* năm 1987 trên tạp chí *Science of Computer Programming* [5]. Statechart là mở rộng của FSM truyền thống với ba đặc điểm chính:

**1. Hierarchical States (Trạng thái phân cấp)**
Statechart cho phép **states lồng nhau** (*nested states*) — một state "cha" có thể chứa nhiều states "con". Khi ở trong bất kỳ state con nào, thiết bị cũng được coi là đang ở state cha. Điều này giảm đáng kể số lượng transitions cần định nghĩa.

**2. Parallel States (Trạng thái song song)**
Thiết bị có thể ở nhiều "region" song song cùng lúc — ví dụ: region `connectivity` (online/offline) song song với region `management_state` (enrolled/locked).

**3. Guard Conditions (Điều kiện bảo vệ)**
Transitions chỉ xảy ra khi một biểu thức boolean (guard) là `true`. Ví dụ: transition `enroll_complete` chỉ valid khi `device.certificate_valid == true`.

### 2.18.2 So Sánh FSM và Harel Statechart

| Đặc điểm | FSM truyền thống | Harel Statechart |
|-----------|-----------------|-----------------|
| **States** | Phẳng (flat) | Phân cấp (hierarchical) |
| **Parallel regions** | Không | Có |
| **Guard conditions** | Không (hoặc manual) | Tích hợp sẵn |
| **Lịch sử (History)** | Không | Deep/Shallow history states |
| **Complexity** | Tăng theo bình phương số states | Tăng tuyến tính nhờ hierarchy |
| **Phù hợp cho** | Systems đơn giản, ít states | Systems phức tạp, nhiều states lồng nhau |

*Bảng 2.13: So sánh FSM và Harel Statechart*

### 2.18.3 Áp Dụng Trong Fluxion

DeviceFSM của Fluxion sử dụng FSM phẳng (*flat FSM*) với guard conditions — đủ để mô hình hoá 6 trạng thái thiết bị mà không cần độ phức tạp của full Statechart. Quyết định này tuân theo nguyên tắc KISS: Statechart mang lợi ích rõ ràng khi số lượng states và transitions tăng lên đáng kể.

> **Quyết định triển khai:** Fluxion implement FSM theo hướng **DB-driven** — states và transitions được lưu trong database (bảng `state`, `policy`, `action`) thay vì hardcode trong code. Xem chi tiết schema tại mục 2.20.2.

---

## 2.19 DeviceFSM Trong Fluxion

### 2.19.1 Định Nghĩa States

| State | Mô tả | Các lệnh được phép |
|-------|-------|-------------------|
| **idle** | Thiết bị được tạo trong hệ thống, chưa đăng ký | `register_complete` |
| **registered** | Đã đăng ký MDM, chưa hoàn tất enrollment | `enroll_start`, `enroll_complete`, `release` |
| **enrolled** | Đang trong quá trình enrollment | `enroll_complete`, `release` |
| **active** | Đã enrolled đầy đủ, đang hoạt động bình thường | `lock`, `notify`, `release` |
| **locked** | Bị khóa bởi admin (mất/trộm/vi phạm chính sách) | `unlock`, `release` |
| **released** | Đã loại khỏi quản lý MDM | *(terminal — không có transition ra)* |

*Bảng 2.14: DeviceFSM states trong Fluxion*

### 2.19.2 Định Nghĩa Transitions

```python
DEVICE_STATES = [
    "idle",
    "registered",
    "enrolled",
    "active",
    "locked",
    "released",
]

DEVICE_TRANSITIONS = [
    # Đăng ký hoàn tất
    {
        "trigger": "register_complete",
        "source":  "idle",
        "dest":    "registered",
    },
    # Bắt đầu enrollment (MDM profile push)
    {
        "trigger": "enroll_start",
        "source":  "registered",
        "dest":    "enrolled",
    },
    # Enrollment hoàn tất — device sẵn sàng quản lý
    # Source nhiều state: hỗ trợ fast-path enrollment (bỏ qua intermediate states)
    {
        "trigger": "enroll_complete",
        "source":  ["idle", "registered", "enrolled"],
        "dest":    "active",
    },
    # Khóa thiết bị (mất/trộm/vi phạm)
    {
        "trigger": "lock",
        "source":  "active",
        "dest":    "locked",
    },
    # Mở khóa thiết bị
    {
        "trigger": "unlock",
        "source":  "locked",
        "dest":    "active",
    },
    # Release: loại khỏi MDM từ BẤT KỲ state nào
    {
        "trigger": "release",
        "source":  "*",   # wildcard — áp dụng cho tất cả states
        "dest":    "released",
    },
]
```

**Lưu ý thiết kế:**
- `enroll_complete` có nhiều source states → hỗ trợ *fast-path enrollment* (Apple DEP có thể skip bước `registered` → `enrolled` và đến thẳng `active`)
- `release` dùng wildcard `"*"` → admin có thể thu hồi thiết bị từ bất kỳ state nào (mất thiết bị khi đang `locked`, hết hợp đồng khi đang `active`, v.v.)
- `notify` không thay đổi state → *internal transition* (gửi thông báo mà không chuyển state)

### 2.19.3 State Diagram

```mermaid
stateDiagram-v2
    [*] --> idle: device created

    idle --> registered: register_complete
    idle --> active: enroll_complete\n(fast-path DEP)

    registered --> enrolled: enroll_start
    registered --> active: enroll_complete\n(fast-path)

    enrolled --> active: enroll_complete

    active --> locked: lock\n[admin action]
    active --> released: release

    locked --> active: unlock
    locked --> released: release

    enrolled --> released: release
    registered --> released: release
    idle --> released: release

    released --> [*]

    note right of active
        Lệnh được phép:
        lock, notify, release
    end note

    note right of locked
        Lệnh được phép:
        unlock, release
    end note

    note right of released
        Terminal state
        Không có transition ra
    end note
```

*Hình 2.5: DeviceFSM state diagram trong Fluxion*

### 2.19.4 Guard Conditions

Guard conditions đảm bảo transitions chỉ xảy ra khi điều kiện thoả mãn:

| Transition | Guard | Mô tả |
|-----------|-------|-------|
| `enroll_complete` | `device.mdm_certificate_valid == true` | Certificate hợp lệ trước khi active |
| `lock` | `device.state == 'active'` | Chỉ lock thiết bị đang active |
| `unlock` | `admin.has_permission('unlock_device')` | Chỉ admin có quyền mới unlock được |
| `release` | `device.pending_actions == 0` | Không có lệnh đang chờ trước khi release |
| `notify` | `device.state == 'active'` | **Internal transition** — chỉ cho phép khi device đang `active`; không thay đổi state, không được phép khi `locked` |

---

## 2.20 So Sánh Cách Triển Khai FSM

### 2.20.1 Custom Implementation vs Library

| | Custom FSM | Library (transitions) |
|--|------------|----------------------|
| **Kiểm soát** | Toàn quyền | Phụ thuộc API của lib |
| **Boilerplate** | Nhiều (if/else chains) | Ít (declarative config) |
| **Guard conditions** | Tự implement | Built-in |
| **Callbacks** | Tự implement | Built-in (on_enter, on_exit) |
| **Logging/audit** | Tự implement | Có thể hook vào transitions |
| **Visualize** | Không | Có (graphviz export) |
| **Phù hợp cho** | FSM đơn giản ≤3 states | FSM phức tạp ≥5 states |

*Bảng 2.15: Custom FSM vs transitions library*

### 2.20.2 Python transitions Library *(Tham Khảo)*

> ⚠️ **Fluxion không sử dụng thư viện này.** Mục này giữ lại như tham khảo học thuật. Implementation thực tế dùng **DB-driven FSM** — xem schema bên dưới.

[`transitions`](https://github.com/pytransitions/transitions) là thư viện FSM Python phổ biến, hỗ trợ:
- Declarative state/transition definition
- Callbacks: `on_enter_<state>`, `on_exit_<state>`, `before_<trigger>`, `after_<trigger>`
- Guard conditions via `conditions` parameter
- Hierarchical states (HierarchicalMachine)

**Ưu điểm:** Nhanh, ít boilerplate, visualize được.
**Nhược điểm:** States hardcoded trong code — không linh hoạt khi cần quản lý qua UI hoặc đa tenant.

### 2.20.3 DB-driven FSM (Fluxion Implementation)

Fluxion lưu trữ toàn bộ FSM definition trong database — states và transitions là dữ liệu, không phải code:

| Bảng | Vai trò |
|------|---------|
| `state` | Định nghĩa các trạng thái (`id smallint`, `name`, `color`) |
| `policy` | Quy tắc chuyển đổi (`id smallint`, `name`, `service_type_id`, `state_id`) |
| `action` | Hành động kích hoạt transition (`id uuid`, `name`, `from_state_id`, `apply_policy_id`, `configuration jsonb`, `ext_fields jsonb`) |
| `milestone` | Lịch sử thực thi (`id uuid`, `device_id`, `assigned_action_id`, `policy_id`, `ext_fields`) |

**Lợi ích so với transitions library:**
- States/transitions có thể thay đổi mà không cần redeploy code
- Hỗ trợ audit trail tự nhiên qua bảng `milestone`
- `action.configuration` (JSONB) cho phép tham số hoá từng hành động

---

## 2.21 Tích Hợp DeviceFSM với action_executions

DeviceFSM (device lifecycle) và action_executions FSM (command execution — mục 2.11) là **hai FSM độc lập** nhưng liên kết:

```
Admin gửi lệnh "lock"
    → action_executions FSM: ACTION_PENDING → ACTION_SENT → ACTION_COMPLETED
    → (khi ACTION_COMPLETED) → DeviceFSM: active → locked
```

`checkin-ecs` sau khi nhận device callback:
1. UPDATE `action_executions` SET state = `ACTION_COMPLETED`
2. Trigger DeviceFSM transition tương ứng (ví dụ: `device.lock()`)
3. UPDATE `devices` SET state = new DeviceFSM state

---

## 2.22 Tổng Hợp: Ánh Xạ Lý Thuyết — Thực Tiễn

| Khái niệm lý thuyết | Nguồn | Biểu hiện trong Fluxion |
|---------------------|-------|------------------------|
| FSM quintuple (Q, Σ, δ, q₀, F) | [1] | DeviceFSM: 6 states, 7 triggers, δ=DEVICE_TRANSITIONS |
| Moore Machine | [1] | Device state xác định actions được phép, độc lập với input |
| Guard conditions | Harel [5] | Validate certificate, permission, pending actions |
| Wildcard source (`*`) | [5] | `release` từ bất kỳ state nào |
| Fast-path enrollment | — | `enroll_complete` có nhiều source states (DEP support) |
| Terminal state | [1] | `released` — không có transition ra |
| Two FSMs linked | — | action_executions FSM → trigger DeviceFSM transition |

*Bảng 2.16: Ánh xạ lý thuyết FSM — thực tiễn Fluxion*

---

## Tài Liệu Tham Khảo

**[1]** Hopcroft, J. E., Motwani, R., & Ullman, J. D. (2006). *Introduction to Automata Theory, Languages, and Computation*, 3rd ed. Pearson.
[https://www.pearson.com/en-us/subject-catalog/p/introduction-to-automata-theory-languages-and-computation/P200000003596](https://www.pearson.com/en-us/subject-catalog/p/introduction-to-automata-theory-languages-and-computation/P200000003596)

**[5]** Harel, D. (1987). *Statecharts: A Visual Formalism for Complex Systems*. Science of Computer Programming, 8(3), 231–274. Elsevier.
[https://www.sciencedirect.com/science/article/pii/0167642387900359](https://www.sciencedirect.com/science/article/pii/0167642387900359)

**[6]** pytransitions. (2024). *transitions — A lightweight, object-oriented state machine library for Python*.
[https://github.com/pytransitions/transitions](https://github.com/pytransitions/transitions)

**[7]** Miro Samek. (2008). *Practical UML Statecharts in C/C++: Event-Driven Programming for Embedded Systems*, 2nd ed. Newnes.
[https://www.state-machine.com/qm/sm_intro.html](https://www.state-machine.com/qm/sm_intro.html)

---

*Các câu hỏi đã được giải đáp:*

1. **Notify transition** ✅ — `notify` là **internal transition**: gửi push notification đến device mà không thay đổi state. Chỉ cho phép khi `device.state == 'active'`. Đã thêm vào guard conditions (mục 2.19.4).

2. **Concurrent states** ✅ — Khi device `locked`, admin **không được phép** push `notify`. Guard condition `device.state == 'active'` loại bỏ hoàn toàn trường hợp này — thiết bị bị lock là thiết bị mất/trộm/vi phạm, không cần gửi notification.

3. **History states** ✅ — `released` là **terminal state** không thể quay lại. Nếu muốn re-enroll, phải **xóa device khỏi hệ thống Fluxion** rồi tạo lại device mới (new `device_id`). Không cần track history state — `released` đồng nghĩa với "thiết bị không còn trong quản lý MDM".
