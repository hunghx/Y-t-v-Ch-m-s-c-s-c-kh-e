Chào các bạn\! Với vai trò là **Giảng viên hướng dẫn đồ án kiêm Kiến trúc sư giải pháp (Solution Architect)**, tôi xin bóc tách Bộ khung dự án **MediCore HIS/EMR** thành danh sách công việc (Backlog) chi tiết, cụ thể hóa theo từng phân hệ (Subsystems) và phân công rõ ràng cho 4 vai trò trong nhóm sinh viên: **BA**, **Backend Dev**, **Frontend Dev**, và **QC/Tester**.

### CƠ CẤU PHÂN CÔNG THEO VAI TRÒ (ROLE RESPONSIBILITIES)

Trước khi đi vào từng phân hệ, từng thành viên trong nhóm cần nắm rõ phạm vi trách nhiệm của mình:

* **BA (Business Analyst):** Viết tài liệu đặc tả (SRS/User Stories), vẽ sơ đồ quy trình (BPMN), thiết kế Giao diện mẫu (Figma Mockup), định nghĩa các quy tắc nghiệp vụ (Business Rules) và kịch bản Ngoại lệ (Edge Cases).  
* **Backend Dev (BE):** Thiết kế mô hình dữ liệu (ERD/Entities), xây dựng RESTful APIs, viết Logic xử lý nghiệp vụ, đảm bảo tính toàn vẹn dữ liệu (Transactions), bảo mật và phân quyền (Auth/RBAC).  
* **Frontend Dev (FE):** Xây dựng bộ thành phần UI (Component Library), phát triển các màn hình làm việc (Workstation Layouts), xử lý luồng giao diện (Screen Flow/State Management) và tích hợp API với Backend.  
* **QC/Tester:** Lập Test Plan, viết bộ Test Cases (Happy Path, Boundary, Edge Cases, Negative), chuẩn bị dữ liệu mẫu (Test Data), thực thi kiểm thử và theo dõi lỗi (Bug Tracking).

### CHI TIẾT ĐẦU VIỆC TỪNG PHÂN HỆ (MODULE BREAKDOWN)

\+---------------------------------------------------------------------------------------+  
\|                   HỆ THỐNG PHẦN MỀM QUẢN LÝ Y TẾ MEDICORE (HIS/EMR)                   \|  
\+-------------------+-------------------+-------------------+---------------------------+  
\| 1\. PAM (Tiếp đón) \| 2\. EMR (Khám bệnh)\| 3\. LIS/PACS (CLS) \| 4\. RCM & Pharmacy         \|  
\+-------------------+-------------------+-------------------+---------------------------+  
\| \- Entities:       \| \- Entities:       \| \- Entities:       \| \- Entities:               \|  
\|   Patients,       \|   Encounters,     \|   ServiceOrders,  \|   Invoices,               \|  
\|   Appointments... \|   Prescriptions.. \|   LabResults...   \|   MedicineInventory...    \|  
\| \- Screens:        \| \- Screens:        \| \- Screens:        \| \- Screens:                \|  
\|   Registration,   \|   Doctor          \|   Lab/Radiology   \|   Cashier Billing,        \|  
\|   Queue Scheduling\|   Workstation     \|   Workstation     \|   Pharmacy Dispensing     \|  
\+-------------------+-------------------+-------------------+---------------------------+  
\|                         5\. ADMIN & AUTH (Phân quyền & Log)                            \|  
\+---------------------------------------------------------------------------------------+

#### PHÂN HỆ 1: TIẾP ĐÓN & ĐẶT LỊCH HẸN (PATIENT ADMINISTRATION & SCHEDULING \- PAM)

##### 1\. Thực thể dữ liệu chính (Core Entities)

* Patients (Bệnh nhân): PatientID (PK), PatientCode, FullName, DOB, Gender, IdentityCardNo (CCCD), Phone, Address, EmergencyContact.  
* InsuranceCards (Thẻ BHYT): InsuranceID (PK), PatientID (FK), CardNumber, BenefitCode, ValidFrom, ValidTo, RegistrationHospitalCode.  
* Appointments (Lịch hẹn): AppointmentID (PK), PatientID (FK), DoctorID (FK), DepartmentID (FK), AppointmentDate, TimeSlot, Status (PENDING, CONFIRMED, CANCELLED).  
* Encounters (Lượt khám): EncounterID (PK), PatientID (FK), DoctorID (FK), QueueNumber, CheckInTime, Status (WAITING, IN\_PROGRESS, COMPLETED, CANCELLED).

