# Day 21 — NuocFTraiK — L2 / Track 2

**Bản đang làm.** Đã giải nén gói `day21-g03-package.zip` và gom manifest. Đang chờ nhãn CVAT và kết quả QC của nhóm.

## Phiên bản

- Toolkit: `dms_lab 1.1.0`.
- Guideline: `dms-lab-v1.1`.
- Python môi trường local: `3.14.10`, venv ở `.venv/`.
- CVAT local: `2.84.0` tại `http://localhost:8080`. Đã tạo và kiểm tra 8 task qua giao diện CVAT.
- Mã nhóm `day21-g03`, `driver_id=drv-g03`.

## Chạy lại trên Windows PowerShell

Chạy từ gốc repo. Dùng Python trong venv để tránh phải đổi execution policy:

```powershell
.\.venv\Scripts\python.exe -m dms_lab preflight --cvat off
```

Gói đề đã được giải nén. Điền token CVAT trong `.env` trên máy.

```powershell
.\.venv\Scripts\python.exe -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
.\.venv\Scripts\python.exe -m dms_lab preflight --cvat on
.\.venv\Scripts\python.exe -m dms_lab create-tasks --prefix day21-g03 --clips all
.\.venv\Scripts\python.exe -m dms_lab create-tasks --prefix day21-g03 --clips c1 --replica 2
```

Hai lệnh tạo task ở trên là dry-run. Sáu task chính và hai task overlap đã được tạo qua giao diện CVAT. A/B/C lần lượt gán c1/c2/c3.

Thành viên **D** gán hai task overlap `day21-g03-state-g03-c1-r2` (video 480 frame) và `day21-g03-landmark-g03-c1-r2` (3 ảnh tổng hợp). D tự gán và lưu bản riêng trước khi xem bản của A. Khi xuất, chọn annotations-only và giữ nguyên tên hai ZIP có đuôi `-r2` trong `exports/overlap/`.

Sau khi gom và làm sạch thông tin cá nhân trong các ZIP annotations-only:

```powershell
.\.venv\Scripts\python.exe -m dms_lab normalize --input exports/before --out work/before
.\.venv\Scripts\python.exe -m dms_lab check --input work/before --out reports/before
# Xem flag, ghi review_log, sửa trên CVAT rồi xuất lại vào exports/after.
.\.venv\Scripts\python.exe -m dms_lab normalize --input exports/after --out work/after
.\.venv\Scripts\python.exe -m dms_lab check --input work/after --out reports/after
.\.venv\Scripts\python.exe -m dms_lab normalize --input exports/overlap --out work/overlap
.\.venv\Scripts\python.exe -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
.\.venv\Scripts\python.exe -m dms_lab qc --form-template qc/qc_form.csv
# Điền phiếu và hai YAML từ số lỗi đã xác nhận thực tế rồi chạy:
.\.venv\Scripts\python.exe -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

Không chạy lại vào thư mục kết quả cũ nếu cần giữ lịch sử. `check` trả mã 2 khi có blocker; vẫn phải đọc báo cáo. Tỷ lệ đồng thuận không phải accuracy.

## Đóng góp

Đã xác nhận phân công của D. Cập nhật bảng theo phần việc thực tế của từng thành viên trước khi nộp.

| Thành viên | Đóng góp |
|---|---|
| D | Phụ trách bản gán độc lập state và landmark cho c1 để đo đồng thuận. Đã rà bản nháp và xuất hai ZIP annotations-only trong `exports/overlap/`. |

Bản overlap đã được chuẩn hóa với 480 frame và 150 điểm landmark. Kiểm tra cơ bản ghi nhận một mục cần review ở frame 466–479, khi đoạn nhắm mắt chạm cuối clip. Kết quả so với bản A đã phân xử frame 86 nằm trong `qc/agreement.json`. Nhật ký chạy lại của lượt đo trên c1:

```powershell
.\.venv\Scripts\python.exe -m dms_lab normalize --input work/a-c1-revised/exports --out work/after-a-c1-revised
.\.venv\Scripts\python.exe -m dms_lab compare --ref work/after-a-c1-revised --pred work/overlap --intersect --out qc/agreement.json
```

## Kiểm tra trước khi nộp

- Đủ 6 ZIP before, 6 ZIP after, 2 ZIP overlap; không kèm ảnh/video.
- Manifest đúng gói nhóm; normalize bản gộp không thiếu clip hoặc ảnh.
- Có ít nhất 3 flag đã review với quyết định và bằng chứng cụ thể.
- Điền mẫu số riêng cho state, landmark và event; hoàn tất phân xử overlap.
- Gom đủ tệp theo `SUBMISSION.md`; hoàn thiện `report.md` và bảng đóng góp.
- Chỉ gắn tag `day21-submission` khi bài thực sự hoàn tất.
