# Thiết Kế Kiến Trúc Tổng Thể Fluxion MDM

> **Issue:** [#21 — Thiết kế kiến trúc tổng thể (Component Diagram)](https://github.com/congsinhv/fluxion/issues/21)
> **Tuần:** 4 | **14/04 – 20/04/2026**

---

## 3.7 Component Diagram

### 3.7.1 Tổng Quan Kiến Trúc

Fluxion được thiết kế theo kiến trúc **100% serverless, event-driven** trên AWS, chia thành **3 lớp chính**: UI, BE (Backend), OEM (Original Equipment Manufacturer — 3rd party integration).

```mermaid
graph TB
    subgraph "UI Layer"
        FE[React + Tailwind Dashboard]
        CHAT[Chat UI Component]
    end

    subgraph "BE Layer"
        APPSYNC[AWS AppSync<br/>Unified GraphQL API]
        COGNITO[AWS Cognito<br/>Authentication]

        DR[device-resolver λ]
        UR[user-resolver λ]
        PR[platform-resolver λ]
        AR[action-resolver λ]
        AT[action-trigger λ]
        CK[checkin-handler λ]
        CH[chat-handler λ]
    end

    subgraph "Event Layer"
        SNS_CMD[command-sns<br/>SNS Topic]
        SNS_CHECKIN[checkin-sns<br/>SNS Topic]
        SQS_AT[action-trigger-sqs]
        SQS_OEM[apple-process-action-sqs]
        SQS_CK[checkin-handler-sqs]
        DLQ[Dead Letter Queue]
    end

    subgraph "OEM Layer"
        APIGW[API Gateway<br/>fluxion.oem-service.com/api/v1/apple]
        OEM_L[apple-process-action λ]
        CACHE[(Redis / DynamoDB<br/>Command Cache)]
    end

    subgraph "Data Layer"
        RDS[(RDS PostgreSQL)]
        S3[(S3 Bucket)]
    end

    subgraph "External"
        APNS[Apple APNS]
        LLM[LLM API<br/>GPT-4o mini]
        DEVICE[iOS Devices]
    end

    FE & CHAT -->|GraphQL| APPSYNC
    FE -->|Auth| COGNITO
    COGNITO -->|JWT| APPSYNC

    APPSYNC --> DR & UR & PR & AR & CH

    AR -->|enqueue| SQS_AT
    SQS_AT --> AT
    AT -->|publish| SNS_CMD
    SNS_CMD --> SQS_OEM
    SQS_OEM --> OEM_L

    OEM_L -->|cache command| CACHE
    OEM_L -->|POST /apns| APIGW
    APIGW -->|proxy| APNS
    APNS -->|wake| DEVICE

    DEVICE -->|PUT /mdm| APIGW
    APIGW -->|invoke| OEM_L
    OEM_L -->|read command| CACHE
    OEM_L -->|publish result| SNS_CHECKIN
    SNS_CHECKIN --> SQS_CK
    SQS_CK --> CK

    DR & UR & PR & AR & AT & CK --> RDS
    CH -->|query/mutate| RDS
    CH -->|API call| LLM

    CK -->|state change| APPSYNC
    APPSYNC -->|subscription push| FE

    SQS_AT & SQS_APNS -->|3 failures| DLQ
```

### 3.7.2 3-Layer Architecture

| Layer | Responsibility | DB Access | 3rd Party Access |
|-------|---------------|-----------|-----------------|
| **UI** | User interface | ❌ | ❌ |
| **BE** | Business logic, DB CRUD | ✅ RDS | ❌ (trừ LLM cho chatbot) |
| **OEM** | Apple MDM protocol | ❌ | ✅ APNS, MDM devices |

**Nguyên tắc:** BE chỉ biết DB. OEM chỉ biết 3rd party. Giao tiếp giữa BE ↔ OEM qua SNS/SQS events.

### 3.7.3 Mô Tả Các Component

#### UI Layer
| Component | Công nghệ | Vai trò |
|-----------|----------|---------|
| Dashboard | React 19 + Tailwind CSS | Giao diện quản lý: device list, detail, command status, stats |
| Chat UI | React component | Giao diện chatbot NLP tích hợp trong dashboard |

#### BE Layer — Lambda Resolvers (AppSync)
| Lambda | Vai trò |
|--------|---------|
| `device-resolver` | CRUD devices, query by state/ID |
| `user-resolver` | CRUD users, role management |
| `platform-resolver` | Platform-level queries (stats, aggregates) |
| `action-resolver` | Validate action + enqueue to SQS |
| `chat-handler` | Process chat → LLM → tool calls → response |

#### BE Layer — Lambda Workers
| Lambda | Trigger | Vai trò |
|--------|---------|---------|
| `action-trigger` | SQS | INSERT action_executions (ACTION_PENDING), UPDATE devices.assigned_action_id, publish command to SNS |
| `checkin-handler` | SQS (from OEM) | Process device events → update DB (tokens, device info, action results) |

#### OEM Layer
| Component | Type | Vai trò |
|-----------|------|---------|
| API Gateway | HTTP API | `fluxion.oem-service.com/api/v1/apple` — tất cả HTTPS traffic |
| `apple-process-action` | Lambda (SQS + API GW) | 1 Lambda, 2 triggers: cache + APNS (SQS) và MDM protocol (API GW) |
| Command Cache | Redis hoặc DynamoDB | Temporary command storage — OEM không query RDS |

**API Gateway routes:**

| Route | Direction | Target |
|-------|-----------|--------|
| `PUT /mdm` | Inbound (device → Fluxion) | → invoke `apple-process-action` λ |
| `POST /apns/{token}` | Outbound (Fluxion → Apple) | → HTTP proxy → `api.push.apple.com` |

**Lambda không gọi HTTPS trực tiếp** — mọi HTTP traffic đi qua API Gateway → no NAT Gateway needed.

#### Event Layer
| Component | Vai trò |
|-----------|---------|
| `command-sns` | Fan-out commands từ BE → OEM |
| `checkin-sns` | Fan-out device events từ OEM → BE |
| `action-trigger-sqs` | Buffer cho action-trigger Lambda |
| `apple-process-action-sqs` | Buffer cho apple-process-action Lambda |
| `checkin-handler-sqs` | Buffer cho checkin-handler Lambda |
| DLQ | Capture messages thất bại sau 3 retries |

#### Data Layer
| Store | Dịch vụ | Dữ liệu |
|-------|--------|---------|
| PostgreSQL | RDS db.t3.micro | devices, device_informations, device_tokens, users, action_executions, milestones, chat |
| S3 | S3 Standard | Terraform state, static assets |

---

## 3.8 Deployment Diagram (AWS Infrastructure)

```mermaid
graph TB
    subgraph "AWS Region"
        subgraph "Public"
            CF[CloudFront CDN]
            APPSYNC_SVC[AppSync Service]
            COGNITO_SVC[Cognito User Pool]
            APIGW_SVC[API Gateway — mTLS<br/>MDM endpoint]
        end

        subgraph "Private Subnet"
            LAMBDA_BE[BE Lambdas<br/>resolvers + workers]
            LAMBDA_OEM[OEM Lambda<br/>apple-process-action]
            RDS_PRI[(RDS Primary<br/>db.t3.micro)]
        end

        subgraph "Messaging"
            SNS_SVC[SNS Topics]
            SQS_SVC[SQS Queues + DLQ]
        end

        subgraph "Cache"
            CACHE_SVC[ElastiCache Redis<br/>or DynamoDB]
        end

        CF --> S3_STATIC[S3 Static<br/>React Build]
    end

    INTERNET((Internet)) --> CF
    INTERNET --> APPSYNC_SVC
    IOS((iOS Devices)) -->|mTLS| APIGW_SVC
    APIGW_SVC --> LAMBDA_OEM
    LAMBDA_OEM --> CACHE_SVC
    LAMBDA_OEM --> APNS_EXT((Apple APNS))
    LAMBDA_BE --> LLM_EXT((GPT-4o mini))
    LAMBDA_BE --> RDS_PRI
```

### 3.8.1 Network Architecture

| Zone | Components | Access |
|------|-----------|--------|
| **Public** | CloudFront, AppSync, Cognito, API Gateway (mTLS) | Internet-facing |
| **Private** | All Lambda functions, RDS | VPC internal; outbound NAT Gateway |
| **Messaging** | SNS, SQS | AWS managed; VPC endpoint |
| **Cache** | ElastiCache Redis / DynamoDB | VPC internal (Redis) or AWS managed (DynamoDB) |

### 3.8.2 Terraform Modules

| Module | Resources |
|--------|----------|
| `network` | VPC, subnets, NAT, security groups |
| `database` | RDS PostgreSQL, subnet group |
| `auth` | Cognito User Pool, App Client |
| `api` | AppSync API, all BE resolvers |
| `compute-be` | BE Lambda functions, IAM roles |
| `compute-oem` | `apple-process-action` Lambda, IAM roles |
| `messaging` | SNS topics, SQS queues, DLQ |
| `mdm-endpoint` | API Gateway HTTP API, mTLS config, custom domain |
| `cache` | ElastiCache Redis cluster / DynamoDB table |

---

## 3.9 Luồng Dữ Liệu Chính

### 3.9.1 Command Flow (Lock Device)

```
Admin → Dashboard → AppSync mutation executeAction(deviceId, actionId)
  → action-resolver λ [validate: busy? valid transition?]
    → SQS (action-trigger-sqs)
      → action-trigger λ [INSERT action_executions: ACTION_PENDING, UPDATE devices]
        → SNS (command-sns) [command payload + device tokens]
          → SQS (apple-process-action-sqs)
            → apple-process-action λ [cache command → Redis]
              → API Gateway POST /apns/{token} → proxy → APNS [silent push]
                → iOS Device [wake up]
                  → API Gateway PUT /mdm → apple-process-action λ [read cache → respond]
                    → Device executes DeviceLock
                      → API Gateway PUT /mdm → apple-process-action λ [receive result]
                        → SNS (checkin-sns) [ACTION_COMPLETED]
                          → SQS → checkin-handler λ
                            → UPDATE action_executions: ACTION_COMPLETED
                            → UPDATE devices: current_policy_id → Locked
                            → INSERT milestones
                            → AppSync subscription → Dashboard real-time update
```

### 3.9.2 Checkin Events

| Event | Source | checkin-handler Action |
|-------|--------|----------------------|
| `DEVICE_TOKEN_UPDATE` | Device TokenUpdate check-in | UPSERT `device_tokens` (push_token, push_magic, unlock_token) |
| `DEVICE_RELEASED` | Device CheckOut (MDM profile removed) | UPDATE `devices` → Released policy |
| `ACTION_COMPLETED` | Device Status=Acknowledged | UPDATE `action_executions` + `devices.current_policy_id` + INSERT `milestones` |
| `ACTION_FAILED` | Device Status=Error | UPDATE `action_executions` → FAILED, clear `assigned_action_id` |

### 3.9.3 Chat Flow

```
Admin → Chat UI → AppSync mutation sendChatMessage(input)
  → chat-handler λ
    → validate JWT → load 10 recent messages from RDS
      → build [system_prompt + history + user_msg]
        → call GPT-4o mini API (with tools)
          → LLM returns tool_call → Lambda executes tool
            → return response to user via AppSync
```

### 3.9.4 Real-time Subscription Flow

```
Dashboard (React) → AppSync WebSocket → subscribe onDeviceStateChange
  ...
  checkin-handler receives ACTION_COMPLETED event → updates RDS
    → triggers AppSync mutation
      → AppSync pushes to all active subscriptions
        → Dashboard re-renders device card with new state
```
