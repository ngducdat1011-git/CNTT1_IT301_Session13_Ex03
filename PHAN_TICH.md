# Phân tích lỗi: tra cước chuyến đi

## 1. Chạy tay kịch bản (mã hiện tại)

Sau từng lệnh put, các ô liên quan có nội dung:

| Lệnh | Ô 6 | Ô 3 |
|---|---|---|
| Ban đầu | [] | [] |
| put("CX0001", 125000) | [["CX0001", 125000]] | [] |
| put("CX0002", 48000) | [["CX0001", 125000]] | [] |
| put("CX0009", 0) | [["CX0001", 125000], ["CX0009", 0]] | [] |
| put("CX0017", 230000) | [["CX0001", 125000], ["CX0009", 0]] | [["CX0017", 230000]] |
| put("CX0028", 61000) | [["CX0001", 125000], ["CX0009", 0]] | [["CX0017", 230000], ["CX0028", 61000]] |

CX0002 nằm ở ô 7 nên không làm thay đổi ô 6 hoặc ô 3.

## 2. Chạy tay get("CX0028") với mã hiện tại

_index("CX0028") trả về 3, vì vậy get lấy ô 3. Ô này có hai cặp theo thứ tự:

1. ["CX0017", 230000]
2. ["CX0028", 61000]

Mã cũ chỉ kiểm tra bucket[0], do mã này khác CX0028, điều kiện sai và hàm đi đến return None. Hàm không kiểm tra cặp thứ hai nên bỏ sót chuyến CX0028.

## 3. Chuyến nào tra được trong cùng một ô

Với mã cũ, chuyến được thêm đầu tiên vào ô thường tra được vì nó nằm ở bucket[0]. Các chuyến thêm sau vào cùng ô không tra được bằng get, do hàm chỉ kiểm tra phần tử đầu tiên. Vì vậy CX0017 tra được còn CX0028 không tra được: yếu tố quyết định là vị trí/thứ tự cặp trong danh sách chaining, không phải chuyến nào quan trọng hơn.

## 4. Dòng làm default bị bỏ qua

Dòng return None ở cuối get làm mất giá trị default mà người gọi truyền vào. Sửa thành return default. Khi không tìm thấy khóa, get("CX0099", -1) sẽ trả -1; nếu không truyền đối số thứ hai thì trả None.

## 5. if fare: và chuyến 0 đồng

Sau khi sửa get để duyệt hết ô, get("CX0009") trả về 0. Tuy nhiên fare_message vẫn báo không tìm thấy vì điều kiện if fare: coi 0 là giá trị sai trong Python. Các giá trị như None, "", False, [] cũng bị coi là sai trong ngữ cảnh điều kiện. Với bài này cần phân biệt rõ None (không tìm thấy) với 0 (chuyến miễn phí).

## 6. Hai cách phân biệt 0 đồng với không có

-fare is None: chỉ coi None là không tìm thấy. Đây là cách an toàn hơn vì cước âm (ví dụ -1 do hoàn tiền/điều chỉnh) vẫn là cước hợp lệ và không bị nhầm thành không có chuyến.
-ledger.get(code, -1) rồi so sánh với -1: phân biệt được 0 với -1 nếu chắc chắn cước không bao giờ âm. Nhưng nếu sau này -1 là một cước hợp lệ thì sẽ trùng với giá trị đánh dấu và gây nhập nhằng.

Vì thế chọn fare = ledger.get(code) rồi kiểm tra fare is None.

## 7. Chi phí duyệt cả ô

Duyệt cả danh sách trong một ô là yêu cầu bắt buộc của chaining. Với hàm băm rải đều và hệ số tải α = n/m = 0,5, số cặp trung bình cần so sánh cho một lần tìm kiếm **thành công** xấp xỉ 1 + α/2 = 1,25 cặp. Một lần tìm kiếm **không thành công** trung bình xem α = 0,5 cặp. Do đó chi phí kỳ vọng vẫn là O(1) khi hệ số tải được giữ ở mức nhỏ; không phải cứ duyệt cả ô là phải duyệt toàn bộ bảng.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chuyến đầu ô: thêm ("CX0002", 48000), tra CX0002 | 48000 | Đạt |
| Chuyến thứ hai và thứ ba cùng ô: thêm CX0001, CX0009, CX0017; tra CX0009, CX0017 | 0, 230000 | Đạt |
| Chuyến 0 đồng: thêm ("CX0009", 0), gọi fare_message | Chuyến CX0009: 0đ | Đạt |
| Mã không có: gọi get("CX0099") và get("CX0099", -1) | None và -1 | Đạt |
| Bảng rỗng: TripLedger().get("CX0001", "trống") | "trống" | Đạt |
