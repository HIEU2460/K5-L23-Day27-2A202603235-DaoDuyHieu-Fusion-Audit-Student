# Phân công công việc nhóm · Day 27

## Phạm vi

Phân công này mặc định theo **nhánh A**, ưu tiên các phần việc độc lập và hạn chế nhiều người sửa cùng một tệp.

> Lưu ý: đề bài và `labkit` yêu cầu nhóm 4–5 người. Với 3 thành viên hiện tại, nhóm cần xin coach chấp thuận ngoại lệ hoặc bổ sung thành viên thứ tư. Không điền thành viên giả vào `TEAM.md`.

## Thành viên và vai trò

| Thành viên | Bí danh | Vai trò chính | Phạm vi sequence |
| --- | --- | --- | --- |
| Phạm Hoàng Minh | P1 | Guideline, phân tích sức khỏe track, chốt ngưỡng | `sequence_01` |
| Phạm Vũ Tùng Dương | P2 | Chạy checker, xác nhận cờ, phần nâng cao nếu còn thời gian | `sequence_02`, `sequence_03` |
| Đào Duy Hiếu | P3 | Nhật ký, tích hợp, holdout và nộp bài | `sequence_04`, `sequence_05` |

## 1. Phạm Hoàng Minh — P1

- Chuẩn bị và kiểm tra CVAT cho `sequence_01`.
- Chạy `python -m labkit --health sequence_01`.
- Phân tích `ket-qua/track_health_01.csv` và đề xuất ngưỡng dựa trên dữ liệu.
- Sau khi nhận số liệu của P2 và P3, chỉnh bản cuối `ket-qua/thresholds.yaml`.
- Giữ nguyên `calib_deg: 0.5`; sáu ngưỡng bắt buộc phải có `# lý do:`:
  `calib_min_frames`, `size_cv`, `yaw_jump_deg`, `v_max_car_ms`,
  `no_support_frames`, `moving_px`.
- Chạy checker và hoàn thiện `ket-qua/flags_01.csv`.
- Xem các cờ cần thiết trên CVAT, điền `checked` và `correct`.
- Gửi cho P3 các bằng chứng: sequence, frame, track, camera, số pixel và nguyên nhân.
- Soạn nội dung QC cho sequence 01.
- Hoàn thành báo cáo cá nhân và Exit ticket.

### Đầu ra P1 sở hữu

```text
ket-qua/track_health_01.csv
ket-qua/flags_01.csv
phần QC của sequence_01 trong qc6.csv
report/team/<MSSV>_PhamHoangMinh.md
```

## 2. Phạm Vũ Tùng Dương — P2

- Chuẩn bị và kiểm tra CVAT cho `sequence_02` và `sequence_03`.
- Chạy health cho hai sequence được giao.
- Hoàn thiện:

  ```text
  ket-qua/track_health_02.csv
  ket-qua/track_health_03.csv
  ket-qua/flags_02.csv
  ket-qua/flags_03.csv
  ```

- Kiểm tra cờ theo từng luật; mỗi cờ đã xem phải có kết luận đúng/sai và bằng chứng.
- Gửi kết quả review cho P3 để tổng hợp vào nhật ký và báo cáo.
- Soạn nội dung QC cho sequence 02–03.
- Chỉ khi phần chính đã hoàn tất, có thể phụ trách điểm cộng CVAT:
  `ket-qua/cvat_features.md` và mã trong `ket-qua/tinh-nang/`.
- Hoàn thành báo cáo cá nhân và Exit ticket.

### Đầu ra P2 sở hữu

```text
ket-qua/track_health_02.csv
ket-qua/track_health_03.csv
ket-qua/flags_02.csv
ket-qua/flags_03.csv
phần QC của sequence_02–03 trong qc6.csv
report/team/<MSSV>_PhamVuTungDuong.md
```

## 3. Đào Duy Hiếu — P3

