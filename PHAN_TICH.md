# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

Với `nightly = [800, 800, 950, 1200, 1200, 800, 750]`:

- Mảng hiện tại (`build_prefix` cũ): `[800, 1600, 2550, 3750, 4950, 5750, 6500]` (dài 7).
- Mảng đúng: `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]` (dài 8).

Hai mảng khác nhau ở chỗ: mảng hiện tại thiếu phần tử `0` ở đầu, dẫn đến mọi phần tử bị lệch sang trái 1 vị trí (`prefix_cũ[k]` đang lưu tổng `k + 1` đêm đầu thay vì `k` đêm đầu) và độ dài chỉ bằng `len(nightly)` thay vì `len(nightly) + 1`.

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào

Với mảng hiện tại:
- `prefix[5]` = 5750 (tổng 6 đêm đầu: đêm 0..5).
- `prefix[2]` = 2550 (tổng 3 đêm đầu: đêm 0..2).
- `prefix[5] - prefix[2] = 5750 - 2550 = 3200`.

Thực chất nó đang cộng các đêm **3, 4, 5** (`1200 + 1200 + 800 = 3200`) thay vì các đêm 2, 3, 4 (`950 + 1200 + 1200 = 3350`).

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn

- Nhận 0 trả 7 gây `IndexError` vì `checkout = 7`, nhưng mảng `prefix` hiện tại chỉ dài 7 (chỉ số hợp lệ từ `0` đến `6`), nên `prefix[7]` vượt quá phạm vi list.
- Nhận 0 trả 1 ra đúng 800 là do may mắn: `prefix[1] - prefix[0] = 1600 - 800 = 800`, tình cờ đây chính là giá của đêm 1. Vì đêm 0 và đêm 1 cùng có giá 800 nên kết quả trùng khớp với đêm 0.
- Nếu đêm 1 có giá 950 thì `prefix` là `[800, 1750, ...]`, khi đó `prefix[1] - prefix[0] = 1750 - 800 = 950`, dòng đó sẽ in:
  `Nhận 0, trả 1: 2 đêm, 950 nghìn đồng`.

## 4. Lỗi số đêm

- Dòng làm số đêm thừa một trong `report` là: `nights = checkout - checkin + 1` (vì không tính đêm của ngày trả phòng, số đêm phải là `checkout - checkin`).
- Khách nhận 2 trả 5 ở những đêm: **đêm 2, đêm 3, đêm 4** (tổng cộng 3 đêm).

## 5. Chạy tay sau khi sửa

Mảng đúng: `prefix = [0, 800, 1600, 2550, 3750, 4950, 5750, 6500]`.

- `stay_total(prefix, 5, 6) = prefix[6] - prefix[5] = 5750 - 4950 = 800`.
- `stay_total(prefix, 0, 7) = prefix[7] - prefix[0] = 6500 - 0 = 6500`.

## 6. 10.000 lượt báo giá trên 365 đêm

- Cộng lại từ đầu mỗi lượt (trường hợp xấu nhất là cộng cả 365 đêm): khoảng `10.000 × 364 = 3.640.000` (xấp xỉ `3,65 × 10^6`) phép cộng.
- Dùng mảng cộng dồn: dựng mảng một lần hết `365` phép cộng, sau đó `10.000` lượt báo giá mỗi lượt chỉ cần `1` phép trừ (tổng cộng `365` phép cộng + `10.000` phép trừ).

## 7. Độ phức tạp

- `build_prefix`: thời gian `O(n)` với `n` là số đêm.
- `stay_total`: thời gian `O(1)`.
- Bộ nhớ phụ của mảng cộng dồn: `O(n)` (cần một list dài `n + 1`).

## 8. Bộ dữ liệu thử

| Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| 0, 1 (một đêm đầu tuần) | 1 đêm, 800 nghìn đồng | Nhận 0, trả 1: 1 đêm, 800 nghìn đồng |
| 3, 4 (một đêm cuối tuần) | 1 đêm, 1200 nghìn đồng | Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng |
| 0, 7 (cả tuần) | 7 đêm, 6500 nghìn đồng | Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng |
| 6, 7 (đêm cuối cùng) | 1 đêm, 750 nghìn đồng | Nhận 6, trả 7: 1 đêm, 750 nghìn đồng |
| 2, 4 (hai đêm khác giá: 950 + 1200) | 2 đêm, 2150 nghìn đồng | Nhận 2, trả 4: 2 đêm, 2150 nghìn đồng |
