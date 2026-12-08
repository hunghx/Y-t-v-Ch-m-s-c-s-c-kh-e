Chào các bạn\! Với vai trò là **Giảng viên hướng dẫn đồ án kiêm Kiến trúc sư giải pháp (Solution Architect)**, tôi xin gửi tới các bạn bản **Đối chiếu & Bảng Ma trận tính năng chung (Common Feature Matrix)** dựa trên toàn bộ 5 hệ thống phần mềm y tế thương mại tiêu biểu trong nguồn dữ liệu: **Epic EHR**, **athenaOne**, **Oracle Health**, **FPT.eHospital** và **VNPT Healthcare** 1-5.  
Bản đối chiếu này giúp đội ngũ làm đồ án (**BA**, **Dev**, **Tester**) định hình rõ đâu là **nghiệp vụ lõi bắt buộc (Must-have Core)** phải xây dựng trong học kỳ, và đâu là các **tính năng mở rộng nâng cao (Nice-to-have / Differentiators)** để ghi điểm xuất sắc.

### BẢNG MA TRẬN TÍNH NĂNG CHUNG (FEATURE MATRIX TABLE)

Nhóm Phân hệ / Tính năng,Epic EHR,athenaOne,Oracle Health,FPT.eHospital,VNPT Healthcare,Phân loại Nghiệp vụ  
1\. Tiếp đón & Đặt lịch (Patient Admin & Scheduling),"(Prelude, Cadence) 6","(athenaCollector) 3, 7",(Financial Ops / Reg) 8,(Tiếp nhận) 2,(VNPT HIS) 5,Nghiệp vụ Lõi (≥ 3 hệ thống)  
2\. Hồ sơ Bệnh án điện tử (EMR / EHR Clinicals),(EpicCare) 6,(athenaClinicals) 9,(Clinical Suite) 4,"(EMR) 2, 10","(VNPT EMR/HIS) 5, 11",Nghiệp vụ Lõi (≥ 3 hệ thống)  
3\. Quản lý Viện phí & Doanh thu (Billing / RCM),(Grand Central/ADT) 12,"(athenaCollector) 3, 13",(Financial Ops) 8,(Viện phí) 2,(VNPT HIS Viện phí) 5,Nghiệp vụ Lõi (≥ 3 hệ thống)  
4\. Quản lý Dược & Đơn thuốc (Pharmacy & e-Prescribing),(Willow) 6,(Bản cơ bản) 9,(PharmNet) 4,(Quản lý Dược) 2,(VNPT HIS Dược) 5,Nghiệp vụ Lõi (≥ 3 hệ thống)  
5\. Cổng thông tin Bệnh nhân (Patient Portal),(MyChart) 14,(athenaCommunicator) 9,(Consumer Exp) 15,(Hỗ trợ BN) 2,(VNPT HSSK) 16,Nghiệp vụ Lõi (≥ 3 hệ thống)  
6\. Xét nghiệm & Chẩn đoán hình ảnh (LIS / PACS),(Tích hợp) 1,(Tích hợp Order) 17,(Interoperability) 18,(LIS / PACS) 2,"(VNPT LIS & RIS/PACS) 19, 20",Nghiệp vụ Lõi (≥ 3 hệ thống)  
7\. Lịch hẹn thông minh AI (AI Waitlist Scheduling),❌,(Waitlist AI) 7,❌,❌,❌,Tính năng Nâng cao (1-2 hệ thống)  
8\. Tự động dự đoán Copay & Claim Scrubbing AI,(AI Prior Auth) 21,"(AI Copay/Scrubbing) 13, 22",(GenAI Revenue) 8,❌,❌,Tính năng Nâng cao (1-2 hệ thống)  
"9. Phân hệ Chuyên khoa sâu (ASAP, OpTime, Stork...)","(ASAP, OpTime...) 14, 23",❌,(Service Lines) 24,❌,❌,Tính năng Nâng cao (1-2 hệ thống)  
10\. Quản trị Chuỗi cung ứng y tế doanh nghiệp (Supply Chain),(ERP Tích hợp) 6,❌,"(Fusion Cloud / NetSuite) 15, 25",❌,❌,Tính năng Nâng cao (1-2 hệ thống)  
11\. Bệnh án Ký số Pháp lý & Liên thông Cổng BHYT Quốc gia,❌,❌,❌,(EMR Chữ ký số) 2,"(EMR Ký số, Cổng BHYT/Bộ Y tế) 11, 26",Tính năng Đặc thù / Nâng cao (1-2 hệ thống)  
12\. Trạm Y tế xã phường & Phòng khám gia đình (HMIS / Home),❌,❌,❌,❌,"(VNPT HMIS & Home & Clinic) 26, 27",Tính năng Đặc thù / Nâng cao (1-2 hệ thống)

