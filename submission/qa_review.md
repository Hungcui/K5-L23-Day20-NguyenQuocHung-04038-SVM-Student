# Báo cáo QA và QC — Nhóm N36 (Reviewer: Nhan1724)

- **Ngày rà soát:** 2026-12-05
- **Reviewer xác nhận:** `Nhan1724` (đã kiểm tra trực quan toàn bộ ứng viên lỗi từ `svmlab.check_tracks` trên CVAT)
- **Phạm vi thực tế (3 thành viên có sản phẩm):**
  1. `damtranminhquang125-oss` (`quang`): `damtranminhquang125-oss/clip086.xml`, `clip002.xml`, `clip004.xml`
  2. `ntha291` (`ha`): `ntha291/clip_086.xml`, `clip_089.xml`, `clip_289.xml`
  3. `Hungcui` (Data lead / Pre-label): `submission/prelabel/N36_clip_289_model.xml`

> [!IMPORTANT]
> **Tách riêng thành viên không tham gia (`nuibachcode`):** Thành viên `nuibachcode` (`bach`, được phân `clip_086` overlap và 2 clip riêng `clip_406`, `clip_421`) **không thực hiện và không có tệp XML nộp bài**. Thành viên này được tách khỏi phần đánh giá QA/QC của 3 thành viên còn lại; nhóm hiện thiếu dữ liệu `clip_406`, `clip_421` và bản overlap thứ ba.

---

## 1. Kết quả QA & QC theo từng thành viên

### 1.1. `damtranminhquang125-oss` (`quang`)

| Tệp XML | Clip | Định dạng & khối lượng | Lớp trong XML (ngoài 4 lớp v0) | Ứng viên `check_tracks` đã xác nhận | Kết luận QC |
|---|---|---|---|---|---|
| `damtranminhquang125-oss/clip086.xml` | `clip_086` | Video 1.1; 50 frame; **222 track**; **222 track-frame** | `traffic_sign` (50), `lane` (72), `road_curb` (50), **`drivable` (50 — ngoài guideline)** | `556` `QCV-21` (chính), `222` `QCV-24` (chính) | **↻ Rework** |
| `damtranminhquang125-oss/clip002.xml` | `clip_002` | Video 1.1; 50 frame; **323 track**; **323 track-frame** | `traffic_sign` (50), `traffic_light` (160), `lane` (24), `road_curb` (8), **`drivable` (50), `stop_line` (15), `crosswalk` (16)** | `820` `QCV-21` (chính), `323` `QCV-24` (chính) | **↻ Rework** |
| `damtranminhquang125-oss/clip004.xml` | `clip_004` | Video 1.1; 50 frame; **250 track**; **250 track-frame** | `traffic_sign` (13), `road_curb` (100), `lane` (87), **`drivable` (50 — ngoài guideline)** | `662` `QCV-21` (chính), `250` `QCV-24` (chính) | **↻ Rework** |

- **Nhận xét QA:** Cả 3 tệp đều có số track bằng đúng số track-frame (mỗi track chỉ tồn tại đúng 1 frame), cho thấy annotator đang vẽ rời rạc từng frame thay vì dùng **Track mode** (`R-TRK-01`). Ngoài ra, cả 3 clip đều chứa lớp ngoài phạm vi 4 lớp trong `submission/guideline_v0.md` (`drivable` ở cả 3 clip; `stop_line` và `crosswalk` ở `clip_002`).
- **Yêu cầu sửa:** Vẽ lại bằng Track mode giữ nguyên 1 `track_id` xuyên suốt, xóa các lớp ngoài 4 lớp guideline (`drivable`, `stop_line`, `crosswalk`), và lưu đúng tên `N36_clip_<id>_quang.xml` vào `submission/cvat_export/`.

### 1.2. `ntha291` (`ha`)

| Tệp XML | Clip | Định dạng & khối lượng | Lớp trong XML | Lỗi `check_tracks` đã reviewer xác nhận | Kết luận QC |
|---|---|---|---|---|---|
| `ntha291/clip_086.xml` | `clip_086` | Video 1.1; 50 frame; **6 track**; **241 track-frame** | `lane` (3), `traffic_sign` (3) — đúng phạm vi 4 lớp | `4` `QCV-21` (chính) tại track `#2` (`traffic_sign`, f45–f48, nhảy 31–48 px, IoU < 0,1) | **↻ Rework** |
| `ntha291/clip_089.xml` | `clip_089` | Video 1.1; 50 frame; **4 track**; **96 track-frame** | `lane` (2), `traffic_sign` (2) — đúng phạm vi 4 lớp | `5` `QCV-21` (chính) tại track `#1` f19/f21/f22 & `#2` f21/f22 (nhảy 46–89 px); `3` `QCV-23` (nhẹ) tại track `#0` (`lane`, f7–f9) | **↻ Rework** |
| `ntha291/clip_289.xml` | `clip_289` | Video 1.1; 50 frame; **13 track**; **650 track-frame** | `traffic_light` (8), `traffic_sign` (4), `lane` (1) — đúng phạm vi 4 lớp | `4` `QCV-22` (chính) tại track `#0`–`#3` (`traffic_light`, nhấp nháy `color` tại f49, < 3 frame) | **↻ Rework** |

