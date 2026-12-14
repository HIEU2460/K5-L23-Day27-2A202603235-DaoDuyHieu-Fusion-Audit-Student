# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: 03235
- Nhánh thực hiện: A
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng nhóm: xem `ket-qua/thresholds.yaml`.
- Tag `lock-d27` chưa tạo vì `TEAM.md` hiện có 3 thành viên và cần coach xác nhận ngoại lệ.
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md`.
- Quỹ lượt mở ảnh đã ghi: `8 / 30` lượt, chi tiết trong `ket-qua/audit_log.csv`.

## 3. Kết quả sequence kiểm tra

Gói `day27_holdout_seq05.zip` đã nhận nhưng chưa giải nén/chạy vì chưa có tag `lock-d27`. Trạng thái tạm thời của sequence 05 là **Hold**, `sync_signature=chua_kiem`; điều kiện là chạy checker đúng một lần sau khi tag được tạo.

## 4. Quyết định bàn giao và điều kiện

Các bằng chứng đã ghi nhận:

- `sequence_01`, cam03, frame 8–19: calibration step 1.10 độ, residual sau bước khoảng 19.00 px; nghi `SNS`.
- `sequence_01`, track 3, frame 10–19: size tăng 25%; nghi `LBL`.
- `sequence_03`, cam05, frame 0–9: moving-static 9.7 px; nghi đồng bộ `SNS`/`PRC`.
- `sequence_03`, track 2, 4 và 6: yaw flip/ID jump; nghi `LBL`.
- `sequence_04`, track 5 và 90: size bất thường và thiếu điểm LiDAR; hiện **Hold** trong `ket-qua/decision.md`.

Quyết định cuối cùng cho toàn bộ nhóm còn chờ holdout sequence 05 và việc coach xác nhận ngoại lệ nhóm 3 người.

## 5. Tổng hợp đóng góp và phần nâng cao

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong các tệp báo cáo cá nhân trong `report/team/`.
- Nhóm chưa thực hiện phần cộng điểm Xưởng tính năng CVAT.
