# Báo cáo Day 14 — Phan Lê Hoàng Phúc — 2A202603180

- Mã học viên dùng với `--student`: `180`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng `score_thr` (từ `0.1` lên khoảng `0.3–0.4`), kết hợp với `min_points` ở mức nhỏ (`3` hoặc `5`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Trên 3 frame tập A (`s03f33`, `s04f42`, `s05f05`), box thừa nhiều hơn rất nhiều so với box sót: cấu hình gốc sinh ra tới 81 box dự đoán trong khi nhãn tham chiếu chỉ có 31 box, dẫn đến phải xóa 54 box thừa (chiếm khoảng 80% tổng chi phí) và chỉ thêm 4 box bị sót, 0 box cần sửa. Quan sát ảnh BEV và khi sửa trên CVAT cho thấy phần lớn box thừa là nhiễu ở lề đường, cây cối và các box `Cyclist`, `Pedestrian` có điểm tin cậy thấp.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (score_thr=0.1, min_points=0) | 54 | 4 | 0 | 20.2 |
| best_config.json (score_thr=0.5, min_points=0) | 15 | 5 | 0 | 9.5 |

- Tham số đã đổi trong best_config.json: score_thr tăng từ 0.1 lên 0.5, còn min_points giữ nguyên bằng 0. Trên bảng sweep, cặp score_thr=0.5 và min_points=5 cũng cho cùng mức chi phí 9.5, còn khi tăng min_points lên 10 thì chi phí tăng lên 10.5 vì bị sót thêm 1 box thật.
- Kết quả leave-one-out in ra từ scripts/pp_sweep.py:

```text
Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s03f33: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.4 (tốt nhất có thể 4.4)
  s04f42: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.3 (tốt nhất có thể 1.3)
  s05f05: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.8 (tốt nhất có thể 3.8)
```

- Nhận xét độ ổn định và lý do chọn cấu hình: Cấu hình score_thr=0.5 và min_points=0 chạy khá ổn định trên cả 3 frame tập A. Ở cả 3 lượt leave-one-out, cấu hình chọn từ 2 frame còn lại đều ra đúng score_thr=0.5, min_points=0 và đạt bằng mức thấp nhất có thể trên frame kiểm tra (lần lượt là 4.4, 1.3 và 3.8). Mình quyết định chọn cấu hình này cho tập B vì nó lọc bớt được tới 39 box thừa mà chỉ làm sót thêm 1 box thật trên tập A, đồng thời không đẩy min_points lên cao tránh làm rơi các xe ở xa. Dù vậy, mình vẫn lưu ý rằng tập tune chỉ có 3 frame nên kết quả tốt trên tập A chưa chắc đã giữ nguyên khi sang tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_180/compare/s03f33.jpg)

- Kết quả từ scripts/pp_compare.py cho thấy cấu hình mới giảm 53% công sửa trên tập A, từ 20.2 xuống còn 9.5. Cụ thể từng frame: s03f33 giảm từ 11.3 xuống 4.4, s04f42 giảm từ 3.7 xuống 1.3 và s05f05 giảm từ 5.2 xuống 3.8.
- Đối chiếu với dự đoán ở mục 1: Dự đoán ban đầu của mình đúng về hướng chính nhưng hơi lệch ở mức tham số cụ thể. Đúng ở chỗ tăng score_thr thật sự là yếu tố giúp giảm công sửa nhiều nhất, vì số box phải xóa giảm mạnh từ 54 xuống 15 (giảm được 11.7 điểm chi phí), trong khi số box phải thêm chỉ tăng nhẹ từ 4 lên 5 (tăng 1.0 điểm) và số box sửa vẫn bằng 0, nên tổng chi phí giảm ròng 10.7 điểm. Phần lệch là lúc đầu mình nghĩ mức tốt nhất chỉ nằm quanh 0.3 đến 0.4 kết hợp min_points bằng 3 hoặc 5, nhưng thực tế chạy sweep thì score_thr=0.5 mới cho chi phí thấp nhất (9.5 so với 15.1 ở mức 0.3 và 14.0 ở mức 0.4). Ngoài ra ở mức score_thr=0.5, min_points=0 và min_points=5 cho kết quả giống hệt nhau vì các box nhiễu ít điểm đã bị ngưỡng điểm 0.5 lọc bỏ trước rồi.

