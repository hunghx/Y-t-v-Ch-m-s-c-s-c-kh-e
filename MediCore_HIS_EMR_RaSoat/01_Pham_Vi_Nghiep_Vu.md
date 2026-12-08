# Phạm vi Nghiệp vụ — MediCore HIS/EMR

## 1. Nhóm phân hệ lõi (bắt buộc phải có trong đồ án)

Đây là nhóm tính năng phổ biến ở hầu hết các hệ thống quản lý bệnh viện thương mại. Nhóm sinh viên **bắt buộc** thiết kế CSDL và API cho các phân hệ này:

1. **Tiếp đón & Đặt lịch hẹn (Patient Admin & Scheduling)** — tiếp nhận thông tin bệnh nhân, thẻ BHYT/bảo hiểm, xếp lịch khám, check-in/check-out, phân phòng khám.
2. **Hồ sơ Bệnh án điện tử (EMR/EHR Clinical Core)** — màn hình làm việc bác sĩ, ghi nhận tiền sử, diễn biến lâm sàng, chẩn đoán ICD-10, ra chỉ định và kê đơn.
3. **Quản lý Viện phí & Doanh thu (Billing/RCM)** — tính chi phí khám chữa bệnh, khấu trừ BHYT/bảo hiểm, thu tạm ứng, xuất hóa đơn.
4. **Quản lý Dược & Đơn thuốc (Pharmacy & e-Prescribing)** — tiếp nhận đơn thuốc điện tử, kiểm tra tồn kho, cấp phát thuốc, quản lý nhập-xuất-tồn.
5. **Cổng thông tin Bệnh nhân (Patient Portal)** — bệnh nhân đăng nhập xem lịch sử khám, kết quả xét nghiệm, lịch hẹn, nhận thông báo/nhắc lịch.
6. **Xét nghiệm & Chẩn đoán hình ảnh (LIS/PACS)** — nhận chỉ định từ EMR, cập nhật trạng thái thực hiện, trả kết quả xét nghiệm và hình ảnh.

### Đầu ra cụ thể cho sinh viên
- Màn hình tiếp đón + API tạo Hồ sơ bệnh nhân & Phiếu hẹn khám.
- Luồng tạo Bệnh án (Encounter) + lưu y lệnh kê đơn (CPOE).
- Module tính hóa đơn, tách dòng tiền Bệnh nhân trả / Bảo hiểm chi trả.
- Module Danh mục thuốc + Quản lý kho.
- API nhận/trả kết quả xét nghiệm + lưu trữ link ảnh y khoa.
- Giao diện xem thông tin dành riêng cho vai trò Bệnh nhân.

## 2. Nhóm tính năng mở rộng (không bắt buộc — chọn 1 để làm điểm nhấn)

Các hệ thống lớn thường chỉ có một vài tính năng "đặc trưng" riêng, không phổ biến ở mọi nơi. Nhóm sinh viên có thể **chọn 1 tính năng** dưới đây làm điểm nhấn công nghệ cho đồ án:

- **Lịch hẹn thông minh bằng AI**: tự động quét danh sách chờ, gợi ý lấp chỗ trống khi có người hủy lịch.
- **Dự đoán chi phí & kiểm tra lỗi hóa đơn tự động**: tự động rà lỗi mã hóa dịch vụ/ICD-10 trước khi xuất hóa đơn, dự đoán số tiền bệnh nhân phải trả ngay khi tiếp đón.
- **Phân hệ chuyên khoa sâu**: luồng nghiệp vụ riêng cho Phẫu thuật, Cấp cứu, Sản khoa, Ung bướu...
- **Ký số bệnh án điện tử & liên thông cổng BHYT/Bộ Y tế**: số hóa bệnh án, tích hợp chữ ký số có giá trị pháp lý, xuất dữ liệu liên thông.
- **Quản trị chuỗi cung ứng y tế**: quản lý mua sắm, vật tư, thiết bị ở quy mô doanh nghiệp.
- **Mô hình trạm y tế xã/phường & phòng khám gia đình**: mở rộng ra ngoài phạm vi một bệnh viện trung tâm.

## 3. Ma trận Vai trò người dùng (Actors) dùng cho thiết kế phân quyền RBAC

| Nhóm | Vai trò | Quyền hạn chính |
|---|---|---|
| Hành chính | Nhân viên Lễ tân / Đặt lịch | Đăng ký bệnh nhân, tra cứu BHYT, xếp lịch hẹn, check-in |
| Lâm sàng | Bác sĩ | Xem lịch sử bệnh án, khám bệnh, chẩn đoán ICD-10, ra y lệnh, kê đơn, ký số EMR |
| Lâm sàng | Điều dưỡng | Tiếp nhận bệnh nhân tại phòng khám, đo chỉ số sinh tồn, thực hiện y lệnh chăm sóc |
| Cận lâm sàng | Kỹ thuật viên Xét nghiệm/Hình ảnh | Tiếp nhận mẫu/chỉ định, chạy máy, nhập/duyệt kết quả, tải file ảnh |
| Tài chính | Dược sĩ | Tiếp nhận đơn thuốc, kiểm tra liều dùng/tương tác, xuất kho, cấp phát |
| Tài chính | Thu ngân / Billing | Quản lý tạm ứng, tính chi phí, áp giá BHYT, xuất hóa đơn |
| Khách hàng | Người bệnh (Patient) | Đăng nhập Cổng thông tin, xem lịch hẹn, đơn thuốc, kết quả cận lâm sàng |
| Quản trị | Quản trị viên hệ thống | Quản lý người dùng, phân quyền (RBAC), cấu hình danh mục y tế |

## 4. Gợi ý sử dụng cho từng vai trò trong nhóm
- **BA**: dùng mục 1 (6 phân hệ lõi) làm phạm vi chính cho tài liệu SRS và sơ đồ BPMN.
- **Dev**: thiết kế CSDL với bảng Users phân quyền theo vai trò (Actor), cùng các bảng thực thể lõi (Patients, Encounters, Orders, Prescriptions, Invoices).
- **Tester**: xây dựng bộ test kiểm thử luồng xuyên suốt qua các vai trò: Lễ tân (đăng ký) → Bác sĩ (khám & chỉ định) → KTV (trả kết quả) → Bác sĩ (kê đơn) → Thu ngân (thu tiền) → Dược sĩ (cấp thuốc).
