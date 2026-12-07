# Data card · chỉ cho đường tự do

## Dữ liệu train
- Nguồn: Bộ dữ liệu công khai `allenai/ai2_arc` (tập con `ARC-Easy`, split `train`) trên Hugging Face (`https://huggingface.co/datasets/allenai/ai2_arc`), chuyển đổi sang định dạng `prompt` / `completion` + `system` prompt yêu cầu trả lời duy nhất một chữ cái đáp án.
- License, quyền dùng: `CC-BY-SA-4.0` (cho phép sử dụng, chỉnh sửa và huấn luyện cho mục đích học tập/nghiên cứu có ghi nguồn). Model nền `Qwen/Qwen2.5-0.5B-Instruct` dùng license `Apache-2.0`.
- Số example → số row: 1000 → 1000 · token p50 / p95: 103 / 145 · share được tính loss: 1.9% (`0.0186`)
- Đã làm sạch gì, bỏ gì, vì sao: Chuẩn hoá nhãn đáp án dạng số (`1/2/3/4/5`) sang chữ cái (`A/B/C/D/E`) để thống nhất với scorer `choice`; loại bỏ các câu có nhãn đáp án không khớp danh sách lựa chọn; trộn cố định với `seed=21` lấy 1.000 câu train; đồng thời dùng `labkit.custom.overlap` lọc bỏ 1 câu `near overlap` (ví dụ `Mercury_SC_401158`) khỏi tập validation để tập dev sạch hoàn toàn.

## Benchmark
- Đo cái gì, vì sao quan trọng với nhóm: Đo khả năng trả lời câu hỏi trắc nghiệm khoa học phổ thông kèm tuân thủ chặt định dạng đầu ra ngắn gọn (chỉ một chữ cái đáp án) trên model nhỏ 0.5B.
- Nguồn và số item: `allenai/ai2_arc` (`ARC-Easy`, split `validation`), 60 item · scorer: `choice` · ngưỡng PASS: 1.0 (đúng đáp án trên cả `k = 3` lượt để tính `pass^3`).
- Vì sao benchmark là held-out: Lấy từ split `validation` tách riêng sẵn từ nguồn gốc, mỗi câu dùng `id` gốc làm `group` và đã kiểm tra bằng `labkit.custom.overlap` cho kết quả overlap exact / near / group = 0 / 0 / 0.
- Scorer có thể sai ở đâu (đúng mà bị chấm sai, sai mà vẫn qua): Scorer `choice` trong `labkit/custom.py` dùng regex `\b([A-J])\b` lấy chữ cái độc lập đầu tiên trong câu trả lời. Nếu model trả lời dài dòng bằng tiếng Anh (ví dụ `"A puddle drying... therefore C"`), mạo từ `"A"` đứng đầu sẽ bị bắt nhầm là đáp án `A` (đáp án đúng là `C` nhưng bị chấm sai, hoặc ngược lại model chọn sai nhưng có chữ `"A"` đầu câu vẫn qua).

## Regression
- Đo thứ gì không được train: Đo trên bộ `LogiX SQL` mặc định (sinh câu `SELECT` SQLite tiếng Việt trong khối ```` ```sql ```` với prompt `few`-shot) để kiểm tra xem việc fine-tune chuyên biệt cho trắc nghiệm ngắn 1 ký tự có làm suy giảm khả năng sinh code có cấu trúc và tiếng Việt hay không.