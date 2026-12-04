# Nhóm Day 20

- Level học: Level 2
- Hình thức: nhóm
- Mã nhóm Coach cấp: N36
- Làm cá nhân: Không áp dụng (làm nhóm)

| Tài khoản GitHub | Vai vòng 1 → vòng 2 | Phần việc hoặc tệp phụ trách |
|---|---|---|
| Hungcui | Guideline owner + Data lead → Kiểm chéo QA & Tổng hợp nộp bài | `guideline_v0.pdf`, `guideline_v1.pdf`, `changelog.md`, `edge_cases.csv`, gửi CR (`cr_form.csv`), `session.md`, `clip_metadata.csv`, chạy `scrub`/`iaa_video`/`verify`, `present.pdf`, push repo |
| Nhan1724 | Reviewer / QA → Phân xử team-gold & QA mẫu | Kiểm chéo clip vòng 1, phân tích bất đồng IAA v0, tạo `N36_clip_086_team-gold.xml`, chấm `qc2_sheet.csv` (≥ 60 nhãn), chạy `gold_compare`, viết `decision.md` |
| damtranminhquang125-oss | Annotator 1 (`quang`) → Annotator v1 overlap / Kiểm chéo | Gán độc lập `clip_086` (v0 & v1, bí danh `quang`), gán 2 clip riêng `clip_002`, `clip_004`; kiểm chéo clip của Annotator 2 ở Task 6 |
| ntha291 | Annotator 2 (`ha`) → Annotator v1 overlap / Kiểm chéo | Review pre-label Task 2 trên `clip_289`, gán độc lập `clip_086` (v0 & v1, bí danh `ha`), gán 2 clip riêng `clip_089`, `clip_289`; kiểm chéo clip của Annotator 3 ở Task 6 |
| nuibachcode | Annotator 3 (`bach`) → Annotator v1 overlap / Kiểm chéo | Gán độc lập `clip_086` (v0 & v1, bí danh `bach`), gán 2 clip riêng `clip_406`, `clip_421`; kiểm chéo clip của Annotator 1 ở Task 6 |

## Kế hoạch Vòng 1 & Tên file XML (N36 · D20-AI20k)

- **Overlap clip (cả lớp, 3 annotator gán độc lập):** `clip_086`
- **6 clip riêng bắt buộc:** `clip_002`, `clip_004`, `clip_089`, `clip_289`, `clip_406`, `clip_421` (xem chi tiết tại `submission/session.md`)
- **Clip review pre-label (Task 2):** `clip_289` (`ntha291` review tối đa 10 track đầu trong `prelabel/`)
- **Clip stretch (tùy chọn):** `clip_084`, `clip_243`

| Thành viên (bí danh) | Clip phụ trách | Đường dẫn & tên file XML trong `submission/` |
|---|---|---|
| `Hungcui` | Toàn nhóm | Quản lý `guideline_v0.pdf`, `guideline_v1.pdf`, `changelog.md`, `edge_cases.csv`, `cr_form.csv`, `clip_metadata.csv`, `session.md`, `present.pdf` |
| `Nhan1724` | `clip_086` + kiểm chéo | `cvat_export/v1/N36_clip_086_team-gold.xml` (Task 6), `qc2_sheet.csv` (≥ 60 nhãn), `gold_report.md`, `decision.md` |
| `damtranminhquang125-oss` (`quang`) | Overlap: `clip_086`<br/>Riêng: `clip_002`, `clip_004` | `cvat_export/v0/N36_clip_086_quang.xml`<br/>`cvat_export/v1/N36_clip_086_quang.xml`<br/>`cvat_export/v1/N36_clip_002_quang.xml`, `cvat_export/v1/N36_clip_004_quang.xml` |
| `ntha291` (`ha`) | Overlap: `clip_086`<br/>Pre-label & Riêng: `clip_089`, `clip_289` | `prelabel/N36_clip_289_model.xml`, `prelabel/N36_clip_289_review.xml`<br/>`cvat_export/v0/N36_clip_086_ha.xml`<br/>`cvat_export/v1/N36_clip_086_ha.xml`<br/>`cvat_export/v1/N36_clip_089_ha.xml`, `cvat_export/v1/N36_clip_289_ha.xml` |
| `nuibachcode` (`bach`) | Overlap: `clip_086`<br/>Riêng: `clip_406`, `clip_421` | `cvat_export/v0/N36_clip_086_bach.xml`<br/>`cvat_export/v1/N36_clip_086_bach.xml`<br/>`cvat_export/v1/N36_clip_406_bach.xml`, `cvat_export/v1/N36_clip_421_bach.xml` |

### Quy ước bắt buộc trên CVAT
- Nạp bộ nhãn Road v2.0 từ `cvat/labels.json`; dùng **Track mode** đủ 50 frame; **không gán xe và người**.
- 3 annotator gán `clip_086` **độc lập**, không trao đổi trước Task 5; giữ nguyên đúng bí danh (`quang`, `ha`, `bach`) giữa `v0/` và `v1/`.
- Export định dạng **CVAT for video 1.1**, tắt **Save images**, giải nén `annotations.xml` và đổi tên đúng mẫu `team_clip_annotator.xml`.

Nếu lớp yêu cầu đối chiếu MSSV, điền thông tin đó qua kênh nộp của lớp.
