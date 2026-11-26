# Báo cáo Day 14 — Cao Van Duong — 2A202604056

- Mã học viên dùng với `--student`: `2A202604056`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (nâng từ 0.1 lên khoảng 0.3–0.4)
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Nhìn ảnh BEV, box thừa nhiều hơn hẳn box sót. Model dự đoán 33 box ở s02f23 nhưng chỉ có 13 vật thể thật, 38 box ở s03f40 nhưng chỉ có 5 vật thể thật. Phần lớn box thừa có score thấp (dưới 0.3–0.4). Nâng `score_thr` sẽ loại bỏ nhiều box ảo mà ít ảnh hưởng đến box đúng (các box đúng thường có score cao > 0.5). Tham số `min_points` cũng có thể giúp loại thêm box có rất ít điểm LiDAR (npts = 1–2), nhưng tác động nhỏ hơn `score_thr`.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604056/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604056/frames_B.txt --config d14_2A202604056/best_config.json --gt d14_2A202604056/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
