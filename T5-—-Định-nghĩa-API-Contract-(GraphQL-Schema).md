# Định Nghĩa API Contract (GraphQL Schema)

> **Issue:** [#28 — Định nghĩa API Contract (GraphQL Schema)](https://github.com/congsinhv/fluxion/issues/28)
> **Tuần:** 5 | **21/04 – 27/04/2026**

> **Numbering chính thức:** Mục 3.8 theo Master TOC

---

## 3.8 Định Nghĩa API Contract (GraphQL Schema)

## 3.8.1 Overview

Fluxion sử dụng **AWS AppSync** làm unified GraphQL API. Mọi giao tiếp giữa UI ↔ BE đi qua AppSync — bao gồm cả chatbot (không có REST endpoint riêng).

**CQRS mapping:**
- **Queries** (read) → `device-resolver`, `user-resolver`, `platform-resolver`
- **Mutations** (write) → `action-resolver`, `upload-resolver`, `chat-resolver`, `user-resolver`
- **Subscriptions** (real-time) → AppSync built-in, triggered by `checkin-handler`

**Auth:** AWS Cognito JWT — mọi request phải có valid token. Role-based: `ADMIN`, `OPERATOR`.

---

## 3.8.2 GraphQL Schema

### 3.8.2.1 Enums

```graphql
enum UserRole {
  ADMIN
  OPERATOR
}

enum ActionStatus {
  ACTION_PENDING
  ACTION_COMPLETED
  ACTION_FAILED
}

enum ChatMessageRole {
  USER
  ASSISTANT
  TOOL
}
```

### 3.8.2.2 Types

```graphql
# ─── State / Policy / Action (config) ─────────────────

type State {
  id: Int!
  name: String!
}

type Service {
  id: Int!
  name: String!
  isEnabled: Boolean!
}

type Policy {
  id: Int!
  name: String!
  stateId: Int!
  state: State!
  serviceTypeId: Int!
  color: String
}

type Action {
  id: ID!
  name: String!
  actionTypeId: Int!
  fromStateId: Int
  fromState: State
  serviceTypeId: Int
  applyPolicyId: Int!
  applyPolicy: Policy!
  configuration: AWSJSON
}

# ─── Device ────────────────────────────────────────────

type Device {
  id: ID!
  stateId: Int!
  state: State!
  currentPolicyId: Int
  currentPolicy: Policy
  assignedActionId: ID
  createdAt: AWSDateTime!
  updatedAt: AWSDateTime!
  information: DeviceInformation
  tokens: DeviceToken
}

type DeviceInformation {
  id: ID!
  deviceId: ID!
  serialNumber: String!
  udid: String!
  name: String
  model: String
  osVersion: String
  batteryLevel: Float
  wifiMac: String
  isSupervised: Boolean
  lastCheckinAt: AWSDateTime
  extFields: AWSJSON
}

type DeviceToken {
  id: ID!
  deviceId: ID!
  topic: String!
  updatedAt: AWSDateTime!
}

type DeviceConnection {
  items: [Device!]!
  nextToken: String
  totalCount: Int
}

# ─── Action Execution ──────────────────────────────────

type ActionExecution {
  id: ID!
  deviceId: ID!
  device: Device
  actionId: ID!
  action: Action
  commandUuid: ID!
  status: ActionStatus!
  createdAt: AWSDateTime!
  updatedAt: AWSDateTime!
  extFields: AWSJSON
}

type ActionExecutionConnection {
  items: [ActionExecution!]!
  nextToken: String
  totalCount: Int
}

# ─── Milestone ─────────────────────────────────────────

type Milestone {
  id: ID!
  deviceId: ID!
  assignedActionId: ID
  action: Action
  policyId: Int
  policy: Policy
  createdAt: AWSDateTime!
  extFields: AWSJSON
}

type MilestoneConnection {
  items: [Milestone!]!
  nextToken: String
}

# ─── User ──────────────────────────────────────────────

type User {
  id: ID!
  email: String!
  name: String!
  role: UserRole!
  isActive: Boolean!
  createdAt: AWSDateTime!
  updatedAt: AWSDateTime!
}

type UserConnection {
  items: [User!]!
  nextToken: String
  totalCount: Int
}

# ─── Chat ──────────────────────────────────────────────

type ChatSession {
  id: ID!
  userId: ID!
  createdAt: AWSDateTime!
  updatedAt: AWSDateTime!
  messages: [ChatMessage!]
}

type ChatMessage {
  id: ID!
  sessionId: ID!
  role: ChatMessageRole!
  content: String
  toolCalls: AWSJSON
  toolResult: AWSJSON
  createdAt: AWSDateTime!
}

type ChatResponse {
  message: ChatMessage!
  session: ChatSession!
}

# ─── Platform Stats ────────────────────────────────────

type DeviceStats {
  totalDevices: Int!
  byState: [StateCount!]!
}

type StateCount {
  state: String!
  count: Int!
}

# ─── Upload ────────────────────────────────────────────

type UploadResult {
  totalRequested: Int!
  accepted: Int!
  rejected: Int!
  errors: [UploadError!]
}

type UploadError {
  index: Int!
  serialNumber: String
  reason: String!
}

# ─── Action Response ───────────────────────────────────

type ExecuteActionResponse {
  executionId: ID!
  commandUuid: ID!
  status: ActionStatus!
}

type BulkActionResponse {
  valid: [ExecuteActionResponse!]!
  failed: [BulkActionError!]!
}

type BulkActionError {
  deviceId: ID!
  reason: String!
}
```

### 3.8.2.3 Inputs

```graphql
input DeviceFilter {
  stateId: Int
  policyId: Int
  search: String          # search by name, serial, udid
}

input UploadDeviceInput {
  serialNumber: String!
  udid: String!
  name: String
  model: String
  osVersion: String
}

input ExecuteActionInput {
  deviceId: ID!
  actionId: ID!
  configuration: AWSJSON  # optional: { "Message": "...", "PhoneNumber": "..." }
}

input BulkActionInput {
  deviceIds: [ID!]!
  actionId: ID!
  configuration: AWSJSON
}

input SendChatMessageInput {
  sessionId: ID           # null = new session
  content: String!
}

input CreateUserInput {
  email: String!
  name: String!
  role: UserRole!
}

input UpdateUserInput {
  name: String
  role: UserRole
  isActive: Boolean
}
```

### 3.8.2.4 Queries

```graphql
type Query {
  # ─── device-resolver ──────────────────────────
  getDevice(id: ID!): Device
  listDevices(
    filter: DeviceFilter
    limit: Int = 20
    nextToken: String
  ): DeviceConnection!

  # ─── platform-resolver ────────────────────────
  getDeviceStats: DeviceStats!
  listActionExecutions(
    deviceId: ID
    status: ActionStatus
    limit: Int = 20
    nextToken: String
  ): ActionExecutionConnection!
  listMilestones(
    deviceId: ID!
    limit: Int = 20
    nextToken: String
  ): MilestoneConnection!

  # ─── user-resolver ────────────────────────────
  getUser(id: ID!): User
  listUsers(limit: Int = 20, nextToken: String): UserConnection!
  me: User!    # current logged-in user from JWT

  # ─── config ───────────────────────────────────
  listStates: [State!]!
  listPolicies(serviceTypeId: Int): [Policy!]!
  listActions(fromStateId: Int, serviceTypeId: Int): [Action!]!
  listServices: [Service!]!

  # ─── chat-resolver ────────────────────────────
  getChatSession(id: ID!): ChatSession
  listChatSessions(limit: Int = 10, nextToken: String): [ChatSession!]!
}
```

### 3.8.2.5 Mutations

```graphql
type Mutation {
  # ─── action-resolver ──────────────────────────
  executeAction(input: ExecuteActionInput!): ExecuteActionResponse!
  executeBulkAction(input: BulkActionInput!): BulkActionResponse!

  # ─── upload-resolver ──────────────────────────
  uploadDevices(devices: [UploadDeviceInput!]!): UploadResult!

  # ─── user-resolver (ADMIN only) ───────────────
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: UpdateUserInput!): User!

  # ─── chat-resolver ────────────────────────────
  sendChatMessage(input: SendChatMessageInput!): ChatResponse!
}
```

### 3.8.2.6 Subscriptions

```graphql
type Subscription {
  # Device state changed (lock, unlock, release, etc.)
  onDeviceStateChanged(deviceId: ID): Device
    @aws_subscribe(mutations: ["notifyDeviceStateChanged"])

  # Action execution status updated
  onActionExecutionUpdated(deviceId: ID): ActionExecution
    @aws_subscribe(mutations: ["notifyActionExecutionUpdated"])
}

# Internal mutations (called by checkin-handler, not exposed to UI)
extend type Mutation {
  notifyDeviceStateChanged(id: ID!, stateId: Int!, currentPolicyId: Int!): Device
    @aws_iam   # only BE Lambda can call
  notifyActionExecutionUpdated(id: ID!, status: ActionStatus!): ActionExecution
    @aws_iam
}
```

---

## 3.8.3 Resolver Mapping

| Resolver | Queries | Mutations | Auth |
|----------|---------|-----------|------|
| `device-resolver` | `getDevice`, `listDevices` | — | ADMIN, OPERATOR |
| `platform-resolver` | `getDeviceStats`, `listActionExecutions`, `listMilestones`, `listStates`, `listPolicies`, `listActions`, `listServices` | — | ADMIN, OPERATOR |
| `user-resolver` | `getUser`, `listUsers`, `me` | `createUser`, `updateUser` | ADMIN (mutations), ADMIN+OPERATOR (queries) |
| `action-resolver` | — | `executeAction`, `executeBulkAction` | ADMIN, OPERATOR |
| `upload-resolver` | — | `uploadDevices` | ADMIN |
| `chat-resolver` | `getChatSession`, `listChatSessions` | `sendChatMessage` | ADMIN, OPERATOR |
| `checkin-handler` (internal) | — | `notifyDeviceStateChanged`, `notifyActionExecutionUpdated` | IAM only |

---

## 3.8.4 Error Codes

```graphql
# Error response format (AppSync standard)
{
  "data": null,
  "errors": [
    {
      "message": "Device is busy",
      "errorType": "DEVICE_BUSY",
      "data": { "deviceId": "...", "assignedActionId": "..." }
    }
  ]
}
```

| Error Code | HTTP-equiv | Description | Thrown by |
|---|---|---|---|
| `UNAUTHORIZED` | 401 | Invalid/expired JWT token | Cognito |
| `FORBIDDEN` | 403 | Role not allowed for operation | All resolvers |
| `DEVICE_NOT_FOUND` | 404 | Device ID does not exist | device-resolver, action-resolver |
| `USER_NOT_FOUND` | 404 | User ID does not exist | user-resolver |
| `SESSION_NOT_FOUND` | 404 | Chat session ID does not exist | chat-resolver |
| `DEVICE_BUSY` | 409 | Device has pending action (`assigned_action_id IS NOT NULL`) | action-resolver |
| `INVALID_TRANSITION` | 422 | `action.from_state_id != device.state_id` | action-resolver |
| `INVALID_INPUT` | 400 | Missing/invalid input fields | All resolvers |
| `UPLOAD_PARTIAL_FAILURE` | 207 | Some devices accepted, some rejected | upload-resolver |
| `INTERNAL_ERROR` | 500 | Unexpected server error | All resolvers |

---

## 3.8.5 Auth Flow

```
Client → Cognito (login) → JWT access token
Client → AppSync (with JWT header)
  → AppSync validates JWT
    → Extract: sub, email, custom:role
      → Resolver checks role against operation
        → Execute or FORBIDDEN
```

**Cognito JWT custom claims:**

```json
{
  "sub": "cognito-user-id",
  "email": "admin@fluxion.io",
  "custom:role": "ADMIN",
  "exp": 1714000000
}
```

**AppSync auth modes:**
- `AMAZON_COGNITO_USER_POOLS` — UI requests (queries, mutations)
- `AWS_IAM` — internal Lambda-to-AppSync (subscription triggers from `checkin-handler`)

---

## Kết Luận

GraphQL Schema của Fluxion được thiết kế theo mô hình **CQRS mapping rõ ràng**: Queries ánh xạ vào read resolvers (device-resolver, platform-resolver, user-resolver), Mutations ánh xạ vào write resolvers (action-resolver, upload-resolver, chat-resolver, user-resolver), và Subscriptions được triggered nội bộ bởi checkin-handler qua IAM-only mutations. Bảy resolver Lambda có ranh giới trách nhiệm tách biệt, tránh cross-resolver dependencies và cho phép scale độc lập.

Auth flow 2 lớp (Cognito JWT validation tại AppSync + RBAC check tại Lambda) đảm bảo defense-in-depth: AppSync reject request không có valid token trước khi Lambda được invoke, Lambda kiểm tra role claim trước khi thực thi mutation. Internal subscription trigger mutations (`notifyDeviceStateChanged`, `notifyActionExecutionUpdated`) được bảo vệ bằng `@aws_iam` — không có client nào có thể giả mạo subscription events từ bên ngoài.

Error handling theo AppSync standard format (errorType + data) cung cấp 10 error codes có thể phân biệt (UNAUTHORIZED, FORBIDDEN, DEVICE_BUSY, INVALID_TRANSITION, v.v.) đủ để client xử lý gracefully từng loại lỗi. Schema sử dụng Connection pattern (DeviceConnection, UserConnection) cho pagination, AWSDateTime/AWSJSON cho scalar types chuẩn AppSync, và input types riêng biệt cho mutations — đảm bảo type safety và backward compatibility khi schema evolve.

## Tài Liệu Tham Khảo

[1] GraphQL Foundation. GraphQL Specification. 2021. https://spec.graphql.org/

[2] AWS. AWS AppSync Developer Guide. 2024.

[3] Buna, S. GraphQL in Action. Manning, 2021.

[4] AWS. AppSync Security Best Practices. 2024.
