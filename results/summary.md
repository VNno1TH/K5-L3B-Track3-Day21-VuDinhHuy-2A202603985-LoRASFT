# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.12 | 0.08 | 1.00 | 947 | 14425 | live |
| base-tool-few | tool | few | 0.28 | 0.25 | 1.00 | 1916 | 14121 | live |
| base-sql-few | sql | few | 0.23 | 0.13 | 0.69 | 471 | 2216 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.97 | 1.00 | 1055 | 3425 | live |
| adapted-sql-few | sql | few | 0.37 | 0.30 | 0.98 | 471 | 1395 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.25,
  "adapted": 0.9667
 },
 "tokens_per_solved": {
  "base_best": 14121,
  "adapted": 3425
 },
 "regression": {
  "contract": "sql",
  "base": 0.1333,
  "adapted": 0.3,
  "delta": 0.1667
 }
}
```
