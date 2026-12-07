# Mask audit · đường tự do · data/custom/arc_train.jsonl · row NYSEDREGENTS_2006_4_10

## Phần được tính loss (2 / 97 token)

```text
C<|im_end|>
```

## Phần chỉ là context (trích)

```text
<|im_start|>system
You are a science multiple-choice assistant. Answer with ONLY the single uppercase letter of the correct option (e.g. A, B, C, or D), no explanation.<|im_end|>
<|im_start|>user
Question: Which is the best example of evaporation?

Choices:
A. raindrops freezing
B. an ice cube melting
C. a puddle drying in the sun
D. a sponge soaking up water

Answer:<|im_end|>
<|im_start|>assistant


```

| Kiểm tra | Kết quả |
|---|---|
| examples → rows | 1000 → 1000 (mask last) |
| tokens per row (p50 / p95 / max) | 103 / 145 / 189 |
| supervised share of all tokens | 1.9% |
| rows skipped | 0 |
| this row: supervised tokens | 2 / 97 |
| tool results supervised? | False |
| benchmark | 60 items · scorer choice |
| overlap train ↔ bench (exact / near / same group) | 0 / 0 / 0 |

## Nhận xét của bạn

- Trong row mẫu `NYSEDREGENTS_2006_4_10`, chỉ đúng 2/97 token (`C<|im_end|>`) được tính loss; trên toàn bộ 1.000 dòng train, tỷ lệ token mang loss là 1.9% (`supervised_share = 0.0186`), phần system prompt và câu hỏi user hoàn toàn nằm trong vùng bị mask (`-100`).
- Các lượt `tool` result không bao giờ được tính loss (`tool results supervised?: False`) vì đó là phản hồi từ môi trường bên ngoài chứ không phải phát ngôn của model; nếu tính loss lên đó, model sẽ bị dạy tự bịa ra kết quả quan sát thay vì chờ môi trường trả về.
- Kiểm tra prefix cho thấy prompt lúc inference là tiền tố chính xác của chuỗi huấn luyện, và độ trùng lặp giữa tập train (1.000 câu) với tập benchmark dev (60 câu) là `0 / 0 / 0` (exact / near / same group), đảm bảo tập đánh giá hoàn toàn held-out.