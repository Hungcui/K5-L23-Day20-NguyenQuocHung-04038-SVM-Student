# Báo cáo đồng thuận (IAA)

- File: N36_clip_086_quang.xml, N36_clip_086_ha.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## quang ↔ ha

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 0 | 0 | 50 | 0,00 | 0,00 | 0,00 | — | — |
| lane | polyline | 72 | 29 | 0 | 0,71 | 1,00 | 0,83 | 5,3 | 0,51 |
| road_curb | polyline | 0 | 0 | 50 | 0,00 | 0,00 | 0,00 | — | — |
| traffic_sign | rectangle | 28 | 112 | 22 | 0,20 | 0,56 | 0,29 | — | — |

F1 gộp (micro): **0,43**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 72 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 72 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 28 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **96** trên 100 track-frame đã khớp → **96,00 / 100 track-frame**

## Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 72 | 2 | 30,6% | -0,521 | [-0,663; -0,402] | không dùng (< 0,667) |
| lane.color | 72 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| traffic_sign.group | 28 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| quang | 0 | 222 | — |
| ha | 0 | 241 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.
