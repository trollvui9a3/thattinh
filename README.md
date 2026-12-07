# AfterNote

Một website ghi chú/nhật ký cá nhân chạy hoàn toàn trên trình duyệt và có thể triển khai miễn phí bằng GitHub Pages.

## Chạy thử
Mở `index.html` bằng trình duyệt.

## Đưa lên GitHub Pages
1. Đăng nhập GitHub và tạo repository mới, ví dụ `afternote`.
2. Chọn Public (hoặc cấu hình Pages phù hợp với gói tài khoản).
3. Upload `index.html` lên thư mục gốc của repository và commit.
4. Vào **Settings → Pages**.
5. Trong **Build and deployment**, chọn **Deploy from a branch**.
6. Chọn branch `main`, folder `/ (root)`, rồi nhấn **Save**.
7. Đợi GitHub tạo website; địa chỉ thường có dạng `https://TEN-GITHUB.github.io/afternote/`.

## Lưu trữ dữ liệu
- Ghi chú tự lưu vào LocalStorage của trình duyệt trên thiết bị hiện tại.
- Dữ liệu không tự đồng bộ giữa các thiết bị/trình duyệt và không được gửi lên GitHub.
- Dùng nút **Sao lưu** thường xuyên để tải file JSON dự phòng.
- Xóa dữ liệu trình duyệt hoặc dùng chế độ ẩn danh có thể làm mất ghi chú. Hãy giữ file sao lưu ở nơi an toàn.
