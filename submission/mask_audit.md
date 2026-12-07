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

Trong chế độ `decision`, chỉ quyết định cuối cùng của assistant (`<tool_call>...</tool_call><|im_end|>`, chiếm 37/1194 token ≈ 3.1%) được tính loss; toàn bộ system prompt, câu hỏi người dùng, các lượt trước, các `<tool_response>` và phần prefix `<think>\n\n</think>\n\n` đều được gán nhãn bỏ qua (`-100`). Các `tool_response` tuyệt đối không được tính loss vì đó là phản hồi từ môi trường/CSDL bên ngoài, không phải lời model sinh ra — nếu tính loss lên đó sẽ dạy model tự bịa observation thay vì chờ kết quả tool thật. Nếu dùng chế độ `everything` (1194/1194 token mang loss), gradient sẽ bị nhiễu khi model phải học thuộc cả system prompt, user query và tool result giả lập, dễ dẫn tới hallucinate cả lượt người dùng hoặc kết quả tool. Ngoài ra, khi tách mỗi quyết định thành một dòng riêng, prompt lúc inference luôn khớp làm prefix của text lúc train (`True`), khắc phục việc render cả trajectory chỉ khớp prefix ở lượt cuối (`1/4`).
