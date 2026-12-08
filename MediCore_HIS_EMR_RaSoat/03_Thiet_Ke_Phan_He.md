# Thiết kế & Backlog chi tiết theo Phân hệ — MediCore HIS/EMR

## Phân công vai trò trong nhóm
- **BA**: viết SRS/User Stories, vẽ BPMN, thiết kế wireframe, định nghĩa quy tắc nghiệp vụ & ngoại lệ.
- **Backend Dev**: thiết kế ERD, xây API RESTful, xử lý logic nghiệp vụ, đảm bảo toàn vẹn dữ liệu (transaction), bảo mật & phân quyền.
- **Frontend Dev**: xây component UI, màn hình làm việc, xử lý luồng giao diện, tích hợp API.
- **QC/Tester**: lập test plan, viết test case (happy path, boundary, edge case, negative), chuẩn bị dữ liệu mẫu, thực thi kiểm thử, theo dõi lỗi.

## Sơ đồ 5 phân hệ

```
┌──────────────┬──────────────┬──────────────┬──────────────┐
│ 1. PAM       │ 2. EMR       │ 3. LIS/PACS  │ 4. RCM &     │
│ (Tiếp đón)   │ (Khám bệnh)  │ (Cận lâm sàng│    Pharmacy  │
├──────────────┴──────────────┴──────────────┴──────────────┤
│              5. Admin & Auth (Phân quyền & Log)            │
└──────────────────────────────────────────────────────────┘
```

---

## Phân hệ 1: Tiếp đón & Đặt lịch hẹn (PAM)

**Thực thể dữ liệu**
- `Patients`: PatientID (PK), PatientCode, FullName, DOB, Gender, IdentityCardNo, Phone, Address, EmergencyContact
- `InsuranceCards`: InsuranceID (PK), PatientID (FK), CardNumber, BenefitCode, ValidFrom, ValidTo, RegistrationHospitalCode
- `Appointments`: AppointmentID (PK), PatientID (FK), DoctorID (FK), DepartmentID (FK), AppointmentDate, TimeSlot, Status (PENDING/CONFIRMED/CANCELLED)
- `Encounters`: EncounterID (PK), PatientID (FK), DoctorID (FK), QueueNumber, CheckInTime, Status (WAITING/IN_PROGRESS/COMPLETED/CANCELLED)

**Màn hình chính**
1. Đăng ký & tra cứu bệnh nhân (tìm theo CCCD/mã BN/SĐT; nếu chưa có thì mở form tạo mới).
2. Điều phối & xếp hàng khám (chọn phòng/bác sĩ → cấp số thứ tự tự động → vào hàng đợi).

**Việc cần làm**

| Vai trò | Công việc |
|---|---|
| BA | SRS luồng đăng ký mới/đăng ký lại/đặt lịch trước; wireframe màn hình tiếp đón & cấp số; quy tắc kiểm tra trùng CCCD/BHYT, validate hạn thẻ BHYT |
| Backend | Thiết kế bảng Patients/InsuranceCards/Appointments/Encounters; API tra cứu bệnh nhân, API tạo hồ sơ (tự sinh mã BN), API check-in xếp hàng |
| Frontend | Form đăng ký có validate (SĐT, CCCD 12 số); UI hàng đợi có màu trạng thái (đang khám/chờ khám/đã xong) |
| Tester | Test trùng lặp thông tin bệnh nhân; test biên (ngày sinh tương lai, sai định dạng BHYT, trùng khung giờ bác sĩ) |

---

## Phân hệ 2: Khám bệnh & Bệnh án điện tử (EMR)

**Thực thể dữ liệu**
- `Diagnoses`: DiagnosisID (PK), EncounterID (FK), ICD10Code, DiseaseName, DiagnosisType (PRIMARY/SECONDARY), Notes
- `ServiceOrders`: OrderID (PK), EncounterID (FK), ServiceID (FK), Quantity, UnitPrice, Status (PENDING/PAID/COMPLETED/CANCELLED)
- `Prescriptions`: PrescriptionID (PK), EncounterID (FK), DoctorID (FK), PrescriptionDate, Note, Status (DRAFT/FINALIZED/DISPENSED)
- `PrescriptionDetails`: DetailID (PK), PrescriptionID (FK), MedicineID (FK), Quantity, Dosage, UsageInstruction
- `PatientAllergies`: AllergyID (PK), PatientID (FK), Allergen, Severity

