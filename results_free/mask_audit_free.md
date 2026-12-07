<!-- auto --> (bước 1 tự sinh file này; viết phần nhận xét của bạn ở cuối rồi xoá dòng auto)
# Mask audit · đường tự do · examples/free/orders.jsonl · row ord-0000

## Phần được tính loss (37 / 122 token)

```text
{"san_pham": "giày chạy", "so_luong": 4, "tinh": "Hải Phòng", "giao_nhanh": false}<|im_end|>
```

## Phần chỉ là context (trích)

```text
<|im_start|>system
Trích đơn hàng từ tin nhắn thành đúng một JSON: {"san_pham": str, "so_luong": int, "tinh": str, "giao_nhanh": bool}. Không giải thích.<|im_end|>
<|im_start|>user
cho e đặt bốn cái giày chạy nha, địa chỉ Hải Phòng. giao thường là được<|im_end|>
<|im_start|>assistant
<think>

</think>



```

| Kiểm tra | Kết quả |
|---|---|
| examples → rows | 210 → 210 (mask last) |
| tokens per row (p50 / p95 / max) | 121 / 127 / 130 |
| supervised share of all tokens | 30.8% |
| rows skipped | 0 |
| this row: supervised tokens | 37 / 122 |
| tool results supervised? | False |
| benchmark | 30 items · scorer json |
| overlap train ↔ bench (exact / near / same group) | 0 / 0 / 0 |

## Nhận xét của bạn

<!-- 3–5 câu: dữ liệu từ đâu, phần nào mang loss và vì sao, benchmark có thật sự held-out không (số overlap). -->
