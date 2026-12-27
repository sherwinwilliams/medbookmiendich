# MedBook — Miễn dịch học

Ứng dụng học tập tĩnh, không cần cài package. Nội dung tên bài và chủ đề được tổng hợp từ mục lục, tiêu đề trang và các trang đọc được trong bản scan giáo trình PNT. Phần ghi chú được diễn đạt lại để ôn tập; đối chiếu giáo trình gốc khi cần nguyên văn hoặc đề mục chi tiết.

## Chạy thử trên máy

Mở terminal tại thư mục này và chạy:

```sh
node serve.mjs
```

Sau đó mở `http://127.0.0.1:4173`. Ứng dụng dùng Google Fonts nếu thiết bị có kết nối mạng; nếu không, trình duyệt dùng font dự phòng.

Tiến độ, câu trả lời, EXP, sao và mục rà soát được lưu trong `localStorage` của trình duyệt theo khóa `medbook_miendich_v1`.

