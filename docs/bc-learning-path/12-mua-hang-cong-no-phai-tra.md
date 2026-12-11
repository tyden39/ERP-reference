# Bài 12: Mua hàng và công nợ phải trả (Source to pay 75)

[← Lộ trình](README.md) · Trước: [Bài 11](11-ton-kho-co-ban.md) · Tiếp: [Bài 13](13-ban-hang-cong-no-phai-thu.md)

## Mục tiêu

- Sau bài này bạn tạo được nhà cung cấp (vendor) với đủ posting group và điều khoản thanh toán.
- Sau bài này bạn đi trọn chuỗi chứng từ mua: **Purchase Quotes** (báo giá mua) → **Purchase Orders** (đơn mua) → **Release** → post *Receive*, *Invoice* hoặc *Receive and Invoice*, kể cả nhận hàng từng phần.
- Sau bài này bạn ghi được hóa đơn mua trực tiếp, phân bổ chi phí vận chuyển vào giá nhập kho bằng item charge, và trả hàng cho nhà cung cấp.
- Sau bài này bạn trả tiền nhà cung cấp bằng **Payment Journals**, dùng **Suggest Vendor Payments**, áp trừ (apply) và bỏ áp trừ (unapply) công nợ.
- Sau bài này bạn đọc được dấu vết của một lần mua trên sổ cái, sổ chi tiết nhà cung cấp và sổ kho.

## Cần biết trước

Học xong [Bài 10](10-tai-chinh-co-ban.md): đã có các posting group `NOIDIA` (general business, VAT business, vendor), `NVL`, `VAT10`, ngân hàng `NH-VCB`, và khoảng ngày được ghi sổ bao tháng 11–12/2026. Học xong [Bài 11](11-ton-kho-co-ban.md): đã có kho `NM1`, nhóm tồn kho, ĐVT và các mã NVL, bao bì. Trường **Vendor No.** trên thẻ hàng đang để trống, sẽ điền ở bài này.

> **Trên CRONUS USA (bản US).** Bảng tiền trong bài có cột VAT 10%. Trên bản US không có VAT; nếu khách và NCC để trống **Tax Area Code** thì chứng từ không tính thuế, tổng tiền bằng số trước thuế. Các bước còn lại làm y như bài.

## Khái niệm

### Nghiệp vụ mua và cách BC chia chứng từ

Ở nhà máy sữa bột, phòng mua xin báo giá, đặt đơn, kho nhận hàng, kế toán nhận hóa đơn đỏ của nhà cung cấp (NCC) rồi trả tiền theo hạn. Mỗi bước có thể lệch nhau về thời gian và số lượng: NCC giao thiếu, hóa đơn về sau hàng, trả lại hàng lỗi. BC theo dõi việc này bằng một chứng từ đang mở (đơn mua) và nhiều chứng từ đã post sinh ra từ nó.

| Chứng từ | Trang | Khi nào dùng | Có post không |
|---|---|---|---|
| Báo giá mua | **Purchase Quotes** | Xin giá. **Make Order** biến báo giá thành đơn mua và xóa báo giá; số báo giá lưu ở trường **Quote No.** | Không |
| Đơn mua | **Purchase Orders** | Cần nhận từng phần, hoặc hàng về trước hóa đơn | Post nhiều lần |
| Hóa đơn mua trực tiếp | **Purchase Invoices** | Nhận hàng và hóa đơn cùng lúc, không cần theo dõi giao từng phần | Một lần |
| Phiếu nhập đã post | Posted Purchase Receipts (Learn gọi là **Purchase Receipts**, bảng `Purch. Rcpt. Header`) | Kết quả của *Receive* | Đã post |
| Hóa đơn mua đã post | **Posted Purchase Invoices** (bảng `Purch. Inv. Header`) | Kết quả của *Invoice* | Đã post |
| Đơn trả hàng | **Purchase Return Orders** | Trả hàng vật lý cho NCC | Post nhiều lần |
| Giảm trừ / trả hàng | **Purchase Credit Memos** | Ghi giảm công nợ, có hoặc không trả hàng | Một lần |

