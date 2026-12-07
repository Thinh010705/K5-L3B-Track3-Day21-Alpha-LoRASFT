# LAB 21 · Nhóm

Tên nhóm: Alpha · Lớp: L3B · Repo: K5-L3B-Track3-Day21-Alpha-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Nguyễn Năng Thịnh (trưởng nhóm) | 2A202604028 | Phụ trách môi trường train, mask audit và huấn luyện LoRA | có |
| 2 | Cao Minh Quang | 2A202603906 | Phụ trách kiểm tra dữ liệu, đánh giá, export GGUF và tổng hợp báo cáo | có |


# Cá nhân

## NguyenNangThinh-2A202604028

- Checkpoint đã làm: CP1, CP2.
- Đã làm gì: Chuẩn bị repo và môi trường Colab T4, chạy mask audit và đưa kết quả CP1 lên nhánh `cp1-mask-audit`. Chạy smoke test và huấn luyện LoRA trên contract tool, lưu adapter cùng metadata train lên Drive để bàn giao cho bước đánh giá.
- Phối hợp: Bàn giao notebook và adapter cho Quang tiếp tục CP3–CP4, rà soát báo cáo và bài nộp chung.
- Đóng góp: 50%.

## CaoMinhQuang-2A202603906

- Checkpoint đã làm: CP1, CP2, CP3, CP4.
- Đã làm gì: Hoàn thiện nhận xét mask audit, kiểm tra phễu dữ liệu và việc tách task train/dev với sự hỗ trợ của ChatGPT/Codex. Chạy CP3 trên Colab với 20 task dev mỗi contract và k=3, đối chiếu kết quả base/adapted cùng regression SQL, tổng hợp REPORT.
- CP4: Tiếp nhận phần export theo bàn giao của Thịnh, tạo ba GGUF f16, Q8_0 và Q4_K_M, xử lý môi trường llama.cpp CUDA và chấm lại cùng 20 task tool với k=3. Lưu GGUF lên Drive, tải kết quả, cập nhật báo cáo và đối chiếu chỉ số với từng lượt chấm.
- Đóng góp: 50%.
