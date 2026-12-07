# LAB 21 · Báo cáo (1 trang)

Nhóm: Phan Gia Bảo (bài cá nhân, nhóm 1 người) · Máy: Colab T4 (15 GB) · Adapter: live do tôi train (`adapters/n21-lora`)
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-PhanGiaBao-2A202603562-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1SvKiEuf5bzLAdDxeFSxtYRT-ZKjvdpc8?usp=sharing · Công cụ AI đã dùng: Claude (đọc đề, sửa notebook Colab để chạy không lỗi, gợi ý cách viết báo cáo); mọi số liệu lấy nguyên từ `results/`

## 1 · Mask audit
Chỉ khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối được tính loss: 37 / 1194 token (3.1%) ở dòng mẫu A-0002. System prompt, câu người dùng, các lượt gọi tool trước và mọi `<tool_response>` chỉ là context. Tool result bị loại vì đó là lời của môi trường; train lên nó là dạy model tự bịa observation thay vì gọi tool. Prompt lúc inference là prefix của text train (script assert True), nên train và đo dùng cùng một cách render.

## 2 · Train
Config: LoRA r = 16, α = 32, target all-linear (attention + MLP), lr 2e-4, 1 epoch, effective batch 8 · rows: 1040 (pool 1058 → 782 PASS theo verdict → 727 sau khử trùng → 1040 row tool-call, mỗi quyết định một row; split theo `task_id`, dev không vào train) · 10,092,544 tham số train · thời gian: ≈ 12 phút trên T4 (11.8 phút ở lần train đầu cùng config).
Ở lần train có log, loss giảm rất nhanh (xuống khoảng 0.002–0.005 từ giữa epoch, train_loss trung bình 0.058), nhưng loss chỉ đo khả năng chép lại đúng token của 3% phần được supervise trên dữ liệu train. Nó không cho biết model có gọi tool đúng thứ tự, đúng luật và làm database đổi đúng trên task chưa thấy hay không, nên tôi không chọn adapter theo loss; bước 3 mới trả lời câu đó.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

30 dev task đầu của mỗi contract (`--limit 30`), cùng task IDs và cùng k cho mọi run, temperature 0.7, tất cả là run `live`.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.33 | 10716 |
| adapted | zero | 0.90 | 3005 |
| regression: contract còn lại | base → adapted | 0.10 → 0.17 | |

Base zero-shot chỉ đạt pass^k 0.13 (pass^1 0.20); few-shot nâng lên 0.33 nên đó là baseline cần thắng. Regression đo trên contract B (text-to-SQL, cùng prompt few-shot, chỉ khác adapter).

Kết luận: Trên contract A (tool-call), adapter thắng rõ prompt tốt nhất của chính model gốc: pass^k 0.33 → 0.90, và rẻ hơn khoảng 3.6 lần tính theo token / task giải được (10716 → 3005), vì adapted chạy prompt zero (1026 token/call) còn base few-shot cần 1920 token/call mà vẫn hỏng nhiều. Lỗi chính của base là bỏ qua bước (không gửi tin nhắn, không mở ticket, không đổi xe) hoặc trả lời mà không gọi `get_shipment` trước; adapted chỉ còn lỗi "số xe bị đổi trạng thái = 0" (4 lượt). Đổi lại, adapter không làm hỏng contract B trong phép đo này: SQL pass^k 0.10 → 0.17, tỉ lệ đúng format tăng 0.69 → 0.96; nhưng với 30 task, chênh lệch này chỉ là khoảng 2 task nên tôi coi là "không thấy regression" chứ không phải "adapter giỏi SQL hơn".

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.90 |
| n21-f16.gguf | 1198.2 | 0.93 |
| n21-Q8_0.gguf | 639.4 | 0.90 |
| n21-Q4_K_M.gguf | 396.7 | 0.77 |

Chat template có nằm trong GGUF (`template_in_gguf: true`) và llama-server chạy với `--jinja`, cùng 30 task IDs như trước export. f16 và Q8_0 không mất điểm (0.93 / 0.90 so với 0.90; chênh 1 task là nhiễu lấy mẫu vì temperature 0.7 và llama.cpp lấy mẫu khác HF). Q4_K_M mất điểm thật: 0.90 → 0.77, xuất hiện lỗi mới "sai loại xe: truck, cần van" (6 lượt), nên nếu deploy tôi chọn Q8_0.

## 5 · Điều chúng tôi chưa chắc
- Phép đo nhỏ: 30 / 60 dev task mỗi contract, k = 3, một seed train, temperature 0.7. Lần chạy đầu với batch mặc định 16 bị CUDA out of memory ở bước 3, nên lần chạy chính dùng `--batch 8` (lùi về 4 nếu hết bộ nhớ) và `--limit 30` cho cả bước 3 và 4. Batch chỉ đổi số lượt chạy song song, không đổi cách chấm.
- Chênh lệch nhỏ (regression SQL +0.07, f16 0.93 vs HF 0.90) nằm trong mức 1–2 task, không đủ để kết luận; chênh lệch lớn (0.33 → 0.90, Q4_K_M 0.77) thì vượt xa mức đó.
- Base chỉ được thử zero và few (4 ví dụ), chưa thử many-shot (`--many`); một prompt dài hơn có thể giúp base thêm.
- Bước 4 phục vụ GGUF bằng llama-server trên Colab, có thể đã chạy trên CPU (mỗi file mất khoảng 30–40 phút); việc này chỉ ảnh hưởng thời gian, không ảnh hưởng điểm.
- Ngoài bài chính, tôi chạy thêm ô "Đường tự do" với dữ liệu mẫu `examples/free/orders.jsonl` (trích đơn hàng thành JSON, scorer `json`, overlap 0/0/0) như một thí nghiệm phụ, không phải bài nộp chính; kết quả để trong `results_free/`: base few 0.87 → adapted 0.93, nhưng regression SQL 0.17 → 0.00 vì adapter đó làm model bỏ khối ```` ```sql ````.
