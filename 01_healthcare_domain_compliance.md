---
doc_id: SRS-01
title: "Tổng quan Domain & Tuân thủ Pháp lý — Hệ thống Quản lý Phòng khám & Trợ lý Hành chính Y tế"
domain: Healthcare
version: "1.0"
status: Draft
---

> **Phạm vi & Nguồn dữ liệu của tài liệu này**
> Toàn bộ nội dung dưới đây được xây dựng **chỉ dựa trên** 3 tài liệu nghiên cứu đã có trong Project (`Ma_trận_Phần_mềm_Y_tế.md`, `MediCore_HIS.md`, `Thiết_Kế_HIS_EMR.md`) và bản rà soát của các tài liệu này. Các tài liệu gốc được thiết kế ở quy mô **bệnh viện (HIS/EMR)**; tài liệu này diễn giải lại ở quy mô **phòng khám** và bổ sung vai trò **Trợ lý hành chính y tế (AI Assistant)** theo yêu cầu.
> Bất kỳ nội dung pháp lý/nghiệp vụ nào **không có trong nguồn nghiên cứu** đều được đánh dấu rõ bằng `[Cần xác nhận với chuyên gia y tế/pháp chế]` — tài liệu **không tự suy diễn hay bổ sung** quy định pháp luật nằm ngoài nguồn đã cho.

---

## 1. Bối cảnh vận hành & Điểm nghẽn theo 5 mảng nghiệp vụ

Các điểm nghẽn dưới đây được suy ra trực tiếp từ các **Quy tắc nghiệp vụ, Ràng buộc và Test Case** đã nêu trong nguồn nghiên cứu — tức là những tình huống mà nguồn đã xác định là cần có cơ chế kiểm soát, đồng nghĩa với việc nếu không xây dựng hệ thống sẽ phát sinh lỗi/rủi ro vận hành.

### 1.1. Tiếp nhận bệnh nhân (Patient Administration)
- **Trùng lặp hồ sơ bệnh nhân**: nếu không kiểm tra, có thể tạo nhiều mã bệnh nhân cho cùng một người khi trùng CCCD hoặc số thẻ BHYT.
- **Thẻ BHYT hết hạn/sai định dạng** không được phát hiện tại thời điểm tiếp đón.
- **Xếp số thứ tự/phòng khám thủ công** dễ gây nhầm lẫn và chờ đợi kéo dài nếu không tự động hoá.

### 1.2. Đặt lịch & Lịch bác sĩ (Scheduling)
- **Trùng lịch bác sĩ (double booking)** trong cùng khung giờ nếu hệ thống không kiểm soát.
- Nguồn nghiên cứu có đề cập một tính năng mở rộng (không bắt buộc) là **quản lý danh sách chờ tự động khi có người hủy lịch** — hiện tại đây là khoảng trống vận hành nếu không triển khai tính năng này.

### 1.3. Hồ sơ bệnh án (EMR / Clinical Core)
- **Chẩn đoán không chuẩn hóa theo ICD-10** gây khó khăn tra cứu, thống kê.
- **Thiếu cơ chế khóa bệnh án** sau khi bác sĩ hoàn tất khám → rủi ro bị sửa đổi trái phép chẩn đoán/đơn thuốc.
- **Kê đơn trùng hoạt chất hoặc kê thuốc gây dị ứng** nếu không có cảnh báo tự động tại thời điểm kê đơn.

### 1.4. Thuốc / Vật tư y tế (Pharmacy & Inventory)
- **Kê vượt số lượng tồn kho hiện có** nếu không kiểm soát theo thời gian thực.
- **Rủi ro tranh chấp dữ liệu (race condition)**: nhiều dược sĩ cùng duyệt xuất một loại thuốc sắp hết hàng có thể dẫn đến âm kho nếu không xử lý giao dịch (transaction) đúng cách.
- **Thiếu cảnh báo tồn kho tối thiểu / hạn sử dụng** là một khoảng trống nếu không triển khai các tính năng báo cáo nâng cao.