##### 2\. Luồng màn hình chính (Screen Flows)

1. **Màn hình Đăng ký & Tra cứu Bệnh nhân (Patient Registration & Search):** Cho phép tìm kiếm bệnh nhân qua CCCD/Mã BN/Số ĐT. Nếu chưa có ➔ Mở Form tạo mới hồ sơ bệnh nhân và thông tin thẻ BHYT.  
2. **Màn hình Điều phối & Xếp hàng Khám (Queue Management Workstation):** Chọn phòng khám/bác sĩ ➔ Hệ thống cấp số thứ tự tự động ➔ Đẩy bệnh nhân vào danh sách hàng đợi (Waiting Queue) của phòng khám tương ứng.

##### 3\. Phân công chi tiết theo vai trò

* **BA:**  
* Viết SRS cho luồng đăng ký khám mới, đăng ký lại và đặt lịch trước.  
* Thiết kế Figma Wireframe cho Màn hình Tiếp đón & Màn hình Cấp số thứ tự.  
* Quy định Business Rule: Kiểm tra trùng lặp CCCD/BHYT; Validate hạn thẻ BHYT.  
* **Backend Dev:**  
* Thiết kế các bảng Patients, InsuranceCards, Appointments, Encounters.  
* Viết API Tra cứu Bệnh nhân (Search/Filter), API Tạo hồ sơ (Auto-gen Mã BN BN-YYYYMMDD-XXXX), API Check-in xếp hàng.  
* **Frontend Dev:**  
* Dựng Form Đăng ký bệnh nhân với validation client (Số điện thoại, CCCD 12 số).  
* Dựng UI Danh sách hàng đợi phòng khám với trạng thái Color-coded (Đang khám, Chờ khám, Đã xong).  
* **QC/Tester:**  
* Lập Test Case kiểm thử trùng lặp thông tin bệnh nhân.  
* Kiểm thử biên (Boundary): Nhập ngày sinh tương lai, nhập sai định dạng thẻ BHYT, đặt lịch trùng khung giờ bác sĩ.

#### PHÂN HỆ 2: KHÁM BỆNH & BỆNH ÁN ĐIỆN TỬ (CLINICAL CORE & EMR)

##### 1\. Thực thể dữ liệu chính (Core Entities)

* Diagnoses (Chẩn đoán ICD-10): DiagnosisID (PK), EncounterID (FK), ICD10Code, DiseaseName, DiagnosisType (PRIMARY, SECONDARY), Notes.  
* ServiceOrders (Chỉ định Cận lâm sàng): OrderID (PK), EncounterID (FK), ServiceID (FK), Quantity, UnitPrice, Status (PENDING, PAID, COMPLETED, CANCELLED).  
* Prescriptions (Đơn thuốc): PrescriptionID (PK), EncounterID (FK), DoctorID (FK), PrescriptionDate, Note, Status (DRAFT, FINALIZED, DISPENSED).  
* PrescriptionDetails (Chi tiết đơn thuốc): DetailID (PK), PrescriptionID (FK), MedicineID (FK), Quantity, Dosage (Liều dùng), UsageInstruction (Cách dùng: Sáng/Trưa/Chiều/Tối).  
* PatientAllergies (Tiền sử dị ứng): AllergyID (PK), PatientID (FK), Allergen (Tác nhân dị ứng/Hoạt chất), Severity.

##### 2\. Luồng màn hình chính (Screen Flows)

1. **Bàn làm việc Bác sĩ (Doctor Workstation Dashboard):** Hiển thị danh sách bệnh nhân chờ khám trong ngày ➔ Chọn bệnh nhân ➔ Mở Hồ sơ bệnh án điện tử.  
2. **Màn hình Khám & Ra Y lệnh CPOE (EMR & Clinical Order Entry):** Nhập triệu chứng, tiền sử ➔ Ghi chẩn đoán ICD-10 ➔ Chỉ định Xét nghiệm/X-quang ➔ Kê đơn thuốc ➔ Nút "Hoàn tất khám & Khóa bệnh án".

##### 3\. Phân công chi tiết theo vai trò