Không chuyển thẳng báo giá thành hóa đơn được; phải qua đơn mua. Không ghi hóa đơn cho phần chưa nhận, trừ khi post *Receive and Invoice* cùng lúc.

### Trạng thái và các lựa chọn post

Trường **Status** của đơn mua: *Open* (đang sửa) và *Released* (đã chốt, đưa vào tính khả dụng tồn kho từ ngày dự kiến nhận). **Reopen** đưa về *Open* để sửa. Khi bật duyệt hoặc trả trước sẽ có thêm trạng thái như *Pending Prepayment* (học ở [Bài 34](34-quan-tri-he-thong.md)).

Khi bấm **Post** trên đơn mua, hộp thoại hỏi *Receive*, *Invoice* hay *Receive and Invoice*. Quản trị có thể ép chính sách cho từng người bằng trường **Purch. Invoice Posting Policy** trên **User Setup**: *Allowed* (mặc định, được chọn), *Prohibited* (chỉ được *Receive*), *Mandatory* (chỉ được *Receive and Invoice*). Số lượng từng lần post lấy từ **Qty. to Receive** và **Qty. to Invoice** trên dòng.

**Vendor Invoice No.** là số hóa đơn của NCC. Nó bắt buộc khi **Ext. Doc. No. Mandatory** được bật trên **Purchases & Payables Setup**; điền **Vendor Order No.** không thay được.

```mermaid
sequenceDiagram
  participant MH as Mua hàng
  participant BC as Business Central
  participant NCC as NCC (V-NLC, V-VICHAT, V-BAOBI)
  participant KHO as Kho NM1
  participant KT as Kế toán phải trả
  MH->>BC: Purchase Quote V-BAOBI
  BC-->>MH: Make Order, Purchase Order
  MH->>BC: Release (Status Released)
  BC-->>NCC: Gửi đơn mua
  NCC->>KHO: Giao hàng
  KHO->>BC: Post Receive (Qty. to Receive)
  BC-->>KHO: Posted receipt, Item Ledger Entry
  NCC->>KT: Hóa đơn GTGT
  KT->>BC: Post Invoice (Vendor Invoice No.)
  BC-->>KT: Posted Purchase Invoice, Vendor Ledger Entry, G/L Entry
  KT->>BC: Payment Journals, Suggest Vendor Payments, Post
  BC-->>NCC: Tiền về, công nợ đóng (Open = No)
```

### Nhà cung cấp và posting group

Trên **Vendor Card**, ba trường quyết định hạch toán: **Gen. Bus. Posting Group** (cùng với nhóm của hàng chọn ra tài khoản mua trong **General Posting Setup**), **VAT Bus. Posting Group** (chọn thuế suất trong **VAT Posting Setup**), **Vendor Posting Group** (chọn **Payables Account**, tài khoản phải trả ~ 331). Ngoài ra **Payment Terms Code** tính ngày đến hạn, **Payment Method Code** cho cách trả, **Priority** dùng khi gợi ý thanh toán, **Prepayment %** cho trả trước, **Blocked** (giá trị *All* chặn mọi giao dịch, *Payment* chỉ chặn trả tiền).

### Item charge: chi phí mua cộng vào giá nhập

Phí vận chuyển, bốc xếp, bảo hiểm hàng mua là một phần giá gốc hàng tồn kho (theo chuẩn mực kế toán Việt Nam cũng vậy). BC ghi chúng bằng dòng có **Type** = *Charge (Item)*, rồi phân bổ vào các dòng phiếu nhập qua trang **Item Charge Assignment**. Việc post **không** tạo dòng sổ kho mới mà tạo thêm `Value Entry` gắn vào `Item Ledger Entry` của lần nhập gốc, nên **Cost Amount (Actual)** của lần nhập tăng lên. Cách chia (**Suggest Item Charge Assignment**): *Equally*, *By Amount*, *By Weight*, *By Volume*.

### Trả trước cho NCC (giới thiệu)

Khi NCC đòi đặt cọc, nhập **Prepayment %** trên FastTab **Prepayment** của đơn mua (mặc định lấy từ thẻ NCC), rồi **Prepayment** > **Post Prepayment Invoice**. Tài khoản trả trước lấy từ **Purch. Prepayments Account** trên **General Posting Setup**. Đơn có thể ở trạng thái *Pending Prepayment* cho đến khi khoản trả trước được thanh toán. Bài này chỉ giới thiệu, không làm bài tập.