### 1.5. Điều phối phòng khám (Operations Coordination)
- **Thiếu giám sát thời gian thực** số bệnh nhân đang chờ, tình trạng phòng khám — nguồn chỉ coi đây là tính năng nâng cao, chưa phải mặc định.
- **Rủi ro truy cập trái quyền** giữa các vai trò (ví dụ lễ tân cố gọi chức năng kê đơn) nếu không có kiểm soát phân quyền (RBAC) chặt chẽ xuyên suốt toàn bộ điều phối.

> [!WARNING]
> Các điểm nghẽn trên được xác định từ **ngữ cảnh một hệ thống HIS quy mô bệnh viện** trong nguồn nghiên cứu. Khi áp dụng cho **phòng khám** (quy mô nhỏ hơn, có thể không có đủ các khoa/phòng ban như bệnh viện), cần đối chiếu lại mức độ phù hợp của từng điểm nghẽn với thực tế vận hành phòng khám — `[Cần xác nhận với chuyên gia y tế/pháp chế]` và với quản lý phòng khám trước khi đưa vào phạm vi triển khai chính thức.

---

## 2. Tác nhân & Personas (Actors)

| Actor | Persona / Mô tả vai trò | Quyền hạn chính (theo nguồn nghiên cứu) | Giới hạn / Ghi chú |
|---|---|---|---|
| **Bệnh nhân** | Người đến khám hoặc sử dụng cổng thông tin trực tuyến | Đăng nhập cổng thông tin, xem lịch hẹn, đơn thuốc, kết quả cận lâm sàng | Không có quyền chỉnh sửa bất kỳ dữ liệu lâm sàng/hành chính nào |
| **Lễ tân / Điều phối viên** | Nhân sự tiếp đón, xếp lịch | Đăng ký bệnh nhân, tra cứu BHYT, xếp lịch hẹn, check-in | Không được xem chẩn đoán bệnh án, không được sửa giá dịch vụ |
| **Bác sĩ** | Nhân sự khám & ra quyết định lâm sàng | Xem toàn bộ hồ sơ y tế, khám bệnh, chẩn đoán ICD-10, ra y lệnh, kê đơn, ký số bệnh án | Không được sửa viện phí, không được thu tiền |
| **Điều dưỡng / KTV** | Hỗ trợ lâm sàng & thực hiện cận lâm sàng | Đo chỉ số sinh tồn, thực hiện y lệnh chăm sóc; (KTV) nhận mẫu/chỉ định, nhập & trả kết quả xét nghiệm/hình ảnh | Không có quyền ra chẩn đoán hoặc kê đơn |
| **Dược sĩ / Thủ kho** | Quản lý thuốc & cấp phát | Tiếp nhận đơn thuốc, kiểm tra liều dùng/tương tác, xuất kho, cấp phát | Không được sửa đơn thuốc hay kết quả xét nghiệm; không cấp phát đơn chưa thanh toán |
| **Quản lý phòng khám** | Vai trò giám sát/phê duyệt đặc biệt | Có quyền **mở khóa bệnh án** đã đóng trong trường hợp ngoại lệ (tương đương vai trò Trưởng khoa trong nguồn) | Thao tác mở khóa phải được ghi vào Audit Log |
| **Admin (Quản trị hệ thống)** | Vận hành kỹ thuật hệ thống | Quản lý người dùng, phân quyền (RBAC), cấu hình danh mục y tế (thuốc, ICD-10, bảng giá) | Không có quyền truy cập nội dung chẩn đoán trừ khi được cấp quyền riêng — `[Cần xác nhận với chuyên gia y tế/pháp chế]` |
| **Trợ lý hành chính y tế (AI Assistant)** | Hỗ trợ tác vụ hành chính, **không phải nhân sự y tế** | Xem mục 2.1 bên dưới | Xem ranh giới bắt buộc bên dưới |

### 2.1. Ranh giới của Trợ lý hành chính y tế (AI Assistant)

Vai trò này **không xuất hiện trong nguồn nghiên cứu gốc** (các tài liệu gốc chỉ mô tả con người ở các vai trò nghiệp vụ). Ranh giới dưới đây được xây dựng theo nguyên tắc an toàn tối thiểu bắt buộc khi thiết kế một trợ lý AI trong bối cảnh y tế, dựa trên chính các giới hạn phân quyền mà nguồn nghiên cứu đã đặt ra cho vai trò Lễ tân (không được chạm vào nội dung lâm sàng):