## 4. Tập B

Số đo từ scripts/pp_prelabel.py trên 12 frame tập B với best_config.json và ref_B.json:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 28 | 18 | 2 | 27.4 |

Trên tổng 12 frame tập B có 155 box tham chiếu, model dự đoán 165 box và khớp 137 box. Frame tốn công nhất là s01f01 với 3 box xóa, 10 box thêm và 0 box sửa (chi phí 10.9), tiếp theo là s05f46 (chi phí 3.9) và s05f15 (chi phí 3.5).

- Loại box tốn công sửa nhất ở tập B: Các vật thể bị model bỏ sót phải vẽ mới hoàn toàn (18 box thêm, chiếm khoảng 65.7% tổng chi phí 27.4). Khi so sánh số lượng theo lớp giữa pred_B.json (147 Car, 17 Cyclist, 1 Pedestrian) và ref_B.json (133 Car, 12 Cyclist, 4 Truck, 3 Bus, 3 Pedestrian), mình thấy các nhóm tốn công nhất gồm xe hai bánh Cyclist và người đi bộ Pedestrian ở xa hoặc bị khuất (như ở s01f01 phải thêm 10 box, trong đó có 5 Cyclist và 2 Pedestrian), cùng các xe cỡ lớn như Truck (4 box) và Bus (3 box) do model KITTI không học trực tiếp nên dễ bỏ sót hoặc nhận nhầm thành Car. Bên cạnh đó vẫn còn 28 box thừa chủ yếu là Car và Cyclist nhiễu ở lề đường cần xóa.

## 5. Giới hạn

- Tập tune quá ít dữ liệu: Tập A chỉ gồm 3 frame nên rất dễ khớp quá mức với 3 cảnh đó. Dù leave-one-out trên tập A rất đẹp, khi mang score_thr=0.5 sang 12 frame tập B thì số box bị sót tăng lên 18 box, đặc biệt ở cảnh đông như s01f01. Điều này cho thấy ngưỡng 0.5 hơi chặt với một số khung hình có nhiều Cyclist và Pedestrian.
- Khác biệt giữa dữ liệu huấn luyện KITTI và dữ liệu VF: Trọng số PointPillars được huấn luyện trên bộ KITTI với LiDAR 64 tia, chỉ nhìn phía trước và chỉ có 3 lớp Car, Cyclist, Pedestrian. Khi áp sang dữ liệu VF 360 độ, model không nhận diện trực tiếp được Truck và Bus (chỉ đổi nhãn dựa trên luật kích thước) và dễ bỏ sót người đi bộ hoặc xe máy ở khoảng cách xa.
- Công thức chi phí chỉ mang tính ước lượng: Trọng số 0.3 cho xóa, 1.0 cho thêm và 0.5 cho sửa chỉ là quy ước của bài lab để so sánh cấu hình, chưa phải thời gian hay giờ công thực tế của người gán nhãn.
- Về công cụ hỗ trợ khi sửa nhãn: Trong lúc rà soát trên CVAT local, mình có bật tiện ích trình duyệt CVAT 3D Pro để hỗ trợ hiển thị và thao tác phím tắt nhanh hơn trên giao diện 3D. Tuy nhiên toàn bộ quyết định xóa box thừa, chỉnh kích thước, đổi lớp và vẽ thêm cuboid mới trong ref_A.json và ref_B.json đều do mình tự kiểm tra và thực hiện từng frame.

## 6. Bonus Hướng 1: Đo thao tác sửa nhãn bằng Telemetry

Trong quá trình sửa 12 frame tập B trên Job 31, mình bật userscript bonus/cvat-telemetry-addon.user.js và tách mỗi frame thành một phiên log riêng. Riêng ở frame đầu tiên (s01f01), do trình duyệt Edge chạy userscript trong sandbox riêng trước khi mình sửa lại dòng unsafeWindow nên file log đầu tiên bị rỗng và được script bỏ qua. 11 phiên còn lại từ s01f31 đến s05f46 được ghi lại đầy đủ trong file [d14_180/telemetry.csv](../../d14_180/telemetry.csv):

