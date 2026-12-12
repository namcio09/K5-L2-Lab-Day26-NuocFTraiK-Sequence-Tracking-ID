# Báo cáo cá nhân — Chu Tuấn Ngọc (2A202603234)

Báo cáo do điều phối soạn theo yêu cầu của Ngọc từ kết quả đã lưu. Các Track STT 3 được gộp có hỗ trợ kỹ thuật, sau đó Ngọc xác nhận đã rà trên CVAT.

## 1. Thông tin thành viên

- Họ tên: Chu Tuấn Ngọc
- MSSV: 2A202603234
- Email: chưa xác nhận trong danh sách nhóm
- STT: 3
- Khúc phụ trách: frame 9–15
- Vai trò: giữ sổ `SO_ID.csv` và phối hợp bàn giao `gid` ở frame gối

## 2. Phần việc phụ trách

Phụ trách cuboid và tracking của frame 9–15. Đối chiếu frame 9 với STT 2 và frame 15 với STT 4. Dùng bảng ID của Bình cho các vật đã có mặt ở frame 9 và bàn giao các ID tiếp tục xuất hiện ở frame 15.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh frame 0 và 12.** Hồ sơ nhóm chưa có biên bản hiệu chỉnh riêng. Các quyết định có bằng chứng được ghi tại bước kiểm chéo frame gối.
- **Phase 1 và kiểm chéo.** Xem lại ảnh camera trong CVAT và xác nhận xe ở frame 15, gần x = 27,5 m, là Van. Bỏ khối Pedestrian ở frame 15, cách xe ghi hình khoảng 50,5 m. Từ xác nhận của Bình, bản STT 3 đồng bộ thêm 5 khối người thật quanh x = 16 m và bỏ khối đã xác định là cột tại x ≈ 24,3 m, y ≈ 9,3 m. Các cập nhật được ghi tại `cac8e77` và `1cfcadb`.
- **Phase 2.** File STT 3 có 13 Track và 8 cuboid xuất hiện ở một frame. Bản gộp dùng cuboid Phase 1 và 14 ID Bình bàn giao ở frame 9. ID mới trong khúc STT 3 bắt đầu từ 201. Sau khi Ngọc rà Job #11, nhóm lưu bản STT 3 tại commit `cac9ce0`.
- **Bàn giao frame 15.** Bình đối chiếu 13 vật ở frame 15 và cập nhật khúc STT 4 theo ID của STT 3. Bản ghép nhóm không báo lỗi trùng ID cùng frame, thiếu ID hoặc một ID có nhiều lớp. Hai điểm có nhãn Car và Cyclist khác nhau qua frame được giữ ID riêng trong bản STT 3 hoặc STT 1 theo biên bản.

## 4. Bằng chứng

- [Phase 1 STT 3](../../nop_bai/p1/3.json) và [bản gốc](../../nop_bai/p1/goc/3.json)
- [Phase 2 STT 3](../../nop_bai/p2/3.json) và [bản gốc](../../nop_bai/p2/goc/3.json)
- [Sổ quyết định](../../QUYET_DINH.md), [biên bản kiểm chéo](../../KIEM_CHEO.md) và [sổ ID](../../SO_ID.csv)
- Tin #108 về Van, #116 về cụm người và cột thấp, #123 về bảng bàn giao ID tại frame 9

## 5. Đánh giá và bài học rút ra

Khi kiểm cuboid, nên xem cả ảnh camera và point cloud để tách người thật khỏi cột hoặc tán cây. Khi chuyển sang tracking, nên chốt lớp và tọa độ tại frame gối sớm để hai người có thể dùng cùng một ID. Các trường hợp đổi lớp và chênh kích thước cần được ghi rõ để nhóm biết chỗ cần xem lại.