* **BA:**  
* Viết SRS luồng khám ngoại trú; Ma trận kiểm tra dị ứng và tương tác thuốc.  
* Thiết kế Mockup Màn hình Bác sĩ (Tabs: Thông tin chung ➔ Tiền sử ➔ Khám bệnh ➔ Chỉ định ➔ Đơn thuốc).  
* **Backend Dev:**  
* Thiết kế các bảng Diagnoses, ServiceOrders, Prescriptions, PrescriptionDetails, PatientAllergies.  
* Viết API Search gợi ý mã ICD-10; API Lưu y lệnh CPOE; Logic chặn kê thuốc trùng hoạt chất hoặc thuốc nằm trong danh mục dị ứng của bệnh nhân.  
* Viết API Khóa bệnh án (Encounter Status \-\> COMPLETED) chặn sửa đổi dữ liệu.  
* **Frontend Dev:**  
* Dựng Layout Bàn làm việc Bác sĩ đa tab.  
* Xây dựng Component Tìm kiếm & Chọn thuốc/Dịch vụ cận lâm sàng có Autocomplete (Gõ đến đâu gợi ý đến đó).  
* Render Màn hình xem & In đơn thuốc PDF chuẩn Bộ Y tế.  
* **QC/Tester:**  
* Viết Test Cases kiểm thử việc kê quá số lượng tồn kho, kê thuốc dị ứng.  
* Kiểm thử luồng Khóa bệnh án: Xác nhận sau khi hoàn tất khám, Bác sĩ không thể sửa/xóa chẩn đoán hay đơn thuốc.

#### PHÂN HỆ 3: CẬN LÂM SÀNG & KẾT QUẢ (LIS & RIS/PACS SIMULATION)

##### 1\. Thực thể dữ liệu chính (Core Entities)

* LabResults (Kết quả Xét nghiệm): LabResultID (PK), OrderID (FK), TestParameterName (Tên chỉ số), ResultValue (Giá trị), ReferenceRange (Khoảng tham chiếu), Unit (Đơn vị), IsAbnormal (Boolean).  
* ImagingResults (Kết quả Chẩn đoán hình ảnh): ImagingResultID (PK), OrderID (FK), Description (Mô tả tổn thương), Conclusion (Kết luận), ImageURL (Đường dẫn file ảnh DICOM/PNG), RadiologistID (FK).

##### 2\. Luồng màn hình chính (Screen Flows)

1. **Màn hình Tiếp nhận & Nhập kết quả Xét nghiệm (Lab Workstation):** Danh sách bệnh nhân có chỉ định xét nghiệm ➔ Nhập chỉ số xét nghiệm ➔ Hệ thống tự động cảnh báo chỉ số bất thường ➔ Duyệt trả kết quả.  
2. **Màn hình Trả kết quả Chẩn đoán hình ảnh (Radiology Workstation):** Xem thông tin chỉ định X-quang/Siêu âm ➔ Upload file ảnh y khoa ➔ Nhập mô tả & kết luận ➔ Ký duyệt trả kết quả về EMR.

##### 3\. Phân công chi tiết theo vai trò

* **BA:**  
* Viết SRS cho quy trình Cận lâm sàng; Quy định các chỉ số xét nghiệm tiêu chuẩn và khoảng tham chiếu.  
* Thiết kế Mockup Màn hình nhập kết quả Xét nghiệm dạng bảng grid và Màn hình xem ảnh PACS.  
* **Backend Dev:**  
* Thiết kế bảng LabResults, ImagingResults.  
* Viết API Upload file ảnh y khoa (lưu trữ Cloud/Local Storage); API cập nhật trạng thái chỉ định ServiceOrders.Status \= COMPLETED.  
* API đính kèm kết quả cận lâm sàng tự động vào hồ sơ EMR của Bệnh nhân.  
* **Frontend Dev:**  
* Dựng bảng nhập chỉ số xét nghiệm cho phép ấn Tab/Enter chuyển ô nhanh.  
* Dựng Component xem file ảnh y khoa (hỗ trợ phóng to, thu nhỏ, xoay ảnh cơ bản).  
* **QC/Tester:**  
* Kiểm thử luồng dữ liệu hai chiều: Bác sĩ chỉ định ➔ KTV nhận chỉ định ➔ KTV trả kết quả ➔ Bác sĩ xem được kết quả ngay lập tức trên EMR.  
* Kiểm thử Upload file: Upload file không đúng định dạng (exe, txt), upload file quá dung lượng cho phép.

