# Bài N3
## Quy tắc 1: Nhóm tiêu đề
- Bộ chọn: `h1, h2`
- Số phần tử khớp: 4 (1 h1 và 3 h2).
- Giải thích: Không dùng bộ chọn rộng hơn như `*` vì chỉ cần định dạng hai loại tiêu đề, không cần thay đổi phông chữ và màu sắc của tất cả phần tử trên trang.

## Quy tắc 2: Mốc giờ
- Bộ chọn: `.schedule > li`
- Số phần tử khớp: 4.
- Giải thích: Không dùng bộ chọn rộng hơn như `li` vì sẽ ảnh hưởng đến cả các mục trong danh sách giải thưởng và lưu ý, trong khi đề yêu cầu giữ nguyên hai danh sách này.
## Quy tắc 3: Các trận
- Bộ chọn: `.schedule > li > ul > li`
- Số phần tử khớp: 4.
- Giải thích:  Không dùng bộ chọn rộng hơn như `.schedule li` vì sẽ chọn cả mốc giờ cấp 1, không chỉ các trận đấu cấp 2.
