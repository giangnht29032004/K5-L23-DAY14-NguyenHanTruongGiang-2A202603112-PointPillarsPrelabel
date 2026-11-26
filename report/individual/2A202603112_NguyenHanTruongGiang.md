# Báo cáo Day 14 — Nguyễn Hán Trường Giang — 2A202603112

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `112`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Thừa nhiều box.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 53 | 7 | 3 |24.4 |
| `best_config.json` | 13 | 16 | 2 | 20.9 |

- Tham số đã đổi trong `best_config.json`: score_thr
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): 
Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s02f20: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 5.4 (tốt nhất có thể 4.6)
  s03f40: cấu hình chọn {'score_thr': '0.1', 'min_points': '5'} → 10.6 (tốt nhất có thể 3.0)
  s05f26: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 13.1 (tốt nhất có thể 7.1)
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình ổn định nhưng tôi không chọn do tôi tin tưởng khả năng annotation của mình hơn.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_112/compare/s02f20.jpg)

- `scripts/pp_compare.py` báo giảm 14% công sửa trên tập A.
- Dự đoán ở mục 1 đã đúng bởi vì khi tăng score_thr số lượng box rác đã bị xóa đi rất nhiều

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`: TỔNG (12 frame có nhãn): GT 176, dự đoán 210, khớp 150, xóa 60, thêm 26, sửa 10 → chi phí 49.0

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 60 | 26 | 10 | 49.0 |

- Loại box tốn công sửa nhất ở tập B: car

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): 
GH1: model không gán truck và bus.
GH2: rất hay gán nhầm bụi cây thành pedestrian hoặc cyclic hoặc car.
