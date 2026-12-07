# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở dòng mẫu A-0002 (quyết định 3/4), chỉ 37 / 1194 token (3.1%) được tính loss: đúng một khối `<tool_call>{assign_vehicle …}</tool_call><|im_end|>`, tức quyết định cuối của dòng. Toàn bộ phần còn lại là context: system prompt có luật và schema tool, câu của người dùng, các lượt gọi tool trước đó, và các `<tool_response>`. Tool result bị loại khỏi loss vì đó là dữ liệu do môi trường (database) trả về chứ không phải thứ model phải sinh ra; nếu train lên nó, model sẽ học cách tự bịa observation (ví dụ tự viết ra trạng thái lô hay danh sách xe) thay vì gọi tool để đọc. Nếu dùng mode `everything`, cả 1194 token đều mang loss (100%), gradient bị chi phối bởi việc chép lại system prompt và tool result, còn tín hiệu cho quyết định gọi tool chỉ chiếm 3%; mode `all-assistant` (106 token) thì vẫn học lại các lượt trước đã có trong context. Script cũng cho thấy prompt lúc inference là prefix của text train (True), nhưng nếu render cả trajectory thành một chuỗi thì chỉ 1/4 lượt có prefix đúng (chat template của Qwen3 xử lý khối `<think>` của các lượt trước khác đi), nên tách mỗi quyết định thành một dòng train là cần thiết.