- Điền thông tin nhóm, vai trò và ghi nhận T1 vào `TEAM.md`.
- Chuẩn bị và kiểm tra CVAT cho `sequence_04`.
- Chạy health và checker cho `sequence_04`.
- Hoàn thiện `ket-qua/track_health_04.csv` và `ket-qua/flags_04.csv`.
- Là người duy nhất cập nhật `ket-qua/audit_log.csv`, tránh trùng lượt mở ảnh.
- Tổng hợp `ket-qua/check_report.md`, gồm:
  - Precision dạng `đúng/đã xem`.
  - Số pixel trung vị của xe đỗ và xe chạy.
  - Kết luận calibration hay đồng bộ.
  - Các sequence sạch hoặc chưa có cờ.
- Ở phút 80, chạy checkpoint, commit và tạo tag `lock-d27`.
- Sau khi coach phát sequence 05, chạy checker đúng một lần để tạo `ket-qua/flags_holdout.csv`.
- Hoàn thiện các tệp tích hợp:

  ```text
  ket-qua/qc6.csv
  ket-qua/decision.md
  report/team/group_report.md
  ket-qua/present.pdf
  ```

- Chạy checkpoint cuối và điều phối trình bày.
- Hoàn thành báo cáo cá nhân và Exit ticket.

### Đầu ra P3 sở hữu

```text
TEAM.md
ket-qua/track_health_04.csv
ket-qua/flags_04.csv
ket-qua/audit_log.csv
ket-qua/check_report.md
ket-qua/flags_holdout.csv
ket-qua/qc6.csv
ket-qua/decision.md
report/team/group_report.md
ket-qua/present.pdf
report/team/<MSSV>_DaoDuyHieu.md
```

## Quy tắc sở hữu tệp

- Chỉ P1 chỉnh bản cuối `ket-qua/thresholds.yaml`.
- Chỉ P3 chỉnh `audit_log.csv`, `check_report.md`, `qc6.csv`, `decision.md`, báo cáo nhóm và PDF.
- Mỗi người chỉ sửa file health/flags của sequence được giao.
- Mỗi thành viên tự tạo và hoàn thành báo cáo cá nhân của mình.
- Không sửa ngưỡng sau tag `lock-d27`.
- Không chạy tính năng nâng cao trên `sequence_05` trước tag.

## Ngân sách lượt mở ảnh

T1 làm quen không tính vào quỹ. Từ T3 trở đi, nhóm dùng ngân sách như sau:

| Sequence | Người phụ trách | Mức dự kiến tối đa trước holdout |
| --- | --- | ---: |
| `sequence_01` | P1 | 6 lượt |
| `sequence_02` | P2 | 6 lượt |
| `sequence_03` | P2 | 6 lượt |
| `sequence_04` | P3 | 7 lượt |
| Dự phòng `sequence_05` | P3 | 5 lượt |
| **Tổng** |  | **30 lượt** |

Luôn giữ các giới hạn: tối đa 30 lượt toàn nhóm, 3 lượt mỗi track và 10 lượt mỗi sequence. Mỗi lượt phải có `track_id`, `reason` và `finding` trong `audit_log.csv`.

## Mốc bàn giao

| Mốc | Việc phải hoàn tất | Người chốt |
| --- | --- | --- |
| Phút 15 | CVAT và T1; có đủ thông tin nhóm | P3 |
| Phút 40 | Bốn file `track_health_01..04.csv`, chốt ngưỡng | P1 |
| Phút 80 | Bốn file flags, audit log, check report; tạo `lock-d27` | P3 |
| Phút 95 | Chạy sequence 05 đúng một lần | P3 |
| Phút 135 | QC, quyết định, báo cáo nhóm, PDF, báo cáo cá nhân | P3 + từng thành viên |
| Phút 180 | Trình bày và mỗi người tự nộp URL fork lên LMS | Tất cả |

## Các lệnh kiểm tra bắt buộc

```powershell
python check_setup.py --data data --cvat-url http://localhost:8080
python -m labkit --checkpoint team
python -m labkit --checkpoint thresholds
python -m labkit --checkpoint flags
python -m labkit --checkpoint holdout
python -m labkit --checkpoint submit
```

Sequence 05 chỉ được chạy sau khi coach phát dữ liệu và nhóm đã tạo tag `lock-d27`.
