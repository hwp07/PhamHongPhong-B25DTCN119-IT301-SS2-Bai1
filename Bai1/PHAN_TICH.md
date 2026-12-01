# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Với danh sách 4 đơn (`len(orders) == 4`), điều kiện `i < len(orders) - 1` tương đương `i < 3`, nên biến `i` chỉ chạy các giá trị `0, 1, 2`.
- Đơn không bao giờ được xét là **đơn cuối cùng** ở vị trí `3` (`DH1004`, trạng thái `"Đang giao"`).

## 2. Bảng chạy tay lần tra DH0903

Danh sách tuần trước: `DH0901` (Đã giao), `DH0902` (Đã hủy), `DH0903` (Đang giao). Điều kiện lặp hiện tại: `i < 2`.

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 1 | `DH0901` (Đã giao) | Không khớp mã `DH0903`, tăng `i` lên `1` |
| 2 | 1 | 1 | `DH0902` (Đã hủy) | Gặp `continue`, nhảy thẳng lên đầu `while`; bỏ qua `checked += 1` và `i += 1` |
| 3 | 1 | 1 | `DH0902` (Đã hủy) | Gặp `continue` lần nữa; `i` vẫn là `1`, `checked` vẫn là `1` |

Vì sao vòng lặp không dừng:
- Từ **lượt 2** trở đi, giá trị của `i` không còn thay đổi (mãi bằng `1`). Vì `1 < 2` luôn đúng nên vòng lặp `while` chạy vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- Dòng lệnh làm vòng lặp bỏ qua `i += 1` là lệnh `continue` trong nhánh `if orders[i]["status"] == "Đã hủy":`.
- Viết lại thân vòng lặp sao cho ở mọi lượt `i` đều tăng (và mỗi đơn được đọc đều cộng vào `checked`):

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

- Trong mã hiện tại, đơn đã hủy **không** được cộng vào `checked` vì lệnh `continue` nằm trước `checked += 1`.
- Theo quy ước, mỗi đơn được đọc (kể cả đơn đã hủy) đều phải tính là 1 vào `checked`, nên cần đặt `checked += 1` ở đầu thân vòng lặp trước khi kiểm tra trạng thái.

## 5. Tra mã DH0902 phải trả về gì

- Tra mã `DH0902` phải trả về `(None, 3)`.
- Không được trả về vị trí `1` vì theo quy tắc nghiệp vụ, đơn có trạng thái `"Đã hủy"` coi như không có (không hợp lệ để trả về vị trí). Hàm vẫn phải duyệt hết cả 3 đơn trong danh sách trước khi kết luận không tìm thấy nên số đơn đã xét là `3`.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Khi khách có $n$ đơn ($n \ge 1$):
- **Trường hợp tốt nhất**: xét **1** đơn (đơn cần tìm nằm ngay ở vị trí đầu tiên `i = 0` và không bị hủy). Nếu danh sách rỗng ($n = 0$), số đơn đã xét là **0**.
- **Trường hợp xấu nhất**: xét **$n$** đơn. Xảy ra khi đơn cần tìm nằm ở vị trí cuối cùng `n - 1`, hoặc mã đơn không có trong danh sách, hoặc mã cần tìm thuộc về một đơn đã bị hủy (hàm phải duyệt hết toàn bộ danh sách).

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `today`, `"DH1004"` (đơn cuối) | `(3, 4)` | `(3, 4)` |
| Mã không có | `today`, `"DH9999"` | `(None, 4)` | `(None, 4)` |
| Danh sách rỗng | `[]`, `"DH1001"` | `(None, 0)` | `(None, 0)` |
