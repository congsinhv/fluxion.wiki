# Android-Only Scope Correction

> **Decision date:** 2026-05-11
> **Status:** Active source of truth for current thesis scope

## Kết luận

Fluxion trong phạm vi ĐATN hiện là **Android-only**.

Các quyết định cố định:

- Android app là **repo module chính thức**
- demo target là **Android emulator only**
- `release` nghĩa là **gỡ ràng buộc Fluxion**, không factory reset
- active MVP chỉ tập trung vào **một vòng điều khiển thiết bị hoàn chỉnh**

## MVP loop phải chứng minh

1. enroll / register device
2. dashboard hiển thị device
3. gửi `lock` hoặc `kiosk`
4. emulator thực thi
5. backend nhận state callback
6. `unlock` hoặc `release` hoạt động
7. audit trail hiển thị rõ

## Những gì không còn thuộc active MVP

- iOS / Apple MDM / APNS
- supervised-device / ABM / ASM story
- NLP chatbot
- anomaly detection
- broad multi-platform parity claims

## Hệ quả tài liệu

Các trang cũ có nội dung iOS-first hoặc AI-first nên được hiểu là:

- **tài liệu nghiên cứu lịch sử**, hoặc
- **deferred future work**

Chúng không còn là active product scope của đồ án.

## Hệ quả kiến trúc

- giữ **một control plane**
- build **Android command path** trước
- tách rõ execution lifecycle:
  - `requested`
  - `dispatched`
  - `acknowledged`
  - `succeeded`
  - `failed`
  - `timed_out`

## Ghi chú trình bày luận văn

Nếu cần nhắc tới iOS:

- chỉ nhắc như **research already done**
- không mô tả là core MVP
- không hứa demo iOS
