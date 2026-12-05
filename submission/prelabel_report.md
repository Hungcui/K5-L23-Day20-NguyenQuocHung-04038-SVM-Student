# Báo cáo pre-label

- Model: YOLOv8s + ByteTrack
- Pre-label: N36_clip_289_model.xml (5 track)
- Đã sửa: N36_clip_289_review.xml (13 track)
- Đã review: 5/5 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 0 (0%) | 1 (20%) | 4 (80%) | 12 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

| Track | Lớp | Frame | Số frame |
|---|---|---|---|
| #0 | traffic_light | f0–f49 | 50 |
| #1 | traffic_light | f0–f49 | 50 |
| #2 | traffic_light | f0–f49 | 50 |
| #4 | traffic_light | f0–f49 | 50 |
| #5 | traffic_light | f0–f49 | 50 |
| #6 | traffic_light | f0–f49 | 50 |
| #7 | traffic_light | f0–f49 | 50 |
| #8 | traffic_sign | f0–f49 | 50 |
| #9 | traffic_sign | f0–f49 | 50 |
| #10 | traffic_sign | f0–f49 | 50 |
| #11 | lane | f0–f49 | 50 |
| #12 | traffic_sign | f0–f49 | 50 |

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| edit | 1 | 3 | traffic_light | vòng đời, hình, thuộc tính |
| delete | 0 | — | traffic_light | — |
| delete | 2 | — | traffic_light | — |
| delete | 3 | — | traffic_light | — |
| delete | 4 | — | traffic_light | — |

## Giải thích 3 ví dụ bỏ sót (trên `clip_289`)

1. **`#0 traffic_light` (`f0–f49`, 50 frame):** Ở `f0`, đèn nằm xa với hộp chỉ khoảng 7×20 px (`(606.84, 422.64)–(613.40, 442.65)`, `color=unknown`), nên `YOLOv8s` bỏ sót hoàn toàn và người gán phải vẽ bổ sung.
2. **`#8 traffic_sign` (`f0–f49`, 50 frame):** Biển báo nhóm `prohibitory` (hộp nhỏ 14×17,5 px tại `f0`: `(127.34, 488.25)–(141.34, 505.75)`); `YOLOv8s` học trên COCO chỉ có lớp `stop sign`, không nhận diện được hệ thống biển báo giao thông Việt Nam.
3. **`#11 lane` (`f0–f49`, 50 frame):** Vạch kẻ làn `polyline` (`position=L1`, `style=solid`, `color=yellow`, `kind=single`); mô hình `YOLOv8s + ByteTrack` chỉ xuất bounding box cho đèn/biển, không hỗ trợ phát hiện vạch đường.
