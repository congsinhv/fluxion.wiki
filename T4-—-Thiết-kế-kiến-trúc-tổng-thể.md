# Thiết Kế Kiến Trúc Tổng Thể Fluxion MDM

> **Issue:** [#21 — Thiết kế kiến trúc tổng thể (Component Diagram)](https://github.com/congsinhv/fluxion/issues/21)
> **Tuần:** 4 | **14/04 – 20/04/2026**

---

## 3.7 Component Diagram

### 3.7.1 Tổng Quan Kiến Trúc

Fluxion được thiết kế theo kiến trúc **event-driven serverless** trên AWS, gồm 5 lớp chính:

```mermaid
graph TB
    subgraph "Client Layer"
        FE[React + Tailwind Dashboard]
        CHAT[Chat UI Component]
    end

    subgraph "API Layer"
        APPSYNC[AWS AppSync<br/>GraphQL API]
        APIGW[API Gateway<br/>REST /api/v1/chat]
        COGNITO[AWS Cognito<br/>Authentication]
    end

    subgraph "Compute Layer — Lambda Resolvers"
        DR[device-resolver]
        UR[user-resolver]
        PR[platform-resolver]
        AR[action-resolver]
        CH[chat-handler]
    end

    subgraph "Event Layer"
        SNS[device-event-sns<br/>SNS Topic]
        SQS_AT[action-trigger-sqs]
        SQS_IOS[ios-process-action-sqs]
        DLQ[Dead Letter Queue]
    end

    subgraph "Action Layer — Lambda Workers"
        AT[action-trigger Lambda]
        IPA[ios-process-action Lambda]
    end

    subgraph "Long-Running Services"
        ECS[checkin-ecs<br/>ECS Fargate]
    end

    subgraph "Data Layer"
        RDS[(RDS PostgreSQL)]
        S3[(S3 Bucket)]
        REDIS[(ElastiCache Redis)]
    end

    subgraph "External"
        APNS[Apple Push<br/>Notification Service]
        LLM[LLM API<br/>GPT-4o mini]
        DEVICE[iOS Devices]
    end

    FE -->|GraphQL| APPSYNC
    CHAT -->|REST POST| APIGW
    FE -->|Auth| COGNITO
    COGNITO -->|JWT| APPSYNC
    COGNITO -->|JWT| APIGW

    APPSYNC --> DR & UR & PR & AR
    APIGW --> CH

    AR -->|publish| SNS
    SNS -->|fan-out| SQS_AT
    SQS_AT -->|trigger| AT
    AT -->|publish| SNS
    SNS -->|fan-out| SQS_IOS
    SQS_IOS -->|trigger| IPA
    SQS_IOS -->|3 failures| DLQ

    DR & UR & PR & AR & AT --> RDS
    IPA -->|push| APNS
    APNS -->|wake| DEVICE
    DEVICE -->|callback| ECS
    ECS --> RDS
    ECS -->|publish state change| APPSYNC

    CH -->|query/mutate| RDS
    CH -->|API call| LLM

    APPSYNC -->|subscription push| FE
```

### 3.7.2 Mô Tả Các Lớp

#### Client Layer
| Component | Công nghệ | Vai trò |
|-----------|----------|---------|
| Dashboard | React 19 + Tailwind CSS | Giao diện quản lý: device list, detail, command status, stats |
| Chat UI | React component | Giao diện chatbot NLP tích hợp trong dashboard |

#### API Layer
| Component | Dịch vụ AWS | Vai trò |
|-----------|-----------|---------|
| AppSync | AWS AppSync | GraphQL API: queries, mutations, **subscriptions** (real-time) |
| API Gateway | AWS API Gateway | REST endpoint cho chatbot (`POST /api/v1/chat`) |
| Cognito | AWS Cognito | Authentication (email/password), JWT token issuance, RBAC |

#### Compute Layer — Lambda Resolvers
| Lambda | Kết nối từ | Vai trò |
|--------|----------|---------|
| `device-resolver` | AppSync | CRUD devices, query by state/ID |
| `user-resolver` | AppSync | CRUD users, role management |
| `platform-resolver` | AppSync | Platform-level queries (stats, aggregates) |
| `action-resolver` | AppSync | Validate + dispatch commands → SNS |
| `chat-handler` | API Gateway | Process chat message → LLM → tool calls → response |

#### Event Layer
| Component | Dịch vụ | Vai trò |
|-----------|--------|---------|
| `device-event-sns` | SNS Topic | Fan-out events tới multiple SQS subscribers |
| `action-trigger-sqs` | SQS Queue | Buffer cho action-trigger Lambda |
| `ios-process-action-sqs` | SQS Queue | Buffer cho ios-process-action Lambda |
| Dead Letter Queue | SQS DLQ | Capture messages thất bại sau 3 retries |

#### Action Layer — Lambda Workers
| Lambda | Trigger | Vai trò |
|--------|--------|---------|
| `action-trigger` | SQS | INSERT action_execution (ACTION_PENDING) + publish SNS |
| `ios-process-action` | SQS | Gửi APNS push tới iOS device |

#### Long-Running Services
| Service | Dịch vụ | Vai trò |
|---------|--------|---------|
| `checkin-ecs` | ECS Fargate | Nhận device callbacks, update FSM state, update action_execution status |

#### Data Layer
| Store | Dịch vụ | Dữ liệu |
|-------|--------|---------|
| PostgreSQL | RDS db.t3.micro | devices, users, action_executions, chat_sessions, chat_messages |
| S3 | S3 Standard | Terraform state, static assets |
| Redis | ElastiCache | Session cache, rate limiting (optional) |

---

## 3.8 Deployment Diagram (AWS Infrastructure)

```mermaid
graph TB
    subgraph "AWS Region (us-east-1)"
        subgraph "Public Subnet"
            ALB[Application Load Balancer]
            APPSYNC_SVC[AppSync Service]
            APIGW_SVC[API Gateway]
            COGNITO_SVC[Cognito User Pool]
        end

        subgraph "Private Subnet A"
            LAMBDA_1[Lambda Functions<br/>device/user/platform/action resolvers]
            LAMBDA_2[Lambda Workers<br/>action-trigger, ios-process-action]
            LAMBDA_3[Lambda<br/>chat-handler]
        end

        subgraph "Private Subnet B"
            ECS_SVC[ECS Fargate<br/>checkin-ecs]
            RDS_PRI[(RDS Primary<br/>db.t3.micro)]
        end

        subgraph "Messaging"
            SNS_SVC[SNS Topics]
            SQS_SVC[SQS Queues + DLQ]
        end

        subgraph "Storage"
            S3_SVC[S3 Buckets]
            REDIS_SVC[ElastiCache Redis]
        end

        CF[CloudFront CDN] --> S3_STATIC[S3 Static<br/>React Build]
    end

    INTERNET((Internet)) --> CF
    INTERNET --> APPSYNC_SVC
    INTERNET --> APIGW_SVC
    IOS((iOS Devices)) --> ECS_SVC
    IOS --> APNS_EXT((APNS))
    LAMBDA_2 --> APNS_EXT
    LAMBDA_3 --> LLM_EXT((GPT-4o mini API))
```

### 3.8.1 Network Architecture

| Zone | Components | Access |
|------|-----------|--------|
| **Public** | CloudFront, AppSync, API Gateway, Cognito | Internet-facing |
| **Private Subnet A** | All Lambda functions | VPC internal; outbound NAT Gateway |
| **Private Subnet B** | ECS Fargate, RDS | VPC internal only |
| **Messaging** | SNS, SQS | AWS managed; VPC endpoint |

### 3.8.2 Terraform Modules

| Module | Resources | Mô tả |
|--------|----------|-------|
| `network` | VPC, subnets, NAT, security groups | Network foundation |
| `database` | RDS PostgreSQL, subnet group | Data persistence |
| `auth` | Cognito User Pool, App Client | Authentication |
| `api` | AppSync API, resolvers, API Gateway | API layer |
| `compute` | Lambda functions, IAM roles | Business logic |
| `messaging` | SNS topics, SQS queues, DLQ | Event pipeline |
| `services` | ECS cluster, Fargate task, ALB | Long-running services |

---

## 3.9 Luồng Dữ Liệu Chính

### 3.9.1 Command Flow (Lock Device)

```
Admin → Dashboard → AppSync mutation lockDevice(id)
  → action-resolver Lambda [validate JWT role + device state]
    → publish SNS (device-event-sns)
      → SQS (action-trigger-sqs)
        → action-trigger Lambda [INSERT action_executions: ACTION_PENDING]
          → publish SNS
            → SQS (ios-process-action-sqs)
              → ios-process-action Lambda [send APNS push]
                → iOS Device [execute lock]
                  → POST callback → checkin-ecs
                    → UPDATE action_executions: ACTION_COMPLETED
                    → UPDATE devices: state = locked
                    → AppSync subscription → Dashboard real-time update
```

### 3.9.2 Chat Flow

```
Admin → Chat UI → POST /api/v1/chat
  → API Gateway → chat-handler Lambda
    → validate JWT → load 10 recent messages from RDS
      → build [system_prompt + history + user_msg]
        → call GPT-4o mini API (with tools)
          → LLM returns tool_call: send_device_command(id, "lock", confirmed=false)
            → Lambda: confirmed=false → return confirmation prompt
              → LLM → User: "Xác nhận khóa thiết bị X?"
                → User: "xác nhận"
                  → LLM: send_device_command(confirmed=true)
                    → Lambda: execute GraphQL mutation → command pipeline
                      → return response to user
```

### 3.9.3 Real-time Subscription Flow

```
Dashboard (React) → AppSync WebSocket → subscribe onDeviceStateChange
  ...
  checkin-ecs receives callback → updates RDS
    → triggers AppSync mutation
      → AppSync pushes to all active subscriptions
        → Dashboard re-renders device card with new state
```