**Được phép (phạm vi hành chính):**
- Hỗ trợ đặt lịch hẹn, nhắc lịch khám, nhắc lịch tái khám.
- Tra cứu thông tin hành chính: trạng thái hóa đơn, trạng thái đơn thuốc (đã cấp phát hay chưa), lịch sử lịch hẹn.
- Hỗ trợ soạn thảo biểu mẫu hành chính, hướng dẫn thủ tục (ví dụ: thủ tục đăng ký khám, giấy tờ cần mang theo).
- Trả lời câu hỏi về quy trình vận hành phòng khám (giờ làm việc, các bước khám, các loại giấy tờ).

**Tuyệt đối không được phép (phạm vi lâm sàng):**
- Chẩn đoán bệnh, diễn giải kết quả xét nghiệm/hình ảnh mang tính y khoa.
- Gợi ý, thay đổi hoặc tự động kê đơn thuốc.
- Đưa ra lời khuyên điều trị hoặc thay thế quyết định của bác sĩ.
- Truy cập/chỉnh sửa trực tiếp dữ liệu chẩn đoán (Diagnoses), y lệnh (ServiceOrders), đơn thuốc (Prescriptions) với vai trò ghi (write) — chỉ được đọc (read) các trường hành chính liên quan nếu được cấp quyền.

> [!IMPORTANT]
> Mọi thao tác của Trợ lý hành chính y tế phải được ghi nhận vào **Audit Log** (giống cơ chế đã nêu trong nguồn nghiên cứu cho các vai trò khác), và phải tuân theo **Ma trận phân quyền RBAC** như một tài khoản riêng biệt — không được gán quyền cao hơn vai trò Lễ tân.

> [!WARNING]
> Phạm vi chính xác, các trường dữ liệu được phép truy cập, và cơ chế giám sát/ghi đè (human-in-the-loop) đối với Trợ lý hành chính y tế **chưa được quy định trong nguồn nghiên cứu** và bắt buộc phải được rà soát bởi chuyên gia y tế và pháp chế trước khi triển khai — `[Cần xác nhận với chuyên gia y tế/pháp chế]`.

---

## 3. Từ điển thuật ngữ (Healthcare & Operational Glossary)

| Thuật ngữ | Viết tắt | Định nghĩa (theo ngữ cảnh sử dụng trong nguồn nghiên cứu) |
|---|---|---|
| Hospital Information System | HIS | Hệ thống thông tin quản lý tổng thể hoạt động khám chữa bệnh |
| Electronic Medical Record | EMR | Bệnh án điện tử — hồ sơ lưu trữ chẩn đoán, y lệnh, đơn thuốc của một lượt khám |
| Computerized Physician Order Entry | CPOE | Màn hình bác sĩ nhập y lệnh điện tử (chẩn đoán, chỉ định, kê đơn) |
| International Classification of Diseases, 10th revision | ICD-10 | Bộ mã chuẩn hóa dùng để ghi nhận chẩn đoán bệnh |
| Laboratory Information System | LIS | Hệ thống quản lý quy trình xét nghiệm, từ nhận mẫu đến trả kết quả |
| Radiology Information System / Picture Archiving and Communication System | RIS / PACS | Hệ thống quản lý quy trình và lưu trữ hình ảnh chẩn đoán (X-quang, siêu âm...) |
| Encounter | — | Một lượt khám của bệnh nhân, gắn với trạng thái WAITING/IN_PROGRESS/COMPLETED/CANCELLED |
| Role-Based Access Control | RBAC | Cơ chế phân quyền truy cập hệ thống theo vai trò người dùng |
| Audit Log | — | Nhật ký ghi lại các thao tác nhạy cảm: ai, thao tác gì, thời điểm nào, giá trị cũ/mới |
| Revenue Cycle Management | RCM | Quản lý chu trình viện phí/doanh thu, từ tính tiền đến thu tiền và xuất hóa đơn |
| First In, First Out | FIFO | Nguyên tắc xuất kho thuốc: lô có hạn sử dụng gần hết được xuất trước |
| Bảo hiểm Y tế | BHYT | Loại thẻ bảo hiểm y tế dùng để khấu trừ chi phí khám chữa bệnh |
| Căn cước công dân | CCCD | Giấy tờ định danh dùng để chống trùng lặp hồ sơ bệnh nhân |
| Ký số điện tử | — | Cơ chế xác thực pháp lý trên bệnh án điện tử, được nguồn nghiên cứu dẫn chiếu tới Thông tư 54/2017/TT-BYT |
| Patient Portal | — | Cổng thông tin cho phép bệnh nhân tự tra cứu lịch sử khám, kết quả, lịch hẹn |
| Personally Identifiable Information | PII | *(Xem định nghĩa và phân loại chi tiết tại Mục 4.1 — thuật ngữ chung, không có trong nguồn nghiên cứu gốc)* |
| Protected Health Information | PHI | *(Xem định nghĩa và phân loại chi tiết tại Mục 4.1 — thuật ngữ chung, không có trong nguồn nghiên cứu gốc)* |

