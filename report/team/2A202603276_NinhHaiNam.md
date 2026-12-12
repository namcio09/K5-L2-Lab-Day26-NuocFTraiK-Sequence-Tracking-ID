# Báo cáo cá nhân — Ninh Hải Nam (2A202603276)

Báo cáo do điều phối soạn theo yêu cầu của Ngọc, dựa trên tệp bài làm, commit và biên bản nhóm. Phần gộp Track STT 1 có hỗ trợ kỹ thuật.

## 1. Thông tin thành viên

- Họ tên: Ninh Hải Nam
- MSSV: 2A202603276
- Email: chưa xác nhận trong danh sách nhóm
- STT: 1
- Khúc phụ trách: frame 0–4
- Vai trò: trưởng nhóm, phụ trách ghép, tự kiểm hai phase và điều phối nộp Phase 1

## 2. Phần việc phụ trách

Phụ trách dữ liệu cuboid và tracking của frame 0–4. Đối chiếu frame gối 4 với Bình, người làm thay khúc STT 2, để thống nhất nhãn và bàn giao ID trước khi ghép cả chuỗi.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh frame 0 và 12.** Hồ sơ nhóm chưa có biên bản hiệu chỉnh riêng. Việc thống nhất được ghi nhận qua kiểm chéo ở các frame gối.
- **Phase 1.** Bản STT 1 có cuboid ở đủ frame 0–4 và đã lưu bản gốc riêng. Ở frame 4, ghi nhận cụm Truck, Van và Car còn thiếu trong khúc STT 2. Bình kiểm tra lại, thêm các khối và xuất lại file. Bản nhóm chốt ở commit `7229a7f`.
- **Phase 2.** File STT 1 có 17 Track. Bản gộp có hỗ trợ kỹ thuật từ cuboid Phase 1 và được rà trong Job #11. Tại frame 4, dùng dải `gid` 101–115 đã bàn giao với Bình để nối sang STT 2. Bản của STT 1 lên main ở commit `cac9ce0`.
- **Kết quả kiểm chéo.** Bản ghép P2 của nhóm có 67 Track. Còn các dòng đối chiếu kích thước cuboid ở frame gối. Kết quả ghép không báo lỗi `gid`.

## 4. Bằng chứng

- [Phase 1 STT 1](../../nop_bai/p1/1.json) và [bản gốc](../../nop_bai/p1/goc/1.json)
- [Phase 2 STT 1](../../nop_bai/p2/1.json) và [bản gốc](../../nop_bai/p2/goc/1.json)
- [Biên bản kiểm chéo](../../KIEM_CHEO.md), [sổ ID](../../SO_ID.csv) và báo cáo bàn giao frame 4 trong phòng `lab26`, tin #121–123

## 5. Đánh giá và bài học rút ra

Frame 4 cho thấy cùng một vật vẫn có thể được gán kích thước và hướng khác nhau. Khi làm lại, nhóm nên chốt một số cuboid mẫu và lưu biên bản hiệu chỉnh trước khi chia khúc. Bảng `gid` kèm tọa độ giúp kiểm tra vật đi qua frame gối và tránh cấp hai số cho cùng một vật.
