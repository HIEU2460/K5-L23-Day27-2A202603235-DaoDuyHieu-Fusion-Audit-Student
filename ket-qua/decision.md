# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_04 | track 5 frame 0–19; track 90 frame 4–11 | Hold | 2/2 cờ đã xác nhận: size `l=9.50 m`, no_support `<10` điểm LiDAR | Đối chiếu overlay CVAT trên cam01/cam03/cam05; xác định xử lý LBL/MDL trước khi Release hoặc Rework |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
