# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

## Số dùng để suy ngưỡng (Khối 1 · bài A · Keeply)

| Mục | Số (Khối 1) |
|---|---|
| Giá gói tháng | 99.000đ |
| Chi phí AI trung bình mỗi người trả tiền | 28.000đ/tháng |
| Chi phí AI của 10% người trả tiền dùng nặng nhất | 85.000đ/tháng mỗi người |
| Chi phí AI mỗi người dùng miễn phí | 2.500đ/tháng |
| CAC (quảng cáo) mỗi người trả tiền | 420.000đ |
| Mục tiêu công ty | LTV/CAC ≥ 3 · hoàn vốn CAC ≤ 6 tháng |

Nguyên tắc chung cho các ngưỡng TỰ TÍNH: **Xanh = đạt đúng mục tiêu Khối 1** (LTV/CAC ≥ 3 hoặc hoàn vốn ≤ 6 tháng); **Đỏ = trượt quá một nửa mục tiêu** (LTV/CAC < 1,5 hoặc hoàn vốn > 12 tháng, gấp đôi mục tiêu). Ở mức đỏ, mỗi người trả tiền chỉ còn đem về ≤ 1,5 × 420.000đ = 630.000đ lãi gộp, tức ≤ 210.000đ sau khi trừ CAC để gánh toàn bộ lương, hạ tầng, phí cổng thanh toán: không còn là chuyện tinh chỉnh quảng cáo nữa. Khối 1 chưa có phí cổng thanh toán và thuế, nên mọi ngưỡng dưới đây đều **lạc quan** (thật sự cần chặt hơn một chút).

## Bảng ngưỡng

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Độ phẳng đường giữ chân sau W4 (rơi tương đối mỗi tuần) | ≤ 1,3%/tuần | 1,3–2,7%/tuần | > 2,7%/tuần | TỰ TÍNH: xem phép tính L1 · Khối 1: giá 99.000đ, chi phí AI 28.000đ, CAC 420.000đ | Rơi 1,3%/tuần ≈ huỷ 5,6%/tháng là mức tối đa để LTV/CAC còn ≥ 3; rơi quá 2,7%/tuần ≈ huỷ 11,3%/tháng thì LTV/CAC < 1,5, tức đường cong không "phẳng" theo nghĩa kinh tế dù nhìn bằng mắt có vẻ chậm lại. |
| L2 | Kích hoạt ngày đầu | ≥ mốc (chưa có mốc) | từ mốc − 5 điểm % tới mốc (chưa có mốc) | < mốc − 5 điểm % (chưa có mốc) | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Deck ghi rõ chỉ số này không có chuẩn ngành, và mốc 30% trong slide là ví dụ chứ không phải số của Keeply; biên độ 5 điểm % lấy từ nhiễu mẫu: với đợt ≥ 1.000 đăng ký và tỷ lệ quanh 30%, sai số 95% là ±1,96 × √(0,3 × 0,7 ÷ 1.000) ≈ ±2,8 điểm %, nên rơi quá 5 điểm % là thay đổi thật chứ không phải đợt xui. |
| L3 | Chi phí AI nhóm 10% người trả tiền dùng nặng nhất ÷ giá gói | ≤ 0,29 (≤ 29.000đ/người/tháng) | 0,29–0,65 | > 0,65 (> 64.000đ/người/tháng) | TỰ TÍNH: xem phép tính L3 · Khối 1: 85.000đ/người dùng nặng | Ở 0,29 một người dùng nặng vẫn tự hoàn vốn CAC trong 6 tháng như mục tiêu; quá 0,65 thì chính người đó mất hơn 12 tháng mới trả lại CAC, tức nhóm "trung thành nhất" lại là nhóm lỗ (con số trùng khớp gần đúng mức 0,3 / 0,6 trong bộ chỉ số B2C của deck, nhưng ở đây được tính ra từ Khối 1). |
| O1 | Đăng ký → trả tiền trong 30 ngày | > 8,5% | 5–8,5% | < 5% | NGÀNH: RevenueCat, State of Subscription Apps 2026 (03/2026), trung vị dùng thử → trả tiền app có AI 8,5%, app không AI 5,6%; mức đèn theo slide "Bộ chỉ số B2C" deck Day 27 · kiểm tra 14/12/2026 | Xanh nghĩa là hơn trung vị app AI; dưới 5% là thua cả trung vị app không AI, tức tính năng AI không tạo ra lý do trả tiền (lưu ý: RevenueCat đo dùng thử có hạn còn Keeply là gói miễn phí, nên số của Keeply dễ thấp hơn: đây là mức sàn, không phải mục tiêu). |
| O2 | Tỷ lệ huỷ gói tháng của người trả tiền | ≤ 5,6%/tháng | 5,6–11,3%/tháng | > 11,3%/tháng | TỰ TÍNH: xem phép tính O2 · Khối 1: lãi gộp 71.000đ/người/tháng, CAC 420.000đ | 5,6%/tháng là mức huỷ tối đa để một người sống đủ 17,7 tháng và đem về 3 × CAC lãi gộp; trên 11,3% thì LTV/CAC < 1,5 (so sánh: 5,6%/tháng ≈ còn 50% sau 12 tháng, cao hơn hẳn trung vị 21,1% của app AI theo RevenueCat 03/2026, nên mục tiêu Khối 1 vốn đã đòi giữ chân giỏi hơn ngành). |
| O3 | Chi phí AI người miễn phí trên mỗi người trả tiền | ≤ 1.000đ | 1.000–36.000đ | > 36.000đ | TỰ TÍNH: xem phép tính O3 · Khối 1: 2.500đ/người miễn phí, 28.000đ/người trả tiền | Với giá 99.000đ và chi phí AI 28.000đ, hoàn vốn ≤ 6 tháng chỉ chừa 1.000đ (≈ 0,4 người miễn phí cho mỗi người trả tiền); quá 36.000đ (≈ 14,4 người miễn phí cho mỗi người trả tiền) thì hoàn vốn vượt 12 tháng: gói miễn phí đang ăn hết lãi của gói trả tiền. |
| G1 | LTV / CAC | ≥ 3 | 1,5–3 | < 1,5 | TỰ TÍNH: xem phép tính G1 · Khối 1: mục tiêu LTV/CAC ≥ 3 | Xanh là đúng mục tiêu công ty trong Khối 1; dưới 1,5 thì mỗi người trả tiền chỉ còn ≤ 210.000đ lãi gộp sau CAC cho toàn bộ chi phí cố định, không đủ nuôi công ty. |
| G2 | Thời gian hoàn vốn CAC | ≤ 6 tháng | 6–12 tháng | > 12 tháng | TỰ TÍNH: xem phép tính G2 · Khối 1: mục tiêu hoàn vốn ≤ 6 tháng | Xanh là mục tiêu Khối 1; đỏ là gấp đôi mục tiêu và cũng là mức "< 12 tháng" trong bộ chỉ số B2C của deck, quá mức này thì tiền quảng cáo bỏ ra năm nay không quay về trong năm nay. |

