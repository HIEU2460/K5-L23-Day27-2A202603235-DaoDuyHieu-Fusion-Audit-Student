# Báo cáo cá nhân — Đào Duy Hiếu — 2A202603235

## 1. Thông tin thành viên

- Họ tên: Đào Duy Hiếu
- MSSV: 2A202603235
- Email: Duyh2934@gmail.com
- Bí danh & vai trò trong nhóm: P3 — trưởng nhật ký, QC, tích hợp và holdout

## 2. Phần việc phụ trách và đóng góp cụ thể

- Chuẩn bị dữ liệu và task CVAT `D27-03235-seq04`, task ID 50.
- Kiểm tra health và chạy checker cho `sequence_04`.
- Xác nhận hai cờ: `size_plausible` của track 5 ở frame 0–19 và `no_support` của track 90 ở frame 4–11.
- Duy trì `audit_log.csv`, `check_report.md`, `qc6.csv` và `decision.md`.
- Chuẩn bị holdout `sequence_05`; chỉ chạy sau tag `lock-d27`.

## 3. Bằng chứng

- `ket-qua/track_health_04.csv`
- `ket-qua/flags_04.csv`
- `ket-qua/audit_log.csv`
- `ket-qua/check_report.md`
- `ket-qua/qc6.csv`
- `ket-qua/decision.md`
- CVAT task 50, nhóm `03235`, sequence 04.

## 4. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nghi lỗi đồng bộ thời gian giữa camera và LiDAR; mã nguyên nhân có thể là `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ sequence 05 là holdout độc lập, tránh điều chỉnh ngưỡng dựa trên kết quả holdout.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Có thể là ID switch/box nhảy hoặc timestamp sai. Mở frame hiện tại và frame liền trước, đối chiếu xe trong ảnh với cuboid và track ID.
