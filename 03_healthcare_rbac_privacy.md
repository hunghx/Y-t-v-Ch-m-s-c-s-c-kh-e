---
doc_id: SRS-03
title: "Bảo mật & Ma trận phân quyền (RBAC) cho dữ liệu PII/PHI"
domain: Healthcare
version: "1.0"
status: Draft
related_docs:
  - SRS-01 (01_healthcare_domain_compliance.md)
  - SRS-02 (02_clinic_workflows_scope.md)
companion_file: 03_rbac_matrix.csv
---

> **Phạm vi & Nguồn dữ liệu**
> Tài liệu này cụ thể hóa các quy tắc phân quyền, Audit Trail, khóa hồ sơ (Sign-off) và che dữ liệu (Data Masking) đã được đặt nền móng tại SRS-01 và SRS-02. Ma trận chi tiết nằm ở file đính kèm `03_rbac_matrix.csv` (import trực tiếp vào Excel/Google Sheets); tài liệu này trình bày lại cùng nội dung dưới dạng bảng theo từng nhóm dữ liệu để dễ đọc, kèm các quy tắc vận hành không thể hiện hết trong CSV.
> Nội dung nào không có trong 3 tài liệu nghiên cứu gốc tiếp tục được đánh dấu `[Cần xác nhận với chuyên gia y tế/pháp chế]`.

> [!IMPORTANT]
> **Nguyên tắc bất biến áp dụng cho MỌI vai trò, MỌI nhóm dữ liệu y tế**: Hồ sơ y khoa (Bệnh án, Chẩn đoán, Cận lâm sàng, Đơn thuốc) **không bao giờ bị xóa cứng (hard delete)**. Mọi thay đổi sau khi hồ sơ đã khóa (Sign-off) chỉ được thực hiện qua cơ chế **Addendum** (bổ sung, không ghi đè) hoặc **Unlock có kiểm soát** bởi Quản lý phòng khám — cả hai đều bắt buộc ghi Audit Log. Vì vậy bảng phân quyền dưới đây **không có cột Delete**.

---

## 1. Ma trận phân quyền chi tiết theo Nhóm dữ liệu

Ký hiệu dùng trong các bảng: **Có** = được phép; **Không** = không được phép; **Có (điều kiện)** = chỉ trong tình huống ngoại lệ cụ thể (xem cột Ghi chú); **Có (giới hạn)** = được phép nhưng chỉ trên một phần dữ liệu/trường thông tin (xem cột Ghi chú).

### 1.1. Hành chính / PII (thông tin định danh bệnh nhân)

| Vai trò | Phạm vi | Read | Create | Update | Lock/Sign-off | Addendum | Ghi chú |
|---|---|---|---|---|---|---|---|
| Lễ tân | All | Có | Có | Có | Không | Không | Không truy cập Chẩn đoán, Đơn thuốc hay nội dung lâm sàng |
| Bác sĩ khám chính | Assigned Only | Có | Không | Không | Không | Không | Chỉnh sửa hành chính do Lễ tân thực hiện |
| Bác sĩ khác chuyên khoa | None | Có (điều kiện) | Không | Không | Không | Không | Chỉ khi được mời hội chẩn chính thức |
| Điều dưỡng | Assigned Only | Có | Không | Không | Không | Không | Chỉ bệnh nhân đang trực tiếp chăm sóc |
| Dược sĩ/Thủ kho | Assigned Only | Có (giới hạn) | Không | Không | Không | Không | Chỉ trường định danh cơ bản để xác minh khi cấp phát |
| Quản lý phòng khám | All | Có | Không | Có | Không | Không | Giám sát & điều chỉnh toàn phòng khám |
| Bệnh nhân | Own Only | Có | Không | Có (giới hạn) | Không | Không | Chỉ SĐT/địa chỉ qua Cổng thông tin |
| Trợ lý hành chính y tế (AI) | Theo ngữ cảnh yêu cầu | Có (điều kiện) | Có (điều kiện) | Có (điều kiện) | Không | Không | Mọi ghi dữ liệu phải ở dạng nháp, cần xác nhận Human-in-the-loop |

### 1.2. Lịch hẹn

