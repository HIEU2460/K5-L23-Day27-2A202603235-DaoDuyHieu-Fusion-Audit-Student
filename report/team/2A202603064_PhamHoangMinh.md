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
- Ở lần health ban đầu, trước khi sửa nhãn, Track 3 có size_cv = 0.1111 và l_mean = 4.90 m.
- Sau khi sửa nhãn và chạy lại health: l_mean = 4.35 m, size_cv = 0.0, median_residual_px = 2.2.
- Các Track 1–2 và 4–10 không thay đổi.
- Tất cả 10 tracks có max_yaw_jump_deg = 0.
- Median residual của các track nằm trong khoảng 2.0–4.6 px.

### 2.2. Ngưỡng đã đề xuất

Đã tạo `ket-qua/thresholds.yaml`.

Các ngưỡng đáng chú ý:
- `calib_deg: 0.5`: phát hiện thay đổi calibration vượt 0.5 độ.
- `calib_min_frames: 3`: yêu cầu duy trì tối thiểu 3 frames.
- `moving_speed_ms: 1.0`: phân biệt nhóm chuyển động chậm 0.36–0.58 m/s và nhóm nhanh 6.77–13.36 m/s.
- `size_cv: 0.05`: giữ ngưỡng mặc định; tại thời điểm chốt ngưỡng, Track 3 có size_cv = 0.1111 nên được đưa vào diện kiểm tra. Sau khi sửa lỗi size drift, health hiện tại có size_cv = 0.0. Không thay đổi ngưỡng đã khóa.
- `yaw_jump_deg: 120`: giữ ngưỡng mặc định; cả 10 tracks đều có max_yaw_jump_deg = 0.
- `v_max_car_ms: 50`: tốc độ lớn nhất quan sát được là 13.36 m/s, chưa vượt ngưỡng.
- Các ngưỡng còn lại được giữ theo template do chưa có đủ dữ liệu để hiệu chỉnh.

Kết quả: bộ ngưỡng do P1 đề xuất đã được nhóm tiếp nhận và khóa tại tag `lock-d27` (commit `cb130c6`). Đã đối chiếu nội dung thresholds.yaml hiện tại với bản trong tag và xác nhận trùng khớp.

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

Hai flags đã được đánh dấu `checked=yes`, `correct=yes` trong flags_01.csv. Ở đây, `correct=yes` xác nhận flag phát hiện đúng vấn đề, không có nghĩa lỗi đã được khắc phục. Việc đối chiếu ban đầu thực hiện bằng dữ liệu và ảnh local; sau đó tiếp tục xác minh trực tiếp trên giao diện CVAT Task 47.

### 2.4. Một lần thay đổi nhận định khi có số liệu mới

Ban đầu, kết quả IoU trên cam03 có vẻ ủng hộ chiều dài 5.440 m. Tuy nhiên, sau khi đối chiếu thêm cam01 và cam05 — hai camera không có thay đổi extrinsic tương ứng — cả hai đều ủng hộ chiều dài 4.352 m.

Vì vậy, không kết luận dựa trên riêng cam03. Đây là ví dụ cho thấy cần tách lỗi calibration khỏi lỗi kích thước vật thể trước khi sửa nhãn.

### 2.5. Dấu hiệu phân biệt calibration và đồng bộ

- Calibration: xe đỗ và xe chạy có thể cùng lệch theo một camera; cần kiểm tra residual và thay đổi extrinsic.
- Đồng bộ: xe đỗ có thể vẫn khớp nhưng xe chạy lệch do sai khác thời điểm giữa camera và LiDAR.
- Với sequence_01, bằng chứng nổi bật là cam03 có góc extrinsic thay đổi khoảng 0.9 độ và median residual tăng từ 2.18 px lên 19.00 px.

### 2.6. Sửa lỗi size drift và xác minh trên CVAT

Sau khi xác minh trực quan, kết luận Track ID 3 bị dư chiều dài cuboid, không phải kích thước thực tế của xe thay đổi:
- Phạm vi lỗi: frames 10–19.
- Chiều dài trước sửa: 5.440 m.
- Chiều dài sau sửa: 4.352 m.
- Mức sửa: đưa chiều dài về giá trị ổn định ở frames 0–9.
- Giữ nguyên width, height, vị trí và yaw.
- Đã cập nhật file `data/sequence_01/labels.json`.
- Đã cập nhật trực tiếp 10 shapes tương ứng trên CVAT Task 47.
- Đã đọc lại dữ liệu từ CVAT và xác minh đủ 10 shapes có chiều dài 4.352 m.
- Đã kiểm tra lại trên giao diện CVAT; cuboid không còn nhô ra ngoài xe ở hai đầu.

Kết luận: Flag `size_drift` của Track ID 3 là hợp lệ và đã được khắc phục. Flag `calib_step` của cam03 là vấn đề riêng, chưa được xem là đã sửa trong đợt này.

### 2.7. Đối chiếu dữ liệu nguồn với CVAT Task 47

Đã kiểm tra dữ liệu của Task 47 (`D27-P1-seq01-test`) qua CVAT API:

- Task có 20 frames, từ frame 000000 đến 000019.
- Metadata cho biết mỗi frame có related context và 3 related files.
- PCD ở frame 7 và frame 8 tải từ CVAT có SHA256 khớp tuyệt đối với PCD tương ứng trong ZIP nguồn.
- API `context_image` trả về ZIP gồm `cam01.jpg`, `cam03.jpg`, `cam05.jpg` cho các frame đã kiểm tra.
- ZIP `context_image` của frame 7, 8 và 19 không chứa file sidecar `.jpg.json`.
- Trong ZIP nguồn, sidecar `cam03.jpg.json` thay đổi extrinsic từ frame 7 sang frame 8 và giữ ma trận sau thay đổi đến frame 19.

Kết luận: Đã xác minh PCD frame 7 và 8 trên CVAT khớp dữ liệu nguồn. Tuy nhiên, endpoint `context_image` chỉ trả về ảnh camera và không cung cấp sidecar calibration trong ZIP phản hồi. Vì vậy, chưa đủ bằng chứng để xác nhận calibration metadata đã được giữ nguyên trong CVAT; cũng không thể kết luận metadata đã bị xóa khỏi toàn bộ Task. Flag `calib_step` vẫn là phát hiện hợp lệ và chưa được khắc phục trong phạm vi công việc này.

## 3. Bằng chứng

Các artifact P1 đã tạo:
- `ket-qua/track_health_01.csv`
- `ket-qua/thresholds.yaml`
- `ket-qua/flags_01.csv`
- `data/sequence_01/labels_before_fix_track3_20261214_164312.json` (bản sao lưu trước khi sửa nhãn)
- `ket-qua/cvat_task47_before_track3_fix_20261214_164746.json` (bản sao lưu annotation CVAT trước khi cập nhật)
- Đối chiếu PCD frame 7 và 8 bằng SHA256 giữa CVAT Task 47 và `../d27-cvat/seq01-test.zip`.
- Đối chiếu ZIP `context_image` của CVAT ở frame 7, 8 và 19 với sidecar calibration trong ZIP nguồn.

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
