# Exit ticket và retro · Day 20

> Nhóm `N36` (`D20-AI20k`, Level 2). Ghi bằng tài khoản GitHub; thành viên `nuibachcode` không tham gia từ Vòng 1 và đã được `Hungcui` tiếp nhận gán bù 2 clip `clip_406`, `clip_421`.

## Tự chấm (7 điểm)

### `Hungcui` (Guideline owner + Data lead + Annotator `clip_406`, `clip_421`)
1. **Chỉ số đồng thuận đổi rõ nhất (v0 → v1):** **ID switch / 100 track-frame** trên `clip_086` (`ha ↔ quang`) giảm từ **`96,00 / 100`** (`96` switch / `100` cặp khớp ở v0) xuống **`2,00 / 100`** (`2` switch / `100` cặp khớp ở v1) sau khi sửa lỗi vẽ Shape mode rời từng frame; **ID switch so với `team-gold` ở v1 đạt `0,00 / 100`** cho cả `ha` (`F1 = 0,87`) và `quang` (`F1 = 0,60`).
2. **Quy tắc / ca biên khó nhất:** `R-LANE-01` / `CR-N36-04` tại **`clip_086` `f0–f49`** — vạch vàng `L1` ban đêm bị ánh đèn xe phản chiếu làm hai annotator gán ngược `lane.style` (`quang` gán `solid`, `ha` gán `dashed` → `kappa = 0,00`, `α = -0,521` CI `[-0,663; -0,402]`, `% thô = 30,6%`), hiện đang để trạng thái `chờ duyệt` (`ambiguous_pending=yes` trên `L-01`, `L-02`).
3. **Quyết định & số liệu QC:** **`↻ Rework`** trên mẫu **64 nhãn** (`≥ 60`, phủ đủ 7/7 clip bắt buộc trong `session.md`): **0 lỗi nặng**, **11 lỗi chính (`17,2% > 5%`)**, **3 lỗi nhẹ (`QCV-23`)**, **2 ca mơ hồ chờ duyệt** (`CR-N36-04`). Tỷ lệ lỗi chính vượt 5% do `clip_002`/`clip_004` (`quang`) còn lớp ngoài phạm vi (`drivable`, `stop_line`) và `clip_004`/`clip_089`/`clip_289` còn lỗi nhảy hộp `QCV-21`/`QCV-22`.

### `Nhan1724` (Reviewer / QA & Phân xử `team-gold`)
1. **Chỉ số đồng thuận đổi rõ nhất (v0 → v1):** **ID switch / 100 track-frame** giảm mạnh từ **`96,00` (v0)** xuống **`2,00` (v1)**; khi đối chiếu bản `v1` với `N36_clip_086_team-gold.xml`, cả `ha` và `quang` đều đạt **0 ID switch (`0,00 / 100`)**, trong khi `Micro F1` cặp đôi vẫn giữ **`0,43` → `0,43`** vì chưa thống nhất `road_curb` và `drivable`.
2. **Quy tắc / ca biên khó nhất:** **`R-TRK-04` / `CR-N36-01`** tại `clip_086` và `clip_002` (vướng phạm vi 4 lớp khiến `drivable` và `road_curb` cùng `F1 = 0,00`) và **`R-TRK-01`** tại `clip_086` `#4 traffic_sign` (`f45–f48`) — `check_tracks` báo 4 ứng viên `QCV-21` (nhảy `31–48 px`), nhưng kiểm tra trực quan trong CVAT xác nhận đây là biển thật trôi nhanh sát mép phải, không phải lỗi gộp ID.
3. **Quyết định & số liệu QC:** **`↻ Rework`** dựa trên **64/64 nhãn hợp lệ** trong `qc2_sheet.csv` (`0` lỗi nặng, **`11/64 = 17,2%` lỗi chính** `> 5%`, `3` lỗi nhẹ, `2` `ambiguous_pending=yes`).

