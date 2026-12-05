# Memo quyết định (5 dòng)

Nhóm: N36 · Guideline: v1 (giữ v0 do 4 CR chờ duyệt) · Ngày: 2026-12-05
Mẫu kiểm: 64 nhãn (≥ 60, đủ 7/7 clip bắt buộc) · lỗi nặng: 0 · lỗi chính: 11/64 = 17,2% · lỗi nhẹ: 3 · ca mơ hồ chờ duyệt: 2 (`CR-N36-04`)
Đồng thuận (`clip_086`, `ha ↔ quang` v0 → v1): Micro F1 `0,43` → `0,43` (`ha` so `team-gold` F1 = `0,87`, `quang` F1 = `0,60`); `lane.style` kappa `0,00` → `0,00`, α `-0,521` (CI `[-0,663; -0,402]`); ID switch `96,00` → `2,00 / 100` track-frame
Quyết định: ↻ Rework — lý do: lỗi chính 11/64 = 17,2% (> ngưỡng 5%), chủ yếu do bản `v1` của `quang` còn gán lớp ngoài 4 lớp guideline (`drivable`, `stop_line`) ở `clip_002`/`clip_004`, hộp nhảy `QCV-21` trên `clip_004` (`#0`) và `clip_089` (`#1`, `#2`), `#3 lane` bật `occluded` 31/31 frame ở `clip_089`, và `4 QCV-22` ở `clip_289` `f49`.
Rủi ro còn lại: 2/7 clip ban đêm (`clip_086`, `clip_002`), 4 đề xuất CR (`CR-N36-01`..`CR-N36-04`) đang `chờ duyệt`, và `nuibachcode` không tham gia từ Vòng 1 (đã chuyển `clip_406`, `clip_421` sang `Hungcui` hoàn thành với 0 lỗi chính).