---

## 4. Quy tắc nghiệp vụ & Ràng buộc pháp lý / Bảo mật dữ liệu sức khỏe

### 4.1. Phân loại dữ liệu: PII vs. PHI

Nguồn nghiên cứu **không sử dụng trực tiếp thuật ngữ "PII/PHI"**, nhưng có liệt kê các trường dữ liệu cụ thể. Dưới đây là cách phân loại các trường đó theo hai nhóm thuật ngữ bảo mật phổ biến (PII/PHI là khái niệm chung, việc phân loại này mang tính kỹ thuật — **không thay thế cho phân loại chính thức theo quy định pháp luật Việt Nam về dữ liệu cá nhân**, cần chuyên gia pháp chế xác nhận):

| Nhóm | Các trường dữ liệu tương ứng (từ nguồn nghiên cứu) |
|---|---|
| **PII** (Thông tin định danh cá nhân) | Họ tên, Ngày sinh, Giới tính, Số CCCD, Số điện thoại, Địa chỉ, Người liên hệ khẩn cấp, Số thẻ BHYT |
| **PHI** (Thông tin sức khỏe cần bảo vệ) | Chẩn đoán ICD-10, Đơn thuốc & chi tiết đơn thuốc, Kết quả xét nghiệm, Kết quả chẩn đoán hình ảnh, Tiền sử dị ứng, Nội dung bệnh án (Encounter) |

> [!IMPORTANT]
> PHI (dữ liệu lâm sàng) cần mức độ kiểm soát truy cập **cao hơn** PII — phù hợp với nguyên tắc phân quyền đã nêu trong nguồn (Lễ tân không được xem chẩn đoán; Thu ngân không được xem đơn thuốc/kết quả xét nghiệm).

> [!WARNING]
> Việc phân loại chính thức PII/PHI theo đúng khung pháp lý Việt Nam hiện hành, cùng các nghĩa vụ tương ứng (ví dụ: yêu cầu về nơi lưu trữ, thời hạn lưu trữ, xử phạt khi vi phạm) **không có trong nguồn nghiên cứu** → `[Cần xác nhận với chuyên gia y tế/pháp chế]`.

### 4.2. Sự đồng ý của bệnh nhân (Patient Consent)

Nguồn nghiên cứu có đề cập đến việc thu thập thông tin bệnh nhân tại bước tiếp đón (bao gồm thông tin định danh và thẻ BHYT) nhưng **không mô tả quy trình xin/ghi nhận sự đồng ý (consent)** của bệnh nhân đối với việc thu thập, xử lý, hoặc chia sẻ dữ liệu sức khỏe.

> [!WARNING]
> Toàn bộ quy trình Patient Consent — bao gồm: nội dung cần đồng ý, thời điểm thu thập, hình thức lưu vết (chữ ký giấy/điện tử), quyền rút lại đồng ý, và cách hệ thống phản ánh trạng thái đồng ý — **chưa có trong nguồn nghiên cứu** → `[Cần xác nhận với chuyên gia y tế/pháp chế]`.

### 4.3. Lưu trữ & Chia sẻ dữ liệu (Storage & Sharing)

