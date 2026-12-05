# Guideline v0 · Nhóm N36 · Road v2.0 · Ngày 2026-12-04

> Tối đa một trang. Xuất PDF khi nộp (`submission/guideline_v0.pdf`). Chỉ gán phần tử đường trong phạm vi nhóm chọn, không gán xe, người hay các lớp ngoài danh sách.

## 1. Lớp cốt lõi (4 lớp) và lý do

Dùng cố định 4 lớp dưới đây cho cả Vòng 1 và Vòng 2 trên toàn bộ 7 clip bắt buộc (`clip_086` overlap + `clip_002`, `clip_004`, `clip_089`, `clip_289`, `clip_406`, `clip_421`). Bỏ qua 5 lớp còn lại của Road v2.0 (`stop_line`, `crosswalk`, `drivable`, `road_arrow`, `road_text`), xe và người.

| Lớp | Kiểu | Thuộc tính bắt buộc | Vì sao chọn (theo clip của nhóm `N36`) |
|---|---|---|---|
| `lane` | `polyline` | `position` (`L1/R1/L2/R2/other`), `style` (`solid/dashed`), `color` (`white/yellow/other`), `kind` (`single/double`) | Phần tử chính của overlap clip `clip_086` (đường đô thị ban đêm); đo được độ lệch polyline ≤ 5 px và kappa/α cho `style`, `color`. |
| `road_curb` | `polyline` | — | Phần tử chính của 3/7 clip bắt buộc (`clip_004`, `clip_089`, `clip_406` — đường đô thị và cầu/lối lên cầu); đo độ lệch polyline ≤ 5 px. |
| `traffic_light` | `rectangle` | **`color`** (`red/yellow/green/off/unknown`, mutable), `type` (`vehicle/pedestrian/beacon`) | Phần tử chính của 2/7 clip (`clip_002` ban đêm, `clip_289` ban ngày; có track gợi ý `YOLOv8s + ByteTrack`); đo IoU, kappa/α và flicker (`QCV-22`). |
| `traffic_sign` | `rectangle` | `group` (`prohibitory/mandatory/warning/information/supplementary/other`) | Phần tử chính của `clip_421` (cầu/lối lên cầu) và 2 clip stretch (`clip_084`, `clip_243`); đo IoU và kappa/α (`group`). |

**Giải thích:** 4 lớp trên phủ 100% (7/7) phần tử chính ghi trong `submission/clip_metadata.csv` của nhóm `N36` và phủ đủ 4/4 cặp thuộc tính tính Cohen's kappa / Krippendorff α của `svmlab/taxonomy.py`.

## 2. Năm quy tắc quan trọng nhất cho video

1. **ID ổn định:** `[R-TRK-01]` Khi một phần tử đường còn liên tục trong tầm nhìn qua các frame, thì hình học và `track_id` phải được gán bằng **Track mode** giữ nguyên 1 `track_id` duy nhất và chỉ sửa ở keyframe để CVAT nội suy, đạt 0 ID switch (`QCV-21`) và không nhảy hình > 10 px giữa hai frame liền nhau (`QCV-23`).
   - Ví dụ dương: `clip_086 #0 lane f0–f49` · Ví dụ âm: `clip_086 #2 traffic_sign f44–f48` (nhảy 31–48 px), `clip_089 #0 lane f6–f9` · Nguồn: Road v2.0 §Track/QCV-21,23 · Phiên bản: `v0`
2. **Khi bị che (`occluded`):** `[R-TRK-02]` Khi vạch làn, mép lề, đèn hoặc biển bị xe/vật cản che khuất tạm thời ≤ 10 frame (≤ 2 s ở 5 fps) rồi xuất hiện lại cùng vị trí quỹ đạo, thì track phải giữ nguyên `track_id` cũ và bật thuộc tính/cờ `occluded=true` trong suốt các frame bị che (không vẽ đè bừa qua vật cản), đạt 0 ID switch tách track (`QCV-21`, `QCV-24`).
   - Ví dụ dương: `clip_086 #0 lane` (`occluded` 16f), `clip_289 #12 traffic_sign` (`occluded` 9f) · Ví dụ âm: `clip_289 model #0/#3` vắng `f27–f31` không bật `occluded` · Nguồn: Road v2.0 §Occlusion/QCV-24 · Phiên bản: `v0`