#### PHÂN HỆ 4: VIỆN PHÍ & DƯỢC KHO (HOSPITAL BILLING & PHARMACY DISPENSING)

##### 1\. Thực thể dữ liệu chính (Core Entities)

* Invoices (Hóa đơn Viện phí): InvoiceID (PK), EncounterID (FK), TotalAmount (Tổng tiền gốc), InsurancePaid (BHYT chi trả), PatientPaid (Bệnh nhân trả), PaymentMethod (CASH, TRANSFER, QR), Status (UNPAID, PAID, REFUNDED).  
* InvoiceDetails (Chi tiết hóa đơn): DetailID (PK), InvoiceID (FK), ItemType (SERVICE, MEDICINE), ItemID (FK), Quantity, UnitPrice, TotalPrice.  
* MedicineInventory (Kho thuốc): InventoryID (PK), MedicineID (FK), BatchNumber (Số lô), ExpiryDate (Hạn dùng), StockQuantity (Tồn kho), ImportPrice.

##### 2\. Luồng màn hình chính (Screen Flows)

1. **Màn hình Thu ngân & Viện phí (Cashier Billing Station):** Tra cứu bệnh nhân ➔ Hệ thống tự động gom toàn bộ chi phí (Tiền khám \+ Cận lâm sàng \+ Đơn thuốc) ➔ Áp tỷ lệ miễn giảm BHYT ➔ Sinh mã QR thanh toán ➔ In hóa đơn.  
2. **Màn hình Duyệt & Xuất kho Dược (Pharmacy Dispensing Station):** Danh sách đơn thuốc đã thanh toán viện phí ➔ Dược sĩ kiểm tra đơn ➔ Ấn "Xuất thuốc" ➔ Hệ thống tự động trừ kho dược theo nguyên tắc FIFO (Lô hết hạn trước xuất trước).

##### 3\. Phân công chi tiết theo vai trò

* **BA:**  
* Viết SRS công thức tính viện phí chuẩn: PatientPaid \= TotalAmount \- InsurancePaid.  
* Viết quy trình Hủy hóa đơn/Hoàn tiền (Refund Workflow) và quy tắc trừ kho Dược.  
* Thiết kế Mockup Màn hình Thu ngân và Màn hình Kho dược.  
* **Backend Dev:**  
* Thiết kế các bảng Invoices, InvoiceDetails, MedicineInventory.  
* Viết API tính tiền Viện phí tự động; API tích hợp sinh mã VietQR Payment; API trừ tồn kho dược an toàn (sử dụng DB Transaction để tránh Race Condition).  
* Viết API Hủy hóa đơn & Hoàn tiền có ghi lý do.  
* **Frontend Dev:**  
* Dựng Màn hình Thu ngân tính toán chi tiết từng dòng tiền.  
* Integrates thư viện hiển thị mã QR Code thanh toán động.  
* Render template Hóa đơn thanh toán viện phí & Phiếu xuất kho thuốc.  
* **QC/Tester:**  
* Test Case kiểm thử tính chính xác của công thức tính tiền và làm tròn số.  
* Test Concurrent Testing: 2 dược sĩ cùng duyệt xuất 1 loại thuốc sắp hết hàng xem có bị âm kho hay không.  
* Test Case luồng hủy hóa đơn: Xác nhận không cho phép hủy khi thuốc đã xuất kho.

#### PHÂN HỆ 5: QUẢN TRỊ HỆ THỐNG & PHÂN QUYỀN (SYSTEM ADMIN, AUTH & AUDIT LOG)

##### 1\. Thực thể dữ liệu chính (Core Entities)

* Users (Nghệ sĩ/Nhân viên): UserID (PK), Username, PasswordHash, FullName, Email, DepartmentID (FK), IsActive (Boolean).  
* Roles (Vai trò): RoleID (PK), RoleName (RECEPTIONIST, DOCTOR, LAB\_TECH, CASHIER, PHARMACIST, ADMIN).  
* Permissions (Quyền): PermissionID (PK), PermissionCode (PATIENT\_CREATE, EMR\_WRITE, INVOICE\_CANCEL...).  
* AuditLogs (Nhật ký): LogID (PK), UserID (FK), Action, EntityName, EntityID, OldValue (JSON), NewValue (JSON), IPAddress, Timestamp.

##### 2\. Luồng màn hình chính (Screen Flows)