## Thực hành trên Business Central

Đơn giá và số lượng lấy từ ví dụ xuyên suốt: mua đủ nguyên vật liệu cho 10.000 lon SP-800. Đơn giá chưa gồm VAT, VAT 10%.

| NCC | Dòng | Trước thuế (đ) | VAT (đ) | Tổng (đ) |
|---|---|---:|---:|---:|
| `V-NLC` | SMP 4.000 kg x 204.000; BEO 2.000 kg x 210.000; LAC 1.680 kg x 50.000 | 1.320.000.000 | 132.000.000 | 1.452.000.000 |
| `V-VICHAT` | VIT-D3 1,6 kg x 2.000.000; VIT-MIX 30,4 kg x 1.500.000; KHOANG 128 kg x 250.000; DHA 32 kg x 2.900.000; MALTO 128 kg x 50.000 | 180.000.000 | 18.000.000 | 198.000.000 |
| `V-BAOBI` | LON 10.000 x 20.000; NAP 10.000 x 3.000; MUONG 10.000 x 2.000; NHAN 10.000 x 2.915; THUNG 834 x 25.000 | 300.000.000 | 30.000.000 | 330.000.000 |

### Bài tập 1: Điều khoản thanh toán và ba nhà cung cấp

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo điều khoản 30 ngày | Tìm (Alt+Q) "Payment Terms" (các trường lấy theo bảng `Payment Terms`) | **Code**: `30N`; **Due Date Calculation**: `30D`; **Description**: Thanh toán 30 ngày | Dùng lại ở Bài 13 |
| 2 | Tạo NCC | Tìm "Vendors" > **New**. Nếu có nhiều template, trang **Select a template for a new vendor** mở ra, chọn một template rồi **OK** | **No.**: `V-NLC`; **Name**: Công ty Nguyên liệu chính | **Vendor Card** mới, vài trường đã điền từ template |
| 3 | Sửa nhóm hạch toán | **Vendor Card** `V-NLC` | **Gen. Bus. Posting Group**: `NOIDIA`; **VAT Bus. Posting Group**: `NOIDIA`; **Vendor Posting Group**: `NOIDIA`; **Payment Terms Code**: `30N` | Template có thể điền mã CRONUS; ghi đè bằng mã của ta |
| 4 | Lưu làm template | **Vendor Card** > **Save as Template** | Đặt tên template "NCC trong nước" | Lần sau tạo NCC nhanh hơn |
| 5 | Tạo hai NCC còn lại | **Vendors** > **New** > chọn template "NCC trong nước" | `V-VICHAT` Công ty Vi chất; `V-BAOBI` Công ty Bao bì | 3 NCC cùng nhóm |
| 6 | Điền NCC mặc định cho hàng | **Item Card** của 13 mã NVL, bao bì | **Vendor No.** theo bảng trên | Đề xuất mua sau này tự chọn đúng NCC |

### Bài tập 2: Báo giá mua bao bì và chuyển thành đơn mua

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo báo giá | Tìm "Purchase Quotes" > **New** | **Vendor Name**: `V-BAOBI`; dòng **Type** *Item*, **No.** LON/NAP/MUONG/NHAN 10.000, THUNG 834; **Direct Unit Cost** theo bảng | Tổng trước thuế 300.000.000 |
| 2 | Chuyển thành đơn | Mở báo giá > **Make Order** | | Báo giá biến mất. Có **Purchase Order** mới, **Quote No.** = số báo giá |
| 3 | Chỉ định kho | **Purchase Order** | **Location Code**: `NM1` ở header (đổ xuống các dòng); **Posting Date** sẽ đặt khi post | |
| 4 | Chốt đơn | **Release** | | **Status** = *Released* |

