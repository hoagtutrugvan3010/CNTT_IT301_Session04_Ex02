# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

| Tầng | balance | Gọi tiếp | Giá trị trả về |
|---|---|---|---|
| 1 | 1.000.000 | | |

Tầng trả về None và lý do; vì sao lỗi là TypeError:

## 2. Điều kiện balance == goal và cơ sở đúng
- Số dư qua các tầng: 0 -> 300.000 -> 600.000 -> 900.000 -> 1.200.000 -> 1.500.000 -> ...

Điều kiện balance == goal không bao giờ đúng, vì số dư nhảy từ 900.000 sang 1.200.000, bỏ qua đúng 1.000.000. Hàm cứ gọi mãi, số dư càng ngày càng lớn hơn mục tiêu, tới khoảng 1000 tầng thì báo RecursionError. Trường hợp số dư ban đầu đã vượt mục tiêu (6.000.000 > 5.000.000) cũng bị y như vậy.

Sửa cơ sở thành >=:
- if balance >= goal:
    return 0
- Lúc này 1.200.000 >= 1.000.000 nên dừng, kết quả là 4 tháng (đúng)

## 3. Góp 0đ: kiểm tra cần thêm
- Với monthly = 0 thì balance + monthly vẫn là balance, nên lời gọi sau giống hệt lời gọi trước. Hàm không tiến về cơ sở, gọi mãi rồi RecursionError.

-  Cần kiểm tra monthly <= 0 (gồm cả 0 và số âm) thì return None đặt kiểm tra này ở đầu hàm, ngay sau điều kiện đã đủ tiền và trước bước đệ quy mình để sau balance >= goal vì nếu người dùng đã đủ tiền thì cần 0 tháng, góp bao nhiêu cũng không quan trọng


## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError
- Sau khi sửa ba lỗi trên, hàm cần 100.000.000 / 50.000 = 2000 tầng đệ quy, cộng thêm 1 tầng cơ sở là 2001 tầng

- Python mặc định chỉ cho khoảng 1000 tầng (sys.getrecursionlimit() = 1000) mỗi lời gọi chưa xong chiếm một khung trên call stack, 2000 tầng vượt giới hạn nên vẫn RecursionError, dù logic đã đúng. Mình đã chạy thử bản đệ quy đã sửa đủ ba lỗi và nó vẫn báo maximum recursion depth exceeded

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy | |
| Vòng lặp | |

## 6. Vì sao không dùng sys.setrecursionlimit(100000)
- nó chỉ nâng con số giới hạn của Python chứ không làm stack thật của máy to ra. Đệ quy quá sâu có thể làm sập luôn chương trình (crash, segmentation fault) thay vì báo RecursionError để còn bắt lỗi được
- Vẫn tốn O(n) bộ nhớ. Mục tiêu cần 200.000 tháng thì lại phải nâng tiếp, không giải quyết tận gốc
- Nó đổi cài đặt cho cả chương trình, ảnh hưởng tới các phần khác của ứng dụng

Bài này vòng lặp làm được với O(1) bộ nhớ nên dùng vòng lặp là hợp lý nhất
