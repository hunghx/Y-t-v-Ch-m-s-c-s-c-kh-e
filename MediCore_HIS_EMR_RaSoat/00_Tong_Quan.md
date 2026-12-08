# MediCore HIS/EMR — Bộ tài liệu đồ án (đã rà soát)

## Dự án là gì?
Đồ án xây dựng **Hệ thống Quản lý Khám chữa bệnh & Bệnh án điện tử (HIS/EMR)** dành cho sinh viên CNTT, mô phỏng lại các nghiệp vụ lõi của một bệnh viện: tiếp đón, khám bệnh, cận lâm sàng, viện phí, dược, quản trị người dùng.

## Bộ tài liệu gồm
| File | Nội dung |
|---|---|
| `01_Pham_Vi_Nghiep_Vu.md` | 6 phân hệ nghiệp vụ bắt buộc phải có + các tính năng mở rộng (không bắt buộc) + ma trận vai trò người dùng |
| `02_Lo_Trinh_Du_An.md` | Lộ trình 3 cấp độ triển khai (MVP → Quy tắc nghiệp vụ → Nâng cao), luồng xử lý chính, các quy tắc/ràng buộc nghiệp vụ |
| `03_Thiet_Ke_Phan_He.md` | Thiết kế chi tiết từng phân hệ: thực thể dữ liệu, màn hình, việc cần làm của BA/Backend/Frontend/Tester |
| `04_Ghi_Chu_Ra_Soat.md` | Giải thích những gì đã được chỉnh sửa/loại bỏ so với bản gốc, và vì sao |

## Nguyên tắc khi rà soát
- Giữ lại toàn bộ **nghiệp vụ, luồng xử lý, thực thể dữ liệu, quy tắc ràng buộc** vì đây là nội dung do nhóm tự thiết kế cho đồ án — không phải thông tin cần kiểm chứng.
- **Loại bỏ** các số chú thích rời rạc (ví dụ: "6", "3, 7", "1-5") đi kèm trong bản gốc vì không có danh mục nguồn kèm theo, không thể xác minh ý nghĩa — giữ lại dễ gây hiểu nhầm là đã được kiểm chứng.
- **Loại bỏ** các khẳng định gắn cụ thể một tính năng với một module con thương mại của hãng cụ thể (ví dụ tên các module nội bộ của Epic, athenaOne, Oracle Health...) vì không thể xác minh chắc chắn độ chính xác — chỉ giữ lại nhận định tổng quát "các hệ thống HIS thương mại phổ biến đều có nhóm tính năng này".
- Sửa một số lỗi đánh máy/ký tự thừa (dấu `\` escape còn sót, lỗi dịch thuật) để dễ đọc hơn.