1. **Màn hình Đăng nhập & Quản trị Phân quyền (Auth & RBAC Admin):** Đăng nhập hệ thống ➔ Quản lý danh sách người dùng, gán Vai trò (Role) và Phân quyền (Permission).  
2. **Màn hình Nhật ký Hệ thống (Audit Log Viewer):** Tra cứu vết thay đổi dữ liệu theo thời gian, người thực hiện và loại hành động.

##### 3\. Phân công chi tiết theo vai trò

* **BA:** Ma trận phân quyền RBAC chi tiết cho 6 nhóm người dùng; Spec danh mục các hành động bắt buộc phải ghi Audit Log.  
* **Backend Dev:** Đăng nhập JWT/OAuth2; Middleware xác thực & phân quyền APIs; AOP Interceptor tự động ghi Audit Log khi có thao tác CREATE, UPDATE, DELETE.  
* **Frontend Dev:** Màn hình Login; Guard Route chặn người dùng truy cập màn hình không có quyền; UI Quản lý User & Audit Log.  
* **QC/Tester:** Test Case đăng nhập sai mật khẩu quá 5 lần; Test phân quyền (Ví dụ: Lễ tân cố tình gọi API Kê đơn thuốc ➔ Trả về 403 Forbidden).

### BẢNG MA TRẬN TỔNG HỢP PHÂN CÔNG NĂNG LỰC (ASSIGNMENT SUMMARY MATRIX)

Phân hệ / Subsystem,Đóng góp chính của BA,Đóng góp chính của Backend Dev,Đóng góp chính của Frontend Dev,Đóng góp chính của QC/Tester  
1\. PAM (Tiếp đón & Lịch hẹn),"Workflow Tiếp đón, Validate CCCD/BHYT","API Patient CRUD, Auto-gen Code, Queue API","Form Tiếp đón, Hàng đợi Phòng khám","Test trùng lặp dữ liệu, Test biên BHYT"  
2\. EMR (Khám & Bệnh án),"Flow Khám bệnh, ICD-10, Rule CPOE & Dị ứng","API ICD-10, Kê đơn CPOE, Logic Khóa EMR","Workstation Bác sĩ, Form CPOE, In Đơn PDF","Test kê trùng/dị ứng, Test khóa EMR"  
3\. LIS/PACS (Cận lâm sàng),"Spec khoảng tham chiếu XN, Flow PACS","API Upload Ảnh, API Cập nhật KQXN về EMR","Form nhập chỉ số XN, Component xem ảnh DICOM","Test luồng 2 chiều EMR-LIS, Test Upload File"  
4\. RCM & Pharmacy (Viện phí/Dược),"Spec Tính Viện phí/BHYT, Rule Xuất Kho FIFO","API Viện phí, QR Payment, Transaction Kho Dược","UI Thu ngân Viện phí, QR Code, UI Xuất Dược","Test công thức tiền, Test Race Condition Kho"  
5\. Admin & Audit Log,"Ma trận Phân quyền RBAC, Spec Audit Log","JWT Auth, Permission Middleware, Audit Log AOP","Màn hình Login, Routing Guard, UI Log Viewer","Test truy cập trái phép (403), Test Security"  
💡 **Lời khuyên từ Solution Architect để nhóm làm việc hiệu quả:**

1. **Dùng Swagger/Postman Document làm hợp đồng:** Backend Dev và Frontend Dev cần chốt danh sách DTO/API Contract với nhau trước khi viết code.  
2. **BA làm việc chặt chẽ với Tester:** BA viết User Story xong phải review ngay với Tester để viết Test Case, tránh việc Dev hiểu sai nghiệp vụ.  
3. **Ưu tiên hoàn thành theo từng phân hệ (Vertical Slicing):** Đừng làm 100% Backend rồi mới làm Frontend. Hãy dồn lực làm xong dứt điểm Phân hệ 1 (PAM) cả FE \+ BE \+ Test, sau đó mới gối đầu sang Phân hệ 2 (EMR).

📊 Bảng phân công chi tiết này đã sẵn sàng để nhóm sinh viên nhập thẳng vào các công cụ quản lý dự án như **Jira, Trello hoặc GitHub Projects** để bắt đầu Sprint 1\!  
Các bạn có cần tôi hỗ trợ viết mẫu một **Tài liệu API Specification (RESTful Endpoints \+ Request/Response JSON Payload)** cho Phân hệ Tiếp đón hoặc Khám bệnh không?  
