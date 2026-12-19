# Bàn soạn văn bản – Trường PTDTNT THCS&THPT Xín Mần

Ứng dụng web hỗ trợ Ban giám hiệu Trường PTDTNT THCS&THPT Xín Mần (Sở GD&ĐT Tuyên Quang) điều hành văn bản hằng ngày. Dữ liệu được chụp ngày 19/12/2026, gồm thông tin trường, nhân sự, lớp và GVCN, dãy số văn bản, căn cứ thường dùng, văn bản đến và việc theo dõi. Đánh dấu, ghi chú chỉ lưu trên trình duyệt của người xem.

**Xem trực tiếp:** mở `index.html` hoặc trang GitHub Pages của kho này.

## Chức năng trên bản web

- **Tổng quan:** số việc đang theo dõi, sắp đến hạn, quá hạn; lịch hôm nay; việc gấp; soạn nhanh 8 loại văn bản.
- **Văn bản đến:** danh sách kèm hạn xử lý (màu theo mức độ gấp), lọc hoả tốc, có yêu cầu báo cáo; nút ☆ Quan tâm.
- **Theo dõi cần xử lý:** giao việc cho từng người, đánh dấu đã xong, ghi chú; xem việc theo người phụ trách.
- **Lịch công tác tuần:** tự gom hạn xử lý văn bản và lịch tự thêm; xuất lịch tuần ra file Word khổ ngang.
- **Soạn văn bản:** quyết định, kế hoạch, báo cáo, tờ trình, thông báo, công văn, biên bản, giấy mời. Xuất **file Word đúng thể thức Nghị định 30/2020/NĐ-CP**: khổ A4, lề 20–20–30–15 mm, Times New Roman, quốc hiệu, tiêu ngữ, các đường kẻ, căn cứ in nghiêng, nơi nhận, chữ ký, số trang từ trang 2. Trên bản web, dự thảo được ghép theo mẫu từ nội dung người dùng nhập.
- **Tra cứu:** nhân sự, lớp & GVCN, số văn bản dự kiến, căn cứ thường dùng.

## Bản đầy đủ (chạy trong Claude)

Bản dùng thật của nhà trường chạy trong Claude, có thêm:
- AI soạn dự thảo hoàn chỉnh, bám văn bản cấp trên; nhờ AI sửa từng phần.
- Đưa văn bản lên (PDF, Word, ảnh chụp): AI tự tìm yêu cầu, hạn nộp và soạn văn bản trả lời.
- Tự đọc VNPT iOffice nhiều lần mỗi ngày; bản tin trên điện thoại.
- Tra cứu CSDL ngành: tiến độ nhập điểm, khoá sổ, sĩ số, phân công, hồ sơ thiếu (chỉ đọc).
- Bảng cấu hình dùng chung: thông tin trường, nhân sự, dãy số văn bản, căn cứ, nơi nhận.
- Dữ liệu dùng chung cho cả Ban giám hiệu.

## Kỹ thuật

Một file HTML duy nhất, không cần máy chủ. Thư viện ngoài duy nhất là JSZip (cdnjs) để tạo file .docx. Thay đổi của người xem lưu trong `localStorage`.
