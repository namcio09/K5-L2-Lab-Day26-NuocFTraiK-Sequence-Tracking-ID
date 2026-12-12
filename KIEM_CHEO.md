# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Nam (STT 1, ghép thử frame 4) → Bình (STT 2 làm thay) | 4–9 | Truck x≈29–33 y≈0,4; Van x≈34–38 y≈3,5; Car x≈29 y≈6,3 (f9) | thiếu cụm xe (model pre-label không có lớp Van/Truck) | có: thêm 13 khối trên CVAT, xuất lại 2.json (goc giữ nguyên) |
| 1 | Ngọc (STT 3, ghép thử frame 9/15) → Bình (STT 4) | 15–24 | Truck x≈38,6–39,5 y≈0,3 (f15–16); Car x≈28,9–29,5 y≈6,5–6,8; Car x≈36,8 y≈6,2; Van x≈20,7 y≈3,2 (f22) | thiếu cụm xe | có: thêm 15 khối trên CVAT, xuất lại 4.json (goc giữ nguyên) |
| 1 | Ngọc (STT 3) → Bình (STT 4) | 15–22 | Van x≈27,5→20,7 y≈3,6 (Ngọc xác nhận trên CVAT, tin #108) | Bình gán Car, thiếu frame 21, kích thước không đều | có: Van 4,7×1,85×1,98 frame 15–22, thêm frame 21, xuất lại 4.json |
| 1 | Ngọc (STT 3) ↔ Bình (STT 4) | 15–24 | Pedestrian/Cyclist khối ma từ pre-label | ngoài khung camera (20), cụm điểm không chạm đất >0,7 m (27), giữa lòng đường f15 x27,4 y−1,5 (1) | có: xóa 48 khối trên CVAT, xuất lại 4.json (170 khối). Còn nghi f15: x6,4 y−1,7; x12,1 y5,4; x24,8 y−13,1 |
| 1 | Bình (STT 4) → Ngọc (STT 3) | 15 | Pedestrian x≈50,2 y≈−5,7 | ngoài 40 m | có: Ngọc đã xóa khối trên CVAT, xuất lại 3.json và giữ bản gốc |
| 1 | Ngọc (STT 3) ↔ Bình (STT 2) | 9 | Pedestrian x23,1 y8,6 | Bình thiếu (Nam, Ngọc có; cụm điểm chạm đất) | có: thêm, xuất lại 2.json |
| 1 | Ngọc (STT 3) ↔ Bình (STT 4) | 15–16 | Ped x6,4 y−1,7 (f15, f16); x12,1 y5,4; x24,8 y−13,1 | cột mảnh cao >2,2 m; điểm chỉ ở 1,85–2,1 m (tán cây); dẹt 0,2 m cao 1,1 m | có: xóa 4 khối, xuất lại 4.json |
| 1 | Ngọc (STT 3) → Bình (STT 4) | 15 | Ped x31,0 y−4,9; x31,1 y−4,2 | Bình thiếu (cột người cao 1,7 m) | có: thêm, xuất lại 4.json |
| 1 | Bình (STT 4) → Ngọc (STT 3) | 15 | 5 Ped x≈16 y−4,9..−8,0; Ped x24,3 y9,3 | Ngọc thiếu cụm người thật; khối x24,3 là cột thấp 0,2 m cao 1,07 m | có: đồng bộ 5 cuboid đã đối chiếu từ bản STT 4 và bỏ khối cột trong 3.json, giữ bản gốc |
| 2 | Ngọc xác nhận rà Job #11 | 0–4 và 9–15 | Track STT 1 và 3 | Bản gộp hỗ trợ theo tọa độ từ cuboid Phase 1 và gid bàn giao #123 | có: kiểm tra gid không trùng trong cùng frame, 2 chỗ Car/Cyclist khác lớp giữ ID riêng, chờ file STT 2/4 để kiểm chéo nhóm |
