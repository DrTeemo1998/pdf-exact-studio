# PDF Exact Studio — Chuyển đổi PDF sang Word & Excel chuẩn Font

Ứng dụng web cá nhân chạy **100% cục bộ trên trình duyệt** (không cần server, không tải file lên đám mây), dùng để chuyển đổi file PDF sang **Word (.docx)** và **Excel (.xlsx)** với mục tiêu giữ chính xác tên font, cỡ chữ, kiểu chữ, màu sắc và bảo toàn 100% nội dung gốc.

## Tính năng chính
- **Trích xuất & chuẩn hóa Font gốc**: Tự động loại bỏ tiền tố subset (`ABCDEE+`), ánh xạ chính xác các font văn phòng & kỹ thuật (Times New Roman, Arial, Calibri, MS Gothic, Meiryo, Courier New...) cho cả 4 vùng OOXML (`ascii`, `hAnsi`, `eastAsia`, `cs`) để hiển thị đúng tiếng Việt, tiếng Anh và tiếng Nhật.
- **Bảng kiểm tra & tùy chỉnh Font (Font Audit)**: Xem toàn bộ font phát hiện trong PDF trước khi xuất và chỉnh tên font đích nếu cần.
- **Xuất Word (.docx)** với 3 chế độ:
  1. *Chuẩn Font & Văn bản* (tự động nhận diện đoạn văn + bảng biểu gốc, chỉnh sửa được).
  2. *Kết hợp* (chữ chỉnh sửa được + tự động chèn ảnh cho trang scan).
  3. *Ảnh trang độ phân giải cao* (giữ 100% bố cục cho bản vẽ/scan).
- **Xuất Excel (.xlsx)** chuẩn tọa độ cột:
  - Thanh trượt tinh chỉnh độ nhạy tách cột kèm xem trước bảng trực tiếp.
  - Chế độ *Giữ nguyên chuỗi 100%* (`numFmt = '@'`) để không bao giờ mất số `0` ở đầu mã linh kiện/mã tài liệu.
  - Giữ nguyên font chữ, cỡ chữ, in đậm/nghiêng, màu chữ (hỗ trợ cả RichText trong cùng 1 ô).
  - Tùy chọn tách mỗi trang PDF thành 1 Sheet hoặc gộp chung 1 Sheet.

## Lưu ý kỹ thuật về độ chính xác Font
- Với **PDF văn bản số** (digital PDF): toàn bộ ký tự được giữ nguyên 100%, không bị thay đổi. Để Word/Excel hiển thị đúng tuyệt đối, font đó cần được cài sẵn trên máy Windows của bạn (hoặc chỉnh ánh xạ ngay tại tab **Kiểm tra Font chữ**).
- Với **PDF dạng ảnh/scan**: ứng dụng sẽ tự động cảnh báo các trang không có lớp văn bản để bạn chuyển sang chế độ xuất Word *Kết hợp* hoặc *Ảnh trang độ phân giải cao*.