| STT | Frame | Click canvas | Phím tắt | Khoảng cách thời gian trung vị (ms) | Khoảng cách chuột trung bình (px) | Tỉ lệ dùng phím | Thời lượng (s) | Phím dùng nhiều | Xóa / Thêm / Sửa |
|---:|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | s01f31 | 3 | 0 | 3936 | 340 | 0.00 | 8 | không có | 2 / 0 / 0 |
| 2 | s01f53 | 39 | 8 | 2580 | 171 | 0.17 | 127 | Delete (3), w (2), b (1), y (1), t (1) | 3 / 0 / 0 |
| 3 | s02f01 | 31 | 7 | 2821 | 150 | 0.18 | 416 | b (5), Delete (2) | 3 / 1 / 0 |
| 4 | s02f30 | 10 | 7 | 4303 | 175 | 0.41 | 38 | Delete (4), b (3) | 2 / 0 / 0 |
| 5 | s02f51 | 27 | 6 | 2218 | 127 | 0.18 | 77 | Delete (3), Ctrl+c (1), Ctrl+v (1), b (1) | 0 / 0 / 0 |
| 6 | s04f09 | 47 | 9 | 1674 | 139 | 0.16 | 114 | b (6), Delete (2), w (1) | 2 / 1 / 0 |
| 7 | s04f26 | 26 | 11 | 1670 | 125 | 0.30 | 53 | b (6), Delete (2), n (1), Ctrl+z (1), Escape (1) | 1 / 0 / 0 |
| 8 | s04f48 | 44 | 4 | 2120 | 138 | 0.08 | 109 | w (1), Ctrl+c (1), Ctrl+v (1), b (1) | 0 / 2 / 0 |
| 9 | s05f15 | 37 | 18 | 3246 | 174 | 0.33 | 155 | l (8), Delete (5), Escape (1), Ctrl+c (1), Ctrl+v (1) | 5 / 2 / 0 |
| 10 | s05f31 | 23 | 8 | 2816 | 221 | 0.26 | 104 | Delete (4), b (4) | 4 / 0 / 0 |
| 11 | s05f46 | 67 | 41 | 2146 | 139 | 0.38 | 275 | l (18), Delete (5), y (5), b (3), a (3) | 3 / 2 / 2 |
| | Tổng 11 phiên | 354 | 119 | | | | 1476 | | 25 / 8 / 2 |

Phân tích và đối chiếu với công thức chi phí:
- Thói quen thao tác: Trong 11 phiên, mình thực hiện tổng cộng 354 lượt click trên canvas và 119 lượt bấm phím tắt, tỉ lệ dùng bàn phím trung bình khoảng 25%. Các phím dùng nhiều nhất là Delete để xóa nhanh box thừa, nhóm phím b, l, y, a để căn chỉnh đáy, cạnh và góc xoay trên view 3D, cùng Ctrl+c và Ctrl+v để sao chép cuboid khi cần thêm xe tương tự. Khoảng cách di chuột trung bình giữa hai lần click nằm trong khoảng 125 đến 221 px, thời gian trung vị giữa các lần click từ 1.67 đến 4.30 giây.
- So sánh với số xóa, thêm, sửa: Ở 5 frame chỉ phải xóa box thừa mà không cần thêm hay sửa (s01f31, s01f53, s02f30, s04f26, s05f31 với tổng 12 box xóa), mình chỉ mất trung bình khoảng 20 click và 66 giây mỗi frame (trong đó phần lớn thời gian là xoay 3D để kiểm tra xung quanh, còn bấm xóa một hộp thực tế chỉ mất 1 đến 2 click và 1 phím Delete). Ngược lại, các frame có 1 đến 2 box bị sót phải thêm mới (như s04f09, s04f48, s05f15) tăng lên 37 đến 47 click và 109 đến 155 giây. Frame s05f46 vừa có thêm mới vừa có 2 box phải sửa tốn nhiều thao tác nhất với 67 click, 41 phím tắt và 275 giây vì phải căn đi căn lại kích thước và hướng xe.
- Nhận xét về trọng số 0.3 / 1.0 / 0.5: Thứ tự phạt thêm nặng nhất, rồi đến sửa, rồi mới đến xóa là hợp lý với cảm nhận thực tế khi làm trên CVAT. Tuy nhiên nếu nhìn vào số click và thời gian của mình thì thao tác xóa thực ra nhẹ hơn mức 0.3 khá nhiều (chỉ tốn vài giây với phím Delete), trong khi sửa kỹ một cuboid bị lệch cạnh hoặc lệch góc lại tốn công gần sát với vẽ mới. Theo trải nghiệm của mình, bộ trọng số khoảng 0.15 đến 0.2 cho xóa, 1.0 cho thêm và 0.6 đến 0.7 cho sửa sẽ phản ánh sát hơn.
- Giới hạn của dữ liệu telemetry: Dữ liệu chỉ ghi lại trên một mình mình với 11 phiên (bị thiếu frame s01f01 do lỗi sandbox ban đầu). Con số thời lượng còn bao gồm cả lúc mình dừng lại nhìn ảnh camera đối chiếu hoặc nghỉ ngắn giữa chừng (như s02f01 kéo dài tới 416 giây), và ngay cả frame không phải xóa thêm sửa hộp nào như s02f51 vẫn tốn 27 click để xoay kiểm tra. Vì vậy số liệu này chỉ dùng để tham khảo bước đầu chứ không thể suy ra mức tiết kiệm bao nhiêu giờ công.

