---
doc_id: SRS-02
title: "Luồng vận hành Phòng khám & Phạm vi chức năng"
domain: Healthcare
version: "1.0"
status: Draft
related_docs:
  - SRS-01 (01_healthcare_domain_compliance.md)
---

> **Nguồn tham chiếu**
> Tài liệu này kế thừa trực tiếp Actors, Glossary và các ràng buộc pháp lý/an toàn đã xác định tại `01_healthcare_domain_compliance.md` (SRS-01), đồng thời bám sát các thực thể dữ liệu, trạng thái (status) và quy tắc nghiệp vụ đã nêu trong 3 tài liệu nghiên cứu gốc. Mọi nội dung chưa có trong nguồn tiếp tục được đưa vào bảng **Open Questions** ở Mục 3 thay vì tự suy diễn.

---

## 1. Bản đồ phân hệ (5 Modules) & Phân chia phạm vi MVP vs. Phase 2

| # | Module | Mô tả nghiệp vụ | Phạm vi MVP | Phạm vi Phase 2 |
|---|---|---|---|---|
| 1 | **PAM** — Tiếp đón & Đặt lịch hẹn | Đăng ký bệnh nhân, quản lý lịch hẹn, hàng đợi khám | Tra cứu/tạo hồ sơ, chống trùng CCCD/BHYT, đặt lịch, chống double-booking, check-in, cấp số thứ tự | Waitlist AI: tự động quét & gợi ý lấp chỗ trống khi có người hủy lịch |
| 2 | **EMR** — Khám & Bệnh án điện tử | Bàn làm việc bác sĩ, CPOE, chẩn đoán, kê đơn | Chẩn đoán ICD-10, kê đơn, cảnh báo dị ứng/trùng hoạt chất, khóa bệnh án (CLOSED) | Hỗ trợ AI tóm tắt bệnh án / đọc ghi chú lâm sàng *(ngoài phạm vi trợ lý hành chính — `[Cần xác nhận với chuyên gia y tế/pháp chế]`)* |
| 3 | **LIS/PACS** — Cận lâm sàng | Nhận chỉ định, trả kết quả xét nghiệm/hình ảnh | Nhận chỉ định, nhập kết quả xét nghiệm dạng số liệu, cảnh báo chỉ số bất thường, lưu link ảnh cơ bản | Component xem ảnh y khoa nâng cao (phóng to/xoay), lưu trữ chuẩn DICOM đầy đủ |
| 4 | **RCM & Pharmacy** — Viện phí & Dược kho | Tính viện phí, thu tiền, cấp phát thuốc | Tính hóa đơn (khám + CLS + thuốc), tách BHYT/bệnh nhân trả, xuất kho FIFO có transaction an toàn, hủy/hoàn tiền theo điều kiện | QR Payment động, báo cáo tồn kho tối thiểu/hạn dùng, BI Dashboard doanh thu |
| 5 | **Admin & Audit** — Phân quyền & Nhật ký | Xác thực, RBAC, ghi vết thao tác | Đăng nhập JWT, phân quyền theo vai trò, Audit Log cho thao tác nhạy cảm | Dashboard giám sát thời gian thực, báo cáo bảo mật nâng cao |
| 6 *(mới)* | **Trợ lý hành chính y tế (AI Assistant)** | Hỗ trợ hành chính có giám sát con người | Thử nghiệm giới hạn: trả lời câu hỏi thủ tục, tra cứu trạng thái hành chính (đọc), nháp nhắc lịch — **bắt buộc xác nhận (human-in-the-loop) trước khi thực thi** | Mở rộng phạm vi hỗ trợ sau khi có khung giám sát/pháp lý đầy đủ — `[Cần xác nhận với chuyên gia y tế/pháp chế]` |

> [!IMPORTANT]
> Mọi tính năng ở cột **Phase 2** đều được xếp sau MVP vì: (a) nguồn nghiên cứu gốc chỉ xác định đây là tính năng "nâng cao/không bắt buộc", hoặc (b) liên quan đến vai trò **Trợ lý hành chính y tế** mới — cần hoàn thiện khung giám sát trước khi mở rộng phạm vi.

---

## 2. Luồng nghiệp vụ End-to-End

### 2.1. Luồng 1 — Đặt lịch trước (Scheduled Appointment)

