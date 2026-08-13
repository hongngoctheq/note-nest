# Trang Mở — website notebook

Website tĩnh chạy trực tiếp trên GitHub Pages, không cần cài đặt thư viện.

## Đưa lên GitHub Pages

1. Tạo một repository mới trên GitHub.
2. Tải ba file `index.html`, `styles.css`, `app.js` lên thư mục gốc của repository.
3. Vào **Settings → Pages**.
4. Trong **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn nhánh **main**, thư mục **/(root)** và bấm **Save**.

Sau vài phút, GitHub sẽ hiển thị đường dẫn website.

## Dữ liệu và giới hạn của V1

- Notebook, trang ghi chép, mind map và nét vẽ được lưu trong trình duyệt đang dùng.
- Nút mũi tên xuống ở góc trên giúp xuất bản sao lưu JSON. Nút mũi tên lên dùng để khôi phục.
- Vì GitHub Pages không có cơ sở dữ liệu, dữ liệu chưa tự đồng bộ giữa điện thoại và máy tính.
- PDF được chọn chỉ mở trong phiên làm việc hiện tại; trình duyệt không lưu toàn bộ tệp PDF vào website. Ghi chú và nét vẽ vẫn được lưu.

## Các file cần giữ

- `index.html`: cấu trúc giao diện.
- `styles.css`: màu sắc và bố cục responsive.
- `app.js`: chức năng notebook, trình soạn thảo, PDF, mind map và lưu dữ liệu.