### PHẦN 1: CÁC PHÂN HỆ LÕI BẮT BỤC (CORE MODULES \- PHẢI CÓ TRONG ĐỒ ÁN)

Đây là các phân hệ xuất hiện ở **100% các giải pháp y tế số (≥ 3/5 phần mềm)**. Khi làm đồ án, nhóm sinh viên bắt buộc phải thiết kế DB và APIs cho các phân hệ này 2-5:

* **Phân hệ Tiếp đón & Quản lý Lịch hẹn (Patient Administration & Scheduling):**  
* **Nghiệp vụ:** Tiếp nhận thông tin bệnh nhân (nhân khẩu học, thẻ BHYT/Bảo hiểm), xếp lịch khám, check-in, check-out và phân phòng khám 3, 5, 6, 8\.  
* **Đầu ra cho sinh viên:** Màn hình tiếp đón, API tạo mới Hồ sơ bệnh nhân (Patient Profile) và Phiếu hẹn khám (Appointment).  
* **Phân hệ Bệnh án điện tử & Quản lý Lâm sàng (EMR / EHR Clinical Core):**  
* **Nghiệp vụ:** Màn hình làm việc của Bác sĩ (Doctor Workstation), ghi nhận tiền sử bệnh, diễn biến lâm sàng, chẩn đoán ICD-10, ra chỉ định xét nghiệm/chụp chiếu và kê đơn thuốc 2, 4, 6, 9, 11\.  
* **Đầu ra cho sinh viên:** Luồng tạo Bệnh án (Medical Encounter/Record), lưu y lệnh kê đơn (CPOE \- Computerized Physician Order Entry).  
* **Phân hệ Quản lý Viện phí & Thanh toán (Revenue Cycle / Hospital Billing):**  
* **Nghiệp vụ:** Tính toán tổng chi phí khám chữa bệnh (tiền khám, tiền cận lâm sàng, tiền thuốc), khấu trừ BHYT/Bảo hiểm tư nhân, thu tiền tạm ứng và xuất hóa đơn viện phí 3, 5, 8, 12\.  
* **Đầu ra cho sinh viên:** Module tính toán hóa đơn (Invoice), phân tách dòng tiền giữa Bệnh nhân trả và Bảo hiểm chi trả.  
* **Phân hệ Quản lý Dược & Kho thuốc (Pharmacy & Inventory Management):**  
* **Nghiệp vụ:** Tiếp nhận đơn thuốc điện tử từ bác sĩ, kiểm tra tồn kho, duyệt/cấp phát thuốc cho bệnh nhân ngoại trú/nội trú và quản lý nhập-xuất-tồn kho y tế 2, 4-6.  
* **Đầu ra cho sinh viên:** Module quản lý Danh mục thuốc (Drug Catalog) và Quản lý kho (Inventory Stock).  
* **Phân hệ Quản lý Cận lâm sàng (LIS & RIS/PACS Integration):**  
* **Nghiệp vụ:** Tiếp nhận chỉ định xét nghiệm/chẩn đoán hình ảnh từ EMR, cập nhật trạng thái thực hiện, trả kết quả xét nghiệm và file hình ảnh X-quang/CT về hồ sơ bệnh nhân 2, 18-20.  
* **Đầu ra cho sinh viên:** API nhận/trả kết quả xét nghiệm (Lab Results API) và lưu trữ link ảnh y khoa.  
* **Phân hệ Cổng thông tin Bệnh nhân (Patient Portal / Personal Health Record):**  
* **Nghiệp vụ:** Cho phép người bệnh đăng nhập xem lịch sử khám, kết quả xét nghiệm, lịch hẹn và nhận thông báo/nhắc lịch 9, 14-16.  
* **Đầu ra cho sinh viên:** Mobile Web / App view dành riêng cho vai trò Bệnh nhân (Patient View).

