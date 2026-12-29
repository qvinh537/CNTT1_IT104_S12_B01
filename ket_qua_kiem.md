# Phiếu kết quả đo trang cũ

Họ tên: Pham Quang Vinh
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): chrome://version

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) |980|
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 px; khung lọc 240 px và thẻ sản phẩm 200 px không co, làm nhiều phần tử vượt mép phải|
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) |Nút "Thêm vào giỏ": 25 px. Liên kết menu: đề không cho chiều cao (chữ 14 px, bị bẻ hai dòng), cần tự đo|
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | 390 và 390 |