### Bài tập 3: Đơn mua nguyên liệu chính, nhận trước, hóa đơn sau

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo đơn | Tìm "Purchase Orders" > **New** | **Vendor Name**: `V-NLC`; **Location Code**: `NM1`; dòng SMP 4.000, BEO 2.000, LAC 1.680 với giá theo bảng | Tổng 1.320.000.000, VAT 132.000.000 |
| 2 | Release | **Release** | | *Released* |
| 3 | Nhận hàng 13/11 | **Post** > *Receive* | **Posting Date**: 13/11/2026; **Qty. to Receive** mặc định bằng **Quantity** | Phiếu nhập đã post. Trên dòng: **Quantity Received** = **Quantity** |
| 4 | Xem trước hóa đơn | **Preview Posting** | **Posting Date**: 14/11/2026; **Vendor Invoice No.**: `0000602` | Thấy trước bút toán Nợ mua hàng, Nợ VAT, Có phải trả |
| 5 | Ghi hóa đơn 14/11 | **Post** > *Invoice* | | Đơn đã nhận và lập hóa đơn đủ nên rời khỏi danh sách **Purchase Orders**. Có **Posted Purchase Invoice** |

### Bài tập 4: Nhận từng phần và ghi hóa đơn gộp

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | NCC giao thiếu thùng | Đơn mua `V-BAOBI` (Bài tập 2) | Dòng THUNG: **Qty. to Receive** = 800 | Các dòng khác giữ nguyên số lượng đủ |
| 2 | Nhận đợt 1 | **Post** > *Receive*, ngày 13/11/2026 | | Dòng THUNG còn 34 chưa nhận |
| 3 | Nhận đợt 2 | **Post** > *Receive*, ngày 15/11/2026 | **Qty. to Receive** THUNG = 34 | Hai phiếu nhập đã post cho cùng một đơn |
| 4 | Hóa đơn gộp | **Post** > *Invoice*, ngày 15/11/2026, **Vendor Invoice No.**: `0000603` | **Qty. to Invoice** tự bằng số đã nhận chưa lập hóa đơn | Một hóa đơn 330.000.000 cho hai lần nhận |

### Bài tập 5: Vi chất, nhận và ghi hóa đơn một lần

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo đơn | **Purchase Orders** > **New** | `V-VICHAT`, `NM1`, 5 dòng vi chất theo bảng | Tổng 180.000.000 |
| 2 | Post một lần | **Release** > **Post** > *Receive and Invoice*, ngày 11/11/2026, **Vendor Invoice No.**: `0000601` | | Cùng lúc có phiếu nhập và hóa đơn đã post |

### Bài tập 6: Hóa đơn vận chuyển phân bổ vào giá nhập (item charge)

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo mã chi phí | Tìm "Item Charges" > **New** | `VC-MUA` Phí vận chuyển hàng mua; **Gen. Prod. Posting Group**: `NVL`; **VAT Prod. Posting Group**: `VAT10` | |
| 2 | Hóa đơn mua trực tiếp | Tìm "Purchase Invoices" > **New** | **Vendor Name**: `V-NLC`; **Vendor Invoice No.**: `0000610`; **Posting Date**: 15/11/2026; dòng **Type** *Charge (Item)*, **No.** `VC-MUA`, **Quantity** 1, **Direct Unit Cost** 6.600.000 | Tổng 6.600.000 + VAT 660.000 |
| 3 | Gắn vào phiếu nhập | Tab **Lines** > **Item Charge Assignment** > **Get Receipt Lines** | Trên **Purch. Receipt Lines** chọn 3 dòng phiếu nhập của `V-NLC` ngày 13/11 > **OK** | 3 dòng hiện trên **Item Charge Assignment** |
| 4 | Chia theo giá trị | **Suggest Item Charge Assignment** > *By Amount* | | SMP 4.080.000, BEO 2.100.000, LAC 420.000. **Qty. to Assign** hết màu đỏ |
| 5 | Ghi sổ | **Post** | | Giá vốn SMP thành 205.020 đ/kg (4.000 kg) |

