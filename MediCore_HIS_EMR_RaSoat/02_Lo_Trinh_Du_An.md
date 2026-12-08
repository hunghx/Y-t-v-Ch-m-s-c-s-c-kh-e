# Lộ trình Dự án — MediCore HIS/EMR

Lộ trình 8–12 tuần (4–6 sprint), chia làm 3 cấp độ để nhóm dễ phân kỳ công việc.

| Cấp độ | Nội dung chính | Mục tiêu điểm số |
|---|---|---|
| **1 — MVP** (Sprint 1–2) | Master data, Tiếp đón/Hẹn, Khám & EMR, Thu phí & Dược | Điều kiện bắt buộc để **Đạt (Pass)** |
| **2 — Quy tắc nghiệp vụ & Ngoại lệ** (Sprint 3–4) | Ràng buộc an toàn kê đơn, luồng hủy/hoàn trả, RBAC, Audit Log | Điểm **Khá – Giỏi (7.0–8.5)** |
| **3 — Nâng cao** (Sprint 5–6) | BI Dashboard, Import/Export Excel, cảnh báo tự động, tích hợp QR/SMS | Điểm **Xuất sắc (9.0–10.0)** |

## CẤP ĐỘ 1: MVP — Luồng xương sống (Happy Path)

**Mục tiêu:** chạy thông suốt 100% từ đầu đến cuối, không lỗi.

### Dữ liệu gốc cần khởi tạo
- **Bệnh nhân**: mã BN (tự sinh), họ tên, ngày sinh, giới tính, CCCD, số thẻ BHYT, điện thoại, địa chỉ.
- **Danh mục thuốc**: mã thuốc, tên hoạt chất, đơn vị tính, đường dùng, đơn giá.
- **Danh mục dịch vụ khám & cận lâm sàng**: tiền khám, xét nghiệm, chụp X-quang, siêu âm + đơn giá.
- **Cơ cấu tổ chức**: phòng khám, khoa điều trị, danh sách bác sĩ/nhân viên.

### Luồng giao dịch chính (5 bước)
```
[1. Đăng ký/Hẹn] → [2. Tiếp đón/Xếp phòng] → [3. Khám & Ra y lệnh] → [4. Thanh toán viện phí] → [5. Cấp phát thuốc]
```
1. **Đăng ký & Tiếp đón**: lễ tân tiếp nhận bệnh nhân, kiểm tra thẻ BHYT, cấp số thứ tự, gán phòng khám.
2. **Khám bệnh & Y lệnh EMR**: bác sĩ nhập tiền sử, chẩn đoán ICD-10, kê đơn thuốc, chỉ định cận lâm sàng.
3. **Thực hiện cận lâm sàng**: kỹ thuật viên nhận chỉ định, nhập kết quả, trả kết quả về cho bác sĩ.
4. **Thanh toán viện phí**: thu ngân tính tổng chi phí (khám + cận lâm sàng + thuốc), áp BHYT, thu tiền, xuất hóa đơn (trạng thái PAID).
5. **Cấp phát thuốc**: dược sĩ nhận đơn đã thanh toán, hệ thống tự trừ kho, chuyển trạng thái đơn thuốc sang DISPENSED.

## CẤP ĐỘ 2: Quy tắc nghiệp vụ & Ngoại lệ

### Quy tắc ràng buộc an toàn
- **Chống trùng bệnh nhân**: trùng CCCD hoặc BHYT → cảnh báo, yêu cầu dùng lại hồ sơ cũ, không tạo mã mới.
- **Cảnh báo kê đơn an toàn**:
  - Cảnh báo nếu kê 2 thuốc cùng hoạt chất chính trong một đơn.
  - Kiểm tra tiền sử dị ứng, chặn kê thuốc nằm trong danh mục dị ứng của bệnh nhân.
  - Không cho kê vượt quá số lượng tồn kho hiện có.
- **Kiểm soát lịch hẹn**: không cho đặt trùng lịch bác sĩ trong cùng khung giờ (double booking).

### Luồng hủy / hoàn trả
- **Hủy khám & hoàn tiền**: chỉ được hủy khi bác sĩ **chưa khám** (trạng thái Encounter = WAITING) → hệ thống tự tạo phiếu hoàn tiền.
- **Hủy chỉ định cận lâm sàng**: chỉ hoàn tiền khi kỹ thuật viên **chưa nhập kết quả** (Lab Status = PENDING).
- **Khóa bệnh án**: sau khi bác sĩ bấm "Kê đơn & Hoàn tất" → bệnh án chuyển trạng thái CLOSED, không ai được sửa (trừ Trưởng khoa mở khóa).
- **Đơn thuốc đã cấp phát (DISPENSED)**: không được sửa/hủy.

### Phân quyền (RBAC) & Nhật ký hệ thống
- **Lễ tân**: chỉ xem/thêm bệnh nhân, đặt lịch — không xem chẩn đoán, không sửa giá dịch vụ.
- **Bác sĩ**: xem toàn bộ hồ sơ y tế, kê đơn — không sửa viện phí, không thu tiền.
- **Thu ngân**: tạo hóa đơn, thu tiền — không sửa đơn thuốc hay kết quả xét nghiệm.
- **Audit Log** ghi lại mọi thao tác nhạy cảm, gồm: Timestamp, ActorID, ActionType, EntityName, OldValue, NewValue.

## CẤP ĐỘ 3: Tính năng nâng cao

- **BI Dashboard**: số bệnh nhân đang chờ theo thời gian thực, doanh thu theo ngày/tuần/tháng, cơ cấu doanh thu (khám/cận lâm sàng/thuốc); báo cáo xuất-nhập-tồn kho dược (thuốc sắp hết hạn, chạm ngưỡng tồn kho tối thiểu).
- **Import/Export hàng loạt**: import danh mục thuốc/ICD-10 từ Excel kèm kiểm tra lỗi định dạng; export hồ sơ bệnh án ra PDF hoặc XML/HL7.
- **Tích hợp bên thứ ba**: sinh mã QR thanh toán viện phí động; gửi SMS/Email nhắc lịch hẹn và trả kết quả; mô phỏng ký số điện tử (chữ ký số/RSA) cho bệnh án trước khi lưu trữ.

## Phân công theo vai trò qua từng cấp độ

| Vai trò | Cấp độ 1 (MVP) | Cấp độ 2 (Quy tắc & Ngoại lệ) | Cấp độ 3 (Nâng cao) |
|---|---|---|---|
| **BA** | Vẽ BPMN luồng khám chính; viết User Stories cho Tiếp đón, EMR, Viện phí | Lập ma trận RBAC; viết quy tắc nghiệp vụ & ngoại lệ | Thiết kế wireframe dashboard; spec cho Import Excel & QR Payment |
| **Dev** | Thiết kế ERD; viết API CRUD Bệnh nhân, Khám bệnh, Kê đơn, Viện phí | Viết middleware Auth/RBAC; xử lý tương tác thuốc, hủy/hoàn tiền, audit log | Tích hợp thư viện chart, export PDF/Excel, API QR/SMS |
| **Tester** | Test case luồng Happy Path | Kiểm thử biên (boundary), ngoại lệ, phân quyền | Kiểm thử tải khi import dữ liệu lớn; kiểm thử tích hợp QR |