## Phép tính TỰ TÍNH

Mỗi phép tính đã bấm lại bằng máy (script Python, xem AI log). Ký hiệu: m = lãi gộp mỗi người trả tiền mỗi tháng.

### L1

Suy từ mục tiêu LTV/CAC ≥ 3 ra tốc độ rơi mỗi tuần mà đường giữ chân được phép có sau W4.

- m = giá − chi phí AI trung bình = 99.000 − 28.000 = 71.000đ/tháng
- LTV cần cho xanh = 3 × CAC = 3 × 420.000 = 1.260.000đ
- Số tháng sống cần = 1.260.000 ÷ 71.000 ≈ 17,75 tháng → huỷ tối đa mỗi tháng = 1 ÷ 17,75 ≈ 5,63%
- Quy ra tuần (1 tháng = 52 ÷ 12 ≈ 4,33 tuần): 1 − (1 − 0,0563)^(12/52) ≈ 1 − 0,9867 ≈ 1,33%/tuần → **Xanh ≤ 1,3%/tuần**
- LTV cho mức đỏ = 1,5 × 420.000 = 630.000đ → số tháng = 630.000 ÷ 71.000 ≈ 8,87 → huỷ = 1 ÷ 8,87 ≈ 11,27%/tháng
- Quy ra tuần: 1 − (1 − 0,1127)^(12/52) ≈ 1 − 0,9728 ≈ 2,72%/tuần → **Đỏ > 2,7%/tuần**
- Giả định cần ghi rõ: người trả tiền rời theo cùng nhịp với người của đợt ngừng ghi biên bản (người không còn họp với Keeply thì sẽ huỷ ở kỳ gia hạn). Giả định này được kiểm khi O2 có số thật (xem mục "Chưa đo được" ở dashboard).

### L3

Suy từ mục tiêu hoàn vốn: một người dùng nặng phải tự trả lại CAC của chính mình.