### Bài tập 7: Trả 10 kg bột béo bị ẩm

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Chuẩn bị lý do trả | Tìm "Return Reasons" (tên trang *chưa kiểm trên Learn*) | `AM` Hàng bị ẩm | |
| 2 | Tạo đơn trả | Tìm "Purchase Return Orders" > **New** | **Vendor Name**: `V-NLC` | |
| 3 | Lấy dòng từ hóa đơn cũ | **Get Posted Document Lines to Reverse** | Chọn dòng BEO của hóa đơn `0000602`; sửa **Quantity** = 10; **Return Reason Code**: `AM` | Dòng mang **Appl.-to Item Entry** trỏ về lần nhập gốc, để hoàn đúng giá vốn |
| 4 | Ghi sổ | **Post**, ngày 20/11/2026 (các lựa chọn ship/invoice trên đơn trả *chưa kiểm trên Learn*; chọn phương án vừa xuất trả vừa lập chứng từ giảm trừ) | | Phiếu xuất trả và **Posted Purchase Credit Memo** 2.100.000 + VAT 210.000 |
| 5 | Áp vào hóa đơn | Nếu chưa tự áp: mở credit memo đã post hoặc sổ chi tiết NCC > **Apply Entries** | | Hóa đơn `0000602` còn 1.449.690.000 |

Nếu hóa đơn còn chưa trả và sai toàn bộ, Learn cho phép **Correct** hoặc **Cancel** ngay trên hóa đơn đã post (tự sinh credit memo đảo). Hai action này không hỗ trợ trả một phần, nên trường hợp 10 kg phải dùng đơn trả hoặc **Create Corrective Credit Memo**. Bật **Exact Cost Reversing Mandatory** trên **Purchases & Payables Setup** để buộc mọi dòng trả phải trỏ về lần nhập gốc.

### Bài tập 8: Trả tiền nhà cung cấp

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Trả `V-VICHAT` đúng hạn | Tìm "Payment Journals" | **Posting Date**: 11/12/2026; **Document Type**: *Payment*; **Account Type**: *Vendor*; **Account No.**: `V-VICHAT`; **Bal. Account Type**: *Bank Account*; **Bal. Account No.**: `NH-VCB` | |
| 2 | Chọn hóa đơn | Ô **Applies-to Doc. No.** > trang **Apply Vendor Entries** > chọn hóa đơn `0000601` > **OK** | **Amount** tự điền 198.000.000 | Có **Due Date** của hóa đơn |
| 3 | Ghi sổ | **Preview Posting** > **Post** | | Hóa đơn `0000601` đóng |
| 4 | Gợi ý trả phần còn lại | **Payment Journals** > **Suggest Vendor Payments** | Ngày trả 15/12/2026, lọc **Vendor** `V-NLC`, `V-BAOBI`; tên trường hạn trả và ngày ghi sổ trên trang yêu cầu *chưa kiểm trên Learn*, di chuột lên trường để đọc mô tả | Các dòng trả đã gắn sẵn hóa đơn. Xem **Batch Total (LCY)** dưới trang |
| 5 | Kiểm tra và post | **Post** | | Bút toán Nợ phải trả, Có ngân hàng |

Tổng tiền trả cho `V-NLC` = 1.449.690.000 (hóa đơn hàng sau trả lại) + 7.260.000 (hóa đơn vận chuyển) = 1.456.950.000. Tổng chi cả ba NCC: 198.000.000 + 1.456.950.000 + 330.000.000 = 1.984.950.000.

### Bài tập 9: Áp trừ và bỏ áp trừ trên sổ chi tiết

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Xem sổ chi tiết | **Vendors** > mở `V-NLC` > **Ledger Entries** | | Thấy hóa đơn, credit memo, phiếu chi; cột **Open** = No với dòng đã tất toán |
| 2 | Bỏ áp trừ phiếu chi | Chọn dòng phiếu chi > **Unapply Entries** > **Unapply** | | Hóa đơn mở lại. Nếu một bút toán có nhiều lần áp, phải bỏ lần áp **mới nhất** trước |
| 3 | Áp lại | Chọn phiếu chi > **Apply Entries** > chọn hóa đơn > **Set Applies-to ID** > **Post Application** > **OK** | **Amount to Apply** để trống thì áp tối đa | Hóa đơn đóng lại |

## Bút toán và sổ phụ

Tài khoản ghi theo vai trò; con số trong ngoặc là số TT200 tương ứng.

