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

Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối, còn system prompt, câu của user, các lượt gọi tool trước đó và mọi `<tool_response>` đều bị gán nhãn -100.
Tool result không được tính loss vì đó là dữ liệu do database trả về, không phải thứ model phải sinh; nếu train lên nó, model sẽ học cách tự bịa observation (ví dụ tự "nghĩ ra" danh sách xe) thay vì gọi tool và chờ kết quả thật.
Với mode `everything`, 100% token (1194/1194) mang loss, kể cả tool result, nên phần lớn tín hiệu học bị dồn vào việc chép lại system prompt và dữ liệu thế giới chứ không vào quyết định gọi tool nào.
Script cũng cho thấy prompt lúc inference là prefix của text training (True), nhưng khi render cả trajectory một lần thì chỉ 1/4 lượt có prefix đúng (template Qwen3 xử lý khối `<think>` của các lượt cũ khác đi), đây là lý do pipeline tách mỗi quyết định thành một dòng riêng.