- Hoàn vốn ≤ 6 tháng → m ≥ 420.000 ÷ 6 = 70.000đ → chi phí AI ≤ 99.000 − 70.000 = 29.000đ → tỷ lệ = 29.000 ÷ 99.000 ≈ 0,29 → **Xanh ≤ 0,29**
- Hoàn vốn ≤ 12 tháng → m ≥ 420.000 ÷ 12 = 35.000đ → chi phí AI ≤ 99.000 − 35.000 = 64.000đ → tỷ lệ = 64.000 ÷ 99.000 ≈ 0,65 → **Đỏ > 0,65**
- Đối chiếu Khối 1 (số có trước khi mở Khối 2): 85.000 ÷ 99.000 ≈ 0,86; người dùng nặng hoàn vốn sau 420.000 ÷ (99.000 − 85.000) = 30 tháng. Nhóm 10% này chiếm 0,1 × 85.000 = 8.500đ trong 28.000đ trung bình ≈ 30% tổng chi phí AI của người trả tiền.

### O2

Cùng chuỗi tính với L1, nhưng đo trực tiếp trên người trả tiền theo tháng.

- m = 99.000 − 28.000 = 71.000đ
- Xanh: LTV ≥ 3 × 420.000 = 1.260.000đ → số tháng ≥ 1.260.000 ÷ 71.000 ≈ 17,75 → huỷ ≤ 1 ÷ 17,75 ≈ 5,6%/tháng
- Đỏ: LTV < 1,5 × 420.000 = 630.000đ → số tháng < 630.000 ÷ 71.000 ≈ 8,87 → huỷ > 1 ÷ 8,87 ≈ 11,3%/tháng
- Đối chiếu ngành: còn lại sau 12 tháng ở mức xanh = (1 − 0,056)^12 ≈ 0,50 (50%); ở mức đỏ = (1 − 0,113)^12 ≈ 0,24 (24%), sát trung vị 21,1% của app AI (RevenueCat 03/2026). Tức là "bằng ngành" vẫn là đỏ với kinh tế đơn vị của Keeply.

### O3

Suy từ mục tiêu hoàn vốn: người trả tiền còn gánh được bao nhiêu tiền AI cho người miễn phí.

- Hoàn vốn ≤ 6 tháng → tổng chi phí AI mỗi người trả tiền ≤ 99.000 − 420.000 ÷ 6 = 99.000 − 70.000 = 29.000đ
- Phần dành cho người miễn phí = 29.000 − 28.000 = 1.000đ → **Xanh ≤ 1.000đ** (≈ 1.000 ÷ 2.500 = 0,4 người miễn phí cho mỗi người trả tiền)
- Hoàn vốn ≤ 12 tháng → tổng chi phí AI ≤ 99.000 − 420.000 ÷ 12 = 99.000 − 35.000 = 64.000đ
- Phần dành cho người miễn phí = 64.000 − 28.000 = 36.000đ → **Đỏ > 36.000đ** (≈ 36.000 ÷ 2.500 = 14,4 người miễn phí cho mỗi người trả tiền)
- Kết luận đọc được ngay từ Khối 1: với gói miễn phí 3 cuộc họp/tháng, mục tiêu hoàn vốn ≤ 6 tháng gần như không đạt được; vùng vàng rộng là vì thế, và luật xử lý tập trung vào vạch đỏ.

### G1

- LTV = m × số tháng sống = m ÷ huỷ tháng; G1 = LTV ÷ CAC
- Xanh: mục tiêu Khối 1, LTV/CAC ≥ 3 → LTV ≥ 3 × 420.000 = 1.260.000đ
- Đỏ: < 1,5 → LTV < 1,5 × 420.000 = 630.000đ → lãi gộp còn lại sau CAC < 630.000 − 420.000 = 210.000đ mỗi người cho mọi chi phí cố định
- Kiểm tra chéo với O2: ở huỷ 5,6%/tháng, LTV = 71.000 ÷ 0,0563 ≈ 1.260.000đ → 1.260.000 ÷ 420.000 = 3,0 ✓

### G2

- G2 = CAC ÷ m, chưa tính huỷ (đúng cách Khối 1 đặt mục tiêu "hoàn vốn CAC ≤ 6 tháng")
- Xanh: ≤ 6 tháng (mục tiêu Khối 1) ↔ m ≥ 420.000 ÷ 6 = 70.000đ
- Đỏ: > 12 tháng = 2 × 6 ↔ m < 420.000 ÷ 12 = 35.000đ
- Khối 1, chưa tính người miễn phí: 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,9 tháng, chỉ dư 0,1 tháng so với mục tiêu
- Ghi chú: nếu tính cả huỷ, hoàn vốn ≤ 6 tháng đòi huỷ ≤ khoảng 0,5%/tháng (71.000 × [1 − (1 − 0,005)^6] ÷ 0,005 ≈ 420.700đ ≥ 420.000đ). Mục tiêu 6 tháng của Khối 1 vì vậy rất căng; tôi giữ cách tính không có huỷ để khớp mục tiêu công ty, và để O2 / G1 bắt phần huỷ.
