# Memory Book — Sổ ghi nhớ cá nhân

Website ghi chú chạy trực tiếp trên trình duyệt, không cần API key, Firebase hay backend.

## Chạy thử
1. Tải hoặc clone repository.
2. Mở `index.html` bằng trình duyệt hiện đại.
3. Dữ liệu được lưu trong IndexedDB của trình duyệt.

Khuyến nghị chạy qua GitHub Pages hoặc máy chủ tĩnh để có môi trường ổn định.

## Triển khai GitHub Pages
1. Đưa `index.html`, `styles.css`, `app.js` và `README.md` lên thư mục gốc của repository.
2. Vào **Settings → Pages**.
3. Trong **Build and deployment**, chọn **Deploy from a branch**.
4. Chọn nhánh `main`, thư mục `/ (root)`, rồi nhấn **Save**.
5. Chờ GitHub tạo địa chỉ website.

## Lưu trữ và quyền riêng tư
- Nội dung ghi chú nằm trong IndexedDB của trình duyệt trên thiết bị hiện tại.
- Nội dung ghi chú không được gửi lên GitHub.
- Dùng **Cài đặt → Xuất toàn bộ JSON** để sao lưu định kỳ.
- Khi đổi máy/trình duyệt, hãy nhập file JSON đã sao lưu.
- Xóa dữ liệu website trong trình duyệt có thể làm mất ghi chú nếu chưa sao lưu.

## Ghi chú
Bản hiện tại hỗ trợ tạo/sửa và lưu thủ công, danh mục, Tags, ghim, yêu thích, tìm kiếm, lọc, thùng rác/khôi phục, giao diện sáng/tối và sao lưu JSON.

## Tối ưu bộ nhớ (bản cập nhật)
- Nội dung đầy đủ của mỗi văn bản được lưu riêng trong IndexedDB theo khóa `body:<id>`.
- Khi khởi động, ứng dụng chỉ nạp thông tin danh sách và đoạn xem trước; nội dung đầy đủ chỉ được đọc khi mở văn bản.
- Danh sách hiển thị theo từng đợt 40 văn bản bằng nút **Tải thêm 40 văn bản**.
- Dữ liệu từ phiên bản cũ được chuyển tự động sang cấu trúc mới khi mở ứng dụng lần đầu. Không cần xóa dữ liệu trình duyệt.
- Tìm kiếm nhanh hiện quét tiêu đề, đoạn xem trước, thẻ và danh mục; không quét toàn bộ phần thân văn bản.
- Văn bản mới chỉ được tạo trong cơ sở dữ liệu sau khi nhấn **Lưu văn bản**. Khi sửa văn bản, các thay đổi cũng chỉ được ghi lại sau khi nhấn nút này. Rời trang khi còn thay đổi chưa lưu sẽ có cảnh báo.
- Trong **Thùng rác**, có thể khôi phục từng văn bản, xóa vĩnh viễn từng văn bản hoặc dọn sạch toàn bộ thùng rác. Xóa vĩnh viễn sẽ xóa cả nội dung tương ứng khỏi IndexedDB.
- Bản sao lưu JSON vẫn bao gồm đầy đủ nội dung của tất cả văn bản.
