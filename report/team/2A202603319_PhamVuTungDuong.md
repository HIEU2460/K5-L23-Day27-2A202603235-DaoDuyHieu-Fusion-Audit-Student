# Báo cáo cá nhân — Phạm Vũ Tùng Dương

## 1. Thông tin thành viên

- Họ tên: Phạm Vũ Tùng Dương
- MSSV: 2A202603319
- Email: Chưa cung cấp
- Bí danh & vai trò trong nhóm: P2 — chạy checker và phụ trách sequence 02–03

## 2. Phần việc phụ trách và đóng góp cụ thể

- Đã chạy health cho `sequence_02` và `sequence_03`, sinh `ket-qua/track_health_02.csv` và `ket-qua/track_health_03.csv`.
- Đã chạy checker lại cho hai sequence với ngưỡng nhóm `ket-qua/thresholds.yaml`, sinh `ket-qua/flags_02.csv` và `ket-qua/flags_03.csv`. Sequence 02 có 0 cờ; sequence 03 có 4 cờ.
- Ngưỡng đề xuất để P1 cân nhắc khi tổng hợp cả bốn sequence: `size_cv: 0.05`. Trong hai sequence được giao, `size_cv` của các track nằm trong khoảng 0–0.021; ngưỡng này tránh báo động với dao động hiện thấy. Đây chưa phải quyết định ngưỡng chung của nhóm.
- Đã fast-forward nhánh `main` tới `e5a34b7`, lấy ngưỡng nhóm từ `ket-qua/thresholds.yaml`, rồi chạy lại checker trên dữ liệu `day27_practice`: sequence 02 có 0 cờ, sequence 03 có 4 cờ (kết quả như dưới). Đã đóng gói dữ liệu CVAT cho hai sequence tại `../d27-cvat/seq02.zip` và `../d27-cvat/seq03.zip` (20 frame × 3 camera mỗi gói).
- Cờ ưu tiên: `sequence_03`, luật `moving_only`, camera `cam05`, frame 0–9. Giá trị checker là chênh lệch median moving–parked 9.7 px; riêng frame 0, track xe chạy 7 có residual 18.36 px so với median xe đỗ 1.56 px. Bảng residual tổng hợp theo camera cho thấy cam05 có median xe chạy 9.59 px và xe đỗ 2.08 px (chênh 7.51 px); P2 đã xác nhận cờ đúng khi review trên CVAT.
- Đối chiếu độc lập từ nhãn và timestamp: track 2 giữ vị trí gần như ổn định nhưng yaw đổi từ -180° ở frame 5 sang 0° ở frame 6; track 4 và 6 đổi vị trí qua lại ở frame 12, mỗi track dịch khoảng 8.44 m trong 0.1 s (84.4 m/s). Cùng với residual moving–parked ở cam05, số liệu củng cố cả 4 cờ do checker phát hiện.
- Thành viên P2 đã review trực quan 4 cờ trên CVAT và xác nhận cả 4 là đúng; các dòng tương ứng trong `ket-qua/flags_03.csv` đã được cập nhật `checked=yes`, `correct=yes`. CVAT local là phiên bản 2.85.0. Checker hiện dùng ngưỡng trong `ket-qua/thresholds.yaml`; cần chạy lại nếu nhóm sửa ngưỡng trước khi khóa.
- Dấu hiệu phân biệt đáng tin nhất: xe đỗ vẫn khớp nhưng xe chạy lệch nhiều hơn, và độ lệch tăng theo tốc độ, nghiêng về lỗi đồng bộ; nếu xe đỗ và xe chạy cùng lệch gần tương đương thì nghi calibration.

## 3. Bằng chứng

- `ket-qua/track_health_02.csv`: 10 track; `size_cv` 0 cho cả 10 track.
- `ket-qua/track_health_03.csv`: 10 track; `size_cv` lớn nhất 0.021; track 2 có `max_yaw_jump_deg` 180.
- `ket-qua/flags_02.csv`: không có cờ với ngưỡng nhóm hiện tại.
- `ket-qua/flags_03.csv`: 4 cờ với ngưỡng nhóm hiện tại, gồm một `moving_only`, một `yaw_flip` và hai `implied_speed`.

## 4. Nội dung QC bàn giao P3 (cờ đã review, chờ P3 chốt verdict)

| Sequence / camera | Bằng chứng số liệu | Gợi ý QC, chưa phải verdict |
| --- | --- | --- |
| `sequence_02`, cả 3 camera | 0 cờ; median residual xe đỗ/xe chạy: cam01 1.70/2.31 px, cam03 1.60/3.06 px, cam05 2.07/2.50 px | Chưa thấy chữ ký đồng bộ từ checker; nêu sequence sạch theo ngưỡng nhóm hiện tại, không thay thế bước kiểm tra CVAT của nhóm. |
| `sequence_03`, cam01 | Median xe đỗ/xe chạy 2.19/1.71 px; không có cờ checker | Chưa có dấu hiệu lệch đồng bộ theo số liệu hiện tại. |
| `sequence_03`, cam03 | Median xe đỗ/xe chạy 2.05/2.23 px; không có cờ checker | Chưa có dấu hiệu lệch đồng bộ theo số liệu hiện tại. |
| `sequence_03`, cam05, frame 0–9 | `moving_only`, moving–parked 9.7 px; median tổng hợp xe đỗ/xe chạy 2.08/9.59 px; P2 xác nhận đúng trên CVAT | Chữ ký đồng bộ; đề xuất P3 cân nhắc Rework giới hạn cam05 từ frame 0, nguyên nhân `SNS` hoặc `PRC`. |
| `sequence_03`, track 2, frame 6–9 | `yaw_flip`; yaw đổi -180° → 0° giữa frame 5–6 trong khi tâm chỉ dịch khoảng 0.11 m; P2 xác nhận đúng trên CVAT | Lỗi hướng cuboid/nhãn; đề xuất nguyên nhân `LBL`. |
| `sequence_03`, track 4 và 6, frame 11–12 | Hai track đổi vị trí qua lại; mỗi track dịch khoảng 8.44 m/0.1 s (84.4 m/s); P2 xác nhận đúng trên CVAT | Lỗi ID/track; đề xuất nguyên nhân `LBL`. |

P3 giữ quyền cập nhật `audit_log.csv`; cần ghi các lượt review thực tế với `track_id`, `reason`, `finding` và dùng kết quả này khi chốt QC nhóm.

## 5. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nghi lỗi đồng bộ thời gian (`moving_only`), vì xe đỗ không đổi vị trí còn xe chạy dịch chuyển giữa thời điểm ảnh và LiDAR. Nguyên nhân gốc có thể là cảm biến (`SNS`) hoặc quy trình đồng bộ (`PRC`); cần kiểm tra CVAT và timestamp để phân biệt.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để sequence 05 là holdout độc lập; nếu chỉnh ngưỡng sau khi thấy kết quả thì sẽ rò rỉ thông tin và không còn đánh giá khách quan khả năng tổng quát hóa.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Có thể là ID switch/nhãn nhảy sang xe khác, hoặc timestamp/frame bị sai khiến khoảng thời gian tính tốc độ quá nhỏ. Mở đúng sequence, frame chuyển tiếp và camera có cờ; đối chiếu track trước–sau với xe trong ảnh, đồng thời kiểm vị trí cuboid và timestamp để xác định lỗi nằm ở ID hay thời gian.