- **Trigger**: Bệnh nhân/người nhà liên hệ (gọi điện, online) yêu cầu đặt lịch khám trước.
- **Actor**: Bệnh nhân, Lễ tân/Điều phối viên, Hệ thống PAM.
- **Input**: CCCD/BHYT hoặc mã bệnh nhân cũ, chuyên khoa/bác sĩ mong muốn, khung giờ mong muốn.
- **Output**: Bản ghi `Appointment` trạng thái `CONFIRMED`; thông báo xác nhận gửi bệnh nhân.
- **Exception Flows**: Trùng lịch bác sĩ (double-booking) → từ chối, gợi ý khung giờ khác; CCCD/BHYT trùng hồ sơ cũ → dùng lại hồ sơ, không tạo mã mới.

```mermaid
flowchart TD
    A[Bệnh nhân/người nhà liên hệ đặt lịch] --> B[Lễ tân tra cứu hồ sơ theo CCCD/BHYT/SĐT]
    B --> C{Đã có hồ sơ?}
    C -- Không --> D[Tạo hồ sơ bệnh nhân mới]
    C -- Có --> E[Dùng hồ sơ hiện có]
    D --> F[Chọn bác sĩ/chuyên khoa + khung giờ mong muốn]
    E --> F
    F --> G{Khung giờ đã có lịch khác của bác sĩ?}
    G -- Trùng lịch --> H[Từ chối - gợi ý khung giờ khác]
    H --> F
    G -- Trống --> I[Tạo Appointment - Status CONFIRMED]
    I --> J[Gửi xác nhận lịch hẹn cho bệnh nhân]
    J --> K([Kết thúc])
```

---

### 2.2. Luồng 2 — Bệnh nhân Walk-in

- **Trigger**: Bệnh nhân đến trực tiếp phòng khám, không có lịch hẹn trước.
- **Actor**: Bệnh nhân, Lễ tân/Điều phối viên, Hệ thống PAM.
- **Input**: CCCD/BHYT, triệu chứng sơ bộ.
- **Output**: Bản ghi `Encounter` trạng thái `WAITING`, số thứ tự, phòng khám được gán.
- **Exception Flows**: Thẻ BHYT hết hạn/không hợp lệ → tính phí dịch vụ ngoài BHYT; trùng hồ sơ cũ → dùng lại hồ sơ cũ; phòng khám đang quá tải → chuyển ca/bác sĩ khác hoặc thông báo thời gian chờ.

```mermaid
flowchart TD
    A[Bệnh nhân đến trực tiếp phòng khám] --> B[Lễ tân tra cứu CCCD/BHYT]
    B --> C{Trùng hồ sơ cũ?}
    C -- Có --> D[Dùng hồ sơ bệnh nhân cũ]
    C -- Không --> E[Tạo hồ sơ bệnh nhân mới]
    D --> F[Kiểm tra hiệu lực thẻ BHYT]
    E --> F
    F --> G{Thẻ BHYT hợp lệ?}
    G -- Hết hạn/Không có --> H[Ghi nhận dịch vụ thu phí ngoài BHYT]
    G -- Hợp lệ --> I[Áp dụng khấu trừ BHYT]
    H --> J[Cấp số thứ tự + gán phòng khám]
    I --> J
    J --> K[Tạo Encounter - Status WAITING]
    K --> L[Đẩy vào hàng đợi phòng khám]
    L --> M([Kết thúc - chờ bác sĩ gọi vào khám])
```

---

### 2.3. Luồng 3 — Khám & Kê đơn (Clinical Visit & Prescription)

- **Trigger**: Bác sĩ gọi bệnh nhân vào phòng; `Encounter` chuyển `IN_PROGRESS`.
- **Actor**: Bác sĩ, Điều dưỡng, Hệ thống EMR.
- **Input**: Lịch sử bệnh án, tiền sử dị ứng, (nếu có) kết quả cận lâm sàng trước đó.
- **Output**: `Diagnoses` (ICD-10), `ServiceOrders` (nếu có chỉ định), `Prescriptions` trạng thái `FINALIZED`, `Encounter` chuyển `COMPLETED` (khóa bệnh án).
- **Exception Flows**: Kê trùng hoạt chất/thuốc gây dị ứng → hệ thống chặn, yêu cầu bác sĩ xác nhận hoặc đổi thuốc; cần sửa sau khi đã khóa bệnh án → phải có Quản lý phòng khám mở khóa (ghi Audit Log).

