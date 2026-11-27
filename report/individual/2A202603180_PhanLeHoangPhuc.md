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
| Gốc (`score_thr=0.1, min_points=0`) | 54 | 4 | 0 | 20.2 |
| `best_config.json` (`score_thr=0.5, min_points=0`) | 15 | 5 | 0 | 9.5 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5` (`min_points` giữ `0`; lưu ý trên lưới sweep, cặp `score_thr=0.5, min_points=5` cũng cho cùng chi phí `9.5`, còn `min_points=10` tăng lên `10.5` do sót thêm 1 box thật).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s03f33: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.4 (tốt nhất có thể 4.4)
    s04f42: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.3 (tốt nhất có thể 1.3)
    s05f05: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.8 (tốt nhất có thể 3.8)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình `score_thr=0.5, min_points=0` rất ổn định trên cả 3 frame tập A — ở cả 3 lượt leave-one-out, mô hình chọn trên 2 frame còn lại đều trùng khớp `{'score_thr': '0.5', 'min_points': '0'}` và đạt đúng bằng mức tốt nhất có thể (`oracle`: `4.4`, `1.3`, `3.8`). Tôi chọn cấu hình này cho tập B vì nó giảm mạnh 39 box thừa mà chỉ làm tăng 1 box bị sót trên tập A, đồng thời tránh tăng `min_points` quá cao gây mất xe ở xa; tuy nhiên vẫn cần lưu ý tập tune chỉ gồm 3 frame nên kết quả tốt trên tập A chưa chắc đảm bảo không sót vật thể trên tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_180/compare/s03f33.jpg)

- `scripts/pp_compare.py` báo giảm **53%** công sửa trên tập A (`20.2 → 9.5`; chi tiết từng frame: `s03f33: 11.3 → 4.4`, `s04f42: 3.7 → 1.3`, `s05f05: 5.2 → 3.8`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 **đúng về hướng chính nhưng lệch nhẹ ở mức tham số tối ưu**. Cụ thể:
  - **Đúng hướng:** Tăng `score_thr` đúng là yếu tố giảm công sửa mạnh nhất — số box phải xóa giảm mạnh từ `54` xuống `15` (giảm `39 × 0.3 = 11.7` điểm chi phí), trong khi số box bị sót chỉ tăng nhẹ từ `4` lên `5` (`+1.0` điểm), số box sửa giữ nguyên `0`, giúp tổng chi phí giảm ròng `10.7` điểm (`20.2 → 9.5`).
  - **Lệch nhẹ:** Tôi dự đoán mức tối ưu quanh `score_thr = 0.3–0.4` kết hợp `min_points` nhỏ (`3–5`), nhưng kết quả sweep cho thấy `score_thr = 0.5` mới thấp nhất (`9.5`, tốt hơn hẳn `0.3` là `15.1–15.7` và `0.4` là `14.0`). Đồng thời tại `score_thr = 0.5`, `min_points = 0` và `min_points = 5` cho kết quả giống hệt nhau (`9.5`) vì các box nhiễu ít điểm đã bị ngưỡng điểm `0.5` lọc sạch trước đó.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_180/frames_B.txt --config d14_180/best_config.json --gt d14_180/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 28 | 18 | 2 | 27.4 |

*(Tổng 12 frame: GT `155`, dự đoán `165`, khớp `137`; nặng nhất là `s01f01` với xóa 3, thêm 10, sửa 0 → chi phí `10.9`, tiếp theo là `s05f46` chi phí `3.9` và `s05f15` chi phí `3.5`).*

- Loại box tốn công sửa nhất ở tập B: **Các vật thể bị model bỏ sót phải vẽ mới hoàn toàn (`thêm = 18`, chiếm `18.0 / 27.4 ≈ 65.7%` tổng chi phí)**. Đối chiếu phân bố lớp giữa `pred_B.json` (`Car: 147, Cyclist: 17, Pedestrian: 1`) và `ref_B.json` (`Car: 133, Cyclist: 12, Truck: 4, Bus: 3, Pedestrian: 3`), các nhóm tốn công nhất gồm: (1) `Cyclist` và `Pedestrian` ở xa/khuất bị bỏ sót (đặc biệt tại `s01f01` phải thêm 10 box gồm 5 `Cyclist`, 2 `Pedestrian`, 1 `Bus`, 1 `Truck`, ...); (2) phương tiện cỡ lớn `Truck` (4 box) và `Bus` (3 box) mà model KITTI không học trực tiếp nên bị sót hoặc nhận nhầm sang `Car`; (3) vẫn còn 28 box thừa (`Car`/`Cyclist` nhiễu ở lề đường) cần xóa.

## 5. Giới hạn

- **Tập tune quá nhỏ (3 frame):** Dù leave-one-out trên Tập A đạt đúng `oracle` cả 3 lượt, 3 frame không đại diện hết bối cảnh giao thông của 12 frame Tập B. Thực tế khi mang `score_thr=0.5` sang Tập B, số box bị sót tăng đáng kể (`thêm = 18`, đặc biệt ở cảnh đông như `s01f01`), cho thấy ngưỡng `0.5` hơi chặt ở một số khung hình đông `Cyclist`/`Pedestrian`.
- **Chênh lệch miền dữ liệu (Domain shift KITTI → VF):** Trọng số PointPillars huấn luyện trên KITTI (LiDAR 64 tia, chỉ góc nhìn phía trước, 3 lớp `Car`/`Cyclist`/`Pedestrian`) nên trên dữ liệu VF 360° không biết trực tiếp `Truck`/`Bus` (chỉ suy luận thô qua luật kích thước) và dễ bỏ sót người đi bộ/xe hai bánh ở xa hoặc bị che khuất.
- **Công thức chi phí chỉ là ước lượng, không phải thời gian thật:** Trọng số `0.3·xóa + 1.0·thêm + 0.5·sửa` là quy ước của bài lab để so sánh cấu hình, chưa phản ánh trực tiếp số giờ công hay thời gian thao tác thực tế của từng người gán nhãn (xem thêm phân tích đối chiếu ở Mục 6).
- **Ghi chú công cụ hỗ trợ trên trình duyệt:** Trong quá trình kiểm và sửa nhãn trên CVAT local, tôi có bật tiện ích trình duyệt `CVAT 3D Pro` (hỗ trợ phím tắt/hiển thị trên giao diện CVAT 3D); tuy nhiên mọi quyết định xóa, chỉnh kích thước/lớp và thêm cuboid mới trong `ref_A.json` và `ref_B.json` đều do tôi trực tiếp kiểm tra và thực hiện trên từng frame.

## 6. Bonus Hướng 1 — Đo thao tác sửa nhãn bằng Telemetry (`d14_180/telemetry.csv`)

### Bảng metric thao tác theo từng phiên frame (Tập B — Job #31)

Do ở frame đầu tiên (`s01f01`) extension Tampermonkey trên Edge (Manifest V3) chạy trong sandbox riêng trước khi sửa `@grant unsafeWindow`, file log đầu tiên (`d14-telemetry-job31-1795756261882.json`) bị rỗng và được `bonus/telemetry_metrics.py` bỏ qua. 11 phiên kế tiếp (`s01f31` → `s05f46`) được ghi đầy đủ trong [`d14_180/telemetry.csv`](../../d14_180/telemetry.csv):

| # | Frame (ước khớp thứ tự) | File log | Click canvas | Phím tắt | Median gap (ms) | Mean dist (px) | Tỉ lệ phím | Thời lượng (s) | Top phím tắt | Xóa / Thêm / Sửa (Tập B) |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | `s01f31` | `...6573418.json` | 3 | 0 | 3936 | 340 | 0.00 | 8 | *(không)* | 2 / 0 / 0 |
| 2 | `s01f53` | `...6732978.json` | 39 | 8 | 2580 | 171 | 0.17 | 127 | `Delete×3 w×2 b×1 y×1 t×1` | 3 / 0 / 0 |
| 3 | `s02f01` | `...7185081.json` | 31 | 7 | 2821 | 150 | 0.18 | 416 | `b×5 Delete×2` | 3 / 1 / 0 |
| 4 | `s02f30` | `...7251240.json` | 10 | 7 | 4303 | 175 | 0.41 | 38 | `Delete×4 b×3` | 2 / 0 / 0 |
| 5 | `s02f51` | `...7350172.json` | 27 | 6 | 2218 | 127 | 0.18 | 77 | `Delete×3 Ctrl+c×1 Ctrl+v×1 b×1` | 0 / 0 / 0 |
| 6 | `s04f09` | `...7496647.json` | 47 | 9 | 1674 | 139 | 0.16 | 114 | `b×6 Delete×2 w×1` | 2 / 1 / 0 |
| 7 | `s04f26` | `...7571410.json` | 26 | 11 | 1670 | 125 | 0.30 | 53 | `b×6 Delete×2 n×1 Ctrl+z×1 Escape×1` | 1 / 0 / 0 |
| 8 | `s04f48` | `...7710255.json` | 44 | 4 | 2120 | 138 | 0.08 | 109 | `w×1 Ctrl+c×1 Ctrl+v×1 b×1` | 0 / 2 / 0 |
| 9 | `s05f15` | `...7882027.json` | 37 | 18 | 3246 | 174 | 0.33 | 155 | `l×8 Delete×5 Escape×1 Ctrl+c×1 Ctrl+v×1` | 5 / 2 / 0 |
| 10 | `s05f31` | `...8030035.json` | 23 | 8 | 2816 | 221 | 0.26 | 104 | `Delete×4 b×4` | 4 / 0 / 0 |
| 11 | `s05f46` | `...8333605.json` | 67 | 41 | 2146 | 139 | 0.38 | 275 | `l×18 Delete×5 y×5 b×3 a×3` | 3 / 2 / 2 |
| | **Tổng (11 phiên)** | | **354** | **119** | | | | **1476 s** | | **25 xóa / 8 thêm / 2 sửa** |

### Phân tích & đối chiếu với trọng số `0.3 / 1.0 / 0.5`
- **Thói quen thao tác:** Tổng cộng 354 click trên canvas và 119 lượt phím tắt (tỉ lệ dùng phím tắt trung bình `~25%`). Các phím tắt dùng nhiều nhất là `Delete` (xóa box thừa), `b` / `l` / `y` / `a` (căn đáy/khớp cạnh/yaw trên view 3D) và `Ctrl+c`/`Ctrl+v` (nhân bản nhanh cuboid khi thêm xe tương tự). Khoảng cách di chuột trung bình giữa hai click rơi vào `125–221 px`, khoảng thời gian trung vị `1,67–4,30 s`.
- **Đối chiếu thao tác thật với số xóa/thêm/sửa:**
  - Nhóm **chỉ xóa box thừa (không thêm, không sửa)** gồm 5 frame (`s01f31`, `s01f53`, `s02f30`, `s04f26`, `s05f31`, tổng 12 box xóa): trung bình tốn khoảng **~20 click** và **~66 giây/frame** (tính cả thời gian xoay 3D rà soát toàn cảnh 50 m; riêng thao tác xóa thực tế chỉ 1–2 click + phím `Delete`, rất nhanh).
  - Nhóm **có thêm box mới** (`s02f01`, `s04f09`, `s04f48`, `s05f15`: 1–2 box thêm mỗi frame): số click tăng lên **31–47 click/frame** và thời lượng **109–155 s** (riêng `s02f01` là 416 s do có quãng nghỉ/kiểm tra kỹ).
  - Frame **vừa thêm vừa sửa** (`s05f46`: 3 xóa, 2 thêm, 2 sửa) tốn nhiều thao tác nhất: **67 click + 41 phím tắt (275 s)** vì phải chỉnh nhiều lần kích thước/hướng (`l×18`, `y×5`, `b×3`).
- **Đánh giá trọng số `0.3 / 1.0 / 0.5`:** Thứ tự phạt **Thêm > Sửa > Xóa** là **hợp lý về mặt định tính** (thêm hộp mới và chỉnh 3 mặt cắt tốn nhiều click & thời gian hơn hẳn xóa hộp thừa bằng `Delete`). Tuy nhiên, xét trên dữ liệu 11 frame này, chi phí **xóa** thực tế còn nhẹ hơn tỷ lệ `0.3 : 1.0` (một lần xóa chỉ tốn ~2–3 thao tác so với ~15–25 thao tác để vẽ mới và căn 3 view), còn thao tác **sửa** kỹ (chỉnh cạnh/yaw trên `s05f46`) lại gần ngang với thêm mới; nếu chỉnh lại theo trải nghiệm cá nhân có thể là khoảng **`0.15–0.2` (xóa) / `1.0` (thêm) / `0.6–0.7` (sửa)**.
- **Giới hạn dữ liệu telemetry:** Mẫu chỉ đo trên **1 người** qua **11 phiên** (mất frame `s01f01` do lỗi sandbox MV3 ban đầu); thời lượng `active_span_s` bao gồm cả thời gian nhìn ảnh camera và dừng nghỉ (như `s02f01` dài 416 s) chứ không thuần thời gian thao tác tay; ngoài ra log có lẫn thao tác rà kiểm cả các box không cần sửa (như `s02f51` có 0 xóa/thêm/sửa nhưng vẫn tốn 27 click để kiểm tra). Do đó đây chỉ là bằng chứng sơ bộ, không thể quy đổi thành "tiết kiệm X giờ công".

## 7. Bonus Hướng 2 — Chạy PointPillars bên trong CVAT (Nuclio)

- **Triển khai:** Sử dụng CVAT Docker kèm serverless (`docker-compose.serverless.yml`) với container Nuclio `nuclio-nuclio-pth-pointpillars-3d` (hiển thị trong CVAT là **`PointPillars 3D`**, ID `pth-pointpillars-3d`, hỗ trợ 5 lớp cuboid `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`).
- **Chạy auto-annotation trên task 3D:** Tạo task 3D sạch `D14-180-Nuclio-Test` (Task `#33`, gồm 3 frame Tập A: `s03f33`, `s04f42`, `s05f05`) và gọi API Lambda vì giao diện CVAT khóa hộp thoại Automatic Annotation cho task 3D:
  ```json
  POST http://localhost:8080/api/lambda/requests
  {"function": "pth-pointpillars-3d", "task": 33, "threshold": 0.3, "cleanup": true}
  ```
  Kết quả: request `finished`, Nuclio tự sinh **28 cuboid 3D** trực tiếp trên CVAT (lưu tại [`d14_180/nuclio_A.json`](../../d14_180/nuclio_A.json)).
