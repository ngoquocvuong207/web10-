# Editor 2: Bảng so sánh Domain - Hosting - URL

## Mô tả

Trang HTML tĩnh hiển thị bảng so sánh 3 khái niệm cơ bản trong lập trình web: **Domain**, **Hosting**, và **URL**.

## Cấu trúc file

```
project/
└── index.html
```

## Nội dung bảng

| Khái niệm | Định nghĩa | Ví dụ |
|---|---|---|
| Domain | Tên miền — địa chỉ dễ nhớ thay thế cho địa chỉ IP | `example.com` |
| Hosting | Dịch vụ lưu trữ file, dữ liệu website trên máy chủ | GitHub Pages, Netlify |
| URL | Địa chỉ đầy đủ truy cập tài nguyên trên web | `https://example.com/products/list?page=2#top` |

## Cách chạy

1. Lưu file `index.html` về máy
2. Mở bằng trình duyệt (nhấp đôi vào file hoặc kéo vào Chrome/Firefox)
3. Hoặc dán nội dung vào [CodePen](https://codepen.io) để xem trực tiếp online

## Đẩy lên GitHub Pages

```bash
# 1. Tạo repo mới trên GitHub (ví dụ: domain-hosting-url)
git clone https://github.com/<username>/domain-hosting-url.git

# 2. Copy file index.html vào thư mục repo
# 3. Commit và push
git add index.html
git commit -m "Add domain-hosting-url comparison table"
git push origin main

# 4. Vào Settings > Pages > chọn branch main, thư mục root > Save
# Link: https://<username>.github.io/domain-hosting-url/
```

## Yêu cầu đã đáp ứng

- [x] Có tiêu đề trang `<h1>`
- [x] Có bảng `<table>` so sánh 3 khái niệm
- [x] Đủ 3 hàng: Domain, Hosting, URL
- [x] Mỗi hàng có định nghĩa và ví dụ minh họa
- [x] File duy nhất `index.html`, không phụ thuộc file ngoài
