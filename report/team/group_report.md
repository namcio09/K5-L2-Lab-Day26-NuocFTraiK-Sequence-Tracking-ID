# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Nước F Trái K (L2)
- Số thành viên: 4. Nam (STT 1, frame 0–4), Huyền (STT 2, frame 4–9), Ngọc (STT 3, frame 9–15), Bình (STT 4, frame 15–24)
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)
- Phòng điều phối: `lab26`. Mọi số liệu dưới đây lấy từ tin nhắn trong phòng, các commit trên `main` và kết quả chạy `tools/ghep.py` / `tools/kiem_tra.py`.

**Ghi chú minh bạch:**

- Máy của Huyền bị hỏng. Bình làm thay khúc STT 2 (frame 4–9) sau khi xin phép mentor. Tệp của khúc vẫn mang số `2.json` (QUYET_DINH #4, commit `19d6b5d`).
- Ở các khúc Bình phụ trách, Bình dùng mô hình PointPillars của mình (Day 14) để tạo khối gợi ý ban đầu, cũng theo phép mentor. Sau đó Bình rà lại trên CVAT và sửa theo kiểm chéo. Các bước dọn dữ liệu và nối Track trong khúc này được làm bằng script có quy tắc ghi rõ. Chi tiết trong báo cáo cá nhân của Bình.
- Track của khúc STT 1 và STT 3 là bản gộp do điều phối hỗ trợ từ cuboid Phase 1. Ngọc đã xác nhận rà (KIEM_CHEO, dòng Phase 2).

## 2. Quy trình phối hợp và hiệu chỉnh

Không có biên bản nào cho buổi hiệu chỉnh trên frame 0 và frame 12, nên báo cáo không nêu được số điểm bất đồng ban đầu ở hai frame này. Thay vào đó, nhóm thống nhất tiêu chuẩn qua đối chiếu ở các frame gối 4, 9 và 15, dựa trên `khac_biet_p1.csv`. Mỗi bất đồng được nêu trong phòng `lab26`, hai chủ khúc kề nhau xem lại trên CVAT, rồi ghi kết quả vào `KIEM_CHEO.md`.

Các quy ước đã chốt trong `QUYET_DINH.md`:

1. Xe ở x≈27,5 m (frame 15–22) là **Van**, không phải Car. Một vật giữ một lớp và một kích thước suốt đoạn.
2. Bỏ mọi vật cách xe ghi hình trên 40 m hoặc nằm ngoài khung camera.
3. Cụm 5 Pedestrian quanh x≈16 m ở frame 15 là người thật. Khối ở x≈24,3 m, y≈9,3 m là cột thấp nên bỏ.
4. Bình làm thay khúc STT 2.
5. Phase 1 chốt ở commit `7229a7f` (`nop_bai/p1/nhom.json` có 378 cuboid, tự kiểm 0 lỗi). Đây là đầu vào chung cho Phase 2.

Ở Phase 2, nhóm chia dải số cho `gid` mới để khỏi chờ nhau và tránh trùng số: STT 1 dùng 1–99, STT 2 dùng 101–199, STT 3 dùng 201–299, STT 4 dùng 301–399. Vật đi qua frame gối nhận `gid` của người đứng trước (tin #120–#123).

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 57 (lần ghép đủ 4 tệp đầu tiên) | 31 (lúc chốt `7229a7f`) | "chỉ một người gán": 33/57 dòng ban đầu, chủ yếu ở frame 15 |
| Phase 2 (`khac_biet_p2.csv`) | 15 (lần ghép `--track` đủ 4 tệp ở `9becb0c`) | 15 (chưa sửa thêm) | "kích thước lệch quá 15%": cả 15 dòng; 0 lỗi `gid` |

Ở Phase 1, số dòng giảm dần qua các lần sửa: 57 → 50 → 48 → 44 → 43 → 37 → 31.

- **Đã xử lý:** thêm cụm xe Truck/Van/Car mà khúc của Bình thiếu, xóa 48 khối ma, thống nhất Van/Car, thêm hoặc bỏ người ở frame 9 và 15.
- **Còn lại 31 dòng:** chủ yếu là lệch kích thước và hướng Pedestrian ở frame 4 (17 dòng). Đây là chênh lệch ước lượng giữa người gán, nhóm chấp nhận để kịp mốc. Công cụ ghép lấy frame gối theo người đứng trước.

## 4. Ba ca khó nhất

1. **Frame 15–22, xe ở x≈27,5 → 20,7 m, y≈3,6 m (gid 102): Car hay Van.**
   - Hai ý kiến: bản STT 4 gán Car (cỡ 4,1 × 1,7 × 1,6 m), bản STT 3 gán Van.
   - Ngọc mở CVAT xem ảnh camera, xác nhận đây là xe thùng kín (tin #108).
   - Nhóm chốt Van, đổi cho cả đoạn frame 15–22 với một kích thước 4,7 × 1,85 × 1,98 m, và thêm khối ở frame 21 bị thiếu.
   - Lý do: guideline yêu cầu một vật không đổi lớp và không đổi kích thước. Nếu để lệch, sang Phase 2 sẽ không nối được thành một Track.
2. **Frame 15, cụm 5 Pedestrian ở x≈16 m, y −4,9 … −8,0 m (gid 203–207): người thật hay khối ma.**
   - Cụm này chỉ có trong bản STT 4, nên dễ nghi là khối ma từ pre-label.
   - Bằng chứng giữ lại:
     - Nam cũng gán đúng cụm này ở frame 4;
     - khung Front của CVAT thấy 5 dáng người đứng thành hàng;
     - cột điểm cao 1,9 m và chạm mặt đường.
   - Ngược lại, ba khối gần đó bị bỏ:
     - một cột mảnh cao hơn 2,2 m;
     - một tán cây, điểm chỉ nằm ở độ cao 1,85–2,1 m;
     - một vật dẹt 0,2 m cao 1,1 m.
   - Kết quả: đồng bộ 5 khối sang bản STT 3 (QUYET_DINH #3).
3. **Bàn giao `gid` ở frame 4, 9 và 15.**
   - Khó khăn: 12 trong 14 vật ở frame 9 đi qua từ frame 4, nên khúc STT 2 phải chờ số của STT 1, và STT 3 lại phải chờ STT 2.
   - Nhóm chốt cho khúc STT 2 cấp trước các số 101–115 cho 15 vật ở frame 4, và STT 1 dùng lại đúng các số đó. Sau đó STT 2 gửi bảng 14 `gid` ở frame 9 cho STT 3 (tin #123).
   - Ở frame 15, 13 vật của STT 4 khớp 1-1 với STT 3 theo vị trí, nên đổi `gid` tạm 301–313 sang số của STT 3.
   - Kết quả: ghép `--track` có 0 lỗi thiếu `gid`, khác `gid`, một `gid` cho hai khối hoặc một `gid` có nhiều lớp.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- **Hiệu chỉnh frame 0 và 12 phải có biên bản.** Ghi số vật, lớp và cỡ của từng người vào `QUYET_DINH.md` trước Phase 1. Thiếu bước này nên phần lớn bất đồng chỉ lộ ra khi ghép.
- **Chốt cỡ Pedestrian mặc định**, ví dụ 0,6 × 0,6 × 1,75 m, mũi theo hướng đi. Phần lớn số dòng còn lại ở frame 4 là do lệch cỡ và hướng người.
- **Có quy tắc kiểm được để loại khối ma**, nhất là khi dùng khối gợi ý từ mô hình:
  - tâm khối nằm ngoài khung camera (±40°);
  - cụm điểm không chạm đất;
  - cột mảnh hoặc dẹt không có dáng người.
- **Pre-label từ mô hình phải được rà kỹ trước khi lưu `goc/`.** Mô hình bỏ sót lớp nó không có (Van, Truck) và sinh nhiều Pedestrian thừa.
- **Phase 2 nên chia dải `gid`** cho từng khúc ngay từ đầu và bàn giao bảng `gid` ở frame gối bằng tọa độ, để các khúc không phải chờ nhau.
