# Kết quả bước 3 · đường tự do

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-custom-zero | custom | zero | 0.53 | 0.48 | — | 105 | 203 | live |
| base-custom-few | custom | few | 0.68 | 0.62 | — | 428 | 635 | live |
| base-sql-few | sql | few | 0.14 | 0.05 | 0.61 | 467 | 3641 | live |
| adapted-custom-zero | custom | zero | 0.76 | 0.65 | — | 105 | 142 | live |
| adapted-sql-few | sql | few | 0.09 | 0.02 | 0.52 | 467 | 5355 | live |

```json
{
 "track": "free",
 "trained_contract": "custom",
 "bench": "data/custom/arc_dev.jsonl",
 "data": "data/custom/arc_train.jsonl",
 "model": "Qwen/Qwen2.5-0.5B-Instruct",
 "best_base_prompt": "few",
 "k": 3,
 "n_items": 60,
 "shots": 4,
 "pass_k": {
  "base_best": 0.6167,
  "adapted": 0.65
 },
 "mean_score": {
  "base_best": 0.6778,
  "adapted": 0.7556
 },
 "tokens_per_solved": {
  "base_best": 635,
  "adapted": 142
 },
 "regression": {
  "contract": "sql",
  "base": 0.05,
  "adapted": 0.0167,
  "delta": -0.0333
 },
 "overlap": {
  "items": 60,
  "exact": 0,
  "near": 0,
  "same_group": 0,
  "examples": []
 }
}
```
