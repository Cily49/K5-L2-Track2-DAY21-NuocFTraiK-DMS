# Báo cáo Day 21 — NuocFTraiK

**Bản đang làm.** Đã có bản before/after của c1 và c2 cùng bản overlap của D. Còn chờ bản gán c3 và quyết định QC của nhóm.

## Dữ liệu và cách làm

- Gói `day21-g03`, `driver_id=drv-g03`. Ba clip hoạt hình có quyền `perm-synth-0001`. Ba ảnh LaPa dùng trong phạm vi giảng dạy theo `lapa-licence-teaching`. Chi tiết trong `manifest/clips.csv`.
- Phạm vi yêu cầu: 3 clip, 12 ảnh landmark; overlap độc lập c1 và 3 ảnh tổng hợp của c1.
- CVAT local 2.84.0. Người gán từng clip, người gán overlap và người review chưa xác nhận.
- Bản before và after phải là hai lượt xuất riêng từ CVAT; không sửa trực tiếp export gốc.

## Ca khó và review

Chọn ít nhất 3 flag thực tế từ `qc/before/issues.csv`. Mỗi ca ghi issue_id, clip/frame/point, bằng chứng quan sát, quyết định, người review và thay đổi sau khi sửa. Các ca cần chú ý theo guideline: mắt bất đối xứng; điểm bị che/outside; biên event và end+1; ảnh thật nghiêng mặt hoặc bị che.

Các đoạn dưới đây là ghi chú từ việc xem clip gốc, trước khi có export và flag QC:

- `g03-c1`, frame 18–33 và 71–85. Hai đoạn đều nhắm cả hai mắt, nhưng đoạn đầu đủ 16 frame để gán event còn đoạn sau chỉ có 15 frame. Frame 188–193 cho thấy mắt trái theo ảnh nhắm và mắt phải mở, cần `eye=unknown` kèm lý do `asymmetric`.
- `g03-c2`, frame 10–29. Có điện thoại trong khung hình trong khi mắt vẫn hướng về trước. Đối chiếu với frame 99–128, khi tài xế cúi đầu nhìn về phía điện thoại. Gán event theo hướng nhìn quan sát được và thời lượng.
- `g03-c3`, frame 174–192, 228–254 và 296–329. Tay che một mắt, kính râm che hai mắt và khẩu trang che miệng. Ghi lý do theo từng trường hợp và dùng `unknown` cho event khi mất bằng chứng.

Kiểm tự động bản c1 của A ghi nhận 3 flag trước sửa (2 lỗi, 1 cần xem lại) và 1 flag sau sửa (0 lỗi, 1 cần xem lại). Hai flag đã hết là yawn 126–154 (29 frame, dưới ngưỡng 30) và eyes_closed 238–240 (3 frame, dưới ngưỡng 16). Flag còn lại là đoạn 466–479 chạm cuối clip, được giữ ở trạng thái `pending`.

Ở c2, event `phone` nằm ở 99–128, đủ 30 frame. Bản landmark c2 được hỗ trợ bằng MediaPipe rồi rà theo ảnh gốc. Trên ảnh `g03-c2r`, kính râm che hai mắt nên 16 điểm mắt được đặt `outside` với lý do `sunglasses`. Tóc che cụm `longmayphai`, nên bản after giữ cờ cần xem lại `VISIBILITY_MIN` thay vì đánh dấu các điểm đó là nhìn thấy. Hai lượt xuất state c2 có nội dung giống nhau. Lần rà này thay đổi landmark.

## Số liệu trước/sau

| Tầng | Mẫu số đã kiểm | Lỗi xác nhận trước | Lỗi xác nhận sau | Tỷ lệ trước/sau |
|---|---|---|---|---|
| State frames | Chưa đo | Chưa đo | Chưa đo | Chưa đo |
| Landmark points | Chưa đo | Chưa đo | Chưa đo | Chưa đo |
| Events | Chưa đo | Chưa đo | Chưa đo | Chưa đo |

Số flag không đồng nghĩa số lỗi thật. Không cộng ba loại mẫu số. Ghi số resolved/new/remaining từ hai lượt QC khi đã có dữ liệu.

## Đồng thuận và phân xử

So sánh bản `after` mới nhất của A với bản overlap của D trên 480 frame và 3 ảnh tổng hợp chung. Kết quả bên dưới được tính lại sau khi nhóm phân xử frame 86.

| Tầng | Kết quả |
|---|---|
| State | 0/480 frame bất đồng, giảm từ 16/480 ở lần đối chiếu trước phân xử. |
| Event | F1 = 1,000, tăng từ 0,667. Event nhắm mắt 18–33 khớp biên. Đoạn 466–479 cùng ở trạng thái `pending` nên được loại khỏi phép tính F1. |
| Landmark | 124/150 điểm nằm trong dung sai ±5 px theo từng trục, 26 điểm vượt dung sai. Hai bản thống nhất visibility của cả 150 điểm. |

D xác nhận frame 86 là `half` cho cả hai mắt. So với frame 85, tại frame 86 đã thấy lại mống mắt. So với frame 88, mí vẫn che một phần. Đoạn nhắm mắt 71–85 có 15 frame, dưới ngưỡng 16 frame của event. Bản xuất mới của A xác nhận cả ba trường `eye_left`, `eye_right` và `eye` là `half` tại frame 86 và `eyes_closed_event=false` trong đoạn 71–86.

Về landmark, 18/26 điểm vượt dung sai thuộc cụm `moingoai`. Khi phân xử, ưu tiên khoé miệng và các điểm chia đều trên viền môi ngoài của cả ba ảnh.

## Quyết định và hạn chế

Chưa đánh giá chất lượng bộ nhãn. Cần đủ quyền dữ liệu, coverage, phân xử và review trước khi quyết định QC. Release chỉ khi mọi tầng có tỷ lệ lỗi đã xác nhận ≤5% và không còn vấn đề nghiêm trọng chưa xử lý; xem quy tắc Hold/Rework trong guideline.

Hạn chế cần giải thích trong bản cuối: clip 16 giây không đại diện hành vi dài hạn; media tổng hợp không đại diện NIR; checker kiểm tính nhất quán, không đo accuracy; đánh giá vị trí trên ảnh thật phụ thuộc kích thước và mức che khuất khuôn mặt.