```mermaid
flowchart TD
    A[Bác sĩ gọi bệnh nhân vào phòng khám] --> B[Encounter chuyển Status IN_PROGRESS]
    B --> C[Xem tiền sử, dị ứng, kết quả cận lâm sàng trước đó]
    C --> D[Nhập triệu chứng + chẩn đoán ICD-10]
    D --> E{Cần chỉ định cận lâm sàng?}
    E -- Có --> F[Tạo ServiceOrders - Status PENDING]
    F --> G[Chuyển KTV thực hiện - xem Luồng Cận lâm sàng riêng]
    E -- Không --> H[Kê đơn thuốc]
    G --> H
    H --> I{Trùng hoạt chất hoặc thuốc gây dị ứng?}
    I -- Có --> J[Hệ thống chặn/cảnh báo - yêu cầu xác nhận hoặc đổi thuốc]
    J --> H
    I -- Không --> K[Prescription - Status FINALIZED]
    K --> L[Bác sĩ bấm Hoàn tất khám]
    L --> M[Encounter -> Status COMPLETED - Khóa bệnh án]
    M --> N([Chuyển sang Luồng Thanh toán viện phí])
```

---

### 2.4. Luồng 4 — Xuất kho thuốc/vật tư (Pharmacy Dispensing)

- **Trigger**: Hóa đơn chuyển trạng thái `PAID` và đơn thuốc ở trạng thái `FINALIZED`.
- **Actor**: Dược sĩ/Thủ kho, Hệ thống RCM & Pharmacy.
- **Input**: `Prescription` đã thanh toán, dữ liệu `MedicineInventory` hiện tại.
- **Output**: `Prescription` chuyển `DISPENSED`, tồn kho giảm theo nguyên tắc FIFO, phiếu xuất kho.
- **Exception Flows**: Không đủ tồn kho → từ chối xuất, báo thiếu thuốc; hai dược sĩ cùng xuất một lô sắp hết → hệ thống khóa giao dịch (DB transaction), chỉ xử lý tuần tự để tránh âm kho; không cho hủy đơn sau khi đã xuất kho.

```mermaid
flowchart TD
    A[Hóa đơn chuyển Status PAID] --> B[Đơn thuốc xuất hiện trong danh sách chờ cấp phát]
    B --> C[Dược sĩ mở đơn thuốc đã thanh toán]
    C --> D{Đủ tồn kho theo FIFO?}
    D -- Không đủ --> E[Báo thiếu thuốc - không cho xuất]
    E --> F([Thông báo đổi thuốc hoặc chờ nhập hàng])
    D -- Đủ --> G[Bắt đầu giao dịch trừ kho - DB Transaction]
    G --> H{Có dược sĩ khác đang xử lý cùng lô?}
    H -- Có --> I[Khóa giao dịch - xử lý tuần tự, tránh âm kho]
    H -- Không --> J[Trừ kho theo lô hết hạn trước - FIFO]
    I --> J
    J --> K[Prescription -> Status DISPENSED]
    K --> L[In phiếu xuất kho]
    L --> M([Kết thúc lượt khám])
```

---

### 2.5. Luồng 5 — Trợ lý hành chính y tế hỗ trợ (Human-in-the-loop)

- **Trigger**: Bệnh nhân hoặc nhân viên gửi yêu cầu/câu hỏi mang tính hành chính cho AI Assistant.
- **Actor**: Bệnh nhân/Nhân viên, Trợ lý hành chính y tế (AI Assistant), Nhân sự giám sát (Lễ tân/Quản lý phòng khám).
- **Input**: Nội dung yêu cầu, dữ liệu hành chính liên quan (chỉ đọc — read-only).
- **Output**: Hành động/phản hồi đã được nhân sự xác nhận thực thi (ví dụ: gửi nhắc lịch), bản ghi Audit Log.
- **Exception Flows**: Yêu cầu vượt phạm vi hành chính (đụng đến chẩn đoán/kê đơn) → AI từ chối, chuyển tiếp cho bác sĩ/nhân sự y tế; nhân sự giám sát từ chối xác nhận → hành động bị hủy, ghi rõ lý do; dữ liệu không đủ để trả lời chắc chắn → AI báo "cần xác nhận thêm" thay vì tự suy đoán.

```mermaid
flowchart TD
    A[Bệnh nhân/Nhân viên gửi yêu cầu hành chính] --> B{Yêu cầu thuộc phạm vi hành chính?}
    B -- Không, liên quan chẩn đoán/kê đơn --> C[AI từ chối - chuyển tiếp Bác sĩ/Nhân sự y tế]
    B -- Có --> D[AI soạn nháp phản hồi/hành động - chỉ đọc dữ liệu hành chính]
    D --> E[Gửi nháp cho Nhân sự giám sát - Lễ tân/Quản lý phòng khám]
    E --> F{Nhân sự xác nhận?}
    F -- Từ chối --> G[Hủy hành động - ghi lý do vào Audit Log]
    F -- Đồng ý --> H[Thực thi hành động - vd. gửi nhắc lịch/cập nhật thông tin hành chính]
    H --> I[Ghi Audit Log: AI_ASSISTANT_ACTION]
    G --> I
    I --> J([Kết thúc])
```

