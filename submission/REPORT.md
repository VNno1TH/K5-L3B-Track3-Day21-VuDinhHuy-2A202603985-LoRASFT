# LAB 21 · Báo cáo (1 trang)

Nhóm: Vũ Đình Huy (cá nhân, 2A202603985) · Máy: Colab T4 (15 GB) · Adapter: live do tôi tự train trên Colab
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-VuDinhHuy-2A202603985-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: Google Drive, thư mục `Lab21_artifacts` (adapter `n21-lora/` + `n21-f16.gguf`, `n21-Q8_0.gguf`, `n21-Q4_K_M.gguf`): https://drive.google.com/drive/folders/1TkUmpAm9EGioW8BgeKk-k4cUI8s6aZZ6 · Công cụ AI đã dùng: Claude Code (tổng hợp số liệu từ output notebook và soạn báo cáo)

## 1 · Mask audit
Ở mode `decision`, chỉ quyết định cuối của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37/1194 token (3.1%). System prompt, câu của user, các lượt assistant trước, khối `<think></think>` rỗng và mọi `<tool_response>` đều bị gán `-100`. Tool result bị loại vì đó là lời của môi trường (SQLite), không phải của model: train lên nó là dạy model tự bịa observation. Prompt lúc inference là prefix của text lúc train (`True`), còn render cả trajectory thì chỉ 1/4 lượt có prefix đúng, nên mỗi quyết định được tách thành một dòng.

## 2 · Train
Config: LoRA r=16, α=32, target all-linear, lr 2e-4, 1 epoch (130 step, batch hiệu dụng 8), max length 1536 · rows: 1040 (tách theo `task_id`, dev không vào train) · 10,092,544 tham số train được · thời gian: 11.4 phút trên T4.
Train loss trung bình 0.058 và các step cuối chỉ còn 0.001–0.017, tức là model gần như thuộc lòng phần ~3% token được supervise. Đó chỉ là loss trên vài chục token quyết định của dữ liệu train; nó không cho biết model có đi đúng chuỗi tool, chọn đúng xe hay để lại đúng state DB trên task dev hay không, nên tôi không dùng loss để chọn hay đánh giá adapter.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 dev task mỗi contract × 3 lượt (180 episode/run), temperature 0.7, tất cả nhãn `live`.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ; zero chỉ đạt pass^k 0.08) | 0.25 | 14121 |
| adapted | zero | 0.97 (0.9667) | 3425 |
| regression: contract còn lại (SQL, cùng prompt few) | base → adapted | 0.13 → 0.30 | 2216 → 1395 |

Kết luận: trên contract A (tool-call), adapter chạy prompt zero thắng rõ prompt tốt nhất của base: pass^k 0.25 → 0.97, pass^1 0.28 → 0.98. Nó cũng rẻ hơn khoảng 4 lần về token mỗi task giải được (14121 → 3425), vì prompt ngắn hơn (1055 so với 1916 token/call) và ít lượt hỏng phải trả tiền. Cái giá là phải train 11 phút, giữ một adapter 10M tham số, và mô hình bị chuyên biệt hoá cho đúng phân phối task LogiX. Regression trên contract B không âm mà còn tăng (+0.17 pass^k; tỉ lệ đúng format ```` ```sql ```` từ 0.69 lên 0.98). Giải thích hợp lý nhất là adapter học được thói quen trả một khối có cấu trúc rồi dừng bằng `<|im_end|>`, thay vì nói lan man. Tôi chưa kiểm chứng giả thuyết này, và mức tuyệt đối 0.30 vẫn thấp.

## 4 · Export
Chạy lại 30 dev task đầu (k = 3), cùng task IDs với run HF, llama-server `--jinja`, có gửi `enable_thinking=false`.

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 (pass^1 0.98) |
| n21-f16.gguf | 1198.2 | 0.97 (pass^1 0.99) |
| n21-Q8_0.gguf | 639.4 | 0.97 (pass^1 0.99) |
| n21-Q4_K_M.gguf | 396.7 | 0.87 (pass^1 0.92) |

f16 và Q8_0 không mất điểm so với bản HF (Q8_0 nhỏ hơn khoảng 1.9 lần mà vẫn giữ nguyên pass^k). Q4_K_M mất 0.10 pass^k, tức 3/30 task không còn PASS cả 3 lượt. Chat template có nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự), nên vẫn cần chạy lại dev như đã làm để xác nhận file export cư xử giống model HF. Tôi chưa thử `--no-template-kwargs`.

## 5 · Điều tôi chưa chắc
- Chỉ có 60 dev task × k=3, 1 seed train, 1 lần đo ở temperature 0.7, nên một task chiếm khoảng 0.017 pass^k. Kết quả export chỉ dùng 30 task, nên mức giảm 0.10 của Q4_K_M (3 task) có thể một phần là nhiễu sampling.
- Dev tách theo `task_id` nhưng sinh cùng generator với train (cùng template câu, cùng 6 tool), nên 0.97 đo khả năng trong phân phối, không phải tổng quát hoá ra yêu cầu thật. Loss gần 0 gợi ý model đã học thuộc format.
- Base chỉ được thử zero và few (4 ví dụ), chưa thử `--many`. Baseline mạnh hơn có thể thu hẹp khoảng cách.
- Mức tăng SQL (regression dương) chưa được giải thích bằng thí nghiệm, mới chỉ là giả thuyết về format.
- Mọi số trong báo cáo lấy từ `results/` tải về từ runtime Colab (từng run có `task_ids`, `trials`, nhãn `live`). `results/mask_audit.json` là bản mode `decision` chạy ở CP1 (bản trên Colab đã bị lần chạy `--mode everything` ghi đè).