### `damtranminhquang125-oss` (`quang` — Annotator `clip_086`, `clip_002`, `clip_004`)
1. **Chỉ số đồng thuận đổi rõ nhất (v0 → v1):** **ID switch / 100 track-frame** của mình trên `clip_086` giảm từ **`96,00` (v0: 222 track/222 tf)** xuống **`2,00` (v1: 5 track/222 tf)**; `lane.style` khớp với `team-gold` đạt `kappa = 1,00` (`F1 lane = 0,91`, `F1 road_curb = 1,00`).
2. **Quy tắc / ca biên khó nhất:** `R-TRK-04` / `CR-N36-01` trên `clip_086` (`f0–f49`) và `clip_002` — quen tay gán thêm `drivable`, `stop_line`, `crosswalk` ngoài 4 lớp chuẩn, kéo Micro F1 so `team-gold` xuống `0,60`.
3. **Quyết định & số liệu QC:** **`↻ Rework`** (`64` nhãn kiểm, `0` lỗi nặng, **`11` lỗi chính = `17,2% > 5%`**, `3` lỗi nhẹ).

### `ntha291` (`ha` — Review pre-label `clip_289` & Annotator `clip_086`, `clip_089`, `clip_289`)
1. **Chỉ số đồng thuận đổi rõ nhất (v0 → v1):** **ID switch / 100 track-frame** trên `clip_086` giảm từ **`96,00` → `2,00`**; so với `N36_clip_086_team-gold.xml`, bản `v1` đạt **`Micro F1 = 0,87` (`15,0/15` điểm)**, `traffic_sign F1 = 1,00`, `lane F1 = 0,92`, dù `road_curb F1 = 0,00` vì bỏ sót.
2. **Quy tắc / ca biên khó nhất:** `R-LIGHT-01` / `CR-N36-03` tại **`clip_289` `#0–#3` `f49`** — đèn giao thông mới hiện rõ màu đỏ đúng 1 frame cuối `f49` (`unknown → red`), làm phát sinh `4 QCV-22` flicker vì quy tắc yêu cầu ổn định tối thiểu `3` frame.
3. **Quyết định & số liệu QC:** **`↻ Rework`** (`64` nhãn kiểm, `0` lỗi nặng, **`11` lỗi chính = `17,2% > 5%`**, `3` lỗi nhẹ, `2` `ambiguous_pending=yes`).

---

## Retro nhóm (3 điểm)

1. **Bước muốn giữ lại và vì sao:** Quy trình **dùng bộ script tự động (`check_tracks`, `iaa_video`, `gold_compare`) + chuẩn hóa trước clip 50 frame đã làm mờ** trước khi phát cho cả nhóm. Nhờ `check_tracks` và `iaa_video`, nhóm phát hiện ngay lỗi vẽ Shape mode của `quang` (`222` track rời → `96,00` ID switch/100 tf) và chặn được lỗi quên `traffic_sign.group` / bật nhầm `outside` trên `clip_421` trước khi xuất bản cuối.
2. **Bước mất thời gian / bất đồng nhiều nhất (tình huống cụ thể):** Bất đồng định dạng xuất CVAT và phạm vi lớp ở **Vòng 1 (`clip_086` & `clip_002`)** cùng việc xử lý thiếu nhân sự khi `nuibachcode` dừng từ Vòng 1. Ban đầu `quang` xuất nhầm *CVAT for images*, sau đó xuất *CVAT for video 1.1* nhưng vẽ 1 track/frame và thêm `drivable`/`stop_line`/`crosswalk`, làm lệch `F1 = 0,43` và `17,2%` lỗi chính ở phiếu QC; cộng thêm `lane.style` vạch vàng `L1` ban đêm trên `clip_086` (`κ = 0,00`, `α = -0,521`).
3. **Thay đổi cho lần sau và người phụ trách:**
   - **Pre-flight check CVAT trước khi gán hàng loạt (`Hungcui` phụ trách):** tạo sẵn Project CVAT chỉ nạp đúng **4 lớp đã chọn** thay vì đủ 9 lớp Road v2.0 để chặn tuyệt đối lỗi gán thừa `drivable`/`stop_line`, kèm hướng dẫn 1 phút bật **Track mode**.
   - **Chốt phân công dự phòng ngay đầu Task 1 (`Hungcui` + `Nhan1724`):** kiểm tra điểm danh thực tế và rà chéo `check_tracks` trước khi Reviewer chấm `qc2_sheet.csv` để kịp `↻ Rework` về ngưỡng `≤ 5%` lỗi chính trước hạn nộp.
