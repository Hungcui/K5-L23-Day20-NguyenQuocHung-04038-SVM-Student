# Changelog guideline v0 → v1

Mỗi dòng trỏ tới một đề xuất (CR) đã được Coach hoặc người được chỉ định duyệt. Ghi CR chờ duyệt hoặc bị từ chối vào nhật ký đề xuất và tiếp tục dùng quy tắc hiện hành.

Chưa áp dụng thay đổi

## Nhật ký đề xuất (đang chờ duyệt)

Cả 4 đề xuất nhóm `N36` gửi trong [cr_form.csv](cr_form.csv) hiện ở trạng thái `chờ duyệt` (chưa có phản hồi duyệt của Coach), nên `guideline_v1.pdf` giữ nguyên toàn bộ quy tắc của `guideline_v0.pdf` theo quy định tại `SUBMISSION.md`:

| CR | Rule ID | Trạng thái | Tóm tắt đề xuất và căn cứ số liệu |
|---|---|---|---|
| `CR-N36-01` | `R-TRK-04` | `chờ duyệt` | Khóa cứng checklist 4 lớp chuẩn (`lane`, `road_curb`, `traffic_light`, `traffic_sign`), cấm xuất lớp ngoài phạm vi và bắt buộc rà đủ `road_curb` (`clip_086` v0: `F1 drivable=0,00`, `road_curb=0,00`). |
| `CR-N36-02` | `R-TRK-01` | `chờ duyệt` | Bắt buộc gán bằng Track mode, chỉ gán biển `>= 12 px` và đặt keyframe liên tiếp khi biển trôi nhanh gần mép khung hình (`clip_086` v0: `ID switch = 96,00 / 100 tf`, `traffic_sign F1 = 0,29`). |
| `CR-N36-03` | `R-LIGHT-01` | `chờ duyệt` | Xử lý đổi màu `traffic_light` ở `<= 2` frame cuối clip (`clip_289` `#0–#3` `f49`: `4 QCV-22`). |
| `CR-N36-04` | `R-LANE-01` | `chờ duyệt` | Tiêu chí phân biệt `solid`/`dashed` cho vạch giữa vàng `L1` ban đêm (`clip_086` v0/v1: `lane.style kappa = 0,00`, `α = -0,521` CI `[-0,663; -0,402]`, `% thô = 30,6%`). |
