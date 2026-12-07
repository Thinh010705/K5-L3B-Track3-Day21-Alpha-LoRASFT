# LAB 21 · Nhóm

Tên nhóm: Alpha · Lớp: L3B · Repo: K5-L3B-Track3-Day21-Alpha-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Nguyễn Năng Thịnh (trưởng nhóm) | 2A202604028 | Phụ trách môi trường GPU, chạy mask audit, huấn luyện LoRA và export GGUF | có |
| 2 | Cao Minh Quang | 2A202603906 | Phụ trách kiểm tra dữ liệu, nhận xét mask, đánh giá base/adapted và tổng hợp báo cáo | có |


# Cá nhân

## NguyenNangThinh-2A202604028

- Checkpoint phụ trách theo kế hoạch: CP1 chạy mask audit; CP2 huấn luyện; CP3 đối chiếu kết quả; CP4 export và chấm lại GGUF.
- Đã làm gì: Chuẩn bị repo và môi trường Colab T4, chạy mask audit và đưa kết quả CP1 lên nhánh `cp1-mask-audit`. Chạy smoke test và huấn luyện LoRA trên contract tool, lưu adapter cùng metadata train lên Drive để bàn giao cho bước đánh giá. Trực tiếp chạy CP4, export ba bản GGUF f16, Q8_0 và Q4_K_M, chấm lại trên cùng 20 task tool với k=3 và bàn giao kết quả cùng link GGUF.
- Phối hợp theo kế hoạch: Kiểm tra task IDs, k, regression SQL và số liệu so sánh sau khi Quang chạy CP3; rà soát nhận xét, báo cáo và bài nộp chung.
- Đóng góp: 50%.

## CaoMinhQuang-2A202603906

- Checkpoint phụ trách theo kế hoạch: CP1 nhận xét mask; CP2 kiểm tra dữ liệu và metadata train; CP3 chạy đánh giá; CP4 kiểm tra kết quả và hoàn thiện báo cáo.
- Đã làm gì: Hoàn thiện nhận xét mask audit, kiểm tra phễu dữ liệu và việc tách task train/dev với sự hỗ trợ của ChatGPT/Codex. Chạy CP3 trên Colab với 20 task dev mỗi contract và k=3, đối chiếu kết quả base/adapted cùng regression SQL, tổng hợp REPORT.
- CP4: Nhận kết quả export do Thịnh chạy, kiểm tra `results/export.json`, cùng task IDs, chat template và các chỉ số trước/sau export. Hoàn thiện REPORT §4–§5, điền link adapter/GGUF, công cụ AI đã dùng và TEAM; chạy `verify.py` và đối chiếu số liệu báo cáo với JSON.
- Đóng góp: 50%.
