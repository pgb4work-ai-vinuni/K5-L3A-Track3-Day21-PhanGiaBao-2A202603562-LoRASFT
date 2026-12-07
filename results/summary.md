# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.20 | 0.13 | 1.00 | 948 | 8899 | live |
| base-tool-few | tool | few | 0.38 | 0.33 | 1.00 | 1920 | 10716 | live |
| base-sql-few | sql | few | 0.21 | 0.10 | 0.69 | 471 | 2393 | live |
| adapted-tool-zero | tool | zero | 0.96 | 0.90 | 1.00 | 1026 | 3005 | live |
| adapted-sql-few | sql | few | 0.28 | 0.17 | 0.96 | 471 | 1838 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.3333,
  "adapted": 0.9
 },
 "tokens_per_solved": {
  "base_best": 10716,
  "adapted": 3005
 },
 "regression": {
  "contract": "sql",
  "base": 0.1,
  "adapted": 0.1667,
  "delta": 0.0667
 }
}
```
