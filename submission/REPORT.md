# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Quang Vũ (2A202603407, cá nhân) · Máy: Google Colab T4 GPU (15 GB VRAM, fp16) · Adapter: live do cá nhân tự train
Đường: tự do (dữ liệu & benchmark từ `allenai/ai2_arc` — `ARC-Easy`) · Model: `Qwen/Qwen2.5-0.5B-Instruct`
Repo: `K5-L3A-Track3-Day21-NguyenQuangVu-2A202603407-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/189Xd6A6WVZ4NvPvE86TUDKFSk_S9J4Td?usp=sharing · Công cụ AI đã dùng: Antigravity (hỗ trợ phân tích pipeline, viết script chuẩn bị dữ liệu và kiểm tra cấu trúc nộp bài; mọi số liệu đo đều chạy live từ `results/`)

## 1 · Mask audit
Sử dụng chế độ `mask = last` trên 1.000 dòng `arc_train.jsonl`: chỉ phần quyết định cuối của assistant (1 chữ cái đáp án + `<|im_end|>`, chiếm 1.9% tổng số token — 2/97 token ở row mẫu `NYSEDREGENTS_2006_4_10`) được tính loss. Toàn bộ system prompt, câu hỏi user và các lượt tool result (`tool results supervised?: False`) đều bị gán `-100` để tránh model học vẹt ngữ cảnh đầu vào hoặc tự bịa kết quả môi trường. Kiểm tra held-out cho `overlap = 0 / 0 / 0` sau khi lọc 1 câu gần trùng khỏi tập validation.

## 2 · Train
Config: `r = 16`, `α = 32`, `target_modules = all-linear`, `lr = 2e-4`, `epochs = 1.0`, `effective_batch = 8`, `fp16` (`8,798,208 / 502,830,976` = `1.75%` trainable params) · rows: 1000 (`0` skipped) · thời gian: 3.7 phút (`125` steps).
Train loss trung bình đạt `0.3787` (giảm từ vùng `0.45–0.63` đầu epoch xuống `0.23–0.35` cuối epoch), nhưng loss giảm chỉ chứng tỏ model khớp phân phối tập train chứ không đảm bảo cải thiện điểm thực tế trên tập dev held-out hay giữ nguyên các năng lực khác — cần đánh giá ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 60 items)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 shots) | 0.62 | 635 |
| adapted | zero | 0.65 | 142 |
| regression: LogiX SQL | base → adapted (few) | 0.05 → 0.02 | 3641 → 5355 |

*(Ghi chú: `base zero` đạt `pass^3 = 0.48`, `pass^1 = 0.53`, `203` tok/solved; `base few` đạt `pass^3 = 0.62` (`0.6167`), `pass^1 = 0.68`; `adapted zero` đạt `pass^3 = 0.65` (`0.6500`), `pass^1 = 0.76`.)*

Kết luận: LoRA SFT **thắng** prompt mạnh nhất của base (`few`-shot) trên bài toán trắc nghiệm khoa học `ARC-Easy` (`pass^3`: `0.62 → 0.65`, `pass^1`: `0.68 → 0.76`) đồng thời giảm **4.5×** chi phí token cho mỗi câu giải được (`635 → 142` tok/solved) do bỏ được 4 ví dụ dài khỏi prompt. Đổi lại, adapter bị **regression nhẹ** trên `LogiX SQL` (`pass^3`: `0.05 → 0.02`, `delta = -0.0333`; tỷ lệ đúng format ```` ```sql ```` giảm `0.61 → 0.52`), cho thấy việc chuyên biệt hoá đầu ra 1 ký tự ảnh hưởng nhẹ tới tác vụ sinh code có cấu trúc không được train.

## 4 · Export (30 dev items, k = 3)
| file | MB | pass^k |
|---|---|---|
| trước export (HF · cùng 30 task) | — | 0.73 |
| `custom-f16.gguf` | 994.2 | 0.70 |
| `custom-Q8_0.gguf` | 531.1 | 0.73 |
| `custom-Q4_K_M.gguf` | 397.8 | 0.70 |

Chat template được nhúng đầy đủ trong GGUF (`template_in_gguf: true`, `2507` ký tự) và chấm trên cùng 30 task ID (`same_task_ids: true`). Bản `Q8_0` giảm gần 50% dung lượng nhưng giữ nguyên `pass^3 = 0.73` (`pass^1 = 0.83`); bản `f16` và `Q4_K_M` đạt `0.70` (chênh 1/30 câu, nằm trong dao động sampling `T = 0.7`), không có dấu hiệu hỏng template hay sụp đổ chất lượng sau export.

## 5 · Điều chúng tôi chưa chắc
Phép đo chỉ dùng 60 câu dev (30 câu ở bước export), `k = 3`, một seed cố định (`seed = 21`) và một cấu hình `lr / epoch` duy nhất nên chênh lệch nhỏ (`+0.03` giữa adapted và base few, hay `±0.03` sau export) có thể chịu ảnh hưởng của phương sai sampling ở `temperature = 0.7`. Ngoài ra, `Qwen2.5-0.5B-Instruct` vốn có điểm nền trên `LogiX SQL` rất thấp (`0.05`) nên biên độ quan sát regression hẹp; cần kiểm chứng thêm trên một benchmark regression có điểm base cao hơn.

## Bonus · So sánh `q_proj,v_proj` vs `all-linear` ở số tham số tương đương
| target modules | r / α | trainable params | train loss | thời gian | pass^1 | pass^3 | tok/solved |
|---|---|---|---|---|---|---|---|
| `all-linear` | 16 / 32 | 8,798,208 (1.75%) | 0.3787 | 3.7 min | 0.76 | 0.65 | 142 |
| `q_proj,v_proj` | 128 / 256 | 8,650,752 (1.72%) | 0.3766 | 2.3 min | 0.75 | 0.63 | 143 |

Kết quả (`results/bonus_qv.json`) nhất quán với nhận định trong *"LoRA Without Regret"*: ở cùng ngân sách tham số (~8.7M), rải rank nhỏ lên toàn bộ các lớp linear (attention + MLP) cho `pass^3` cao hơn nhẹ (`0.65` vs `0.63`) so với dồn rank rất lớn chỉ vào `q_proj,v_proj`, dù bản `q_proj,v_proj` có train loss hơi thấp hơn (`0.3766` vs `0.3787`).