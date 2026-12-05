# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: N36_clip_086_ha.xml, N36_clip_086_quang.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### ha ↔ quang

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 0 | 50 | 0 | 0,00 | 0,00 | 0,00 | — | — |
| lane | polyline | 72 | 0 | 29 | 1,00 | 0,71 | 0,83 | 5,3 | 0,51 |
| road_curb | polyline | 0 | 50 | 0 | 0,00 | 0,00 | 0,00 | — | — |
| traffic_sign | rectangle | 28 | 22 | 112 | 0,56 | 0,20 | 0,29 | — | — |

F1 gộp (micro): **0,43**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 72 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 72 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 28 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **96** trên 100 track-frame đã khớp → **96,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 72 | 2 | 30,6% | -0,521 | [-0,663; -0,402] | không dùng (< 0,667) |
| lane.color | 72 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 28 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| ha | 0 | 241 | — |
| quang | 0 | 222 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N36_clip_086_ha.xml` · `5e158652a6b8b2fe2fb89cd158ea4115c2bd520050708dba1d2b9acbfc6b5351`
- `N36_clip_086_quang.xml` · `540848975cbb60837c4e078a939c02704a00ae9d9c66d3aa2542e5116066caff`

## IAA v1

- File: N36_clip_086_ha.xml, N36_clip_086_quang.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### ha ↔ quang

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 0 | 50 | 0 | 0,00 | 0,00 | 0,00 | — | — |
| lane | polyline | 72 | 0 | 29 | 1,00 | 0,71 | 0,83 | 5,3 | 0,51 |
| road_curb | polyline | 0 | 50 | 0 | 0,00 | 0,00 | 0,00 | — | — |
| traffic_sign | rectangle | 28 | 22 | 112 | 0,56 | 0,20 | 0,29 | — | — |

F1 gộp (micro): **0,43**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 72 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 72 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 28 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **2** trên 100 track-frame đã khớp → **2,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 72 | 2 | 30,6% | -0,521 | [-0,663; -0,402] | không dùng (< 0,667) |
| lane.color | 72 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 28 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| ha | 0 | 241 | — |
| quang | 0 | 222 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N36_clip_086_ha.xml` · `5e158652a6b8b2fe2fb89cd158ea4115c2bd520050708dba1d2b9acbfc6b5351`
- `N36_clip_086_quang.xml` · `d8c8d8ee020cd510704f34df917d9784a72a6baec6543aaf572cf11ca53ff9dc`

## Phân tích bất đồng

1. **ID switch do Shape mode → Track mode (`clip_086` `f0–f49`, `R-TRK-01`):** Ở v0, `quang` vẽ rời từng frame (`222` track / `222` track-frame) khiến **ID switch = `96` trên `100` cặp khớp (`96,00 / 100` track-frame)** dù không gán sai hình học. Sang v1, `quang` chuyển sang Track mode (`5` track / `222` track-frame) giúp **ID switch giảm mạnh xuống còn `2` trên `100` cặp khớp (`2,00 / 100` track-frame)**.
2. **Bất đồng phạm vi lớp (`clip_086` `f0–f49`, `R-TRK-04` / `CR-N36-01`):** `quang` giữ thêm `drivable` (`#1`, `50` tf — ngoài 4 lớp guideline) còn `ha` bỏ sót `road_curb` (`50` tf ở `#4` của `quang`), khiến **F1 của `drivable` = `0,00` và `road_curb` = `0,00`**, kéo **F1 gộp (micro)** ở cả v0 và v1 xuống **`0,43`**. Riêng lớp `lane` đạt `F1 = 0,83` với độ lệch trung bình `5,3 px` (`51%` điểm `≤ 5 px`), còn `traffic_sign` chỉ đạt `F1 = 0,29` do `quang` chỉ gán 1 biển (`#0`) trong khi `ha` gán 3 biển (`#1–#3`).
3. **Bất đồng `lane.style` trên vạch giữa vàng `L1` (`clip_086` `f0–f49`, `CR-N36-04` đang chờ duyệt):** Trên `72` cặp `lane` khớp, **`lane.color` đạt `kappa = 1,00` và `α = 1,000` (`[1,000; 1,000]`, `% thô = 100,0%`)**, nhưng **`lane.style` chỉ đạt `kappa = 0,00` và `α = -0,521` (CI 95%: `[-0,663; -0,402]`, `% thô = 30,6%`)** vì `quang` (`#2`) gán vạch giữa vàng `L1` là `solid` (`50` tf) còn `ha` (`#0`, `#4`) gán `dashed` (`65` tf). Do `CR-N36-04` đang chờ Coach duyệt nên v1 chưa đổi quy tắc. *(Lưu ý: `traffic_light.color` chưa đo được vì `clip_086` không có đèn giao thông nào — `n = 0`; `traffic_sign.group` `kappa`/`α` = `—` vì mọi cặp khớp `n = 28` đều cùng gán một giá trị `prohibitory`, `% thô = 100,0%`.)*


