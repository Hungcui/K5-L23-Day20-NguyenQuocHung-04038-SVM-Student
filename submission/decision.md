# Memo quyết định (5 dòng)

Nhóm: N36 · Guideline: v0 (chưa nâng v1) · Ngày: 2026-12-05
Mẫu kiểm: 64 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 46 (71,9%) · lỗi nhẹ: 2 · ca mơ hồ chờ duyệt: 0
Đồng thuận sơ bộ (`clip_086`, Quang ↔ Hà): Micro F1 = 0,43; `lane.style` kappa = 0,00 (α = -0,521); `lane.color` kappa = 1,00 (α = 1,000); ID switch = 96,00 / 100 track-frame
Quyết định: ↻ Rework — lý do: lỗi chính 46/64 = 71,9% (> 5%), chủ yếu do XML của `damtranminhquang125-oss` tách 1 track/frame và gán lớp ngoài guideline, `ntha291` còn 13 lỗi chính + 3 lỗi nhẹ, pre-label `Hungcui` có 7 lỗi chính chưa review; thiếu `team-gold` và thiếu `clip_406`/`clip_421` do `nuibachcode` không tham gia.
Rủi ro còn lại: 2/7 clip ban đêm (`clip_086`, `clip_002`), thiếu nhân sự gán `clip_406` và `clip_421` sau khi tách `nuibachcode`, chưa có `N36_clip_289_review.xml` để chốt pre-label acceptance.