### PHẦN 2: CÁC PHÂN HỆ NÂNG CAO & TÍNH NĂNG "ĂN TIỀN" (ADVANCED MODULES \- DÀNH CHO ĐỒ ÁN ĐẠT ĐIỂM TỐI ĐA)

Các phân hệ này chỉ xuất hiện ở 1–2 giải pháp lớn quốc tế hoặc đặc thù Việt Nam. Nhóm sinh viên có thể chọn **1 tính năng** để làm điểm nhấn công nghệ cho đồ án 8, 11, 13, 23:

* **Lịch hẹn thông minh & Quản lý danh sách chờ bằng AI (athenaOne):**  
* **Điểm sáng:** Tự động quét danh sách chờ (Waitlist) và gửi thông báo lấp chỗ trống ngay khi có bệnh nhân hủy lịch 7\.  
* **AI Hỗ trợ Chu trình Doanh thu & Kiểm duyệt Claim (athenaOne & Epic):**  
* **Điểm sáng:** Tự động quét lỗi mã hóa CPT/ICD-10 (Claim Scrubbing), dự đoán chính xác số tiền co-pay tại thời điểm tiếp đón, tự động đưa ra gợi ý xử lý khi claim bị từ chối (Denial Advice) 7, 13, 22\.  
* **Bệnh án điện tử Ký số Pháp lý & Tích hợp Cổng Quốc gia (VNPT & FPT):**  
* **Điểm sáng:** Số hóa 100% bệnh án giấy, tích hợp Chữ ký số (Digital Signature) cho Bác sĩ/Dược sĩ có giá trị pháp lý theo Thông tư 54/2017/TT-BYT, trích xuất dữ liệu XML liên thông Cổng BHYT và Cổng Bộ Y tế 2, 11, 26\.  
* **Hệ thống Quản trị Chuyên khoa sâu (Epic & Oracle Health):**  
* **Điểm sáng:** Thiết kế luồng nghiệp vụ riêng biệt cho Phẫu thuật (OpTime), Cấp cứu (ASAP), Sản khoa (Stork), Ung bướu (Beacon) 14, 23, 24\.  
* **AI Trợ lý Lâm sàng & Đọc ghi chú tự động (Epic AI & Oracle GenAI):**  
* **Điểm sáng:** AI hỗ trợ tóm tắt bệnh án, tự động phát hiện tổn thương/khối u từ ghi chú của bác sĩ chẩn đoán hình ảnh (Incidental Nodule Finding AI) và hỗ trợ soạn thảo câu trả lời cho tin nhắn bệnh nhân 4, 21, 28, 29\.

### PHẦN 3: XÁC ĐỊNH VAI TRÒ NGƯỜI DÙNG (ACTORS) TIÊU CHUẨN XUYÊN SUỐT

