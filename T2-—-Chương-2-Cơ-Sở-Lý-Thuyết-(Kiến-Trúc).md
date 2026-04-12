# Chương 2: Cơ Sở Lý Thuyết

> **Issues:** [#12](https://github.com/congsinhv/fluxion/issues/12), [#10](https://github.com/congsinhv/fluxion/issues/10), [#11](https://github.com/congsinhv/fluxion/issues/11), [#13](https://github.com/congsinhv/fluxion/issues/13), [#14](https://github.com/congsinhv/fluxion/issues/14), [#15](https://github.com/congsinhv/fluxion/issues/15), [#16](https://github.com/congsinhv/fluxion/issues/16), [#18](https://github.com/congsinhv/fluxion/issues/18), [#19](https://github.com/congsinhv/fluxion/issues/19)
> **Tuần:** 2–3 | **31/03 – 13/04/2026**

Chương này trình bày nền tảng lý thuyết cho hệ thống Fluxion MDM, bao gồm: tổng quan MDM, kiến trúc phần mềm (EDA, Microservices, Serverless, Cloud-Native), design patterns (Saga, CQRS, FSM), trí tuệ nhân tạo (Anomaly Detection, NLP/LLM), và khảo sát giải pháp hiện có.

---

## Mục Lục Chương 2 (Master)

| Mục | Nội dung | Wiki Page | Trạng thái |
|-----|---------|-----------|-----------|
| **2.1** | Tổng quan về MDM | Trang này (bên dưới) | ✅ |
| **2.2** | Kiến trúc hướng sự kiện (EDA) | [[T2 — Kiến trúc hướng sự kiện (EDA)]] | ✅ |
| **2.3** | Microservices và Serverless Computing | [[T2 — Microservices và Serverless Computing]] | ✅ |
| **2.4** | Cloud-Native Applications | [[T2 — Microservices và Serverless Computing]] (mục cuối) | ✅ |
| **2.5** | Choreography-based Saga Pattern | [[T3 — Choreography-based Saga Pattern]] | ✅ |
| **2.6** | CQRS Pattern | [[T3 — CQRS Pattern]] | ✅ |
| **2.7** | Finite State Machine và Harel Statechart | [[T3 — Finite State Machine và Harel Statechart]] | ✅ |
| **2.8** | Phát hiện bất thường (Anomaly Detection) | [[T2 — Anomaly Detection trong IoT và MDM]] | ✅ |
| **2.9** | NLP và Large Language Models | [[T3 — NLP và Large Language Models cho Trợ Lý Thông Minh]] | ✅ |
| **2.10** | Khảo sát giải pháp MDM hiện có | [[T3 — Khảo sát giải pháp MDM hiện có]] | ✅ |

> **Lưu ý:** Mỗi wiki page có internal numbering riêng (phục vụ viết chi tiết). Bảng trên là **numbering chính thức** cho luận văn. Khi consolidate sang Word/LaTeX, sử dụng numbering từ bảng này.

### Tổng quan nội dung (~25–30 trang khi consolidate)

- **Mục 2.1–2.4** (Kiến trúc): MDM, EDA, Microservices, Serverless, Cloud-Native — nền tảng kiến trúc hệ thống
- **Mục 2.5–2.7** (Design Patterns): Saga (xử lý lệnh phân tán), CQRS (tách read/write), FSM (vòng đời thiết bị) — patterns áp dụng trực tiếp trong Fluxion
- **Mục 2.8–2.9** (AI/ML): Anomaly Detection (Isolation Forest cho phát hiện bất thường thiết bị), NLP/LLM (trợ lý thông minh function calling) — hai module AI mới
- **Mục 2.10** (Khảo sát): So sánh Jamf Pro, Intune, MicroMDM, Fleet, Mosyle, Kandji — gap analysis cho Fluxion

---

## 2.1 Tổng Quan về Mobile Device Management (MDM)

### 2.1.1 Định Nghĩa MDM

Mobile Device Management (MDM) là một giải pháp quản lý tập trung cho phép các tổ chức kiểm soát, bảo mật và quản lý các thiết bị di động (smartphone, tablet) được sử dụng trong môi trường doanh nghiệp [1]. MDM cung cấp các công cụ và kỹ thuật để triển khai chính sách bảo mật, phân phối ứng dụng, quản lý cấu hình, và giám sát device từ xa mà không cần sự can thiệp trực tiếp của người dùng.

Khái niệm MDM xuất hiện vào những năm 2000 khi các tổ chức bắt đầu phát hiện nhu cầu kiểm soát tập trung các thiết bị BlackBerry và smartphone sớm. Kể từ đó, MDM đã phát triển thành một thành phần thiết yếu trong chiến lược quản lý điểm cuối (*Endpoint Management*), đặc biệt trong bối cảnh xu hướng Bring Your Own Device (BYOD) và công việc từ xa gia tăng [2].

Trong nghiên cứu này, Fluxion được xây dựng như một hệ thống MDM cloud-native tập trung vào quản lý thiết bị iOS trong doanh nghiệp, khai thác hệ sinh thái AWS để đạt được khả năng mở rộng và tính sẵn sàng cao mà không cần quản lý hạ tầng thủ công.

### 2.1.2 Các Chức Năng Cốt Lõi của MDM

MDM cung cấp sáu chức năng cốt lõi trong vòng đời quản lý thiết bị:

**1. Đăng ký thiết bị (Device Enrollment)**
Quá trình đăng ký là bước đầu tiên trong vòng đời quản lý, nơi thiết bị được liên kết với máy chủ MDM thông qua xác thực certificate. Đối với Apple iOS, bao gồm: Apple Automated Device Enrollment (ADE/DEP), Apple Configurator, hoặc đăng ký manual qua invitation [1].

**2. Thực thi chính sách (Policy Enforcement)**
MDM triển khai chính sách bảo mật trên thiết bị: yêu cầu mật khẩu phức tạp, mã hóa dữ liệu, vô hiệu hóa tính năng không an toàn (camera, Bluetooth), hạn chế cài đặt ứng dụng từ nguồn không được phép [1].

**3. Lệnh từ xa (Remote Commands)**
Quản trị viên phát hành lệnh từ xa: khóa thiết bị, xóa dữ liệu (wipe), cấp lại certificate, hoặc yêu cầu báo cáo tình trạng. Fluxion sử dụng mô hình lệnh event-driven — lệnh được queue qua SQS, phân phối qua APNS, thiết bị thực thi và gửi callback về `checkin-ecs`.

**4. Quản lý hàng tồn kho (Inventory Management)**
Thu thập thông tin chi tiết về từng thiết bị: số serial, phiên bản iOS, danh sách ứng dụng, mức pin, dung lượng lưu trữ, thuộc tính phần cứng để hỗ trợ audit và compliance [1].

**5. Tuân thủ (Compliance Monitoring)**
Kiểm tra liên tục xem thiết bị có tuân thủ chính sách bảo mật hay không. Thiết bị không tuân thủ bị cách ly hoặc hạn chế quyền truy cập tài nguyên doanh nghiệp [2].

**6. Quản lý vòng đời (Lifecycle Management)**
Quản lý toàn bộ vòng đời thiết bị từ triển khai ban đầu, bảo trì, cập nhật, cho đến loại bỏ an toàn [1].

### 2.1.3 Kiến Trúc Tổng Quan MDM

Kiến trúc MDM bao gồm bốn thành phần chính [1][4]:

**1. Máy chủ MDM (MDM Server)**
Lưu trữ chính sách, hàng đợi lệnh, thông tin thiết bị, và xử lý toàn bộ logic quyết định. Trong Fluxion: AppSync (GraphQL API) + Lambda resolvers (domain logic) + RDS PostgreSQL (persistent storage).

**2. Tác nhân MDM trên thiết bị (MDM Agent)**
Thành phần tích hợp trong iOS chịu trách nhiệm: nhận push notification từ APNS, kết nối MDM server để lấy lệnh, thực thi, và gửi kết quả. Được kích hoạt thông qua xác thực certificate.

**3. Kênh thông báo push (APNS)**
Apple Push Notification Service cho phép MDM server kích hoạt thiết bị mà không cần kết nối TCP dài hạn. Thiết bị nhận push, kết nối MDM server để lấy lệnh đang chờ xử lý.

**4. Bảng điều khiển quản lý (Management Console)**
Giao diện web cho phép quản trị viên xem trạng thái thiết bị, phát hành lệnh, cấu hình chính sách, tạo báo cáo. Fluxion xây dựng trên GraphQL API với xác thực AWS Cognito.

### 2.1.4 Apple MDM Protocol

Apple MDM Protocol định nghĩa cách thiết bị iOS giao tiếp với MDM server, dựa trên HTTPS và sử dụng property lists (plist/XML) để trao đổi dữ liệu [1].

**Đặc điểm kỹ thuật:**
- **Two-Way SSL Authentication:** Cả server và thiết bị phải trình bày certificate. Thiết bị nhận X.509 certificate duy nhất với UDID trong Common Name.
- **Command Queue Model:** Server không "push" lệnh trực tiếp — lệnh được lưu trong queue, thiết bị check-in để lấy.
- **APNS-Triggered Check-In:** Khi có lệnh mới, server gửi push qua APNS → thiết bị thức dậy → kết nối MDM server → lấy lệnh → thực thi → gửi kết quả.

**Quy trình đăng ký thiết bị (Enrollment):**
1. Quản trị viên tạo `.mobileconfig` chứa thông tin MDM server và push certificate
2. Thiết bị gửi UDID và challenge token đến server
3. Server ký certificate bằng CA nội bộ, gửi lại thiết bị
4. Thiết bị lưu certificate + MDM profile → enrolled

**Vòng lặp lệnh trong Fluxion:**

```
Admin (AppSync GraphQL mutation)
    → action-resolver Lambda (validate + enqueue)
    → action-trigger-sqs → action-trigger Lambda (ghi RDS + publish SNS)
    → device-event-sns → ios-process-action-sqs
    → ios-process-action Lambda (gửi APNS push)
    → iOS Device (nhận push, thực thi lệnh, gửi callback)
    → checkin-ecs (nhận callback, cập nhật device status vào RDS)
```

### 2.1.5 Ứng Dụng MDM Trong Doanh Nghiệp

**Mô hình triển khai MDM:**

| Khía cạnh | Cloud MDM | On-Premise MDM | Hybrid MDM |
|-----------|-----------|---------------|-----------|
| **Triển khai** | SaaS, nhà cung cấp quản lý | Máy chủ tự quản trong data center | Cloud + On-Premise kết hợp |
| **Chi phí ban đầu** | Thấp (subscription) | Cao (infrastructure, licensing) | Trung bình |
| **Khả năng mở rộng** | Cao, tự động | Giới hạn bởi infrastructure | Linh hoạt |
| **Kiểm soát bảo mật** | Phụ thuộc nhà cung cấp | Toàn quyền kiểm soát | Tuỳ chỉnh |
| **Độ trễ** | Phụ thuộc internet | Thấp (local network) | Biến động |
| **Ví dụ** | Jamf Cloud, Microsoft Intune | VMware Workspace ONE (self-hosted) | Tổ chức lớn |

*Bảng 2.1: So sánh mô hình triển khai MDM [2][5]*

Fluxion triển khai theo mô hình **Cloud MDM** trên AWS — phù hợp với quy mô dự án nghiên cứu, tận dụng managed services để giảm overhead vận hành.

**Các use case tiêu biểu:**
- **BYOD (Bring Your Own Device):** Cách ly và xóa an toàn dữ liệu công ty trên thiết bị cá nhân
- **COPE (Corporate-Owned, Personally-Enabled):** Kiểm soát tuyệt đối thiết bị công ty
- **Compliance Audit:** Tuân thủ HIPAA, PCI-DSS, GDPR qua policy enforcement và log retention

### 2.1.6 Thách Thức Kỹ Thuật Trong MDM

| Thách thức | Mô tả | Giải pháp trong Fluxion |
|-----------|-------|------------------------|
| **Scalability** | Hàng nghìn device check-in đồng thời | Lambda auto-scaling + SQS buffering |
| **Real-time delivery** | Độ trễ lệnh → thiết bị | APNS push + event-driven pipeline |
| **Device connectivity** | Thiết bị offline, mạng không ổn định | SQS persistence + DLQ retry |
| **Certificate management** | APNS cert hết hạn → mất khả năng push | Monitoring + auto-renewal |
| **State synchronization** | Thiết bị không phản hồi sau lệnh | Timeout config + event-driven callback |

*Bảng 2.2: Thách thức kỹ thuật MDM và giải pháp trong Fluxion*

---

## 2.2 Kiến Trúc Hướng Sự Kiện (EDA)

Xem chi tiết: **[[T2 — Kiến trúc hướng sự kiện (EDA)]]**

Tóm tắt ứng dụng trong Fluxion:
- **Event Producer:** `action-resolver` Lambda publish vào `action-trigger-sqs`
- **Event Channel:** SNS fan-out (`device-event-sns`) → SQS queues per consumer
- **Event Consumer:** `action-trigger` Lambda (write RDS), `ios-process-action` Lambda (gửi APNS)
- **Pattern:** EDA giải quyết loose coupling — `action-resolver` không biết về `ios-process-action`

---

## 2.3 Microservices và Serverless Computing

Xem chi tiết: **[[T2 — Microservices và Serverless Computing]]**

Tóm tắt ứng dụng trong Fluxion:
- **FaaS:** Lambda resolvers per domain (`action-resolver`, `device-resolver`, `upload-resolver`, v.v.)
- **BaaS:** Cognito, AppSync, SNS, SQS, RDS — managed services thay thế self-built infrastructure
- **Hybrid pattern:** Lambda cho short-lived event-driven tasks + ECS Fargate (`checkin-ecs`) cho long-running inbound service

---

## 2.4 Cloud-Native Applications

Xem chi tiết: **[[T2 — Microservices và Serverless Computing]]** (mục 2.7)

Fluxion tuân thủ định nghĩa CNCF Cloud Native: microservices, managed containers, dynamic orchestration, resilience, declarative APIs, observability.

---

## Bảng So Sánh Tổng Hợp: Monolith / Microservices / Serverless / EDA

| Chiều đánh giá | Monolith | Microservices | Serverless (FaaS) | EDA |
|---------------|----------|---------------|-------------------|-----|
| **Đơn vị triển khai** | Toàn bộ app | Service | Function | Handler/Consumer |
| **Coupling** | Chặt (tight) | Lỏng (loose) | Lỏng | Rất lỏng (async) |
| **Giao tiếp** | In-process | HTTP/gRPC | Event trigger | Message/Event |
| **Scaling** | Toàn bộ app | Per service | Per function | Per consumer |
| **Trạng thái** | Dễ (shared memory) | Cần thiết kế | Stateless | Stateless consumer |
| **Độ trễ** | Thấp nhất | Thấp (local network) | Cold start 100ms–3s | Async (không đồng bộ) |
| **Fault isolation** | Kém | Tốt | Tốt | Rất tốt (DLQ) |
| **Chi phí idle** | Cao | Cao | Rất thấp | Rất thấp |
| **Observability** | Dễ | Phức tạp | Phức tạp | Phức tạp |
| **Phù hợp Fluxion** | Không | Có (resolvers) | Có (command pipeline) | Có (async events) |

*Bảng 2.3: So sánh tổng hợp các mô hình kiến trúc áp dụng trong Fluxion*

**Kết luận:** Fluxion không áp dụng một mô hình đơn lẻ mà kết hợp cả bốn: **Microservices** (Lambda resolvers domain-separated) + **Serverless FaaS** (event-driven command pipeline) + **EDA** (SNS/SQS async messaging) + **Container** (ECS Fargate `checkin-ecs` cho inbound callbacks). Đây là kiến trúc *cloud-native hybrid* phù hợp với đặc thù workload MDM.

---

## Sơ Đồ Tổng Quan Kiến Trúc Fluxion
<img width="658" height="311" alt="image" src="https://github.com/user-attachments/assets/88c023b1-52be-4e22-b34a-032ef3cf91c9" />

*Hình 2.1: Kiến trúc tổng quan hệ thống Fluxion MDM trên AWS*

---

## Tổng Hợp

Chương 2 xây dựng nền tảng lý thuyết toàn diện cho hệ thống Fluxion MDM, bắt đầu từ tổng quan về Quản lý Thiết bị Di động (Mobile Device Management — MDM) và giao thức MDM của Apple. Giao thức Apple MDM, được chuẩn hoá qua tài liệu kỹ thuật chính thức và NIST SP 800-124, định nghĩa vòng đời quản lý thiết bị qua ba giai đoạn: đăng ký (enrollment), duy trì (maintenance), và thu hồi (unenrollment) — đây là khung khái niệm cốt lõi mà Fluxion triển khai trong hệ thống FSM quản lý trạng thái thiết bị.

Phần kiến trúc phần mềm của chương tổng hợp bốn mô hình kiến trúc bổ trợ lẫn nhau: kiến trúc hướng sự kiện (Event-Driven Architecture — EDA), kiến trúc microservices, điện toán serverless (Serverless Computing), và ứng dụng cloud-native. Trong Fluxion, bốn mô hình này không áp dụng đơn lẻ mà được kết hợp thành kiến trúc hybrid: Lambda resolver phân tách theo domain (microservices), pipeline lệnh dựa trên SNS/SQS (EDA + serverless), và ECS Fargate cho callback inbound (container). Sự kết hợp này phản ánh nguyên tắc cloud-native — thiết kế phần mềm tận dụng tối đa khả năng co giãn, tự phục hồi, và độ sẵn sàng cao của nền tảng đám mây AWS.

Bảng tổng hợp cuối chương (Bảng 2.3) xác nhận rằng mỗi mô hình kiến trúc giải quyết một yêu cầu phi chức năng cụ thể của MDM: EDA đảm bảo tính phi đồng bộ và tách biệt giữa các thành phần; serverless đảm bảo khả năng mở rộng tự động theo số lượng thiết bị; microservices đảm bảo ranh giới rõ ràng giữa các domain nghiệp vụ; container đảm bảo xử lý inbound callback ổn định. Sự lựa chọn kiến trúc này tạo ra cơ sở kỹ thuật vững chắc để triển khai các design pattern ở Chương 2 phần sau.

---

## Tài Liệu Tham Khảo

**[1]** Apple Inc. (2024). *MDM Protocol Reference*. Apple Developer Documentation.
[https://developer.apple.com/documentation/devicemanagement/mdm](https://developer.apple.com/documentation/devicemanagement/mdm)

**[2]** NIST. (2023). *Guidelines for Managing the Security of Mobile Devices in the Enterprise (SP 800-124 Rev. 2)*. National Institute of Standards and Technology.
[https://csrc.nist.gov/pubs/sp/800/124/r2/final](https://csrc.nist.gov/pubs/sp/800/124/r2/final)

**[3]** Fowler, M., & Lewis, J. (2014). *Microservices: A Definition of This New Architectural Term*. martinfowler.com.
[https://martinfowler.com/articles/microservices.html](https://martinfowler.com/articles/microservices.html)

**[4]** Oracle Corporation. (2015). *iOS Mobile Device Management Architecture*.
[https://docs.oracle.com/cd/E60418_01/doc.1210/e58650/admmdmarch.htm](https://docs.oracle.com/cd/E60418_01/doc.1210/e58650/admmdmarch.htm)

**[5]** Fleet Device Management. (2025). *What is Apple MDM? How Mobile Device Management Works*.
[https://fleetdm.com/articles/what-is-apple-mdm](https://fleetdm.com/articles/what-is-apple-mdm)

**[6]** CNCF. (2018). *Cloud Native Definition v1.0*.
[https://github.com/cncf/toc/blob/main/DEFINITION.md](https://github.com/cncf/toc/blob/main/DEFINITION.md)

**[7]** AWS. (2023). *Serverless Applications Lens — AWS Well-Architected Framework*.
[https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html)
