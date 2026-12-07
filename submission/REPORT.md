# LAB 21 · Báo cáo (1 trang)

Nhóm Alpha: Nguyễn Năng Thịnh, Cao Minh Quang · Máy train: Colab Tesla T4; đánh giá: Colab, backend HF · Adapter: live, do nhóm train.
Đường: LogiX mặc định · Model: `Qwen/Qwen3-0.6B`.
Repo: `K5-L3B-Track3-Day21-Alpha-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`.
Adapter và metadata train được lưu trong [thư mục Drive của nhóm](https://drive.google.com/drive/folders/1Xhll1xiGkv9uqph-IdcJqFpknXiJePxF). Link GGUF chờ CP4. Công cụ AI đã dùng: ChatGPT/Codex hỗ trợ đọc mã, kiểm tra kết quả và soạn nhận xét, báo cáo.

## 1 · Mask audit
Ở dòng mẫu A-0002, quyết định 3/4, mask `decision` tính loss trên 37/1194 token, gồm lời gọi `assign_vehicle` và token kết thúc `<|im_end|>`.
Prompt, các lượt trước và kết quả tool là context, trong đó kết quả tool bị loại khỏi loss để tránh huấn luyện model tự sinh observation.
Kiểm tra prefix của dòng quyết định trả về `true`, còn khi render cả trajectory chỉ 1/4 lượt có prefix đúng, nên mỗi quyết định được tạo thành một dòng train riêng.

## 2 · Train
Chỉ train contract tool với LoRA `r=16`, `α=32`, `dropout=0.05`, `all-linear`, learning rate `2e-4`, 1 epoch, effective batch 8, max length 1536, seed 21.
Pool gồm 1058 trajectory, còn 782 sau lọc PASS và 727 sau khử trùng trên cả hai contract; riêng tool tạo 1040 dòng từ 360 task train, không có task dev trong train.
Theo `train_meta.json`, lần train chạy 130 step trên Tesla T4, mất 680.8 giây (khoảng 11.35 phút), có 10,092,544 tham số được train và 3.08% token mang loss.
Loss ghi nhận ở step 5 là 0.6453 và step 130 là 0.0041, cho thấy model khớp dữ liệu train tốt hơn; chất lượng trên task held-out được đánh giá ở CP3.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

Đánh giá 20 task dev đầu tiên cho mỗi contract, mỗi task 3 lượt, temperature 0.7, batch 2; mỗi run có 60 lượt và nhãn `live`.
Base được thử `zero` và `few` (4 ví dụ train), chọn prompt có pass^3 cao nhất; các run trong cùng contract có cùng task IDs và cùng k.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10588 |
| adapted | zero | 1.00 | 3052 |
| regression SQL, base → adapted | few → few | 0.15 → 0.25 | 1440 → 1336 |

Trên slice tool đã đo, adapter vượt base few-shot về pass^3 từ 0.35 lên 1.00, tương ứng 7/20 lên 20/20 task thành công cả ba lượt; base zero-shot đạt 0.15.
Token trên mỗi lượt PASS giảm từ 10588 xuống 3052, có tính cả token tiêu tốn ở lượt thất bại.
SQL dùng cùng prompt few-shot cho hai bên và có pass^3 tăng từ 0.15 lên 0.25, nên slice này chưa ghi nhận suy giảm ở contract không được train; chi phí train và chất lượng sau export cần được cân nhắc riêng.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF), tool, 20 task, k=3 | — | 1.00 |
| GGUF, chờ CP4 | Chưa đo | Chưa đo |

CP4 đang chờ Nguyễn Năng Thịnh chạy trên cùng adapter với `--limit 20 --k 3` và bộ kết quả HF ở `results/`.
Chưa có `results/export.json` để kết luận về chênh lệch điểm sau export, kích thước GGUF hoặc chat template được lưu trong file.

## 5 · Điều chúng tôi chưa chắc
Mỗi contract mới được chấm trên 20/60 task dev, với 3 lượt mỗi task và một lần train seed 21; slice lấy theo thứ tự task nên chưa đủ đại diện cho toàn bộ dev hoặc bài toán vận hành thực tế.
Prompt tốt nhất được chọn trong hai mode zero/few ngay trên dev; nhóm chưa thử many-shot hoặc đánh giá trên một tập test độc lập.
Kết quả SQL còn thấp dù tăng sau train, và các tỉ lệ trên slice nhỏ cần được kiểm tra thêm trước khi khái quát.
CP4 cùng link GGUF đang chờ hoàn tất, phần đóng góp cá nhân trong `TEAM.md` cần hai thành viên xác nhận trước khi nộp.
