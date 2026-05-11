# Fluxion Wiki

Tài liệu nghiên cứu và phân tích cho dự án Fluxion — Hệ thống Quản lý Thiết bị Di động (MDM).

> **Cập nhật phạm vi 2026-05-11:** Fluxion hiện là **Android-only** trong phạm vi ĐATN.
> Demo target: **Android emulator only**.
> `release` = **gỡ ràng buộc Fluxion**, **không factory reset**.
> iOS / APNS / NLP chatbot / anomaly detection không còn nằm trong active MVP path.

## Trang quan trọng hiện tại

- [[Android-Only-Scope-Correction]] — quyết định scope mới, MVP loop, phần nào bị loại khỏi active scope
- [[T4 — Phân tích yêu cầu hệ thống]] — yêu cầu hệ thống đã cập nhật theo Android-only scope
- [[T4 — Thiết kế kiến trúc tổng thể]] — kiến trúc active path cho Android command loop

## Mục Lục

### Chương 2: Cơ Sở Lý Thuyết

**[[T2 — Chương 2 Cơ Sở Lý Thuyết (Kiến Trúc)]]** ← Master table of contents + MDM overview (2.1)

#### Kiến Trúc (2.2–2.4)
- [[T2 — Kiến trúc hướng sự kiện (EDA)]] — EDA, Event Sourcing, Message Brokers
- [[T2 — Microservices và Serverless Computing]] — Microservices, Serverless, Cloud-Native, AWS Lambda

#### Design Patterns (2.5–2.7)
- [[T3 — Choreography-based Saga Pattern]] — Saga, distributed transactions, command pipeline
- [[T3 — CQRS Pattern]] — Command Query Responsibility Segregation
- [[T3 — Finite State Machine và Harel Statechart]] — DeviceFSM, state diagram

#### Hướng Phát Triển Tương Lai / Tài liệu lịch sử
- [[T3 — NLP và Large Language Models cho Trợ Lý Thông Minh]] — tài liệu nghiên cứu cũ, ngoài active MVP
- [[T2 — Anomaly Detection trong IoT và MDM]] — tài liệu nghiên cứu cũ, ngoài active MVP

#### Khảo Sát (2.10)
- [[T3 — Khảo sát giải pháp MDM hiện có]] — Jamf Pro, Intune, MicroMDM, gap analysis

### Chương 3: Phân Tích & Thiết Kế

- [[T4 — Phân tích yêu cầu hệ thống]] — Android-only FR/NFR cho active thesis scope
- [[T4 — Thiết kế kiến trúc tổng thể]] — Component diagram, deployment diagram, data flows
- [[T4 — Use Case Diagram]] — 20 use cases, 4 actors, access matrix
- [[T5 — Thiết kế DeviceFSM]] — State diagram, 12 actions, guards, implicit DB-driven FSM (state/policy/action)
- [[T5 — Thiết kế Command Pipeline (Sequence Diagram)]] — Happy/failure/bulk paths, SQS config, enrollment flow
- [[T5 — Thiết kế cơ sở dữ liệu (ER Diagram)]] — 12 tables, ER diagram, indexes, migration SQL
- [[T5 — Định nghĩa API Contract (GraphQL Schema)]] — Types, Queries, Mutations, Subscriptions, error codes, auth flow
- [[T5 — Thiết kế module NLP Chatbot]] — tài liệu nghiên cứu cũ, ngoài active MVP
