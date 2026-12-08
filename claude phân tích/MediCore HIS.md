Chào các bạn\! Với vai trò là **Giảng viên hướng dẫn đồ án kiêm Kiến trúc sư giải pháp (Solution Architect)**, tôi đã tổng hợp toàn bộ phân tích nghiệp vụ từ các hệ thống y tế thương mại lớn như **Epic EHR** 1, 2, **athenaOne** 3, 4, **Oracle Health** 5, 6, **FPT.eHospital** 7 và **VNPT Healthcare** 8, 9 để đóng gói thành **Bộ đề bài & Nghiệp vụ chuẩn cho Đồ án Sinh viên** (Dự án: **Hệ thống Quản lý Khám chữa bệnh & Bệnh án điện tử \- MediCore HIS/EMR**).  
Đề bài này được thiết kế theo lộ trình **8–12 tuần (4–6 Sprints)**, phân chia làm **3 Cấp độ rõ ràng** để các nhóm dễ dàng phân kỳ triển khai, đảm bảo từ luồng cơ bản đến các quy tắc thực tế phức tạp.

### TỔNG QUAN ĐỀ BÀI: HỆ THỐNG MEDICORE HIS/EMR

\+-----------------------------------------------------------------------------------+  
\|               LỘ TRÌNH PHÁT TRIỂN DỰ ÁN HỌC KỲ (AGILE ROADMAP 8-12 TUẦN)          \|  
\+-------------------+-----------------------------------+---------------------------+  
\|  CẤP ĐỘ 1: MVP    \|  CẤP ĐỘ 2: BUSINESS RULES & EDGES \|  CẤP ĐỘ 3: ADVANCED & BI  \|  
\|  (Sprint 1 & 2\)   \|  (Sprint 3 & 4\)                   \|  (Sprint 5 & 6\)           \|  
\+-------------------+-----------------------------------+---------------------------+  
\| \- Master Data     \| \- Ràng buộc an toàn y tế/Kê đơn   \| \- BI Dashboards & Báo cáo \|  
\| \- Tiếp đón/Hẹn    \| \- Luồng Hủy / Hoàn trả viện phí   \| \- Import/Export Excel     \|  
\| \- Khám & EMR      \| \- Ma trận Phân quyền RBAC         \| \- Cảnh báo tự động        \|  
\| \- Thu phí & Dược  \| \- Lịch sử thay đổi (Audit Log)    \| \- Tích hợp QR Payment/SMS \|  
\+-------------------+-----------------------------------+---------------------------+

### CẤP ĐỘ 1: MVP \- LUỒNG XƯƠNG SỐNG (BACKBONE FLOW)

**Mục tiêu:** Phải chạy thông suốt 100% từ đầu đến cuối không lỗi (Happy Path). Đây là điều kiện bắt buộc để **Đạt (Pass)** đồ án.

#### 1\. Khởi tạo dữ liệu gốc (Master Data Management)

* **Quản lý Bệnh nhân (Patient):** Mã bệnh nhân (Auto-gen), Họ tên, Ngày sinh, Giới tính, Số CCCD, Số thẻ BHYT, Điện thoại, Địa chỉ.  
* **Danh mục Thuốc & Cận lâm sàng (Catalog):**  
* Danh mục thuốc (Mã thuốc, Tên hoạt chất, Đơn vị tính, Đường dùng, Đơn giá).  
* Danh mục Dịch vụ khám & Cận lâm sàng (Tiền khám, Xét nghiệm máu, Chụp X-quang, Siêu âm \+ Đơn giá).  
* **Danh mục Cơ cấu tổ chức:** Phòng khám, Khoa điều trị, Danh sách Bác sĩ/Nhân viên.

#### 2\. Luồng giao dịch chính End-to-End (Core Transactional Workflow)

Luồng xử lý dữ liệu trải qua 5 bước nối tiếp nhau:  
\[1. Đăng ký/Hẹn\] ➔ \[2. Tiếp đón/Xếp phòng\] ➔ \[3. Khám & Ra y lệnh\] ➔ \[4. Thanh toán Viện phí\] ➔ \[5. Cấp phát thuốc\]