Các cơ chế sau đây **có được đề cập** trong nguồn nghiên cứu:

- **Audit Log**: ghi nhận ai thay đổi thông tin bệnh nhân, ai chỉnh sửa bảng giá, ai hủy hóa đơn — gồm Timestamp, ActorID, ActionType, EntityName, OldValue, NewValue.
- **Phân quyền RBAC** theo vai trò, giới hạn phạm vi dữ liệu mỗi vai trò được xem/sửa.
- **Ký số điện tử** trên bệnh án, được nguồn dẫn chiếu có giá trị pháp lý theo **Thông tư 54/2017/TT-BYT**.
- **Chia sẻ dữ liệu liên thông**: xuất hồ sơ bệnh án dưới định dạng **XML/HL7** để liên thông với Cổng BHYT và Cổng Bộ Y tế (tính năng nâng cao).

> [!WARNING]
> Các nội dung sau **không có trong nguồn nghiên cứu** và cần được chuyên gia y tế/pháp chế xác nhận trước khi đưa vào thiết kế chính thức:
> - `[Cần xác nhận với chuyên gia y tế/pháp chế]` Mã hóa dữ liệu khi lưu trữ (at rest) và khi truyền tải (in transit).
> - `[Cần xác nhận với chuyên gia y tế/pháp chế]` Thời hạn lưu trữ bệnh án và dữ liệu cá nhân, quy định hủy/xóa dữ liệu.
> - `[Cần xác nhận với chuyên gia y tế/pháp chế]` Quy trình xử lý khi có sự cố rò rỉ dữ liệu (breach notification).
> - `[Cần xác nhận với chuyên gia y tế/pháp chế]` Điều kiện chia sẻ dữ liệu với bên thứ ba ngoài Cổng BHYT/Bộ Y tế (ví dụ: đối tác bảo hiểm tư nhân, đơn vị nghiên cứu).
> - `[Cần xác nhận với chuyên gia y tế/pháp chế]` Quy định lưu trữ dữ liệu trong/ngoài lãnh thổ Việt Nam (nếu hệ thống dùng hạ tầng cloud nước ngoài).

### 4.4. Quy tắc nghiệp vụ liên quan đến an toàn dữ liệu (đã có trong nguồn)

- Chống trùng lặp hồ sơ bệnh nhân khi trùng CCCD hoặc BHYT.
- Khóa bệnh án (CLOSED) sau khi bác sĩ hoàn tất khám; chỉ Quản lý phòng khám (tương đương Trưởng khoa) được mở khóa, và thao tác này phải được ghi Audit Log.
- Đơn thuốc đã cấp phát (DISPENSED) không được sửa/hủy.
- Không cho hủy hóa đơn khi thuốc đã xuất kho.
- Phân quyền chặt: mỗi vai trò chỉ thao tác trong phạm vi nghiệp vụ của mình; truy cập trái quyền phải trả về lỗi 403 Forbidden.

---

## 5. Tổng kết các hạng mục cần xác nhận thêm

| # | Hạng mục | Vì sao cần xác nhận |
|---|---|---|
| 1 | Phạm vi truy cập dữ liệu chi tiết của Trợ lý hành chính y tế | Vai trò mới, chưa có trong nguồn |
| 2 | Khung pháp lý chính thức phân loại PII/PHI tại Việt Nam | Nguồn chỉ liệt kê trường dữ liệu, không phân loại pháp lý |
| 3 | Quy trình Patient Consent | Không có trong nguồn |
| 4 | Mã hóa, thời hạn lưu trữ, quy trình hủy dữ liệu | Không có trong nguồn |
| 5 | Quy trình xử lý sự cố rò rỉ dữ liệu | Không có trong nguồn |
| 6 | Điều kiện chia sẻ dữ liệu với bên thứ ba ngoài BHYT/Bộ Y tế | Không có trong nguồn |
| 7 | Vị trí lưu trữ hạ tầng (trong nước/nước ngoài) | Không có trong nguồn |
| 8 | Mức độ phù hợp của các điểm nghẽn (Mục 1) khi thu nhỏ từ quy mô bệnh viện xuống phòng khám | Nguồn thiết kế ở quy mô bệnh viện |