> [!WARNING]
> Luồng 2.5 chứa vai trò mới (Trợ lý hành chính y tế) chưa có trong nguồn nghiên cứu gốc. Bước xác nhận (human-in-the-loop) là **bắt buộc** theo ranh giới đã nêu tại SRS-01, Mục 2.1 — không được bỏ qua bước này ở bất kỳ phiên bản triển khai nào cho tới khi có xác nhận khác từ chuyên gia pháp chế.

---

## 3. Danh sách câu hỏi mở (Open Questions)

| ID | Phân hệ | Nội dung cần làm rõ | Đối tượng xác nhận | Mức độ ưu tiên |
|---|---|---|---|---|
| OQ-01 | PAM | Thời gian tối thiểu giữa lúc đặt lịch và giờ hẹn là bao lâu? Có cho đặt lịch cùng ngày không? | Quản lý phòng khám | Cao |
| OQ-02 | PAM | Bệnh nhân có thể tự đặt lịch online không cần tài khoản, hay bắt buộc có hồ sơ trước? | BA / Quản lý phòng khám | Trung bình |
| OQ-03 | PAM | Phase 2 có triển khai Waitlist AI (tự động lấp chỗ trống khi hủy lịch) hay vẫn xử lý thủ công? | Quản lý phòng khám | Thấp |
| OQ-04 | EMR | Quy tắc cụ thể khi nào bệnh án đã `COMPLETED` được phép mở khóa lại (ngoài trường hợp Quản lý phòng khám duyệt)? | Chuyên gia y tế / BA | Cao |
| OQ-05 | EMR | Danh mục tương tác thuốc/dị ứng dùng nguồn dữ liệu nào — tự xây dựng hay tích hợp cơ sở dữ liệu dược phẩm chuẩn? | Dược sĩ / Chuyên gia dược | Cao |
| OQ-06 | LIS/PACS | MVP có cần lưu trữ ảnh y khoa theo chuẩn DICOM đầy đủ, hay chỉ lưu file ảnh/link đơn giản là đủ? | BA / Quản lý phòng khám | Trung bình |
| OQ-07 | RCM & Pharmacy | Công thức miễn giảm BHYT áp dụng cho các nhóm đối tượng đặc biệt (trẻ em, người cao tuổi, hộ nghèo...) cụ thể thế nào? | Chuyên gia bảo hiểm y tế | Cao |
| OQ-08 | RCM & Pharmacy | Có cho phép thanh toán từng phần (trả góp/ứng trước) viện phí không? | Quản lý phòng khám | Trung bình |
| OQ-09 | Admin & Audit | Thời gian lưu trữ Audit Log tối thiểu theo quy định là bao lâu? | Chuyên gia pháp chế | Cao |
| OQ-10 | Trợ lý hành chính y tế | Danh sách chính xác các trường dữ liệu hành chính mà AI được phép đọc (read-only) là gì? | Chuyên gia pháp chế / CNTT | Cao |
| OQ-11 | Trợ lý hành chính y tế | Ai đủ thẩm quyền là "Nhân sự giám sát" xác nhận hành động của AI — chỉ Lễ tân, hay cả Quản lý phòng khám? | Quản lý phòng khám | Cao |
| OQ-12 | Trợ lý hành chính y tế | Nếu Nhân sự giám sát không phản hồi xác nhận trong một khoảng thời gian nhất định thì xử lý (timeout) ra sao? | BA / Quản lý phòng khám | Trung bình |
| OQ-13 | Toàn hệ thống | Patient Consent (sự đồng ý của bệnh nhân) được thu thập ở bước nào trong Luồng Walk-in/Đặt lịch, và dưới hình thức nào? | Chuyên gia pháp chế | Cao |

> [!IMPORTANT]
> Toàn bộ 13 câu hỏi trên cần được chốt trước khi hoàn thiện tài liệu SRS chi tiết cho từng phân hệ — đặc biệt các mục đánh dấu **Mức độ ưu tiên: Cao** liên quan trực tiếp đến an toàn dữ liệu sức khỏe và ranh giới hoạt động của Trợ lý hành chính y tế.