3. **Khi nào kết thúc track:** `[R-TRK-03]` Khi phần tử ra khỏi khung hình, bị che khuất liên tục > 10 frame (> 2 s), hoặc kích thước co nhỏ dưới ngưỡng nhận diện (box < 10 px; vạch/lề mờ không còn phân biệt được), thì annotator phải kết thúc track tại đúng frame đầu tiên mất đối tượng (bật `outside=1`), đạt 0 frame dư kéo dài ngoài thực tế (`QCV-24`).
   - Ví dụ dương: `clip_086 #1 traffic_sign f40` (`outside` f41), `#5 lane f35` · Ví dụ âm: `clip_089 #3 lane` giữ `occluded` cả 31/31 frame · Nguồn: Road v2.0 §Lifecycle/QCV-24 · Phiên bản: `v0`
4. **Khi nào bắt đầu track mới:** `[R-TRK-04]` Khi phần tử mới đi vào khung hình đạt kích thước tối thiểu rõ ràng (box ≥ 10 px mỗi cạnh; `lane`/`road_curb` dài ≥ 30 px thấy rõ hướng) hoặc xuất hiện lại sau khi bị che > 10 frame không chắc cùng đối tượng cũ, thì track mới phải được tạo đúng từ frame đầu tiên đạt ngưỡng, đạt độ lệch polyline ≤ 5 px và box IoU ≥ 0,50.
   - Ví dụ dương: `clip_086 #4 lane f35–f49` · Ví dụ âm: `clip_089 #1/#2 traffic_sign` nhảy 46–89 px ở `f19–f22` · Nguồn: Road v2.0 §Lifecycle/Geometry · Phiên bản: `v0`
5. **Thuộc tính đổi theo thời gian:** `[R-LIGHT-01]` Khi màu sáng của `traffic_light` đổi thật ngoài thực tế (đỏ ↔ xanh ↔ vàng), thì thuộc tính `color` (mutable) phải được chuyển đúng tại frame đầu tiên thấy màu mới và giữ ổn định tối thiểu 3 frame liên tiếp (chọn `unknown` nếu chói/mờ ban đêm không chắc màu; thuộc tính tĩnh giữ nguyên), đạt 0 flicker (`QCV-22`) và Cohen's kappa ≥ 0,80.
   - Ví dụ dương: `clip_289 #5/#6 green`, `#4/#7 red` (0 flicker) · Ví dụ âm: `clip_289 #0–#3` đổi `unknown→red` đúng 1 frame `f49` (`QCV-22`) · Nguồn: Road v2.0 §Mutable/QCV-22 · Phiên bản: `v0`

## 3. Ca chưa rõ (kiểm khi gán thử và ghi vào `edge_cases.csv`)

- `clip_086` (`f0–f49`): Bất đồng phạm vi lớp (`quang` gán thêm `drivable`/`road_curb`, `ha` chỉ gán `lane`/`traffic_sign`); `#2 traffic_sign` nhảy hộp 31–48 px ở `f44–f48` (`QCV-21`).
- `clip_289` (`f48–f49`) & `clip_002`: Đèn `#0–#3` đổi từ `unknown` sang `red` đúng 1 frame cuối `f49` dễ kích hoạt cảnh báo `QCV-22` flicker; `clip_002` cần bỏ lớp `drivable`, `stop_line`, `crosswalk` ở Vòng 2.
- `clip_089` (`f0–f30`): `#3 lane` bật `occluded` toàn bộ 31/31 frame và `#1/#2 traffic_sign` nhảy 46–89 px ở `f19–f22`.