* **Bước 1 — Đăng ký & Tiếp đón (Patient Admin):** Nhân viên lễ tân tiếp nhận bệnh nhân (hoặc tạo lịch hẹn), kiểm tra thẻ BHYT, cấp phiếu khám có số thứ tự và gán vào phòng khám của bác sĩ (tham chiếu *Cadence/Prelude* của Epic 1, 2 và *athenaCollector* 3, 10).  
* **Bước 2 — Khám bệnh & Y lệnh EMR (Clinical Core):** Bác sĩ mở màn hình khám, nhập tiền sử, ghi nhận chẩn đoán theo mã **ICD-10**, kê đơn thuốc điện tử và chỉ định cận lâm sàng (Xét nghiệm/X-quang) (tham chiếu *EpicCare* 2, *PowerChart* của Oracle Health 5 và *VNPT EMR* 8).  
* **Bước 3 — Thực hiện Cận lâm sàng (LIS/PACS Simulation):** Kỹ thuật viên tiếp nhận chỉ định, nhập kết quả xét nghiệm/chụp chiếu và trả kết quả về màn hình của Bác sĩ (tham chiếu *VNPT LIS & RIS/PACS* 11, 12).  
* **Bước 4 — Thanh toán Viện phí (Hospital Billing):** Thu ngân tính tổng chi phí (Khám \+ Cận lâm sàng \+ Thuốc), áp tỷ lệ miễn giảm/BHYT, thu tiền mặt/chuyển khoản và xuất hóa đơn (Invoice) trạng thái PAID.  
* **Bước 5 — Xuất kho & Cấp phát thuốc (Pharmacy Dispensing):** Dược sĩ tiếp nhận đơn thuốc đã thanh toán, hệ thống tự động trừ tồn kho dược và chuyển trạng thái đơn thuốc sang DISPENSED (Hoàn tất lượt khám).

### CẤP ĐỘ 2: NGHIỆP VỤ THỰC TẾ & NGOẠI LỆ (BUSINESS RULES & EDGE CASES)

**Mục tiêu:** Chống ngây thơ hóa phần mềm, đảm bảo tính toàn vẹn dữ liệu và an toàn y tế. Bắt buộc để đạt điểm **Khá \- Giỏi (7.0 – 8.5)**.

#### 1\. Các Quy tắc ràng buộc An toàn Nghiệp vụ (Business Rules Validation)

* **Chống trùng lặp bệnh nhân:** Khi đăng ký, nếu trùng So\_CCCD hoặc So\_BHYT ➔ Hệ thống cảnh báo và yêu cầu dùng lại hồ sơ cũ, không tạo mã bệnh nhân mới.  
* **Cảnh báo Kê đơn An toàn (Drug Safety Checks):**  
* **Cảnh báo tương tác/Trùng thuốc:** Cảnh báo nếu bác sĩ kê 2 thuốc có cùng hoạt chất chính trong một đơn.  
* **Cảnh báo Dị ứng:** Kiểm tra tiền sử dị ứng của bệnh nhân, chặn kê thuốc nằm trong danh mục dị ứng.  
* **Kiểm soát tồn kho:** Không cho phép kê quá số lượng tồn kho hiện tại của nhà thuốc.  
* **Kiểm soát Lịch hẹn:** Không cho phép đặt trùng lịch bác sĩ (Double Booking) trong cùng một khung giờ.

#### 2\. Xử lý Luồng Ngoại lệ & Hủy/Hoàn trả (Cancellation & Refund Flows)

* **Hủy khám & Hoàn tiền:** Bệnh nhân đã đóng tiền khám nhưng muốn hủy ➔ Thu ngân chỉ được hủy khi Bác sĩ **chưa thực hiện khám** (Status \== WAITING). Hệ thống tự động tạo Phiếu hoàn tiền (Refund Receipt).  
* **Hủy chỉ định Cận lâm sàng:** Bác sĩ cho chỉ định xét nghiệm nhưng bệnh nhân đổi ý ➔ Thu ngân hoàn tiền chỉ khi Kỹ thuật viên **chưa nhập kết quả** (Lab Status \== PENDING).  
* **Khóa dữ liệu bệnh án (Record Locking / State Machine):**  
* Bệnh án sau khi Bác sĩ ấn **"Kê đơn & Hoàn tất"** sẽ chuyển trạng thái CLOSED ➔ Không ai được chỉnh sửa chẩn đoán hay y lệnh (trừ trường hợp Trưởng khoa mở khóa).  
* Đơn thuốc đã cấp phát (DISPENSED) ➔ Không được sửa/hủy đơn.

#### 3\. Ma trận Phân quyền Chi tiết (RBAC Matrix) & Nhật ký hệ thống (Audit Log)

* **Phân quyền chặt chẽ:**  
* *Lễ tân:* Chỉ được xem/thêm Bệnh nhân, Đặt lịch. Không được xem chẩn đoán bệnh án hay sửa giá dịch vụ.  
* *Bác sĩ:* Được xem toàn bộ hồ sơ y tế, kê đơn. Không được sửa tiền viện phí hay thu tiền.  
* *Thu ngân:* Được tạo hóa đơn, thu tiền. Không được sửa đơn thuốc hay kết quả xét nghiệm.  
* **Nhật ký thay đổi (Audit Logging):**  
* Ghi lại vết mọi thao tác nhạy cảm: *Ai thay đổi thông tin Bệnh nhân? Ai chỉnh sửa bảng giá? Ai hủy hóa đơn?*  
* Thông tin vết bao gồm: Timestamp, ActorID, ActionType, EntityName, OldValue, NewValue.

### CẤP ĐỘ 3: TÍNH NĂNG NÂNG CAO (ADVANCED FEATURES)