| Nghiệp vụ | Nợ | Có | Entry sinh ra |
|---|---|---|---|
| *Receive* (13/11, `V-NLC`) | Nếu bật **Expected Cost Posting to G/L** (**Inventory Setup**): **Inventory Account (Interim)** | **Invt. Accrual Acc. (Interim)** | `Item Ledger Entry` loại *Purchase*, `Value Entry` giá dự kiến. Không có sổ chi tiết NCC |
| *Invoice* (14/11) | **Purch. Account** (General Posting Setup `NOIDIA` x `NVL`) 1.320.000.000; **Purchase VAT Account** (~1331) 132.000.000 | **Payables Account** (Vendor Posting Group, ~331) 1.452.000.000 | `Vendor Ledger Entry`, `VAT Entry`, `G/L Entry` |
| Giá vốn nhập kho (cùng lúc khi **Automatic Cost Posting** bật) | **Inventory Account** (Inventory Posting Setup `NM1` x `NVL`, ~152) 1.320.000.000 | **Direct Cost Applied Account** (General Posting Setup) 1.320.000.000 | `Value Entry` giá thực tế |
| Phí vận chuyển (item charge) | **Purch. Account** 6.600.000; VAT 660.000; **Inventory Account** 6.600.000 | **Payables Account** 7.260.000; **Direct Cost Applied Account** 6.600.000 | `Value Entry` mới gắn vào 3 lần nhập cũ |
| Trả 10 kg BEO (credit memo) | **Payables Account** 2.310.000; **Direct Cost Applied Account** | **Purch. Credit Memo Account** 2.100.000; **Purchase VAT Account** 210.000; **Inventory Account** | `Item Ledger Entry` âm, `Vendor Ledger Entry` âm |
| Trả tiền | **Payables Account** | TK ngân hàng (`NH-VND`, ~1121) | `Vendor Ledger Entry` loại *Payment*, `Bank Account Ledger Entry`, `Detailed Vendor Ledg. Entry` cho lần áp |

Vì sao có cặp **Purch. Account** và **Direct Cost Applied Account**? BC ghi hóa đơn như một khoản "mua hàng" (giống TK 611 của phương pháp kiểm kê định kỳ), đồng thời ghi tăng kho và ghi có **Direct Cost Applied Account**. Nếu hai tài khoản trỏ cùng một số (hoặc cùng nằm trong một nhóm báo cáo), chúng triệt tiêu và kết quả cuối cùng là Nợ 152 / Có 331 như kế toán Việt Nam quen thuộc. Phần trả hàng có giá vốn hoàn theo lần nhập gốc (kể cả phần phí vận chuyển đã phân bổ), nên có thể lệch nhẹ với số tiền credit memo; chi tiết ở [Bài 20](20-gia-von-hang-ton-kho.md).

## Kiểm tra

- **Vendors** > `V-NLC`: số dư bằng 0 sau Bài tập 8. Mở **Ledger Entries** đọc đủ 4 loại dòng: hai hóa đơn, một credit memo, một phiếu chi.
- Trên **Posted Purchase Invoices**, mở hóa đơn `0000602` > **Find entries...**: thấy `G/L Entry`, `VAT Entry`, `Vendor Ledger Entry`, `Value Entry`, `Item Ledger Entry`.
- Mở `Item Ledger Entry` của lần nhập SMP > **Value Entries**: hai dòng, một dòng giá mua 816.000.000 và một dòng phí vận chuyển 4.080.000. **Cost Amount (Actual)** = 820.080.000.
- Báo cáo **Item Charges - Specification** cho thấy phí `VC-MUA` đã chia vào dòng nào.
- Trên **Purchase Orders**, đơn `V-BAOBI` không còn trong danh sách sau khi nhận và lập hóa đơn đủ.

## Điểm dễ sai