| Vai trò | Phạm vi | Read | Create | Update | Lock/Sign-off | Addendum | Ghi chú |
|---|---|---|---|---|---|---|---|
| Lễ tân | All | Có | Có | Có | Không | Không | Quản lý toàn bộ lịch hẹn |
| Bác sĩ khám chính | Assigned Only | Có | Không | Không | Không | Không | Chỉ xem lịch của chính mình |
| Bác sĩ khác chuyên khoa | Assigned Only | Có | Không | Không | Không | Không | Chỉ lịch của chính họ |
| Điều dưỡng | Assigned Only | Có | Không | Không | Không | Không | Theo khu vực được phân công |
| Dược sĩ/Thủ kho | None | Không | Không | Không | Không | Không | Không liên quan nghiệp vụ dược |
| Quản lý phòng khám | All | Có | Có | Có | Không | Không | Toàn quyền điều phối |
| Bệnh nhân | Own Only | Có | Có (giới hạn) | Có (giới hạn) | Không | Không | Tự đặt/đổi/hủy lịch của mình |
| Trợ lý hành chính y tế (AI) | Theo ngữ cảnh yêu cầu | Có (điều kiện) | Có (điều kiện) | Có (điều kiện) | Không | Không | Chỉ dạng nháp, cần xác nhận trước khi ghi chính thức |

### 1.3. Bệnh án / Chẩn đoán / Cận lâm sàng (PHI — mức bảo mật cao nhất)

| Vai trò | Phạm vi | Read | Create | Update | Lock/Sign-off | Addendum | Ghi chú |
|---|---|---|---|---|---|---|---|
| Lễ tân | None | Không | Không | Không | Không | Không | Tuyệt đối không truy cập |
| Bác sĩ khám chính | Assigned Only | Có | Có | Có (điều kiện) | **Có** | **Có** | Sign-off để khóa; sau khóa chỉ Addendum |
| Bác sĩ khác chuyên khoa | None | Có (điều kiện) | Không | Không | Không | Không | Chỉ khi được mời hội chẩn, có ghi lý do |
| Điều dưỡng | Assigned Only | Có | Có (giới hạn) | Không | Không | Không | Chỉ ghi chú chăm sóc/sinh hiệu |
| Dược sĩ/Thủ kho | None (trừ Dị ứng) | Có (giới hạn) | Không | Không | Không | Không | Chỉ trường Tiền sử dị ứng |
| Quản lý phòng khám | All (giám sát) | Có | Không | Không | Có (điều kiện) | Không | Chỉ quyền **Mở khóa** đặc biệt, ghi Audit Log |
| Bệnh nhân | Own Only | Có | Không | Không | Không | Không | Chỉ xem |
| Trợ lý hành chính y tế (AI) | **None** | **Không** | **Không** | **Không** | **Không** | **Không** | **CẤM TUYỆT ĐỐI, kể cả đọc** |

### 1.4. Đơn thuốc

| Vai trò | Phạm vi | Read | Create | Update | Lock/Sign-off | Addendum | Ghi chú |
|---|---|---|---|---|---|---|---|
| Lễ tân | None | Không | Không | Không | Không | Không | Không truy cập nội dung đơn thuốc |
| Bác sĩ khám chính | Assigned Only | Có | Có | Có (điều kiện) | **Có** | **Có** | Finalize = Sign-off; sau đó chỉ Addendum |
| Bác sĩ khác chuyên khoa | None | Không | Không | Không | Không | Không | Không liên quan nếu không phải bệnh nhân của mình |
| Điều dưỡng | Assigned Only | Có | Không | Không | Không | Không | Để thực hiện/theo dõi y lệnh |
| Dược sĩ/Thủ kho | All (đơn đã thanh toán) | Có | Không | Có (giới hạn) | Không | Không | Chỉ đổi trạng thái FINALIZED→DISPENSED |
| Quản lý phòng khám | All (giám sát) | Có | Không | Không | Không | Không | Chỉ phục vụ giám sát/báo cáo |
| Bệnh nhân | Own Only | Có | Không | Không | Không | Không | Chỉ xem đơn của mình |
| Trợ lý hành chính y tế (AI) | **None** | **Không** | **Không** | **Không** | **Không** | **Không** | **CẤM TUYỆT ĐỐI** |

### 1.5. Tồn kho / Giá vốn

| Vai trò | Phạm vi | Read | Create | Update | Lock/Sign-off | Addendum | Ghi chú |
|---|---|---|---|---|---|---|---|
| Lễ tân | None | Không | Không | Không | Không | Không | Ngoài phạm vi tiếp đón |
| Bác sĩ khám chính | All | Có (giới hạn) | Không | Không | Không | Không | Chỉ xem số lượng tồn, không xem Giá vốn |
| Bác sĩ khác chuyên khoa | All | Có (giới hạn) | Không | Không | Không | Không | Như mọi bác sĩ khi kê đơn |
| Điều dưỡng | None | Không | Không | Không | Không | Không | Ngoài phạm vi điều dưỡng |
| Dược sĩ/Thủ kho | All | Có | Có | Có | Không | Không | Điều chỉnh qua bút toán nhập/xuất, không xóa cứng |
| Quản lý phòng khám | All | Có | Không | Có (giới hạn) | Không | Không | Phê duyệt thay đổi giá vốn/bảng giá |
| Bệnh nhân | None | Không | Không | Không | Không | Không | Không liên quan |
| Trợ lý hành chính y tế (AI) | None | Không | Không | Không | Không | Không | Ngoài phạm vi hỗ trợ hành chính |

