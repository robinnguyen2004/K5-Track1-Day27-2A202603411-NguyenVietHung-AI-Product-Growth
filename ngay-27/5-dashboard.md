# Trạm 5 · Operating Dashboard

Tô màu bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md), theo đúng ngưỡng đã commit ở `825c027` (`3-thresholds.md`), không sửa ngưỡng.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · độ phẳng đường giữ chân sau W4 · hiện 19,4%/tuần ở đợt 3 (đợt gần nhất) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Độ phẳng đường giữ chân sau W4 (rơi mỗi tuần) | Đợt 3: 1 − (13 ÷ 20)^(1/2) ≈ 19,4%/tuần · đợt 2: 1 − (32 ÷ 34)^(1/3) ≈ 2,0% · đợt 1: 1 − (35 ÷ 37)^(1/3) ≈ 1,8% | ≤ 1,3% / 1,3–2,7% / > 2,7% mỗi tuần | TỰ TÍNH | O2 · trễ 4–8 tuần | ĐỎ |
| BÁO SỚM | L2 | Kích hoạt ngày đầu | 4.080 ÷ 12.000 = 34% (chưa có mốc để so) | ≥ mốc / mốc − 5 điểm % tới mốc / < mốc − 5 điểm % | TỰ ĐO | L1 · trễ 4–6 tuần | XÁM |
| BÁO SỚM | L3 | Chi phí AI nhóm 10% dùng nặng ÷ giá gói | 85.000 ÷ 99.000 ≈ 0,86 (số Khối 1, Khối 2 không cập nhật; mới 1 tháng) | ≤ 0,29 / 0,29–0,65 / > 0,65 | TỰ TÍNH | G2 · trễ 4–8 tuần | ĐỎ |
| VẬN HÀNH | O1 | Đăng ký → trả tiền trong 30 ngày | 5,1% (Khối 2) | > 8,5% / 5–8,5% / < 5% | NGÀNH | G2 · trễ 1 tháng | VÀNG |
| VẬN HÀNH | O2 | Tỷ lệ huỷ gói tháng | Chưa có kỳ gia hạn nào trong tháng đầu | ≤ 5,6% / 5,6–11,3% / > 11,3% mỗi tháng | TỰ TÍNH | G1 · trễ 3–6 tháng | XÁM |
| VẬN HÀNH | O3 | Chi phí AI người miễn phí trên mỗi người trả tiền | 9.000 × 2.500đ = 22.500.000đ ÷ 610 ≈ 36.885đ | ≤ 1.000đ / 1.000–36.000đ / > 36.000đ | TỰ TÍNH | G2 · trễ 1 tháng | ĐỎ |
| KẾT QUẢ | G1 | LTV / CAC | Cần O2 thật, chưa tính được | ≥ 3 / 1,5–3 / < 1,5 | TỰ TÍNH | (kết quả) | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC | 420.000 ÷ (99.000 − 28.000 − 36.885) = 420.000 ÷ 34.115 ≈ 12,3 tháng (tạm dùng CAC 420.000đ của Khối 1 vì Khối 2 chưa có chi quảng cáo tháng) | ≤ 6 / 6–12 / > 12 tháng | TỰ TÍNH | (kết quả) | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. ⏹ L1: NẾU rơi > 2,7%/tuần sau W4 TRONG 2 đợt liên tiếp VÀ mỗi đợt ≥ 200 tài khoản THÌ dừng toàn bộ quảng cáo 3 tuần, dồn 2 người sửa 7 ngày đầu (nối lịch, nhắc cuộc họp thứ hai) KHÔNG THÌ không tăng ngân sách quảng cáo để bù người rơi.
2. L3: NẾU chi phí AI nhóm 10% dùng nặng > 0,65 × giá (64.000đ) TRONG 2 tháng liên tiếp VÀ nhóm ≥ 30 người THÌ đặt trần mức dùng gói 99.000đ, mở gói Pro 159.000đ KHÔNG THÌ không tăng giá gói 99.000đ cho tất cả.
3. ⏹ O3: NẾU chi phí AI người miễn phí > 36.000đ mỗi người trả tiền TRONG 1 tháng đã chốt hoá đơn VÀ ≥ 1.000 tài khoản miễn phí hoạt động THÌ cắt trần gói miễn phí từ 3 xuống 1 cuộc họp/tháng (≤ 30 phút) KHÔNG THÌ không đóng hẳn gói miễn phí, không tăng giá để bù.
4. O1: NẾU đăng ký → trả tiền < 5% TRONG 2 đợt tháng liên tiếp VÀ mỗi đợt ≥ 1.000 đăng ký THÌ dời màn hình nâng cấp về lúc chạm trần, gọi 20 người chạm trần mà không trả KHÔNG THÌ không giảm giá dưới 99.000đ, không phát mã giảm giá đại trà.
5. O2: NẾU huỷ > 11,3%/tháng TRONG 2 tháng liên tiếp VÀ ≥ 300 người trả tiền đầu tháng THÌ gọi 20 người vừa huỷ, sửa lý do số 1 trong 2 tuần KHÔNG THÌ không tặng tháng miễn phí hay giảm giá để níu người đang huỷ.