- **Post *Invoice* khi chưa nhận.** BC chặn; nếu hàng và hóa đơn về cùng lúc thì chọn *Receive and Invoice*, còn hóa đơn về trước hàng thì giữ hóa đơn chờ, đừng sửa **Qty. to Receive** cho khớp hóa đơn.
- **Nhập sai Vendor Invoice No. hoặc bỏ trống.** Đây là khóa đối chiếu với hóa đơn đỏ. Bật **Ext. Doc. No. Mandatory** ngay từ đầu.
- **Ghi phí vận chuyển vào tài khoản chi phí thay vì item charge.** Giá nhập kho thiếu phí, giá vốn hàng bán thấp, lãi gộp ảo. Phí mua hàng hóa phải qua *Charge (Item)*.
- **Trả hàng bằng credit memo trống không trỏ lần nhập.** Giá vốn trả lại tính theo giá hiện tại thay vì giá đã nhập; bật **Exact Cost Reversing Mandatory** và dùng **Get Posted Document Lines to Reverse**.
- **Bỏ áp trừ không theo thứ tự.** Một hóa đơn trả nhiều lần thì phải unapply lần mới nhất trước, nếu không BC báo lỗi.

## Liên hệ khi tự xây ERP

- Đơn mua là bảng **mở, sửa được** với các cột lũy kế (`qty_received`, `qty_invoiced`); mỗi lần post sinh một chứng từ **bất biến** (phiếu nhập, hóa đơn) có khóa ngoại về dòng đơn. Đừng lưu trạng thái bằng một cột enum duy nhất, hãy suy ra từ số lượng.
- Tách `vendor_ledger_entry` (sổ chi tiết, có `remaining_amount`, `open`) khỏi `detailed_vendor_ledger_entry` (mỗi lần áp trừ là một dòng). Unapply chỉ là ghi thêm dòng đảo, không update ngược.
- Chi phí mua phân bổ (landed cost) nên là bảng `value_entry` riêng gắn vào lần nhập gốc, không sửa giá trên dòng nhập. Như vậy giá vốn có thể điều chỉnh về sau mà sổ kho vẫn bất biến.
- Chính sách post theo người dùng (chỉ nhận, chỉ nhận kèm hóa đơn) là cấu hình phân quyền rẻ mà hiệu quả cho kiểm soát nội bộ.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `75.30.020.501` | Create vendors manually in Dynamics 365 Business Central. [75-30](../d365-bpc/75-source-to-pay/75-30-manage-supplier-relationships.md) |
| `75.35.020.300` | Create request for quotations using Dynamics 365 Business Central. [75-35](../d365-bpc/75-source-to-pay/75-35-source-and-contract-goods-and-services.md) |
| `75.40.030.901` | Create purchase order manually in Dynamics 365 Business Central. [75-40](../d365-bpc/75-source-to-pay/75-40-procure-goods-and-services.md) |
| `75.40.100.201` | Manage short receipts (backorders) in Dynamics 365 Business Central. [75-40](../d365-bpc/75-source-to-pay/75-40-procure-goods-and-services.md) |
| `75.40.070.301` | Create a Purchase order return in Dynamics 365 Business Central. [75-40](../d365-bpc/75-source-to-pay/75-40-procure-goods-and-services.md) |
| `75.50.020.301` | Record supplier invoices and perform three-way invoice matching in Dynamics 365 Business Central. [75-50](../d365-bpc/75-source-to-pay/75-50-manage-accounts-payable.md) |
| `75.50.020.401` | Record supplier invoices by and perform two-way invoice matching in Dynamics 365 Business Central. [75-50](../d365-bpc/75-source-to-pay/75-50-manage-accounts-payable.md) |
| `75.50.080.101` | Create a Credit Memo for a refund in Dynamics 365 Business Central. [75-50](../d365-bpc/75-source-to-pay/75-50-manage-accounts-payable.md) |
| `75.50.090.111` | Create a prepayment on a purchase order in Dynamics 365 Business Central. [75-50](../d365-bpc/75-source-to-pay/75-50-manage-accounts-payable.md) |
| `75.50.090.201` | Pay suppliers manually by using a vendor payment journal in Dynamics 365 Business Central. [75-50](../d365-bpc/75-source-to-pay/75-50-manage-accounts-payable.md) |
| `75.50.090.601` | Settle open transactions in Dynamics 365 Business Central. [75-50](../d365-bpc/75-source-to-pay/75-50-manage-accounts-payable.md) |
| `75.50.110.301` | Reverse a payment entry with Dynamics 365 Business Central. [75-50](../d365-bpc/75-source-to-pay/75-50-manage-accounts-payable.md) |
| `75.80.050.501` | Analyze received not invoiced transactions in Dynamics 365 Business Central. [75-80](../d365-bpc/75-source-to-pay/75-80-analyze-procurement-and-sourcing.md) |
| `75.80.050.301` | Analyze vendor open transactions in Dynamics 365 Business Central. [75-80](../d365-bpc/75-source-to-pay/75-80-analyze-procurement-and-sourcing.md) |

