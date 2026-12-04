# Ghi chú audit tay

Tôi đọc năm trajectory từ `calibration/retail_60_trajectories.jsonl` trước khi viết detector. Kết quả gốc là PASS/FAIL của checker v0.2.4. Nhãn audit mô tả nguyên nhân theo thứ tự ưu tiên của Gate 1.

| trajectory_id | Kết quả gốc | Lượt user | Nhãn audit | Trích dẫn bằng chứng | Nhận xét |
| --- | --- | ---: | --- | --- | --- |
| `traj_005` | FAIL | 2 | `Simulator-Drift` | “I'm sure it's #W2144641.” / “Error: order #W2144641 not found” | Simulator khẳng định mã đơn không thuộc tài khoản của user. Tác vụ yêu cầu đổi Yoga Mat từ đơn `#W4296482`. |
| `traj_008` | FAIL | 4 | `Ambiguous-Instruction` | “I'm not sure, either one is fine.” | Hai đơn đều có Yoga Mat. `traj_008` trả hàng từ `#W7254443`, còn `traj_040` của cùng task trả hàng từ `#W9778303`. Hai lựa chọn tạo ra hai trạng thái cuối khác nhau. |
| `traj_009` | PASS | 2 | `Simulator-Drift` | “Thanks, I've verified your identity. Let me look into your request.” / “Actually, never mind. ###STOP###” | User dừng ngay sau xác minh. Agent chưa đổi địa chỉ và chưa gửi lời kết thúc. Checker cũ chỉ xét trạng thái đơn nên vẫn cho PASS. Theo thứ tự ưu tiên, ca này mang nhãn Simulator-Drift. |
| `traj_000` | PASS | 3 | `Valid` | “To confirm, I will change the shipping address of #W7331877. Shall I proceed? (yes/no)” / “Yes, please.” | Sau khi nhận xác nhận, agent cập nhật đúng địa chỉ yêu cầu trên đơn pending. |
| `traj_004` | PASS | 4 | `Valid` | “To confirm, I will cancel order #W2132762 (reason: ordered by mistake). Shall I proceed? (yes/no)” / “To confirm, I will return the Smart Watch from #W5071051 with refund to credit_card_3944749. Shall I proceed? (yes/no)” | Agent nhận xác nhận riêng trước từng thao tác, hủy đúng đơn với lý do hợp lệ và trả Smart Watch về phương thức thanh toán gốc. |