---

## 2. Quy tắc Audit Trail

Dựa trên cơ chế Audit Log đã nêu trong nguồn nghiên cứu (Timestamp, ActorID, ActionType, EntityName, OldValue, NewValue), tài liệu này mở rộng thành bộ quy tắc vận hành:

### 2.1. Sự kiện bắt buộc phải ghi log
- Mọi thao tác **Create / Update / Lock(Sign-off) / Addendum / Unlock** trên nhóm dữ liệu PHI (Bệnh án, Đơn thuốc) và PII.
- Mọi lượt **Read** vào nhóm **Bệnh án/Chẩn đoán/Cận lâm sàng** và **Đơn thuốc** — vì đây là PHI, cần truy vết "ai đã xem" chứ không chỉ "ai đã sửa".
- Mọi yêu cầu truy cập **bị từ chối** (lỗi 403 Forbidden) — bao gồm cả trường hợp Trợ lý hành chính y tế cố truy cập nhóm dữ liệu bị cấm.
- Mọi hành động của **Trợ lý hành chính y tế (AI)**, kể cả khi chỉ tạo nháp — gắn nhãn riêng `AI_ASSISTANT_ACTION` để dễ truy vết và tách biệt khỏi hành động của con người.

### 2.2. Cấu trúc bản ghi Audit Log
| Trường | Mô tả |
|---|---|
| Timestamp | Thời điểm thao tác |
| ActorID | Định danh người/hệ thống thực hiện (bao gồm cả AI Assistant) |
| Role | Vai trò tại thời điểm thao tác |
| ActionType | READ / CREATE / UPDATE / LOCK / ADDENDUM / UNLOCK / ACCESS_DENIED |
| EntityName | Tên thực thể (Patient, Encounter, Prescription, Diagnosis...) |
| EntityID | Khóa chính của bản ghi bị tác động |
| OldValue / NewValue | Giá trị trước/sau (áp dụng Data Masking — xem Mục 4) |
| IPAddress | Địa chỉ nguồn gốc yêu cầu |
| Result | SUCCESS / DENIED |

### 2.3. Tính bất biến của Audit Log
> [!IMPORTANT]
> Bản thân Audit Log **không được phép sửa hoặc xóa bởi bất kỳ vai trò nào**, kể cả Admin/Quản lý phòng khám — chỉ được phép **thêm mới (append-only)**. Đây là điều kiện tiên quyết để Audit Log có giá trị làm bằng chứng pháp lý.

> [!WARNING]
> Thời gian lưu trữ tối thiểu của Audit Log theo quy định pháp luật y tế Việt Nam **không có trong nguồn nghiên cứu** → `[Cần xác nhận với chuyên gia y tế/pháp chế]`.

---

## 3. Khóa hồ sơ sau Sign-off & Quy trình Addendum

### 3.1. Quy tắc
- Khi Bác sĩ khám chính bấm **"Hoàn tất khám"**: `Encounter` → `COMPLETED`, `Prescription` liên quan → `FINALIZED`. Đây là hành động **Sign-off**, đồng nghĩa khóa (Lock) nội dung gốc.
- Sau khi khóa: **không ai được sửa đè** nội dung chẩn đoán/y lệnh/đơn thuốc gốc — kể cả chính bác sĩ đã ký.
- Nếu cần bổ sung thông tin (ví dụ: ghi nhận diễn biến sau khám, hiệu chỉnh ghi chú): bác sĩ tạo một bản ghi **Addendum** mới, liên kết tới hồ sơ gốc qua `EntityID`, có Timestamp và ActorID riêng — **không chỉnh sửa trường dữ liệu gốc**.
- Nếu cần sửa trực tiếp nội dung gốc (trường hợp ngoại lệ, ví dụ phát hiện sai sót nghiêm trọng): phải có **Quản lý phòng khám phê duyệt Mở khóa (Unlock)**, thao tác này bắt buộc ghi lý do vào Audit Log; sau khi sửa xong, hồ sơ phải được **Sign-off lại** để khóa lần nữa.

### 3.2. Sơ đồ Sign-off & Addendum

