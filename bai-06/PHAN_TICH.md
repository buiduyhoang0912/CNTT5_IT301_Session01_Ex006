# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên
Phép batch / 2 cho kiểu số thực (float), ví dụ 625 / 2 = 312.5.
Biểu thức chia đôi làm tròn lên chỉ dùng số nguyên: (batch + 1) // 2.
Thử với 625 đơn: (625 + 1) // 2 = 313, nửa còn lại là 312, cộng lại đủ 625 đơn, không mất đơn nào.

## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
|---|---|---|---|
| 1 | 1000 | 1000 >= 500 (Đúng) | 500 |
| 2 | 500 | 500 >= 500 (Đúng) | 250 |
| Dừng | 250 | 250 >= 500 (Sai) | - |

Bị chia thêm 1 lần vì dùng >=: khi batch vừa giảm xuống đúng 500 bằng sức chứa, 500 >= 500 vẫn đúng nên bị chia tiếp thành 250.

Cách sửa điều kiện: Đổi while batch >= capacity: thành while batch > capacity:.

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

| Lượt | batch (dùng /) | batch (dùng // làm tròn lên) |
|---|---|---|
| 1 | 50.0 | 50 |
| 2 | 25.0 | 25 |
| 3 | 12.5 | 13 |
| ... | tiến dần về 0 | giảm tới 1 rồi đứng yên vì (1 + 1) // 2 = 1 |

Do batch không bao giờ nhỏ hơn 0 được (với / thì cứ nhỏ dần mãi về 0, còn với (batch + 1) // 2 thì kẹt ở 1), điều kiện batch >= 0 luôn đúng nên lặp vô hạn.

Kiểm tra cần thêm trước vòng lặp: if capacity <= 0: return None

## 4. Số lần chia đôi theo n

| n | Số lần chia |
|---|---|
| 1.000 | 1 |
| 10.000 | 5 |
| 100.000 | 8 |
| 1.000.000 | 11 |

Khi n tăng 10 lần (với sức chứa 500), số lần chia tăng thêm khoảng 3 đến 4 lần.

## 5. Vì sao là O(log n)
Mỗi lượt lặp số đơn giảm đi một nửa chứ không duyệt qua từng đơn, nên số bước tăng theo logarit của n, tức là O(log n) chứ không phải O(n).
Tài liệu không cần ghi cơ số của log vì các logarit khác cơ số chỉ chênh nhau một hằng số nhân, mà trong Big-O thì hằng số được bỏ qua.

## 6. Ước lượng với 8.000.000 đơn
Ước lượng: 8.000.000 = 8 x 1.000.000 = 2^3 x 1.000.000. Chia đôi 3 lần đầu thì về 1.000.000 đơn, cộng thêm 11 lần chia của 1.000.000 đơn nên ước lượng cần 3 + 11 = 14 lần.
Chạy kiểm chứng: split_batches(8000000, 500) ra (14, 489), đúng 14 lần chia.
