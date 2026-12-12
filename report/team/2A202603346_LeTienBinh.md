# Báo cáo cá nhân — LeTienBinh-2A202603346

## 1. Thông tin thành viên

- Họ tên: Lê Tiến Bình
- MSSV: 2A202603346
- Email: không công khai trong repo (liên hệ qua nhóm)
- STT trong nhóm (khớp `<số>.json`): 4, đồng thời làm thay khúc STT 2 (`2.json`)
- Khúc phụ trách (frame): 15–24 (STT 4) và 4–9 (STT 2, làm thay Huyền)
- Vai trò trong nhóm: giữ `KIEM_CHEO.md`, rà hướng và kích thước ở frame gối 15, tổng hợp báo cáo nhóm

## 2. Phần việc phụ trách

- Gán cuboid Phase 1 và Track/`gid` Phase 2 cho khúc 15–24.
- Máy Huyền bị hỏng, nên Bình làm thay khúc 4–9 sau khi xin phép mentor. Việc này đã công bố trong phòng `lab26` (tin #104) và ghi ở QUYET_DINH #4.
- Ghi biên bản kiểm chéo (`KIEM_CHEO.md`), đối chiếu frame gối 4, 9 và 15 với Nam và Ngọc, và soạn `group_report.md`.

**Cách làm (công khai):** Bình được mentor cho phép dùng mô hình PointPillars của chính mình (bài Day 14, `epoch_160.pth`) để tạo **khối gợi ý ban đầu** cho các khúc mình phụ trách. Các bước dọn và nối Track sau đó được làm bằng script có quy tắc kiểm được, liệt kê dưới đây. Mọi lần chỉnh trên CVAT đều thông báo trong phòng `lab26` và ghi vào `KIEM_CHEO.md`. Không dùng nhãn gốc KITTI.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Bình không gán độc lập hai frame này. Bình nhận khúc muộn và ưu tiên hai khúc được giao, nên chuẩn của nhóm được thống nhất qua đối chiếu ở frame gối (xem báo cáo nhóm, mục 2).
- **Phase 1 (cuboid):**
  - Khúc 15–24:
    - Mô hình tạo 202 khối gợi ý, chỉ lấy vật trong 40 m, trước camera, có từ 10 điểm trở lên.
    - Hạ đáy 40 khối lơ lửng xuống mặt đất ngay quanh khối, và gắn `uncertain = có` cho 5 khối nghi tán cây hoặc biển báo.
    - Lưu `goc/4.json`. **Lưu ý:** bản gốc này gần như nguyên pre-label vì được lưu trước khi Bình kịp rà kỹ. Đây là sai sót quy trình của Bình.
  - Khúc 4–9:
    - Mô hình tạo 81 khối gợi ý (đã hạ đáy, gắn cờ 8 khối nghi).
    - Bình rà trên CVAT, xóa khối sai và bổ sung vật sót, rồi lưu `goc/2.json` với 70 khối.
- **Kiểm chéo & sửa lỗi** (mọi thay đổi chỉ sửa bản làm việc, `goc/` giữ nguyên):
  - Thêm cụm xe Truck/Van/Car mà mô hình bỏ sót vì không có lớp Van và Truck: 13 khối ở khúc 4–9 và 15 khối ở khúc 15–24. Vị trí lấy theo bản STT 3 làm gợi ý.
  - Thống nhất xe ở x≈27,5 m là Van suốt frame 15–22, cỡ 4,7 × 1,85 × 1,98 m, thêm khối ở frame 21.
  - Xóa 48 khối ma theo 3 quy tắc:
    - tâm khối ngoài khung camera ±40,5° (20 khối);
    - Pedestrian mà cụm điểm cách đất hơn 0,7 m (27 khối);
    - cột biển giữa lòng đường ở frame 15 (1 khối).
  - Ở frame 9 và 15, đo cột điểm LiDAR (chiều cao, độ rộng, có chạm đất không) để quyết định:
    - xóa cột đèn (frame 15 và 16), tán cây và xe đạp dựng;
    - thêm 3 người mà Nam và Ngọc có;
    - xác nhận cụm 5 người ở x≈16 m là người thật.
  - Số dòng trong `khac_biet_p1.csv` giảm từ 57 xuống 31 lúc chốt Phase 1.
- **Phase 2 (tracking & `gid`):**
  - Tạo task P2 từ bản chốt `7229a7f`.
  - Nối khối thành Track bằng script:
    - cùng lớp, vị trí dự đoán gần nhất giữa các frame;
    - ngưỡng khoảng cách 1 m cho Pedestrian, 2 m cho xe;
    - cho phép khuyết tối đa 3 frame với người và 6 frame với xe đỗ.
  - Mỗi Track giữ một kích thước cố định (trung vị), đặt Outside ở frame ngay sau lần cuối vật xuất hiện. Vật chỉ có ở 1 frame giữ dạng Shape, vẫn có `gid`.
  - Kết quả: 42 Track và 29 khối 1-frame.
  - Đề xuất chia dải `gid` theo khúc. Bàn giao `gid` 101–115 ở frame 4 và bảng 14 `gid` ở frame 9 (tin #121–#123).
  - Đổi 13 `gid` ở frame 15 sang số của Ngọc (khớp 1-1 theo vị trí), thêm 41 dòng vào `SO_ID.csv`.
  - Ghép `--track` cả nhóm: 67 Track, 0 lỗi `gid`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json` (làm thay STT 2: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`)
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json` (và `2.json` của khúc STT 2)
- Ghi nhận khác (nếu có): `QUYET_DINH.md` (#1–#4), `SO_ID.csv` (gid 101–124 và 314–347), `KIEM_CHEO.md`. Các commit `89dd503`, `19d6b5d`, `676772a`, `c92f0c8`, `2004473`, `1aad955`, `9becb0c`. Tin nhắn phòng `lab26` #102–#126.

## 5. Tự đánh giá và bài học rút ra

- **Mặt được:**
  - Mọi quyết định xóa, thêm hay đổi lớp đều dựa trên bằng chứng kiểm được: cột điểm LiDAR, đối chiếu với khúc kề bên, ảnh camera.
  - Số bất đồng ở Phase 1 giảm từ 57 xuống 31.
  - Phase 2 không có lỗi `gid` khi ghép cả nhóm.
- **Mặt chưa được:**
  - Bản gốc `goc/4.json` (Phase 1) được lưu khi pre-label chưa rà xong, nên điểm cá nhân của khúc này phản ánh chất lượng mô hình nhiều hơn chất lượng gán tay.
  - Không tham gia hiệu chỉnh frame 0 và 12.
  - Kích thước Pedestrian chưa thống nhất với Nam ở frame 4.
- **Bài học:**
  - Pre-label giúp nhanh nhưng phải rà xong mới được "khóa" bản gốc.
  - Mô hình bỏ sót lớp nó không biết (Van, Truck) và sinh nhiều người đi bộ giả từ cột, cây.
  - Ở Phase 2, chia dải `gid` theo khúc và bàn giao bằng tọa độ giúp các khúc không phải chờ nhau.