## 7. Bonus Hướng 2: Chạy PointPillars bên trong CVAT bằng Nuclio

Mình sử dụng CVAT Docker chạy kèm phần serverless (docker-compose.serverless.yml) với container Nuclio nuclio-nuclio-pth-pointpillars-3d. Trong CVAT, model này hiển thị dưới tên PointPillars 3D (mã pth-pointpillars-3d) và hỗ trợ đủ 5 lớp cuboid là Car, Truck, Bus, Cyclist, Pedestrian.

Để không ảnh hưởng đến nhãn đã sửa ở tập A và tập B, mình tạo riêng một task 3D trống tên D14-180-Nuclio-Test (Task 33) gồm đúng 3 frame của tập A (s03f33, s04f42, s05f05). Vì giao diện CVAT mặc định khóa phần Automatic Annotation cho task 3D, mình gọi trực tiếp API POST tới đường dẫn /api/lambda/requests với tham số function là pth-pointpillars-3d, task là 33 và threshold bằng 0.3. Request chạy hoàn tất và tự sinh 28 cuboid 3D ngay trong CVAT, kết quả xuất ra được lưu tại [d14_180/nuclio_A.json](../../d14_180/nuclio_A.json).

Video minh chứng model PointPillars 3D và 28 cuboid tự sinh trên 3 frame của Task 33 được lưu tại [d14_180/nuclio_demo.mp4](../../d14_180/nuclio_demo.mp4).

Bảng so khớp khoảng cách tâm nhỏ hơn hoặc bằng 0.5 m giữa kết quả Nuclio và file pred_A.json chạy offline (lọc cùng mức score từ 0.3 trở lên, tổng 66 box offline):

| Frame | Box từ Nuclio (threshold 0.3) | Box offline pred_A (score từ 0.3) | Số box trùng tâm trong 0.5 m | Tỉ lệ khớp trên tổng box Nuclio |
|---|---:|---:|---:|---:|
| s03f33 | 7 | 24 | 4 | 57.1% |
| s04f42 | 6 | 12 | 4 | 66.7% |
| s05f05 | 15 | 30 | 8 | 53.3% |
| Tổng | 28 | 66 | 16 | 57.1% |

Nhận xét: Function PointPillars 3D chạy ổn định trong CVAT và xuất ra đúng định dạng cuboid 3D, với 16 trên 28 box trùng tâm trong bán kính 0.5 m so với kết quả chạy offline. Số lượng box Nuclio tạo ra ít hơn khá nhiều (28 so với 66 ở cùng ngưỡng 0.3) do cấu hình tiền xử lý, hậu xử lý và vùng quét bên trong container Nuclio khác với quy trình xoay 4 lượt của script offline trong bài lab.
