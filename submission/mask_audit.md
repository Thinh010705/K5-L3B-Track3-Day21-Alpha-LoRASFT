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

Ở dòng mẫu A-0002, mode `decision` chỉ tính loss trên 37 trong tổng số 1194 token, gồm lời gọi `assign_vehicle` để gán xe XL-89 cho lô LX-0260 và token kết thúc `<|im_end|>`.
Luật, yêu cầu của người dùng, các quyết định trước và kết quả tool được giữ làm context để model chọn hành động tiếp theo.
Kết quả tool phải bị loại khỏi loss vì đó là dữ liệu do môi trường trả về, và huấn luyện model sinh lại phần này có thể khuyến khích model tự bịa observation.
Mode `everything` tính loss trên cả 1194 token, bao gồm prompt và kết quả tool, nên đưa thêm các phần context vào mục tiêu học.
Kiểm tra prefix của dòng đã cắt theo quyết định trả về `true`, còn khi render cả trajectory chỉ 1/4 lượt có prefix đúng, cho thấy cần tạo mỗi quyết định thành một dòng để model học tiếp từ cùng dạng prompt sẽ nhận lúc inference.
