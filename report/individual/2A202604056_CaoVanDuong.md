# Báo cáo Day 14 — Cao Van Duong — 2A202604056

- Mã học viên dùng với `--student`: `2A202604056`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (nâng từ 0.1 lên khoảng 0.3–0.4)
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Nhìn ảnh BEV, box thừa nhiều hơn hẳn box sót. Model dự đoán 33 box ở s02f23 nhưng chỉ có 13 vật thể thật, 38 box ở s03f40 nhưng chỉ có 5 vật thể thật. Phần lớn box thừa có score thấp (dưới 0.3–0.4). Nâng `score_thr` sẽ loại bỏ nhiều box ảo mà ít ảnh hưởng đến box đúng (các box đúng thường có score cao > 0.5). Tham số `min_points` cũng có thể giúp loại thêm box có rất ít điểm LiDAR (npts = 1–2), nhưng tác động nhỏ hơn `score_thr`.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (score_thr=0.1, min_points=0) | 66 | 6 | 1 | 26.3 |
| `best_config.json` (score_thr=0.5, min_points=0) | 8 | 7 | 0 | 9.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ 0.1 lên 0.5. `min_points` giữ nguyên 0 vì ở score_thr=0.5 thay đổi min_points không ảnh hưởng chi phí.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  - s02f23: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.4 (tốt nhất có thể 6.4)
  - s03f40: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.0 (tốt nhất có thể 1.0)
  - s04f38: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.0 (tốt nhất có thể 2.0)
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình ổn định — cả 3 lần leave-one-out đều chọn cùng bộ tham số (score_thr=0.5, min_points=0) và đều đạt chi phí tốt nhất có thể. Tôi chọn cấu hình này vì nó giảm chi phí từ 26.3 xuống 9.4 (giảm 64%), chủ yếu nhờ loại bỏ 58 box thừa (từ 66 xuống 8) trong khi chỉ tăng thêm 1 box sót (từ 6 lên 7).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604056/compare/s02f23.jpg)

- `scripts/pp_compare.py` báo giảm 64% công sửa trên tập A (chi phí gốc 26.3 → chi phí sau tune 9.4).
- Dự đoán ở mục 1 đúng hay sai? Dự đoán đúng. Tôi dự đoán `score_thr` là tham số giảm công sửa nhiều nhất vì box thừa áp đảo. Kết quả xác nhận: nâng score_thr từ 0.1 lên 0.5 giảm số box cần xóa từ 66 xuống 8 (giảm 58 box thừa), trong khi số box cần thêm chỉ tăng 1 (từ 6 lên 7). Chi phí xóa giảm mạnh hơn chi phí thêm tăng, nên tổng chi phí giảm rõ rệt.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604056/frames_B.txt --config d14_2A202604056/best_config.json --gt d14_2A202604056/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 37 | 38 | 11 | 54.6 |

- Loại box tốn công sửa nhất ở tập B: Box cần thêm (38 box, đóng góp 38.0 vào chi phí, chiếm 70% tổng chi phí). Đây là các vật thể model bỏ sót hoàn toàn — đặc biệt nhiều ở s05f44 (thêm 11 box) và s01f53 (thêm 8 box). Model KITTI yếu với Pedestrian/Cyclist và không nhận dạng được Truck/Bus, nên nhiều vật thể trong cảnh VF bị bỏ sót dù đã nâng score_thr.

## 5. Giới hạn

- Chỉ có 3 frame tune (tập A) nên cấu hình "tốt nhất" có thể không tổng quát tốt trên 12 frame tập B. Thực tế, tập B có chi phí thêm box cao hơn nhiều so với tập A, cho thấy 3 frame chưa đủ đại diện.
- Model PointPillars huấn luyện trên KITTI chỉ biết 3 lớp (Car, Pedestrian, Cyclist) và không nhận dạng Truck/Bus. Trên dữ liệu VF, xe tải và xe buýt phải dựa vào luật kích thước để đổi lớp, dễ sai.
- Chi phí sửa là công thức (0.3·xóa + 1.0·thêm + 0.5·sửa), không phản ánh thời gian sửa thật trên CVAT — ví dụ thêm một box Pedestrian nhỏ có thể nhanh hơn chỉnh hướng một xe tải dài.