- **Video minh chứng:** [`d14_180/nuclio_demo.mp4`](../../d14_180/nuclio_demo.mp4) (hiển thị model `PointPillars 3D` trên `/models` và 28 cuboid tự sinh trên 3 frame của Task `#33`).
- **So khớp tâm `≤ 0.5 m` với `pred_A.json` offline (cùng mức `score >= 0.3`, tổng 66 box offline):**

| Frame | Box Nuclio (`thr=0.3`) | Box offline (`pred_A`, `score>=0.3`) | Trùng tâm `≤ 0.5 m` | Tỉ lệ khớp / Nuclio |
|---|---:|---:|---:|---:|
| `s03f33` | 7 | 24 | 4 | 57.1% |
| `s04f42` | 6 | 12 | 4 | 66.7% |
| `s05f05` | 15 | 30 | 8 | 53.3% |
| **Tổng** | **28** | **66** | **16** | **57.1%** |

- **Nhận xét:** Function chạy ổn định trong CVAT và sinh đúng định dạng cuboid 3D, với **16 / 28 box trùng tâm trong `0.5 m`** so với pipeline offline. Số box do Nuclio sinh ít hơn đáng kể (`28` vs `66` ở cùng ngưỡng `0.3`) chủ yếu do cấu hình tiền/hậu xử lý và vùng quét/lượt xoay bên trong container Nuclio khác với pipeline 4-pass (`passes=4`) của `vf_pp/core.py`.
