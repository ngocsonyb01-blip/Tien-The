# Tiên Thế

Trình đọc online bản thảo tiểu thuyết tiên hiệp **Tiên Thế** (**510 chương**, ~**966.085 từ** — Giai đoạn 1: `Ch 1–500` hoàn tất, Giai đoạn 2: `Ch 501–510` *Thanh Hư Giới, Nam Vực Khởi Hành*).

## Tính năng trình đọc (`index.html`)

- **Tự động lưu & nhớ tiến độ bền vững qua mọi bản cập nhật:** Sử dụng khóa lưu cố định (`tien_the_all_in_one_state_v1`) theo **số chương**, **chỉ số đoạn văn (`paraIdx`)** và **tỷ lệ cuộn (`scrollPct`)**. Khi cập nhật thêm chương mới (`510`, `550`, `600`...) bằng cách ghi đè đúng file `index.html` trên cùng địa chỉ web, trình duyệt vẫn giữ nguyên đúng chương và đoạn bạn đang đọc.
- **Lưu / Nạp tiến độ JSON:** Nút *Lưu tiến độ* và *Nạp tiến độ* trong thanh Mục lục giúp sao lưu hoặc chuyển tiến độ giữa điện thoại và máy tính.
- **Đọc audio (TTS):** Hỗ trợ Web Speech API có chọn giọng đọc, tốc độ `0.75x – 2.0x` và tự chuyển chương.
- **Giao diện sáng & ngà ấm:** Tùy chỉnh cỡ chữ, tìm kiếm chương, nhảy số chương, 100% không phụ thuộc CDN ngoài.

## Lưu ý bảo quản dữ liệu

Repo này **chỉ chứa file đọc tổng (`index.html`)** để nhẹ và tiện đọc online. Toàn bộ bản thảo Word từng chương, các gói HTML 10 chương, tài liệu thiết lập và bản sao lưu gốc vẫn được giữ nguyên trên máy cục bộ.