- **Nhận xét QA:** `ntha291` tuân thủ đúng Track mode và đúng phạm vi 4 lớp của `guideline_v0.md`. Tuy nhiên, cả 3 clip đều còn lỗi chính đã được reviewer xác nhận: gộp nhầm 2 biển báo vào 1 ID (`clip_086` track `#2`), nhảy box/polyline (`clip_089` track `#0`, `#1`, `#2`), và nhấp nháy thuộc tính `color` ở frame cuối `f49` (`clip_289` track `#0`–`#3`).
- **Yêu cầu sửa:** Tách/sửa lại các track lỗi đã xác nhận, xuất lại và lưu đúng quy ước `N36_clip_<id>_ha.xml` vào `submission/cvat_export/`.

### 1.3. `Hungcui` (Data lead — Pre-label)

| Tệp XML | Clip | Định dạng & khối lượng | Lớp trong XML | Lỗi `check_tracks` đã reviewer xác nhận | Trạng thái |
|---|---|---|---|---|---|
| `submission/prelabel/N36_clip_289_model.xml` | `clip_289` | Video 1.1; 50 frame; **5 track**; **103 track-frame** | `traffic_light` (5) | `1` `QCV-22` (chính) tại track `#2` (f19, nhấp nháy `color`); `6` `QCV-24` (chính) do ngắt quãng không bật `occluded`: track `#0` (f27–f28, f30), track `#3` (f28–f29, f31, f40–f44), track `#4` (f44–f46) | **Cần review pre-label** |

- **Nhận xét QA/QC:** Tệp pre-label của `Hungcui` đọc hợp lệ theo định dạng CVAT for video 1.1 (50 frame), theo dõi được các cụm `traffic_light` chính (track `#1` liên tục 47 frame từ f3–f49). Các lỗi `QCV-24` (6 đoạn vắng 1–5 frame không đánh `occluded`) và `QCV-22` (1 điểm nhấp nháy `color` tại f19) là đặc trưng của đầu ra model trước khi review. Hiện chưa có tệp `submission/prelabel/N36_clip_289_review.xml` nên chưa thể tính tỷ lệ accept/edit/delete/missed cho `prelabel_report.md`.

---

## 2. Đối chiếu IAA sơ bộ trên `clip_086` (`damtranminhquang125-oss` vs `ntha291`)

Chạy `svmlab.iaa_video` giữa `damtranminhquang125-oss/clip086.xml` và `ntha291/clip_086.xml` (50 frame):

- **Micro F1:** **0,43** (`lane` F1 = `0,83` với độ lệch TB `5,3 px`, tỷ lệ `≤ 5 px` = `0,51`; `traffic_sign` F1 = `0,29`; `drivable` và `road_curb` F1 = `0,00` do chỉ có ở bản của Quang).
- **Kappa & Krippendorff α:**
  - `lane.style` (72 cặp): Cohen's kappa = `0,00`, Krippendorff α = `-0,521` (CI 95%: `[-0,663; -0,402]`, `% thô = 30,6%`) → **cần sửa quy tắc / thống nhất cách gán**.
  - `lane.color` (72 cặp): Cohen's kappa = `1,00`, Krippendorff α = `1,000` (CI 95%: `[1,000; 1,000]`, `% thô = 100,0%`) → **tin dùng**.
  - `traffic_light.color` & `traffic_sign.group`: chưa xác định (thiếu cặp hoặc chỉ có 1 giá trị).
- **ID switch:** **96** trên `100` track-frame khớp (**96,00 / 100 track-frame**), chủ yếu do bản của Quang tách mỗi frame thành 1 track riêng.

---

## 3. Tổng hợp Phiếu QC 2 (`submission/qc2_sheet.csv`) & Quyết định

- **Mẫu kiểm đã lập trong `submission/qc2_sheet.csv`:** **64 nhãn** (≥ 60 nhãn theo quy định), lấy mẫu có kiểm chứng trực tiếp từng `(clip, frame, track_id, label)` từ 7 tệp XML của 3 thành viên:
  - `damtranminhquang125-oss`: 30 nhãn (`clip_086`: 10, `clip_002`: 10, `clip_004`: 10)
  - `ntha291`: 26 nhãn (`clip_086`: 10, `clip_089`: 8, `clip_289`: 8)
  - `Hungcui` (pre-label): 8 nhãn (`clip_289`: 8)
- **Kết quả kiểm đếm bằng `svmlab.gold_compare.read_qc`:**
  - Tổng nhãn kiểm: **64** (0 dòng lỗi định dạng)
  - Lỗi nặng (`severe`): **0**
  - Lỗi chính (`major`): **46** (**71,9%** > ngưỡng 5%)
  - Lỗi nhẹ (`minor`): **2**
  - Ca mơ hồ chờ duyệt (`ambiguous_pending`): **0**
- **Quyết định tổng hợp:** **↻ Rework** — lý do: tỷ lệ lỗi chính `46/64 = 71,9% > 5%`, đồng thời chưa có `N36_clip_086_team-gold.xml`, chưa có `N36_clip_289_review.xml`, và thiếu 2 clip riêng `clip_406`, `clip_421` do `nuibachcode` không tham gia.
