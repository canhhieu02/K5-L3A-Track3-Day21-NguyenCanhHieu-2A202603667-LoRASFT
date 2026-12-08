# LAB 21 · Báo cáo (1 trang)

Nhóm: NguyenCanhHieu-2A202603667 (cá nhân) · Máy: train trên laptop GTX 1650 4GB; bước 3 trên Colab T4, bước 4 trên Colab CPU · Adapter: live do tôi tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenCanhHieu-2A202603667-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: adapter `n21-lora.zip` https://drive.google.com/file/d/1CyM5r6STiiDrG_4QDWHQZfvDvmNoWWlQ/view?usp=sharing · GGUF: chưa upload (tạo lại được bằng `python steps/4_export.py --adapter adapters/n21-lora`) · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5): cài môi trường, sửa lỗi OOM, chạy lệnh, nháp nhận xét và báo cáo

## 1 · Mask audit
Ở mode `decision` chỉ 37/1194 token (3.1%) mang loss: khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối. System prompt, câu user, các lượt gọi tool trước và mọi tool result đều bị gán -100, vì tool result là dữ liệu thế giới trả về; train lên nó là dạy model tự bịa observation. Mode `everything` tính loss trên 1194/1194 token, kể cả tool result.

## 2 · Train
Config: r=16, α=32, target all-linear, dropout 0.05, lr 2e-4, 1 epoch, batch 1 × grad-accum 8 (effective 8) · rows: 1040 (34,400 / 1,118,648 token mang loss = 3.08%) · thời gian: 213.9 phút (130 step, GTX 1650).
Để vừa 4GB VRAM, tôi bật chế độ `N21_LOW_VRAM=1` (thêm vào `labkit/train.py`): trọng số base đóng băng nạp ở fp16, và chỉ tính logits từ vị trí đầu tiên có nhãn trở đi (cùng giá trị loss, ít bộ nhớ hơn). Loss giảm từ 0.645 (epoch 0.04) xuống 0.004 (cuối), train_loss trung bình 0.0566; loss chỉ cho thấy model chép lại tốt 3% token được giám sát, không cho biết state database cuối có đúng trên task dev chưa thấy, nên tôi không dùng nó để kết luận.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 dev task mỗi contract, temperature 0.7, cùng task IDs cho mọi run.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 (0.2667) | 13283 |
| adapted | zero | 1.00 (1.0) | 3396 |
| regression: contract còn lại | base → adapted | 0.17 → 0.28 (0.1667 → 0.2833) | |

Base zero-shot chỉ đạt pass^k 0.07 (0.0667); few-shot tăng lên 0.27 nhưng prompt dài gấp đôi (1920 so với 947 token/call).
Kết luận: trên contract A (tool-call), adapter zero-shot thắng prompt mạnh nhất của base rõ rệt (pass^k 1.00 so với 0.27) và rẻ hơn khoảng 3.9 lần token cho mỗi lượt giải được. Regression trên contract B (SQL, không train) không xấu đi mà còn tăng +0.1166 pass^k, chủ yếu do format SQL đúng hơn (0.68 → 0.93). Đổi lại: mất 3.5 giờ train và một adapter phải quản lý; và kết quả 1.00 có thể phản ánh việc task dev cùng phân phối/mẫu câu với task train (xem §5).

## 4 · Export
30 dev task đầu của contract A, k = 3, llama-server `--jinja` (chạy CPU trên Colab), cùng task IDs với dòng "trước export".

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 0.97 (0.9667) |
| n21-Q8_0.gguf | 639.4 | 0.97 (0.9667) |
| n21-Q4_K_M.gguf | 396.7 | 0.83 (0.8333) |

Export có làm mất điểm: f16 và Q8_0 trượt cùng một task (A-0044, 2/3 lượt đúng) nên mất 1/30 task; Q4_K_M trượt 5 task (A-0044, A-0065, A-0078, A-0084, A-0188, mỗi task 2/3), tức nén 4-bit làm model kém ổn định hơn dù format vẫn 1.00. Chat template có nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự); vì f16 (chưa nén) cũng mất A-0044, phần chênh đó có thể do template/backend llama.cpp khác HF chứ không chỉ do quantize. Nếu deploy, tôi chọn Q8_0: nhỏ hơn f16 gần một nửa mà giữ nguyên điểm.

## 5 · Điều chúng tôi chưa chắc
- Một seed, k = 3, 60 task dev mỗi contract: khoảng tin cậy rộng; pass^k 1.00 trên 60 task không có nghĩa là 100% trên phân phối thật.
- Dev tách theo `task_id` (không task dev nào trong train), nhưng task được sinh từ cùng bộ mẫu với train, nên adapter có thể đang thắng nhờ học thuộc mẫu chứ chưa chắc tổng quát sang câu hỏi khác kiểu.
- Train trên GTX 1650 với base fp16 (chế độ low-VRAM) thay vì fp32 như mặc định trên T4; có thể lệch nhỏ về số học so với cấu hình gốc.
- Bước 3 chạy trên Colab T4 với `--batch 4` (mặc định 16 bị OOM ở prompt few-shot); batch chỉ đổi cách gom lượt sinh, không đổi task, prompt hay k.
- Bước 4 chỉ chạy 30 task (`--limit 30`), trên runtime CPU của Colab (không có GPU lúc đó); một task trượt 1/3 lượt cũng đổi pass^k 1/30, nên chênh lệch f16 vs Q8_0 vs Q4_K_M cần nhiều task/seed hơn mới chắc.
- Lần chạy bước 3 trên laptop (fp32, `--limit 20 --batch 2`) bị OOM sau ~3 giờ và không cho kết quả; không dùng số nào từ lần đó.
