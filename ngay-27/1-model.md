# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

Bài A · Keeply: app AI nghe cuộc họp và viết biên bản; khách cá nhân tự cài, tự trả gói 99.000đ/tháng; gói miễn phí 3 cuộc họp/tháng.

## Ba câu hỏi

- Ai trả tiền: Từng người dùng cá nhân tự bấm thanh toán gói tháng 99.000đ qua cổng thanh toán trong app; hôm nay không có doanh nghiệp hay đối tác nào ký hợp đồng hoặc chia doanh thu.
- Ai dùng: Chính người trả tiền đó, mỗi lần có cuộc họp cần ghi biên bản (nhịp dùng tự nhiên theo tuần, đi theo lịch họp); ngoài ra có người dùng gói miễn phí đang dùng thử, chưa trả đồng nào.
- Chạm người dùng cuối: Không có trung gian: người dùng tự tải app, tự đăng ký bằng tài khoản của mình, thấy thương hiệu Keeply và nhận biên bản trực tiếp trong app, nên mọi dữ liệu dùng (cuộc họp, biên bản, thanh toán) nằm trong hệ thống của Keeply.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến trực tiếp từ từng người dùng cá nhân tự trả gói tháng, người trả tiền cũng chính là người dùng app, và chúng tôi chạm họ trực tiếp qua app của mình mà không qua doanh nghiệp hay đối tác trung gian nào; nên trận đánh là giữ chân người đã trả tiền, không phải kéo thêm người mới.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép từ slide "Bộ chỉ số B2C" của deck Day 27 (6 dòng đầu), thêm 2 dòng mà deck nhắc ở slide "B2C: ba thứ Day 24 chưa bắt bạn tính" (tiền AI cho người không trả tiền, tỷ lệ hủy tháng). Trả lời với vai người vận hành Keeply, **chưa mở Khối 2**.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa (★ đèn bật trước) | Đo được hôm nay | Bảng sự kiện của app (`minutes_created` theo `user_id`, ngày tạo) ghép với ngày đăng ký để dựng đường giữ chân theo đợt; truy vấn SQL hằng tuần |
| % người mới làm được một việc có ích ngay ngày đầu (ghi xong 1 biên bản thật) | Đo được hôm nay | Cùng bảng sự kiện `minutes_created`; số đếm có ngay, nhưng **chưa có mốc** của chính Keeply: phải đo 2 đợt theo định nghĩa chặt (lọc biên bản demo, cuộc ghi dưới 5 phút) mới có mốc |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Đo được hôm nay | Khối 1 đã có số tháng (10% người trả tiền dùng nặng nhất tốn 85.000đ/người/tháng). Muốn đo **theo tuần** phải gắn `user_id` vào log gọi mô hình (phút ghi âm, token) rồi ghép với hoá đơn nhà cung cấp mô hình; việc này làm trong 2 tuần |
| % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Cổng thanh toán (giao dịch đầu tiên của mỗi `user_id`) ghép với ngày đăng ký. Lưu ý: Keeply là gói miễn phí, không phải dùng thử có hạn, nên "dùng thử" = 30 ngày đầu sau đăng ký |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | Sản phẩm chưa có lứa trả tiền nào đủ 12 tháng; đo trực tiếp phải chờ tới cuối 2027. Ước từ tỷ lệ hủy tháng thì phải giả định đường cong không đổi suốt 12 tháng, mà chúng tôi chưa có lấy một kỳ gia hạn để kiểm giả định đó |
| LTV / CAC | Chưa biết cách đo | CAC có (Khối 1: 420.000đ), nhưng LTV cần số tháng sống thật = 1 ÷ tỷ lệ hủy tháng, mà chưa có kỳ gia hạn nào. Trước 2 kỳ gia hạn, mọi con số LTV đều là giả định, không phải số đo |
| Thời gian hoàn vốn CAC | Đo được hôm nay | Khối 1: CAC 420.000đ ÷ (giá 99.000đ − chi phí AI 28.000đ) ≈ 5,9 tháng; cần thêm phần chi phí AI nuôi người miễn phí (hoá đơn mô hình tách theo gói) để ra số thật |
| Tỷ lệ hủy gói tháng của người trả tiền | Chưa đo được, làm được trong 2 tuần | Cần webhook gia hạn / huỷ / thanh toán thất bại từ cổng thanh toán ghi vào bảng `subscription_events`; số đầu tiên có khi lứa người trả tiền đầu tiên tới hạn gia hạn |
| Chi phí AI của người dùng miễn phí trên mỗi người trả tiền | Đo được hôm nay | Khối 1: 2.500đ/người miễn phí/tháng × số tài khoản miễn phí (bảng người dùng) ÷ số người trả tiền cuối tháng (cổng thanh toán) |
