# Báo cáo Day 14 — Đinh Thành Vinh — 2A202603044

- Mã học viên dùng với `--student`: `2A202603044`
- `seed_tag` trong `frames_A.txt`: `<dán_mã_seed_tag_của_bạn_vào_đây>`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng `score_thr` lên khoảng `0.4` kết hợp với `min_points` khoảng `5`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát ảnh BEV và kết quả đánh giá cấu hình gốc trên tập A (3 frame: `s01f15`, `s04f12`, `s05f16`), mô hình sinh ra tới 88 box trong khi Ground Truth chỉ có 36 vật thể thật (khớp 31, **xóa 57**, thêm 5, sửa 1, tổng chi phí = **22.6**). Như vậy, **box thừa chiếm tỷ lệ áp đảo** (57/88 box dự đoán là nhận diện nhầm), tập trung chủ yếu ở hàng cây hai bên vỉa hè, dải phân cách cứng và khu vực ngoài lòng đường. Các box nhiễu này thường có điểm tự tin (`score`) thấp và ít điểm LiDAR phản xạ; do đó nâng ngưỡng `score_thr` và `min_points` sẽ loại bỏ phần lớn box giả để giảm mạnh chi phí xóa mà vẫn giữ được các phương tiện thật ở gần xe chủ.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 57 | 5 | 1 | 22.6 |
| `best_config.json` | 8 | 9 | 0 | 11.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5` (giữ `min_points: 0`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  s01f15: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.3 (tốt nhất có thể 3.3)
  s04f12: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.6 (tốt nhất có thể 3.6)
  s05f16: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.5 (tốt nhất có thể 4.5)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: **Có, rất ổn định.** Khi chạy đánh giá chéo leave-one-out trên cả 3 frame (`s01f15`, `s04f12`, `s05f16`), mô hình đều hội tụ về cùng một bộ tham số tối ưu `{'score_thr': '0.5', 'min_points': '0'}` và đạt đúng mức chi phí thấp nhất có thể trên từng frame riêng lẻ (lần lượt là 3.3, 3.6 và 4.5). Do đó, tôi chọn cấu hình này để áp dụng cho tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603044/compare/s01f15.jpg)

- `scripts/pp_compare.py` báo giảm **50%** công sửa trên tập A (tổng chi phí giảm từ 22.6 xuống 11.4).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Dự đoán ở mục 1 đúng về xu hướng chính nhưng chưa tối ưu hết mức độ.** Ở mục 1, tôi đoán đúng rằng việc nâng `score_thr` là yếu tố quyết định để dọn hộp rác, nhưng dự đoán ngưỡng dừng ở `score_thr = 0.4` và `min_points = 5` (chi phí 14.3). Thực tế qua sweep cho thấy nâng `score_thr` lên `0.5` giúp giảm mạnh số box phải **xóa** từ **57 xuống còn 8 box** (giảm tới 49 box rác) và giảm box **sửa** từ **1 xuống 0**, trong khi chỉ làm tăng nhẹ số box phải **thêm** từ **5 lên 9 box** (+4 box sót), qua đó tối ưu tổng chi phí xuống mức thấp nhất là 11.4; đồng thời ở mức `score_thr = 0.5` thì `min_points` (0, 5 hay 10) cho kết quả hoàn toàn như nhau vì các box có độ tự tin cao đều đã có đủ số điểm LiDAR.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603044/frames_B.txt --config d14_2A202603044/best_config.json --gt d14_2A202603044/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 56 | 8 | 1 | 25.3 |

- Loại box tốn công sửa nhất ở tập B: **Box cần xóa (56 box, chiếm 16.8/25.3 điểm chi phí — khoảng 66.4% tổng chi phí)**, chủ yếu là các dự đoán nhầm (`Car` và `Cyclist`) xuất hiện ở bụi cây, dải phân cách cứng và vỉa hè ngoài lòng đường trên 12 frame (trung bình ~4.7 box rác/frame, nhiều nhất ở `s05f30` với 8 box và `s02f23` với 7 box). Tuy nhiên, tỷ lệ khớp đạt rất cao (106/114 vật thể thật được giữ lại), chỉ cần vẽ thêm 8 box bị sót và chỉnh kích thước/nhãn 1 box.

## 5. Giới hạn

- **Cỡ mẫu tập tune nhỏ (chỉ 3 frame ở tập A):** Việc tối ưu tham số trên 3 frame chưa bao quát hết mọi bối cảnh giao thông phức tạp (như nút giao đông đúc, ban đêm hoặc khu vực nhiều xe hai bánh), khiến khi sang 12 frame tập B vẫn còn trung bình ~4.7 box giả mỗi frame cần xóa.
- **Lệch miền dữ liệu (Domain Gap) và thiếu lớp nhãn của model KITTI:** Mô hình PointPillars pre-trained trên bộ dữ liệu KITTI không có lớp `Truck` và `Bus`, nên thường gán nhầm xe tải/xe buýt thành `Car` với kích thước ngắn hơn thực tế, đồng thời dễ nhận nhầm cấu trúc cây cối, cột điện và dải phân cách đặc trưng của đường phố Việt Nam thành phương tiện.
- **Hàm chi phí mới chỉ là công thức ước lượng tuyến tính:** Công thức chi phí hiện tại gán trọng số cố định cho thao tác xóa/thêm/sửa mà chưa phản ánh chính xác thời gian thao tác thực tế trên CVAT 3D (ví dụ việc vẽ mới một cuboid 3D bị che khuất một phần tốn nhiều thời gian căn chỉnh trên cả 3 mặt phẳng và 7 camera hơn nhiều so với việc bấm phím xóa một box thừa).
