# Mã hoá chuỗi theo bảng ký tự tuỳ chỉnh

Công cụ web mã hoá một chuỗi văn bản bằng **bảng thay thế ký tự** do người dùng tự định nghĩa. Bạn nhập chuỗi cần mã hoá và tải lên một file cấu hình `.json` ánh xạ từng ký tự sang ký tự khác; công cụ thay thế theo bảng đó và hiển thị kết quả kèm hiệu ứng gõ chữ. Chạy hoàn toàn trong trình duyệt, không gửi dữ liệu đi đâu.

## Cách dùng

1. Mở `index.html` bằng trình duyệt.
2. Nhập chuỗi cần mã hoá vào ô văn bản.
3. Tải lên một file `.json` chứa bảng ánh xạ ký tự (xem `sample.json` làm mẫu).
4. Bấm **Done** để xem chuỗi đã mã hoá.

Bấm biểu tượng ⚠️ ở góc để mở phần "Cách sử dụng" ngay trong trang.

## File cấu hình JSON

Mỗi khoá là ký tự gốc, mỗi giá trị là ký tự thay thế. Ví dụ (trích `sample.json`):

```json
{
  "q": "!",
  "w": "@",
  "e": "#"
}
```

Tự đổi bảng này để có kiểu mã hoá theo ý riêng.

## Cấu trúc

```
├── index.html     # giao diện công cụ
├── style.css      # giao diện, ảnh nền
├── script.js      # đọc file JSON, mã hoá chuỗi, hiệu ứng hiển thị
├── sample.json    # file bảng ký tự mẫu
└── pexels-*.jpg   # ảnh nền
```

## Công nghệ

HTML, CSS, JavaScript thuần (có dùng Font Awesome và jQuery qua CDN).