Khi thiết kế ma trận phân quyền (**RBAC Matrix**), nhóm sinh viên (đặc biệt vai trò **BA** và **Dev**) cần chuẩn hóa các vai trò sau 4-7, 19:  
\+-----------------------------------------------------------------------------------+  
\|                        MA TRẬN VAI TRÒ NGƯỜI DÙNG (ACTORS)                        \|  
\+-------------------+-------------------+-------------------+-----------------------+  
\|   1\. HÀNH CHÍNH   \|   2\. LÂM SÀNG     \|  3\. CẬN LÂM SÀNG  \|  4\. TÀI CHÍNH & KHÁCH \|  
\+-------------------+-------------------+-------------------+-----------------------+  
\| \- Nhân viên Lễ tân\| \- Bác sĩ Khám     \| \- Kỹ thuật viên   \| \- Thu ngân / Billing  \|  
\| \- Nhân viên Đặt   \| \- Điều dưỡng      \|   Xét nghiệm (LIS)\| \- Dược sĩ Cấp phát    \|  
\|   lịch / Tiếp đón \| \- Bác sĩ Chuyên   \| \- Kỹ thuật viên   \| \- Người bệnh (Patient)\|  
\|                   \|   khoa / Phẫu thuật\|  Sống ảnh (PACS)  \| \- Quản trị viên (Admin\|  
\+-------------------+-------------------+-------------------+-----------------------+

* **Nhóm Hành chính & Tiếp đón (Receptionist / Registration Clerk):**  
* *Quyền hạn:* Đăng ký thông tin bệnh nhân, tra cứu thẻ BHYT, xếp lịch hẹn, check-in bệnh nhân vào phòng khám 5-7.  
* **Nhóm Lâm sàng (Physicians / Doctors & Nurses):**  
* *Bác sĩ (Doctor):* Xem lịch sử bệnh án, khám bệnh, nhập chẩn đoán ICD-10, ra y lệnh cận lâm sàng, kê đơn thuốc, thực hiện ký số EMR 4, 6, 11\.  
* *Điều dưỡng (Nurse):* Tiếp nhận bệnh nhân tại phòng khám/buồng bệnh, đo chỉ số sinh tồn (Vital signs), thực hiện y lệnh chăm sóc, truyền dịch 5, 28\.  
* **Nhóm Cận lâm sàng & Dược (Paraclinical & Pharmacy Staff):**  
* *Kỹ thuật viên Xét nghiệm / Hình ảnh (Lab Tech / Radiologist):* Tiếp nhận mẫu chỉ định, chạy máy xét nghiệm/chụp chiếu, nhập/duyệt kết quả và tải file ảnh DICOM 18-20.  
* *Dược sĩ (Pharmacist):* Tiếp nhận đơn thuốc từ EMR, kiểm tra liều dùng/tương tác thuốc, xuất kho và cấp phát thuốc cho bệnh nhân 4-6.  
* **Nhóm Tài chính & Quản trị (Billing, Auditor & Admin):**  
* *Nhân viên Thu ngân / Viện phí (Cashier / Billing Specialist):* Quản lý tạm ứng, tính tổng chi phí, áp giá BHYT, xuất hóa đơn và xử lý hồ sơ đền bù bảo hiểm 3, 5, 8\.  
* *Người bệnh (Patient):* Đăng nhập Patient Portal / Sổ sức khỏe, xem lịch hẹn, tra cứu đơn thuốc và kết quả cận lâm sàng 9, 14, 16\.  
* *Quản trị hệ thống (System Administrator):* Quản lý người dùng, phân quyền vai trò (RBAC), cấu hình danh mục y tế (danh mục thuốc, ICD-10, bảng giá dịch vụ).

💡 **Lời khuyên đóng gói Đồ án từ Solution Architect:**

* **Dành cho BA:** Hãy dùng **Phần 1 (6 phân hệ lõi)** để làm phạm vi chính cho tài liệu **SRS** và thiết kế sơ đồ **BPMN**.  
* **Dành cho Dev:** Thiết kế Database Schema linh hoạt với bảng Users phân quyền Role-based (Actor), các bảng thực thể lõi (Patients, Encounters, Orders, Prescriptions, Invoices).  
* **Dành cho Tester:** Xây dựng Test Suite kiểm thử luồng tích hợp xuyên suốt qua các Actor: *Lễ tân (Đăng ký) ➔ Bác sĩ (Khám & Chỉ định) ➔ KTV (Trả KQXN) ➔ Bác sĩ (Kê đơn) ➔ Thu ngân (Thu tiền) ➔ Dược sĩ (Cấp thuốc)*.

Sau khi xem xong Bảng ma trận này, bạn có muốn tôi giúp viết **tài liệu Đặc tả Yêu cầu Phần mềm (SRS Requirement Specifications)** chi tiết cho phân hệ **Tiếp đón & Bệnh án điện tử (EMR Core)** không?  
