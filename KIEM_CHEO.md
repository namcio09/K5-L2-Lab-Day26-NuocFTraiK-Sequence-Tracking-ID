# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Nam (STT 1, ghép thử frame 4) → Bình (STT 2 làm thay) | 4–9 | Truck x≈29–33 y≈0,4; Van x≈34–38 y≈3,5; Car x≈29 y≈6,3 (f9) | thiếu cụm xe (model pre-label không có lớp Van/Truck) | có: thêm 13 khối trên CVAT, xuất lại 2.json (goc giữ nguyên) |
| 1 | Ngọc (STT 3, ghép thử frame 9/15) → Bình (STT 4) | 15–24 | Truck x≈38,6–39,5 y≈0,3 (f15–16); Car x≈28,9–29,5 y≈6,5–6,8; Car x≈36,8 y≈6,2; Van x≈20,7 y≈3,2 (f22) | thiếu cụm xe | có: thêm 15 khối trên CVAT, xuất lại 4.json (goc giữ nguyên) |
| 1 | Ngọc (STT 3) → Bình (STT 4) | 15–22 | Van x≈27,5→20,7 y≈3,6 (Ngọc xác nhận trên CVAT, tin #108) | Bình gán Car, thiếu frame 21, kích thước không đều | có: Van 4,7×1,85×1,98 frame 15–22, thêm frame 21, xuất lại 4.json |
| 1 | Ngọc (STT 3) ↔ Bình (STT 4) | 15–24 | Pedestrian/Cyclist khối ma từ pre-label | ngoài khung camera (20), cụm điểm không chạm đất >0,7 m (27), giữa lòng đường f15 x27,4 y−1,5 (1) | có: xóa 48 khối trên CVAT, xuất lại 4.json (170 khối). Còn nghi f15: x6,4 y−1,7; x12,1 y5,4; x24,8 y−13,1 |
| 1 | Bình (STT 4) → Ngọc (STT 3) | 15 | Pedestrian x≈50,2 y≈−5,7 | ngoài 40 m | có: Ngọc đã xóa khối trên CVAT, xuất lại 3.json và giữ bản gốc |
