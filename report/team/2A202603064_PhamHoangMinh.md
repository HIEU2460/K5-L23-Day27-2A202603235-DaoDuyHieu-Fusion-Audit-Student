# Báo cáo cá nhân — Phạm Hoàng Minh — 2A202603064

## 1. Thông tin thành viên

- Họ tên: Phạm Hoàng Minh
- MSSV: 2A202603064
- Email: Hoangminhk20hubt@gmail.com
- Bí danh & vai trò trong nhóm: P1 — Trưởng guideline

## 2. Phần việc phụ trách và đóng góp cụ thể

### 2.1. Phân tích track health sequence_01

Đã chạy:

`python -m labkit --health sequence_01`

Kết quả: 10 tracks, mỗi track có 20 frames.

Một số số liệu đáng chú ý:
- Track 1–6 có speed từ 0.36 đến 0.58 m/s.
- Track 7–10 có speed từ 6.77 đến 13.36 m/s.
- Track 3 có size_cv = 0.1111, cao hơn các track còn lại.
- Tất cả 10 tracks có max_yaw_jump_deg = 0.
- Median residual của các track nằm trong khoảng 2.0–4.6 px.

### 2.2. Ngưỡng đã đề xuất

Đã tạo `ket-qua/thresholds.yaml`.

Các ngưỡng đáng chú ý:
- `calib_deg: 0.5`: phát hiện thay đổi calibration vượt 0.5 độ.
- `calib_min_frames: 3`: yêu cầu duy trì tối thiểu 3 frames.
- `moving_speed_ms: 1.0`: phân biệt nhóm chuyển động chậm 0.36–0.58 m/s và nhóm nhanh 6.77–13.36 m/s.
- `size_cv: 0.05`: giữ ngưỡng mặc định; track 3 có size_cv = 0.1111 cần kiểm tra.
- `yaw_jump_deg: 120`: giữ ngưỡng mặc định; cả 10 tracks đều có max_yaw_jump_deg = 0.
- `v_max_car_ms: 50`: tốc độ lớn nhất quan sát được là 13.36 m/s, chưa vượt ngưỡng.
- Các ngưỡng còn lại được giữ theo template do chưa có đủ dữ liệu để hiệu chỉnh.

Lưu ý: thresholds.yaml hiện là đề xuất của P1, chưa xác nhận đã được nhóm khóa bằng tag `lock-d27`.

### 2.3. Flags đã kiểm tra

Đã chạy checker cho sequence_01 và tạo `ket-qua/flags_01.csv`.

Phát hiện 2 flags:

**Flag 1 — calib_step**
- Camera: cam03.
- Frames: 8–19.
- Giá trị checker: 1.10 độ.
- Góc extrinsic thay đổi từ khoảng 60.0 độ lên 60.9 độ từ frame 8.
- Residual cam03 tăng rõ rệt: median trước thay đổi là 2.18 px, sau thay đổi là 19.00 px.
- Đánh giá: `correct=yes`.

**Flag 2 — size_drift**
- Track: 3.
- Frames: 10–19.
- Chiều dài thay đổi từ 4.352 m lên 5.440 m, tăng 25%.
- Width và height không đổi.
- Kiểm tra IoU ở cam01 và cam05 cho thấy kích thước 4.352 m phù hợp hơn ở frame 9 và 10; cam03 có calibration bất thường nên không dùng riêng camera này để kết luận.
- Đánh giá: `correct=yes`.

Hai flags đã được đánh dấu `checked=yes`, `correct=yes` trong flags_01.csv. Việc đối chiếu được thực hiện bằng dữ liệu và ảnh kiểm tra local; chưa ghi nhận xác minh trực tiếp trên giao diện CVAT.

### 2.4. Một lần thay đổi nhận định khi có số liệu mới

Ban đầu, kết quả IoU trên cam03 có vẻ ủng hộ chiều dài 5.440 m. Tuy nhiên, sau khi đối chiếu thêm cam01 và cam05 — hai camera không có thay đổi extrinsic tương ứng — cả hai đều ủng hộ chiều dài 4.352 m.

Vì vậy, không kết luận dựa trên riêng cam03. Đây là ví dụ cho thấy cần tách lỗi calibration khỏi lỗi kích thước vật thể trước khi sửa nhãn.

### 2.5. Dấu hiệu phân biệt calibration và đồng bộ

- Calibration: xe đỗ và xe chạy có thể cùng lệch theo một camera; cần kiểm tra residual và thay đổi extrinsic.
- Đồng bộ: xe đỗ có thể vẫn khớp nhưng xe chạy lệch do sai khác thời điểm giữa camera và LiDAR.
- Với sequence_01, bằng chứng nổi bật là cam03 có góc extrinsic thay đổi khoảng 0.9 độ và median residual tăng từ 2.18 px lên 19.00 px.

## 3. Bằng chứng

Các artifact P1 đã tạo:
- `ket-qua/track_health_01.csv`
- `ket-qua/thresholds.yaml`
- `ket-qua/flags_01.csv`

Kết quả checker: 2 flags trên sequence_01; cả hai đã được đánh dấu `checked=yes`, `correct=yes`.

P1 chưa chỉnh sửa `audit_log.csv` và `qc6.csv` vì đây là phần phụ trách của P3.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**

   - Trả lời: Nghi ngờ lỗi đồng bộ thời gian giữa camera và LiDAR (`sync`). Xe đỗ ít thay đổi vị trí nên có thể vẫn khớp, trong khi xe chạy bị lệch do dữ liệu hai cảm biến không cùng thời điểm. Cần dùng mã nguyên nhân đồng bộ đúng theo danh mục của repo.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**

   - Trả lời: Để tránh điều chỉnh ngưỡng dựa trên kết quả holdout, gây rò rỉ dữ liệu và làm mất tính khách quan của đánh giá. Khóa ngưỡng giúp kết quả sequence 05 phản ánh khả năng tổng quát hóa của bộ kiểm tra.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**

   - Trả lời:
     - Nguyên nhân thứ nhất: lỗi đồng bộ thời gian giữa camera và LiDAR khiến vị trí hai thời điểm không tương ứng.
     - Nguyên nhân thứ hai: ID/track association sai hoặc vị trí 3D bị nhảy bất thường giữa các frame.
     - Một lượt kiểm tra: mở ảnh camera ở frame hiện tại và frame liền trước, đối chiếu cùng chiếc xe với cuboid 3D và dữ liệu LiDAR. Nếu hình ảnh cho thấy xe di chuyển bình thường nhưng cuboid nhảy vị trí, cần kiểm tra association hoặc dữ liệu 3D; nếu xe và cuboid lệch có tính hệ thống theo thời điểm, cần kiểm tra đồng bộ.
