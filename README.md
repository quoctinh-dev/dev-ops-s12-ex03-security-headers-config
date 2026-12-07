# Bài 3: Cấu hình Header Security

## 1. Cấu trúc thư mục
- `default.conf`: Cấu hình Nginx trên cổng `443` kèm các header bảo mật (`X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security`).
- `README.md`: Giải thích tác dụng các header và lệnh kiểm chứng bằng `curl -I`.

## 2. Các HTTP Security Headers đã cấu hình
- `X-Frame-Options: SAMEORIGIN`: Chống Clickjacking bằng cách chỉ cho phép nhúng frame cùng origin.
- `X-Content-Type-Options: nosniff`: Chống MIME-sniffing.
- `Strict-Transport-Security: max-age=31536000; includeSubDomains`: Bắt buộc dùng HTTPS trong 365 ngày cho domain và các subdomain.

## 3. Kiểm tra cú pháp, reload và kiểm chứng bằng `curl -I`
```bash
sudo nginx -t
sudo systemctl reload nginx
curl -Ik [https://secure.example.com](https://secure.example.com)