## Câu hỏi tự kiểm tra

1. Khi nào dùng **Purchase Invoices** thay cho **Purchase Orders**?
<details><summary>Đáp án</summary>Khi hàng và hóa đơn về cùng lúc, không cần theo dõi nhận từng phần hay giao thẳng (drop shipment). Ngược lại, giao thiếu, giao nhiều đợt hoặc hàng về trước hóa đơn thì dùng đơn mua.</details>

2. Sau khi post *Receive* (chưa *Invoice*), sổ chi tiết NCC có dòng nào chưa? Sổ kho thì sao?
<details><summary>Đáp án</summary>Chưa có `Vendor Ledger Entry` vì công nợ chỉ phát sinh khi có hóa đơn. Sổ kho đã có `Item Ledger Entry` loại *Purchase* với giá dự kiến; sổ cái chỉ có bút toán tạm nếu bật **Expected Cost Posting to G/L**.</details>

3. Phí vận chuyển 6.600.000 chia *By Amount* cho SMP, BEO, LAC. Vì sao SMP nhận 4.080.000?
<details><summary>Đáp án</summary>Giá trị dòng SMP là 816.000.000 trên tổng 1.320.000.000, tỷ lệ 61,8%; 61,8% x 6.600.000 = 4.080.000.</details>

4. Hóa đơn đã trả một phần thì có dùng **Cancel** trên hóa đơn đã post được không?
<details><summary>Đáp án</summary>Không. **Correct**/**Cancel** chỉ dành cho hóa đơn chưa thanh toán và không hỗ trợ trả một phần; phải lập credit memo (hoặc đơn trả hàng) rồi áp trừ.</details>

5. Bạn muốn nhân viên kho chỉ được post nhận hàng, không được ghi hóa đơn. Cấu hình ở đâu?
<details><summary>Đáp án</summary>Trên **User Setup**, trường **Purch. Invoice Posting Policy** = *Prohibited*; hộp thoại post khi đó chỉ còn *Receive*.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/purchasing-how-register-new-vendors
- https://learn.microsoft.com/dynamics365/business-central/purchasing-how-request-quotes
- https://learn.microsoft.com/dynamics365/business-central/purchasing-how-record-purchases
- https://learn.microsoft.com/dynamics365/business-central/ui-post-purchases
- https://learn.microsoft.com/dynamics365/business-central/release-reopen-documents
- https://learn.microsoft.com/dynamics365/business-central/admin-setup-invoice-posting-policy
- https://learn.microsoft.com/dynamics365/business-central/payables-how-assign-item-charges
- https://learn.microsoft.com/dynamics365/business-central/purchasing-how-process-purchase-returns-cancellations
- https://learn.microsoft.com/dynamics365/business-central/payables-how-post-payments-refunds
- https://learn.microsoft.com/dynamics365/business-central/payables-how-suggest-vendor-payments
- https://learn.microsoft.com/dynamics365/business-central/payables-how-apply-purchase-transactions-manually
- https://learn.microsoft.com/dynamics365/business-central/finance-how-to-create-prepayment-invoices
- https://learn.microsoft.com/dynamics365/business-central/finance-set-up-prepayments
- https://learn.microsoft.com/dynamics365/business-central/design-details-accounts-in-the-general-ledger
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-setup-general
- https://learn.microsoft.com/dynamics365/business-central/ui-find-entries
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.purchases.vendor.vendor
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.foundation.paymentterms.payment-terms
- https://learn.microsoft.com/dynamics365/business-central/finance-payment-terms
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/enum/microsoft.finance.generalledger.journal.gen.-journal-account-type
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/enum/microsoft.finance.generalledger.journal.gen.-journal-document-type
