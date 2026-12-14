# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Ngọc Vinh
Mã sinh viên: 2A202603877

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Haiku (B) tốn $0.0005/call, bằng 1/20 của Sonnet (A) ở mức $0.0100/call. Theo ticket agent giải quyết được, B tốn $0.6486 so với $0.1652 của A, tức khoảng 3.93 lần. Escalation sang người chiếm $45 trong tổng $45.40 của B (99.1%).
2. Gọi `x` là chi phí một lần escalation. Từ `(3.20 + 8x)/92 = (0.40 + 30x)/70`, suy ra `x ≈ 0.08509 USD`.
3. Chi phí theo request hoặc token bỏ qua số lần thử lại, số ticket agent giải quyết được và chi phí chuyển sang người. Một cấu hình rẻ mỗi lượt gọi vẫn có thể đắt khi tính theo kết quả.

## Bài 2 · Visibility & attribution

1. Trong log prod mẫu, Acme đứng đầu phần xác định được tenant với $0.1320 (40.8%), kế đến là Lawfirm với $0.1160. Nhóm chưa xác định tenant có $0.0270 (8.3%). Nếu toàn bộ khoản này thuộc Lawfirm, thứ hạng sẽ đảo. Chỉ số thiếu tag bắt buộc là 5.8% spend prod và dùng bộ tag khác với nhóm thiếu tenant.
2. Gateway tự lấy user từ danh tính đã xác thực, dùng danh tính service cho request máy, lấy feature từ route đã đăng ký và ghi model thực tế sau routing. Với route hoặc danh tính chưa map, ghi vào nhóm chờ phân bổ và cảnh báo để bổ sung mapping trước khi chốt kỳ báo cáo.
3. Bắt đầu bằng showback để các tenant đối chiếu tag và chi phí trước khi tính tiền nội bộ. Rủi ro là đội dùng nhiều tài nguyên ít có động lực giảm mức dùng khi chưa chịu chi phí trực tiếp.

## Bài 3 · Routing & cascade theo Pareto

1. Với gate 90%, chọn ngưỡng 0.6. Resolution là 90.5% và cost là $0.00199/ticket được giải quyết, tiết kiệm khoảng 75.6% so với $0.00819 của Sonnet.
2. Với chi phí chuyển sang người là $1.50, ngưỡng tốt nhất trong các điểm cascade tăng lên 1.0. Ngưỡng này đạt resolution 98.3% và tốn $0.03454/ticket được giải quyết. Gọi thẳng Sonnet đạt cùng resolution với $0.03413, nên rẻ hơn nếu được chọn cả baseline.
3. Với chi phí chuyển sang người bằng 0, tại ngưỡng 1.0 cascade đắt hơn khoảng 5%. Mọi ticket gọi cả Haiku và Sonnet, trong khi số ticket giải quyết được bằng baseline.
4. Kiểm tra trên ticket thật đã gắn nhãn, theo nhóm độ khó, feature và tenant. Đo độ tin cậy của confidence, tỷ lệ retry, độ trễ p95, số lần chuyển sang người và cost per resolved ticket. Chạy canary trước khi mở rộng.

## Bài 4 · Prompt caching

1. Sonnet hoà vốn tại hit rate 20.8% với TTL 5 phút và 51.3% với TTL 1 giờ. TTL 1 giờ đáng dùng khi các lần gọi lặp lại thường cách nhau hơn 5 phút và số hit tăng đủ để bù phần phí ghi cache cao hơn.
2. Order ID thay đổi làm khoá prefix thay đổi. Mỗi ID mới tạo một cache miss và bị tính phí ghi. Dữ liệu mẫu chỉ có 2/10 hit khi đặt ID đầu prompt, so với 9/10 khi đặt phần ổn định trước.
3. Output tốn $0.005 trong tổng $0.01004/request, khoảng 49.8%. Có thể giảm output dư thừa bằng định dạng trả lời gọn hơn rồi đo lại chất lượng.

## Bài 5 · Semantic-cache trap

1. Tại ngưỡng 0.85, có 7 false hit trên 8 hit (87.5%). Khách có thể thấy trạng thái giao hàng hoặc hoàn tiền của đơn khác. Entity guard giữ lại 1 hit đúng.
2. Tăng ngưỡng lên 0.95 loại cả 8 hit, gồm cả hit đúng. Với tập này cache mất toàn bộ lợi ích ở ngưỡng đó.
3. Guard so các thực thể có chữ số nên bỏ sót phủ định, ngày viết bằng chữ hoặc tên người và địa điểm. Hai câu có cùng mã đơn nhưng đảo vai trò của các thực thể cũng có thể lọt qua.

## Bài 6 · Log sampling

1. Từ 50,000 log xuống 8,538, giảm khoảng 5.86 lần, giữ đủ 98 log ERROR. Mức giảm thấp hơn 10–100 lần vì policy giữ toàn bộ log của các trace có cảnh báo, lỗi, latency cao hoặc cost cao. Với 1 triệu log/ngày và 4 KB/log, chi phí theo giả định của bài giảm từ $2.10 xuống khoảng $0.36/ngày.
2. Một bucket chung giúp giữ các bước của trace nhất quán theo level. Khi một trace bình thường được lấy mẫu ở mức DEBUG, các log INFO của trace đó cũng được giữ, nên dễ tái hiện luồng xử lý.
3. Khi request mới bắt đầu, head sampling chưa biết tổng latency, cost cuối hay các lỗi phát sinh muộn. Những trace đã bị loại ở đầu có thể chính là trace vượt ngưỡng sau khi hoàn tất.
4. Lấy một mẫu nhỏ trace đầy đủ theo feature hoặc khoảng giờ, đặt hạn mức log cho mẫu debug và tăng tỷ lệ tạm thời khi cần điều tra.

## Bài 7 · Cut-validation gate

1. Haiku-only rẻ nhất ở $0.00049/ticket được giải quyết. Eval 81.8% dưới mức 90% và giảm 10.2 điểm phần trăm so với baseline, vượt giới hạn 2 điểm. Cascade 0.6 là ứng viên duy nhất PASS, giảm cost khoảng 76%.
2. Scale-to-zero có p95 TTFT 8,900 ms và p95 latency 9,400 ms, vượt giới hạn 800 và 4,000 ms. Có thể chuyển request sang endpoint đang sẵn sàng trong lúc máy local khởi động, rồi chuyển lại khi đã warm. Đo lại cả hai SLO và chi phí fallback trước khi triển khai.
3. Đặt order ID đầu prompt tăng cost từ $0.00819 lên $0.00910/ticket được giải quyết (khoảng 11.1%) với eval và latency như cũ. Gate đánh dấu `no_savings` vì mục tiêu của thay đổi là giảm chi phí.
4. Đưa gate vào CI trước khi đổi cấu hình router hoặc triển khai canary. Nếu cần ngoại lệ, yêu cầu owner dịch vụ và người phụ trách SLO phê duyệt, ghi lý do, thời hạn và điều kiện rollback.