- GUARDRAIL: Khi đẩy O1 hoặc số đăng ký bằng quảng cáo, L1 của đợt mới không được vượt 2,7%/tuần và L3 không được vượt 0,65; khi chạy Luật 3, L2 của 2 đợt sau không được thấp hơn đợt trước khi cắt quá 5 điểm % (quá thì hoàn tác trần về 2 cuộc họp).
- LUẬT CHẠY ĐẦU TIÊN: Luật 3 ⏹ (O3), vì Khối 2 có 9.000 người miễn phí × 2.500đ = 22,5 triệu đồng chi phí AI ÷ 610 người trả tiền ≈ 36.885đ, vượt ngưỡng đỏ 36.000đ ngay trong tháng đầu (đủ khung 1 tháng, và 9.000 ≥ 1.000 tài khoản). Luật 1 chưa chạy dù L1 đỏ: mới 1 đợt (đợt 3, 19,4%/tuần) vượt 2,7%, đợt 2 chỉ 2,0%; đợt 4 vượt nữa thì Luật 1 chạy. Luật 2 chưa chạy: L3 đỏ mới 1 tháng, luật cần 2.

## Cổng 90 ngày

Tính từ 14/12/2026: ngày 30 = 13/01/2027, ngày 60 = 12/02/2027, ngày 90 = 14/03/2027.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 · Kích hoạt ngày đầu (cổng học: "dùng được ngay" là gì, mốc bao nhiêu) | Có mốc L2 đo trên 2 đợt tuần liên tiếp, mỗi đợt ≥ 1.000 đăng ký, hai đợt chênh nhau ≤ 5 điểm % | File `L2-baseline.csv` xuất từ bảng sự kiện `minutes_created` theo định nghĩa đã chốt ở `2-metrics.csv` (lọc demo, cuộc dưới 5 phút) | FIX: sửa gắn sự kiện, tách biên bản demo khỏi biên bản thật, đo lại 2 đợt trong 30 ngày |
| Ngày 60 | L1 · Độ phẳng đường giữ chân sau W4 | ≤ 2,7%/tuần ở 2 đợt liên tiếp gần nhất, mỗi đợt ≥ 200 tài khoản | Bảng `cohort_retention` chụp mỗi thứ Hai (R(W0)…R(W7) từng đợt) và truy vấn L1 lưu trong repo phân tích | FIX (một lần duy nhất cho L1): giữ quảng cáo ở mức tối thiểu, 30 ngày chỉ sửa 7 ngày đầu (nối lịch, nhắc cuộc họp thứ hai) |
| Ngày 90 | G2 · Thời gian hoàn vốn CAC | ≤ 12 tháng (hết đỏ) tính trên tháng 02/2027 | Báo cáo lãi gộp tháng 02/2027: hoá đơn nhà cung cấp mô hình tách theo gói miễn phí / trả tiền + báo cáo cổng thanh toán + báo cáo chi quảng cáo | PIVOT: đổi người trả tiền sang công ty (bán theo ghế cho đội nhóm, như lối ra ELSA / Grammarly trong deck), giữ nguyên sản phẩm |

- KILL CRITERIA: Nếu tới 14/03/2027 L1 của 2 đợt gần nhất vẫn > 2,7%/tuần sau khi đã dùng FIX ở cổng ngày 60, thì KILL kênh B2C tự trả tiền: dừng 100% chi quảng cáo kéo người dùng cá nhân và chuyển đội sang thử bán cho công ty.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Kích hoạt ngày đầu | Đã có số thô 34% nhưng chưa có mốc: đo 2 đợt tuần theo định nghĩa chặt (lọc biên bản demo, cuộc ghi dưới 5 phút, tạo sau 24 giờ); số thô 34% có thể đang đếm cả biên bản demo | 28/12/2026 |
| O2 · Tỷ lệ huỷ gói tháng | Webhook gia hạn / huỷ / thanh toán thất bại từ cổng thanh toán vào bảng `subscription_events`, và một kỳ gia hạn trọn vẹn của lứa 610 người trả tiền đầu tiên; kiểm luôn giả định "người ngừng ghi biên bản thì huỷ" mà L1 dựa vào | 14/01/2027 |
| G1 · LTV / CAC | O2 thật của ít nhất 2 kỳ gia hạn, cộng O3 sau khi Luật 3 chạy | 14/02/2027 |
| G2 · CAC tháng (dùng trong G1, G2) | Chi quảng cáo theo tháng từ tài khoản quảng cáo, cộng mã chiến dịch gắn vào mỗi người trả tiền mới để đếm đúng "người trả tiền mới đến từ quảng cáo"; có rồi thì O1 tụt sẽ hiện ngay ở G2 | 14/01/2027 |
| L3 · Chi phí AI nhóm dùng nặng (bản tuần) | Hiện chỉ có số tháng của Khối 1; cần gắn `user_id` vào log gọi mô hình (phút ghi âm, token) để tính theo tuần và xếp hạng đúng nhóm 10% | 28/12/2026 |