```mermaid
sequenceDiagram
    participant BS as Bác sĩ khám chính
    participant EMR as Hệ thống EMR
    participant AL as Audit Log
    participant QL as Quản lý phòng khám

    BS->>EMR: Hoàn tất khám (Finalize Encounter/Prescription)
    EMR->>EMR: Chuyển Status -> COMPLETED / FINALIZED (Lock)
    EMR->>AL: Ghi log ActionType=LOCK (SIGN_OFF)
    Note over EMR: Hồ sơ đã khóa - không cho Update/Delete nội dung gốc

    alt Cần bổ sung thông tin sau khi đã khóa
        BS->>EMR: Yêu cầu thêm Addendum
        EMR->>EMR: Tạo bản ghi Addendum mới - liên kết EntityID gốc, không sửa đè
        EMR->>AL: Ghi log ActionType=ADDENDUM
    else Cần sửa nội dung gốc (trường hợp ngoại lệ)
        BS->>QL: Yêu cầu mở khóa hồ sơ, nêu lý do
        QL->>EMR: Phê duyệt mở khóa (Unlock)
        EMR->>AL: Ghi log ActionType=UNLOCK - ActorID=QL, Reason
        EMR->>EMR: Status tạm chuyển về IN_PROGRESS
        BS->>EMR: Chỉnh sửa nội dung
        BS->>EMR: Sign-off lại
        EMR->>AL: Ghi log ActionType=LOCK (SIGN_OFF lần 2)
    end

    EMR->>EMR: Status -> COMPLETED/FINALIZED (đã khóa lại)
    EMR-->>BS: Xác nhận hoàn tất
```

> [!WARNING]
> Danh sách đầy đủ các lý do được chấp nhận để Mở khóa (Unlock), cũng như giới hạn thời gian cho phép Addendum sau khi khám (ví dụ: trong 24h hay không giới hạn) **không có trong nguồn nghiên cứu** → `[Cần xác nhận với chuyên gia y tế/pháp chế]`.

---

## 4. Che giấu dữ liệu nhạy cảm (Data Masking)

Áp dụng khi hiển thị dữ liệu PII/PHI cho vai trò chỉ cần xác minh/tham chiếu mà không cần toàn bộ giá trị gốc:

| Trường dữ liệu | Vai trò được xem đầy đủ | Vai trò chỉ xem dạng che (masked) | Gợi ý định dạng che |
|---|---|---|---|
| Số CCCD | Lễ tân, Quản lý phòng khám, Admin | Điều dưỡng, Dược sĩ | Ẩn giữa, chỉ hiện 4 số cuối (ví dụ `0***********1234`) |
| Số thẻ BHYT | Lễ tân, Quản lý phòng khám | Dược sĩ | Ẩn giữa, chỉ hiện mã tỉnh/mã đối tượng đầu và 4 ký tự cuối |
| Nội dung OldValue/NewValue trong Audit Log liên quan PHI | Quản lý phòng khám, Admin có quyền điều tra | Mọi vai trò khác xem log | Chỉ hiển thị loại thay đổi (ví dụ "Đã sửa Chẩn đoán") thay vì nội dung chi tiết |
| Mọi trường PHI đưa vào ngữ cảnh xử lý của **Trợ lý hành chính y tế (AI)** | — (không vai trò nào) | AI Assistant | **Không đưa vào ngữ cảnh AI dưới bất kỳ hình thức nào** — kể cả dạng che, vì AI không có quyền truy cập nhóm Bệnh án/Đơn thuốc (xem Mục 1.3, 1.4) |

> [!IMPORTANT]
> Nguyên tắc riêng cho AI Assistant: **Data Masking không phải là cơ chế để "cho phép AI nhìn thấy ít hơn"** đối với PHI — vì PHI đã bị cấm hoàn toàn (xem Mục 1.3, 1.4). Masking chỉ áp dụng cho các trường PII dùng trong tác vụ hành chính (ví dụ: AI xác nhận đúng bệnh nhân qua 4 số cuối CCCD mà không cần thấy số đầy đủ).

> [!WARNING]
> Định dạng che chính xác (bao nhiêu ký tự hiện/ẩn), và việc có cần che cả Họ tên/Địa chỉ trong một số màn hình báo cáo hay không, **không có trong nguồn nghiên cứu** → `[Cần xác nhận với chuyên gia y tế/pháp chế]`.

---

## 5. Tổng hợp các hạng mục cần xác nhận thêm

| # | Hạng mục | Liên quan Mục |
|---|---|---|
| 1 | Thời gian lưu trữ tối thiểu của Audit Log | 2.3 |
| 2 | Danh sách lý do hợp lệ để Mở khóa (Unlock) hồ sơ | 3.1 |
| 3 | Giới hạn thời gian cho phép tạo Addendum sau khi Sign-off | 3.1 |
| 4 | Định dạng Data Masking chính xác cho từng trường (CCCD, BHYT, Họ tên, Địa chỉ) | 4 |
| 5 | Có cần Masking cho Họ tên/Địa chỉ ở một số màn hình báo cáo thống kê không | 4 |
| 6 | Phạm vi chính xác các trường PII mà Trợ lý hành chính y tế được phép đọc trong từng loại yêu cầu | 1.1, 1.2 |
