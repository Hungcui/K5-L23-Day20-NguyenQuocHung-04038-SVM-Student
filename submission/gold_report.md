# So với team-gold và quyết định

Team-gold: `N36_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| N36_clip_086_ha | 0,87 | 15,0 | 0 | 0,00 |
| N36_clip_086_quang | 0,60 | 4,4 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| N36_clip_086_ha | lane | 86 | 15 | 0 | 0,92 |
| N36_clip_086_ha | road_curb | 0 | 0 | 50 | 0,00 |
| N36_clip_086_ha | traffic_sign | 140 | 0 | 0 | 1,00 |
| N36_clip_086_quang | drivable | 0 | 50 | 0 | 0,00 |
| N36_clip_086_quang | lane | 72 | 0 | 14 | 0,91 |
| N36_clip_086_quang | road_curb | 50 | 0 | 0 | 1,00 |
| N36_clip_086_quang | traffic_sign | 28 | 22 | 112 | 0,29 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| N36_clip_086_ha | lane.style | 86 | 0,00 |
| N36_clip_086_ha | lane.color | 86 | 1,00 |
| N36_clip_086_ha | traffic_sign.group | 140 | 1,00 |
| N36_clip_086_quang | lane.style | 72 | 1,00 |
| N36_clip_086_quang | lane.color | 72 | 1,00 |
| N36_clip_086_quang | traffic_sign.group | 28 | — |

## Phiếu QC 2

Mẫu kiểm: 64 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 11 (17,2%) · lỗi nhẹ: 3 · ca mơ hồ chờ duyệt: 2

**Quyết định: ↻ Rework** — lý do: lỗi chính 11/64 = 17,2% > 5%.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 10 | 276 | Đã lấy mẫu |
| clip_002 | 9 | 323 | Đã lấy mẫu |
| clip_004 | 9 | 250 | Đã lấy mẫu |
| clip_089 | 9 | 96 | Đã lấy mẫu |
| clip_289 | 9 | 650 | Đã lấy mẫu |
| clip_406 | 9 | 129 | Đã lấy mẫu |
| clip_421 | 9 | 500 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `N36_clip_002_quang.xml` · `979d4a72def9490775735015619d04ea9be12bfce96fdcb3f0dbe66d9222ab13`
- `N36_clip_004_quang.xml` · `e2e1dc13bdeebb3f04f4fe69843acef4d5322f3975caf6d62a27d57d7e01061e`
- `N36_clip_086_ha.xml` · `5e158652a6b8b2fe2fb89cd158ea4115c2bd520050708dba1d2b9acbfc6b5351`
- `N36_clip_086_quang.xml` · `d8c8d8ee020cd510704f34df917d9784a72a6baec6543aaf572cf11ca53ff9dc`
- `N36_clip_086_team-gold.xml` · `bf816deb37f4e6d31f86a48e6d27a793da7d154a7218f930e934b6713b9b3ca5`
- `N36_clip_089_ha.xml` · `95459ddbab9d62ff01860b664cbdb87a2d529170ba1b6cbf2b164b2b467d53d2`
- `N36_clip_289_ha.xml` · `117735163b7d43a997d3feb0ce86d23b3663448c86cc94af7097372c3011cc27`
- `N36_clip_406_hung.xml` · `d1038e05790ec55271ef49a80dbf6c78b4d9ec82cde4a3bba02a7d26eb12911a`
- `N36_clip_421_hung.xml` · `cccf86222b2813310291e18d18f3b5380749b48a9706ede8af31bd34ae1bb009`
- `qc2_sheet.csv` · `ee0f0535cabd6b8b8a5cdc73b4bc82717231b97c618bcce8e731773b6894ba0a`
