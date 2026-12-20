# Quản lý người dùng — lưu trữ mã hoá Base64

Ứng dụng web nhỏ quản lý danh sách người dùng (thêm, tìm, sửa, xoá) chạy hoàn toàn ở trình duyệt. Dữ liệu được lưu trong `localStorage` và mã hoá bằng **Base64** trước khi lưu, giải mã khi hiển thị. Đây là bài tập thực hành thao tác DOM và lưu trữ phía máy khách.

## Tính năng

- Thêm người dùng với các trường: tên, email, mật khẩu, chức vụ, trạng thái, số điện thoại.
- Hiển thị danh sách, tìm theo tên, cập nhật và xoá.
- Mỗi giá trị được mã hoá Base64 (`btoa`/`atob`) trước khi ghi vào `localStorage`.

> Lưu ý: Base64 chỉ là mã hoá chuyển dạng, **không phải bảo mật**. Không dùng cho mật khẩu thật.

## Chạy thử

Mở `index.html` bằng trình duyệt là chạy được, không cần cài gì.

## Cấu trúc

```
├── index.html     # giao diện và biểu mẫu
├── style.css      # giao diện
├── script.js      # thêm/tìm/sửa/xoá, mã hoá Base64, localStorage
└── *.jpg          # ảnh nền
```

## Công nghệ

HTML, CSS, JavaScript thuần.
