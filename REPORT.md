# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`
- **Số ảnh test và số box theo từng lớp:** 30 ảnh; `car` 83, `truck` 4, `pedestrian` 11 (tổng 98 box).
- **Cách tôi chọn 20 ảnh vòng 0 và lý do:** dùng nguyên danh sách gợi ý của `init --seed 42`, không đổi ảnh. Công cụ trải ảnh đều theo các đoạn ghi, nhờ đó tập train đầu không dồn vào một cảnh.
  Danh sách: d19_002, 007, 028, 039, 047, 056, 064, 116, 137, 155, 156, 165, 180, 195, 197, 234, 235, 247, 249, 278.
- **Quy ước tôi tự thêm khi gán nhãn:** xe bị rơ-moóc che gần hết thì bỏ qua, không gán box.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.638 | 0.796 | 0.796 | 0.796 | 0.883 | 0.239 | 0.794 |
| round0 | 20 | 0.723 | 0.874 | 0.847 | 0.860 | 0.915 | 0.492 | 0.763 |
| round1 | 35 | 0.781 | 0.853 | 0.888 | 0.870 | 0.945 | 0.625 | 0.773 |
| round2 | 50 | 0.772 | 0.816 | 0.857 | 0.836 | 0.926 | 0.552 | 0.839 |

Lưu ý: baseline và round0 chạy bằng `torch 2.14.1+cpu`, round1 và round2 chạy bằng `torch 2.14.1+cu130`.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 53 / 9 / 1 / 6 / 8 | d19_232 (điểm 0.942), d19_086 (0.915): đứng đầu danh sách được chọn, các box bất định nhất có độ tin cậy gần 0,5. |
| round2 | 15 / 15 | 29 / 7 / 0 / 4 / 7 | d19_172 (0.819), d19_207 (0.739): các box bất định nhất có độ tin cậy gần 0,5. |

Vòng 1: model gợi ý 71 box, giữ nguyên 53 (khoảng 75%), sau khi sửa còn 69 box.
Vòng 2: model gợi ý 43 box, giữ nguyên 29 (khoảng 67%), sau khi sửa còn 40 box.

## 4. Phân tích

- **So với baseline COCO:** model vòng 2 có mAP50 tăng từ 0.638 lên 0.772. AP50 car 0.883 → 0.926, truck 0.239 → 0.552, pedestrian 0.794 → 0.839. F1 tăng từ 0.796 lên 0.836.
- **So giữa các vòng:** vòng 1 có mAP50 (0.781) và F1 (0.870) cao nhất. Vòng 2 thêm 15 ảnh nhưng mAP50 giảm 0.009 và F1 giảm 0.034. Riêng `car`: đúng 77 → 74, nhận nhầm 7 → 10.
- **Lớp cải thiện nhiều nhất và kém nhất:** `truck` tăng nhiều nhất (+0.313 so với baseline) nhưng vẫn kém nhất (AP50 0.552, precision 0.30). Nhãn train rất lệch: 135 box `car`, 9 `pedestrian`, 8 `truck`. Giả thuyết: quá ít ví dụ `truck` nên model còn lẫn với `car`. Test chỉ có 4 box `truck` nên số này dao động mạnh.
- **Lỗi theo ID ảnh:**
  - Nhận nhầm (round2): ở d19_070, xe trắng có thùng chuyên dụng bên phải được nhãn test ghi `car` nhưng model đoán `truck` (độ tin cậy 0.65, IoU 0.89). Giả thuyết: thùng đồ và giá thang khiến xe trông giống xe tải.
  - Bỏ sót (round2): ở d19_042, một `pedestrian` đứng bên phải đường không được phát hiện. Giả thuyết: người nhỏ (cao khoảng 29 px), tối, chìm trong bóng cây; train chỉ có 9 box `pedestrian`.
- **Ảnh model chọn khác gì ảnh vòng 0:** vòng 0 lấy trải đều theo đoạn ghi, không dựa vào model; vòng 1 và 2 ưu tiên ảnh model bất định, loại ảnh gần trùng hoặc cách nhau dưới 3 giây. Số box trung bình mỗi ảnh: vòng 0 là 2,15; vòng 1 là 4,6; vòng 2 khoảng 2,7. Ảnh vòng 1 đông vật thể hơn rõ rệt.

## 5. Giới hạn

- **Bộ test 30 ảnh từ ba đoạn ghi:** mẫu nhỏ và ít đa dạng, chưa đủ để kết luận cho điều kiện khác. Một box `truck` tương đương 25 điểm phần trăm recall, một box `pedestrian` khoảng 9 điểm. Chênh lệch nhỏ giữa các vòng có thể chỉ là dao động. Môi trường train CPU/GPU không đồng nhất cũng làm so sánh giữa round0 và các vòng sau kém chắc chắn.
- **Dừng ở vòng nào, vì sao, nếu thêm hai giờ:** dừng ở round2 do hết thời gian. Nếu có thêm hai giờ, tôi sẽ soát lại nhãn round2 và bổ sung ảnh có `truck` và `pedestrian`.