**Mục tiêu:** Tự động hóa, phân tích dữ liệu và tích hợp công nghệ hiện đại. Dành cho nhóm cạnh tranh điểm **Xuất sắc (9.0 – 10.0)**.

#### 1\. Báo cáo Quản trị & Dashboard Thống kê (Business Intelligence)

* **Dashboard Giám sát Bệnh viện:** Biểu đồ hiển thị thời gian thực (Real-time Dashboard) số lượng bệnh nhân đang chờ, doanh thu theo ngày/tuần/tháng, cơ cấu doanh thu (Khám vs. Cận lâm sàng vs. Thuốc).  
* **Báo cáo Chuẩn hóa Bộ Y tế:** Trích xuất báo cáo mẫu theo Thông tư 54 của Bộ Y tế (tham chiếu tính năng báo cáo của VNPT HIS 9 và FPT.eHospital 7).  
* **Báo cáo Xuất-Nhập-Tồn Kho Dược:** Thống kê thuốc sắp hết hạn (Expiry date tracking), thuốc chạm ngưỡng tồn kho tối thiểu (Reorder Level).

#### 2\. Xuất/Nhập Dữ liệu hàng loạt (Bulk Import/Export)

* **Import Excel thông minh:** Cho phép Admin import danh mục 10,000 loại thuốc hoặc bảng mã ICD-10 từ file Excel. Có bộ kiểm tra lỗi (Validate format, báo lỗi dòng sai ngay trên UI).  
* **Export Hồ sơ Bệnh án điện tử (EMR Export):** Trích xuất toàn bộ lịch sử khám bệnh của bệnh nhân ra định dạng **PDF chuẩn in** hoặc file **XML/HL7** phục vụ liên thông dữ liệu (tham chiếu *VNPT EMR* 8).

#### 3\. Tự động hóa Cảnh báo & Tích hợp Bên thứ ba (3rd-Party Integrations)

* **Thanh toán QR Code linh hoạt:** Tích hợp Cổng thanh toán (VNPay / Momo / VietQR) để sinh mã QR thanh toán viện phí động cho từng hóa đơn.  
* **Tự động gửi Nhắc lịch & Trả kết quả (Patient Engagement):** Gửi SMS / Email / Zalo Notification tự động nhắc lịch hẹn khám hoặc gửi đường link xem kết quả xét nghiệm (tham chiếu *athenaCommunicator* 4).  
* **Ký số Bệnh án điện tử (Digital Signature Simulation):** Tích hợp chứng thư số (hoặc giải lập RSA Digital Signature) để Bác sĩ ký xác thực pháp lý lên bệnh án PDF trước khi lưu trữ (tham chiếu *VNPT EMR* 8).

### HƯỚNG DẪN BẮT CẶP VAI TRÒ TRONG ĐỘI NGUĨ SINH VIÊN

Vai trò trong Nhóm,Nhiệm vụ ở Cấp độ 1 (MVP),Nhiệm vụ ở Cấp độ 2 (Rules & Edges),Nhiệm vụ ở Cấp độ 3 (Advanced)  
Business Analyst (BA),"Vẽ sơ đồ BPMN luồng khám chính; Viết User Stories cho Tiếp đón, EMR, Viện phí.",Lập Ma trận Phân quyền RBAC; Viết quy tắc ràng buộc (Business Rules) & Edge Cases.,Thiết kế Wireframe Dashboard báo cáo; Thiết kế Spec cho Import Excel & QR Payment.  
Developer (Dev),"Thiết kế DB Schema (ERD); Viết APIs CRUD Bệnh nhân, Khám bệnh, Kê đơn, Viện phí.","Viết Middleware Auth/RBAC; Code Logic xử lý Tương tác thuốc, Hủy/Hoàn tiền, Audit Log.","Tích hợp Thư viện vẽ Chart, Export PDF/Excel, Tích hợp API QR Code / SMS Gateway."  
Tester (QA/QC),Viết Test Cases cho luồng Happy Path (Đăng ký ➔ Khám ➔ Thanh toán ➔ Dược).,"Kiểm thử Boundary Values (Nhập sai BHYT, Kê quá liều), Kiểm thử Ngoại lệ & Phân quyền.",Kiểm thử Tải (Performance Testing) khi Import dữ liệu lớn; Kiểm thử tích hợp Thanh toán QR.  
📊 Bộ đề bài 3 cấp độ này sẽ giúp nhóm sinh viên phân chia Sprint rất mượt mà: **Sprint 1-2** làm xong MVP, **Sprint 3-4** hoàn thiện các quy tắc thực tế để sẵn sàng UAT, và **Sprint 5-6** tập trung làm tính năng nâng cao để ghi điểm tối đa\!  
Bạn có muốn tôi hỗ trợ **soạn sẵn mẫu Bảng thiết kế Cơ sở dữ liệu (Database Schema / ERD Specification)** chi tiết cho các bảng dữ liệu chính của đề bài này không?  
