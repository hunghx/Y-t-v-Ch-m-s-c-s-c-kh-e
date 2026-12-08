# Ghi chú Rà soát

So với 3 file gốc bạn cung cấp (`Ma_trận_Phần_mềm_Y_tế.md`, `MediCore_HIS.md`, `Thiết_Kế_HIS_EMR.md`), bản đã rà soát này có các thay đổi sau:

## Đã loại bỏ
1. **Các số chú thích rời rạc** kiểu "6", "3, 7", "1-5", "2-5"... xuất hiện khắp 3 file gốc, nhưng không kèm theo danh mục nguồn/tài liệu tham chiếu nào. Không thể xác minh các số này trỏ tới đâu nên đã xóa toàn bộ để tránh gây hiểu nhầm là thông tin đã được kiểm chứng.
2. **Các khẳng định gắn trực tiếp một tính năng với tên module nội bộ cụ thể của một hãng phần mềm thương mại** (ví dụ: tên các phân hệ con của Epic, athenaOne, Oracle Health, FPT.eHospital, VNPT Healthcare xuất hiện trong ngoặc đơn ở bản gốc). Đây là các khẳng định về sản phẩm thật bên ngoài — không thể xác minh chắc chắn độ chính xác trong phạm vi tài liệu này, nên đã lược bỏ, chỉ giữ lại mô tả nghiệp vụ tổng quát (ví dụ: "hầu hết hệ thống HIS thương mại đều có nhóm tính năng này" thay vì nêu đích danh tên module).
3. Bảng ma trận đối chiếu 5 hệ thống × 12 tính năng (với các dấu ✅/❌ theo từng hãng) — vì bảng này gắn liền với các khẳng định gắn-hãng-cụ thể nêu trên và không có nguồn xác minh, đã được thay bằng danh sách "phân hệ lõi" và "tính năng mở rộng" ở dạng mô tả chung, không gắn hãng.

## Đã sửa (lỗi rõ ràng, không phải nội dung cần xóa)
- Bảng `Users` ở Phân hệ 5 ghi nhầm "Nghệ sĩ/Nhân viên" — đã sửa lại thành "Nhân viên" (lỗi đánh máy/dịch).
- Dọn các ký tự escape còn sót lại từ bản gốc (`\!`, `\.`, `\-\>`, v.v.) để văn bản dễ đọc hơn.

## Đã giữ nguyên (vì đây là nội dung tự thiết kế, không phải thông tin cần kiểm chứng bên ngoài)
- Toàn bộ thực thể dữ liệu (bảng, trường, khóa chính/khóa ngoại).
- Toàn bộ luồng xử lý nghiệp vụ, trạng thái, quy tắc ràng buộc, luồng hủy/hoàn tiền, ma trận RBAC.
- Phân công công việc theo vai trò (BA/Backend/Frontend/Tester) và lộ trình 3 cấp độ.

## Khuyến nghị
Nếu nhóm vẫn muốn dùng phần so sánh với các phần mềm thương mại thật (Epic, athenaOne, Oracle Health, FPT.eHospital, VNPT Healthcare...) để làm phần "Khảo sát thị trường" trong SRS, nên tự tra cứu lại thông tin từ trang chủ/tài liệu công khai của từng hãng, vì phần đó bị loại bỏ khỏi bản rà soát này do không kiểm chứng được.