**Màn hình chính**
1. Bàn làm việc bác sĩ: danh sách bệnh nhân chờ khám → chọn bệnh nhân → mở bệnh án.
2. Khám & ra y lệnh (CPOE): nhập triệu chứng/tiền sử → chẩn đoán ICD-10 → chỉ định cận lâm sàng → kê đơn → "Hoàn tất khám & khóa bệnh án".

**Việc cần làm**

| Vai trò | Công việc |
|---|---|
| BA | SRS luồng khám ngoại trú; ma trận kiểm tra dị ứng/tương tác thuốc; mockup màn hình bác sĩ (các tab: thông tin chung → tiền sử → khám bệnh → chỉ định → đơn thuốc) |
| Backend | Thiết kế bảng Diagnoses/ServiceOrders/Prescriptions/PrescriptionDetails/PatientAllergies; API tìm mã ICD-10, API lưu y lệnh CPOE, logic chặn kê thuốc trùng hoạt chất/thuốc gây dị ứng; API khóa bệnh án (Status → COMPLETED) |
| Frontend | Layout bàn làm việc bác sĩ nhiều tab; component tìm & chọn thuốc/dịch vụ có autocomplete; màn hình xem & in đơn thuốc PDF |
| Tester | Test kê quá tồn kho, kê thuốc gây dị ứng; test khóa bệnh án (sau hoàn tất, không sửa/xóa được chẩn đoán hay đơn thuốc) |

---

## Phân hệ 3: Cận lâm sàng & Kết quả (LIS & RIS/PACS)

**Thực thể dữ liệu**
- `LabResults`: LabResultID (PK), OrderID (FK), TestParameterName, ResultValue, ReferenceRange, Unit, IsAbnormal
- `ImagingResults`: ImagingResultID (PK), OrderID (FK), Description, Conclusion, ImageURL, RadiologistID (FK)

**Màn hình chính**
1. Tiếp nhận & nhập kết quả xét nghiệm (nhập chỉ số → tự động cảnh báo nếu bất thường → duyệt trả kết quả).
2. Trả kết quả chẩn đoán hình ảnh (upload ảnh y khoa → nhập mô tả/kết luận → ký duyệt trả về EMR).

**Việc cần làm**

| Vai trò | Công việc |
|---|---|
| BA | SRS quy trình cận lâm sàng; quy định chỉ số xét nghiệm chuẩn & khoảng tham chiếu; mockup bảng nhập kết quả dạng grid và màn xem ảnh |
| Backend | Thiết kế bảng LabResults/ImagingResults; API upload ảnh y khoa; API cập nhật ServiceOrders.Status = COMPLETED; API gắn kết quả vào EMR của bệnh nhân |
| Frontend | Bảng nhập chỉ số hỗ trợ Tab/Enter chuyển ô nhanh; component xem ảnh (phóng to/thu nhỏ/xoay) |
| Tester | Test luồng 2 chiều (bác sĩ chỉ định → KTV trả kết quả → bác sĩ xem ngay trên EMR); test upload sai định dạng/quá dung lượng |

---

## Phân hệ 4: Viện phí & Dược kho (RCM & Pharmacy)

**Thực thể dữ liệu**
- `Invoices`: InvoiceID (PK), EncounterID (FK), TotalAmount, InsurancePaid, PatientPaid, PaymentMethod (CASH/TRANSFER/QR), Status (UNPAID/PAID/REFUNDED)
- `InvoiceDetails`: DetailID (PK), InvoiceID (FK), ItemType (SERVICE/MEDICINE), ItemID (FK), Quantity, UnitPrice, TotalPrice
- `MedicineInventory`: InventoryID (PK), MedicineID (FK), BatchNumber, ExpiryDate, StockQuantity, ImportPrice

**Màn hình chính**
1. Thu ngân & viện phí: tra cứu bệnh nhân → gom chi phí (khám + cận lâm sàng + thuốc) → áp miễn giảm BHYT → sinh QR thanh toán → in hóa đơn.
2. Duyệt & xuất kho dược: danh sách đơn đã thanh toán → dược sĩ kiểm tra → "Xuất thuốc" → trừ kho theo nguyên tắc FIFO (lô hết hạn trước, xuất trước).

**Việc cần làm**

