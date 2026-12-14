# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Phạm vi | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | cam03, frame 8–19, 1.10 độ; residual sau bước khoảng 19.00 px |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | cam05, frame 0–9, moving-static 9.7 px |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 5, frame 0–19, l=9.50 m |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | track 3, frame 10–19, tăng 25% |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | track 4 và 6, khoảng 84 m/s |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 90, frame 4–11, dưới 10 điểm LiDAR |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó: sequence 02 không có cờ với ngưỡng hiện tại; sequence 04 không có cờ calibration/đồng bộ. Chưa chỉnh ngưỡng sau khi P1 chốt.

Calibration: sequence 01 cam03 có residual khoảng 2.18 px trước bước và 19.00 px sau frame 8, kèm thay đổi extrinsic khoảng 0.9 độ; xe đỗ và xe chạy cùng chịu bước lệch nên nghi calibration (`SNS`).

Đồng bộ: sequence 03 cam05 có median residual xe đỗ khoảng 2.08 px, xe chạy khoảng 9.59 px, chênh khoảng 7.51 px; xe chạy lệch nhiều hơn nên nghi đồng bộ (`SNS`/`PRC`).

Nhánh A: không áp dụng recall của nhánh C.
