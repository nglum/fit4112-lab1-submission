# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** Nguyễn Đức Lâm  
**Lớp:** CNTT 18-04  
**Mã sinh viên:** 1871020352  
**Dữ liệu:** `transactions_demo.csv` (dữ liệu giả lập)  
**Link mã nguồn:** https://github.com/nglum/fit4112-lab1-submission

**Xác nhận chạy:** Ba notebook đã được chạy lại theo thứ tự 01 → 02 → 03; các kết quả bên dưới khớp với output đã lưu trong notebook.

## 1. Làm sạch và tạo giỏ hàng

- **Số dòng trước/sau làm sạch:** 152 / 149; loại 3 dòng: một hóa đơn hủy có số lượng âm, một dòng có đơn giá bằng 0 và một giao dịch ngoài United Kingdom.
- **Vì sao loại hóa đơn hủy và số lượng âm?** Đây không phải lượt mua hàng hợp lệ; giữ chúng có thể làm sai tập sản phẩm của hóa đơn và các tần suất đồng mua. Đơn giá không dương cũng không phù hợp với mục tiêu phân tích doanh số bán.
- **Kích thước basket:** 40 hóa đơn × 9 sản phẩm.
- **Ý nghĩa 0/1:** 1 nghĩa là sản phẩm xuất hiện trong hóa đơn; 0 nghĩa là không xuất hiện. Mỗi hàng là một hóa đơn, không phải một khách hàng; số lượng mua không được giữ trong ma trận này.

## 2. Năm luật kết hợp đáng chú ý

| STT | Nếu mua | Thì thường mua | Support | Confidence | Lift |
|---:|---|---|---:|---:|---:|
| 1 | Cookies, Rice | Eggs | 0.175 | 1.000 | 5.0 |
| 2 | Rice, Tea | Eggs | 0.200 | 1.000 | 5.0 |
| 3 | Eggs | Rice, Tea | 0.200 | 1.000 | 5.0 |
| 4 | Eggs | Cookies, Rice | 0.175 | 0.875 | 5.0 |
| 5 | Eggs | Rice | 0.200 | 1.000 | 4.0 |

## 3. Thử thay đổi min_support

| min_support | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | 70 | 211 |
| 0.20 | 35 | 84 |

**Nhận xét:** Tăng ngưỡng support từ 0.10 lên 0.20 làm giảm số tập phổ biến và số luật. Với 40 hóa đơn, ngưỡng 0.20 yêu cầu một tập xuất hiện trong ít nhất 8 hóa đơn, so với 4 hóa đơn ở ngưỡng 0.10; vì vậy nhiều tổ hợp ít phổ biến bị loại trước khi sinh luật. Số luật đếm ở đây còn được lọc theo `min_confidence = 0.30` và `max_len = 3`.

## 4. Diễn giải 2 luật

- **Cookies, Rice → Eggs:** Trong các hóa đơn có cả Cookies và Rice, toàn bộ cũng có Eggs trong bộ dữ liệu này (confidence 1.00). Cả ba sản phẩm cùng xuất hiện trong 17.5% hóa đơn; lift 5 cho thấy mức đồng xuất hiện cao hơn nhiều so với kỳ vọng nếu độc lập.
- **Eggs → Rice:** Tất cả hóa đơn có Eggs cũng có Rice (confidence 1.00), nhưng cặp này chỉ xuất hiện trong 20% tổng hóa đơn. Lift 4 cho thấy đây là liên hệ dương trong mẫu, không chứng minh mua Eggs gây ra việc mua Rice.

## 5. Đề xuất và giới hạn

- **Đề xuất một hành động bán lẻ:** Thử trưng bày Eggs gần Rice hoặc thử combo hai mặt hàng trong một đợt ngắn, đồng thời so sánh doanh số với nhóm/kỳ không áp dụng.
- **Dựa vào luật nào và vì sao:** `Eggs → Rice` có confidence 1.00 và lift 4.0 trong mẫu; support 0.20 cho biết luật dựa trên 8/40 hóa đơn, nên cần kiểm chứng thêm trước khi triển khai rộng.
- **Một hạn chế của kết luận:** Đây là dữ liệu giả lập nhỏ, không đại diện hành vi mua sắm thực tế. Luật kết hợp mô tả tương quan, không chứng minh quan hệ nhân quả; confidence cao cũng cần xem cùng lift vì sản phẩm phổ biến có thể tạo confidence cao ngay cả khi mức liên hệ tương đối không mạnh.