| Vai trò | Công việc |
|---|---|
| BA | Công thức viện phí: `PatientPaid = TotalAmount − InsurancePaid`; quy trình hủy hóa đơn/hoàn tiền; quy tắc trừ kho dược; mockup màn hình thu ngân & kho dược |
| Backend | Thiết kế bảng Invoices/InvoiceDetails/MedicineInventory; API tính viện phí tự động; API sinh mã QR thanh toán; API trừ kho an toàn (dùng transaction tránh race condition); API hủy hóa đơn & hoàn tiền có ghi lý do |
| Frontend | Màn hình thu ngân tính chi tiết từng dòng tiền; hiển thị mã QR động; template hóa đơn & phiếu xuất kho |
| Tester | Test công thức tính tiền và làm tròn số; test concurrent (2 dược sĩ cùng xuất 1 loại thuốc sắp hết — kiểm tra có bị âm kho không); test không cho hủy hóa đơn khi thuốc đã xuất kho |

---

## Phân hệ 5: Quản trị hệ thống & Phân quyền (Admin, Auth & Audit Log)

**Thực thể dữ liệu**
- `Users`: UserID (PK), Username, PasswordHash, FullName, Email, DepartmentID (FK), IsActive
- `Roles`: RoleID (PK), RoleName (RECEPTIONIST/DOCTOR/LAB_TECH/CASHIER/PHARMACIST/ADMIN)
- `Permissions`: PermissionID (PK), PermissionCode (PATIENT_CREATE/EMR_WRITE/INVOICE_CANCEL...)
- `AuditLogs`: LogID (PK), UserID (FK), Action, EntityName, EntityID, OldValue (JSON), NewValue (JSON), IPAddress, Timestamp

**Màn hình chính**
1. Đăng nhập & quản trị phân quyền: quản lý người dùng, gán vai trò và quyền.
2. Nhật ký hệ thống: tra cứu vết thay đổi theo thời gian, người thực hiện, loại hành động.

**Việc cần làm**

| Vai trò | Công việc |
|---|---|
| BA | Ma trận RBAC chi tiết cho các nhóm người dùng; danh mục hành động bắt buộc phải ghi audit log |
| Backend | Đăng nhập JWT/OAuth2; middleware xác thực & phân quyền; tự động ghi audit log khi CREATE/UPDATE/DELETE |
| Frontend | Màn hình login; route guard chặn truy cập trái quyền; UI quản lý user & xem audit log |
| Tester | Test đăng nhập sai mật khẩu nhiều lần; test phân quyền (ví dụ lễ tân gọi API kê đơn → phải trả về 403 Forbidden) |

---

## Bảng tổng hợp phân công theo phân hệ

| Phân hệ | BA | Backend | Frontend | Tester |
|---|---|---|---|---|
| 1. PAM | Workflow tiếp đón, validate CCCD/BHYT | API Patient CRUD, auto-gen mã, Queue API | Form tiếp đón, hàng đợi phòng khám | Test trùng lặp dữ liệu, test biên BHYT |
| 2. EMR | Flow khám bệnh, ICD-10, rule CPOE & dị ứng | API ICD-10, kê đơn CPOE, logic khóa EMR | Workstation bác sĩ, form CPOE, in đơn PDF | Test kê trùng/dị ứng, test khóa EMR |
| 3. LIS/PACS | Spec khoảng tham chiếu XN, flow PACS | API upload ảnh, API cập nhật KQXN về EMR | Form nhập chỉ số XN, component xem ảnh | Test luồng 2 chiều EMR-LIS, test upload file |
| 4. RCM & Pharmacy | Spec tính viện phí/BHYT, rule xuất kho FIFO | API viện phí, QR payment, transaction kho | UI thu ngân, QR code, UI xuất dược | Test công thức tiền, test race condition kho |
| 5. Admin & Audit | Ma trận RBAC, spec audit log | JWT auth, permission middleware, audit log | Màn login, routing guard, UI log viewer | Test truy cập trái phép (403), test security |

## Gợi ý làm việc nhóm hiệu quả
1. Dùng tài liệu Swagger/Postman làm "hợp đồng" API giữa Backend và Frontend — chốt DTO trước khi code.
2. BA làm việc chặt với Tester: viết xong User Story thì review ngay để Tester viết test case, tránh Dev hiểu sai nghiệp vụ.
3. Triển khai theo chiều dọc (vertical slicing): làm xong trọn vẹn một phân hệ (FE + BE + Test) rồi mới sang phân hệ tiếp theo, thay vì làm hết toàn bộ backend rồi mới làm frontend.
