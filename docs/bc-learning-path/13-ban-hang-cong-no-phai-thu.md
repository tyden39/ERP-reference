# Bài 13: Bán hàng và công nợ phải thu (Order to cash 65)

[← Lộ trình](README.md) · Trước: [Bài 12](12-mua-hang-cong-no-phai-tra.md) · Tiếp: [Bài 20](20-gia-von-hang-ton-kho.md)

## Mục tiêu

- Sau bài này bạn tạo được khách hàng với hạn mức tín dụng, điều khoản thanh toán, điều khoản nhắc nợ và tính lãi chậm trả, và bật cảnh báo tín dụng.
- Sau bài này bạn đi trọn chuỗi bán: **Sales Quotes** (báo giá) → **Make Order** → **Sales Orders** (đơn bán) → **Release** → post *Ship*, *Invoice*, *Ship and Invoice*, kể cả giao từng phần; và bán thẳng bằng **Sales Invoices**.
- Sau bài này bạn thu tiền bằng **Cash Receipt Journals**, áp trừ từng phần, xử lý chiết khấu thanh toán sớm và hoàn tiền cho khách.
- Sau bài này bạn xử lý khách trả hàng bằng **Sales Return Orders** và hiểu khi nào dùng **Correct**, **Cancel**, **Create Corrective Credit Memo**.
- Sau bài này bạn nhắc nợ bằng **Reminders**, tính lãi chậm trả bằng **Finance Charge Memos**, gửi **Customer Statement** và đọc báo cáo tuổi nợ.

## Cần biết trước

Học xong [Bài 10](10-tai-chinh-co-ban.md) (posting group `NOIDIA`, `THANHPHAM`, `HANGHOA`, `VAT10`, ngân hàng `NH-VCB`) và [Bài 12](12-mua-hang-cong-no-phai-tra.md) (điều khoản `30N`). Bài này cần **hàng có sẵn trong kho** từ [Bài 11](11-ton-kho-co-ban.md): `SP-800` tại `NM1` (tồn đầu kỳ 12.000 lon tạm thay cho sản xuất, Bài 25 sẽ sản xuất thật; sau lệnh chuyển kho còn 10.000 lon), 1.000 thùng `NUOC-500` và 500 thùng `TRA-350` tại kho phân phối `PP-HCM`. Khoảng ngày được ghi sổ phải bao 20/11/2026 đến 31/12/2026.

> **Trên CRONUS USA (bản US).** Bảng tiền trong bài có cột VAT 10%. Trên bản US không có VAT; nếu khách và NCC để trống **Tax Area Code** thì chứng từ không tính thuế, tổng tiền bằng số trước thuế. Các bước còn lại làm y như bài.

## Khái niệm

### Chuỗi chứng từ bán

Nhà phân phối `NPP-HCM` gửi yêu cầu, phòng kinh doanh gửi báo giá, khách đồng ý thì lập đơn, kho xuất hàng (có thể nhiều đợt), kế toán xuất hóa đơn, rồi theo dõi thu tiền theo hạn. Nhánh phân phối đồ uống bán cho đại lý `DL-Q7` thì đơn giản hơn: giao và xuất hóa đơn cùng lúc.

| Chứng từ | Trang | Khi nào dùng |
|---|---|---|
| Báo giá | **Sales Quotes** | Chào giá. **Make Order** (hoặc **Make Invoice**) tạo chứng từ mới, xóa báo giá, số báo giá lưu ở **Quote No.** Ngày hết hiệu lực báo giá tự tính nếu điền **Quote Validity Calculation** trên **Sales & Receivables Setup** |
| Đơn bán | **Sales Orders** | Giao từng phần, giao trước rồi xuất hóa đơn sau, hoặc giao thẳng từ NCC (drop shipment) |
| Hóa đơn bán trực tiếp | **Sales Invoices** | Giao và xuất hóa đơn một lần |
| Phiếu xuất đã post | **Posted Sales Shipments** | Kết quả của *Ship* |
| Hóa đơn đã post | **Posted Sales Invoices** | Kết quả của *Invoice* |
| Đơn khách trả hàng | **Sales Return Orders** | Nhận lại hàng vật lý |
| Giảm trừ cho khách | **Sales Credit Memos** | Giảm công nợ, có hoặc không nhận lại hàng |

Đơn bán cũng có **Status** *Open* / *Released* như đơn mua. Khi post, hộp thoại hỏi *Ship*, *Invoice* hay *Ship and Invoice*; số lượng lấy từ **Qty. to Ship** và **Qty. to Invoice** trên dòng (nhập **Qty. to Ship** thì giá trị chép sang **Qty. to Invoice**). Không xuất hóa đơn cho phần chưa giao, trừ khi chọn *Ship and Invoice*. Nếu **Shipping Advice** trên FastTab **Shipping and Billing** là *Complete* thì không được giao từng phần. Quản trị ép chính sách post qua **Sales Invoice Posting Policy** trên **User Setup**.

```mermaid
flowchart LR
  Q[Sales Quote] -->|Make Order| O[Sales Order<br/>Status Open]
  O -->|Release| R[Status Released]
  R -->|Post: Ship| S[Posted Sales Shipment<br/>Item Ledger Entry]
  R -->|Post: Invoice| I[Posted Sales Invoice<br/>Cust. Ledger Entry, G/L, VAT]
  I -->|Cash Receipt Journal| P[Payment, áp trừ]
  I -->|quá hạn| M[Reminder / Finance Charge Memo]
  I -->|khách trả hàng| C[Sales Return Order<br/>Posted Credit Memo]
```

### Khách hàng và các mã điều khoản

| Trường trên Customer Card | Vai trò |
|---|---|
| **Gen. Bus. Posting Group**, **VAT Bus. Posting Group**, **Customer Posting Group** | Chọn tài khoản doanh thu, thuế đầu ra, phải thu (~131) |
| **Credit Limit (LCY)** | Hạn mức tín dụng. Để trống là không giới hạn |
| **Payment Terms Code** | Tính ngày đến hạn và ngày được chiết khấu |
| **Payment Method Code** | Cách thanh toán; nếu khách trả ngay khi mua, điền ở chứng từ để hóa đơn tự tất toán khi post |
| **Reminder Terms Code**, **Fin. Charge Terms Code** | Quy tắc nhắc nợ và tính lãi chậm trả |
| **Application Method** | *Manual* hoặc *Apply to Oldest* (tiền về tự áp vào hóa đơn cũ nhất) |
| **Blocked** | *Ship*, *Invoice* hoặc *All* |
| **Location Code** | Kho mặc định cho chứng từ bán |

**Cảnh báo tín dụng**: trường **Credit Warnings** trên **Sales & Receivables Setup** nhận *Both Warnings*, *Credit Limit*, *Overdue Balance*, *No Warning*. Khi vượt, hộp thoại **Check Credit Limit** hiện ra. Đây chỉ là **cảnh báo**: người dùng vẫn post được. Muốn chặn hẳn thì dùng **Blocked** hoặc quy trình duyệt ([Bài 34](34-quan-tri-he-thong.md)).

**Payment Terms**: bảng `Payment Terms` có **Due Date Calculation**, **Discount Date Calculation**, **Discount %**, **Calc. Pmt. Disc. on Cr. Memos**. Ví dụ `2%10N30`: hạn 30 ngày, trả trong 10 ngày được giảm 2%. Dung sai chiết khấu trễ vài ngày đặt ở **Payment Discount Grace Period** trên **General Ledger Setup** (FastTab **Application**).

### Nhắc nợ và lãi chậm trả

**Reminder Terms** (điều khoản nhắc nợ) có nhiều **Levels**; mỗi mức có khoảng ân hạn, phí, có tính lãi hay không (**Calculate Interest**). Trên **Reminders**, **Create Reminders** tạo hàng loạt, **Suggest Reminder Lines** tạo cho một khách, **Issue** phát hành (in hoặc gửi PDF) và ghi các entry nhắc nợ, phí. **Finance Charge Terms** định nghĩa lãi: **Interest Rate**, **Interest Period (Days)**, **Interest Calculation Method** (*Average Daily Balance* hoặc *Balance Due*), **Grace Period**, **Additional Fee (LCY)**, **Post Interest**, **Post Additional Fee**. **Finance Charge Memos** áp lãi lên các khoản quá hạn.

## Thực hành trên Business Central

| Khách | Hàng | Số lượng | Đơn giá (đ) | Trước thuế (đ) | VAT 10% (đ) | Tổng (đ) |
|---|---|---:|---:|---:|---:|---:|
| `NPP-HCM` | SP-800 | 10.000 lon | 360.000 | 3.600.000.000 | 360.000.000 | 3.960.000.000 |
| `DL-Q7` | NUOC-500 | 200 thùng | 96.000 (4.000 x 24 chai) | 19.200.000 | 1.920.000 | 21.120.000 |
| `DL-Q7` | TRA-350 | 50 thùng | 192.000 (8.000 x 24 lon) | 9.600.000 | 960.000 | 10.560.000 |

### Bài tập 1: Điều khoản và khách hàng

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Điều khoản chiết khấu | Trang **Payment Terms** (như Bài 12) | **Code**: `2%10N30`; **Due Date Calculation**: `30D`; **Discount Date Calculation**: `10D`; **Discount %**: 2 | |
| 2 | Điều khoản nhắc nợ | Tìm "Reminder Terms" > **New** | `NHACNO`; **Max. No of Reminders**: 3. Chọn dòng > **Levels**: mức 1 **Grace Period** `5D`, mức 2 `10D` (**Grace Period** là khoảng ân hạn sau ngày đến hạn trước khi mức nhắc có hiệu lực; **Due Date Calculation** là công thức tính hạn trả mới tính từ ngày nhắc) | |
| 3 | Điều khoản lãi | Tìm "Finance Charge Terms" > **New** | **Code**: `LAI15`; **Interest Calculation Method**: *Balance Due*; **Interest Rate**: 1,5; **Interest Period (Days)**: 30; **Grace Period**: `5D`; **Post Interest**: bật | 1,5%/30 ngày |
| 4 | Tạo `NPP-HCM` | Tìm "Customers" > **New** (chọn template nếu được hỏi qua trang **Select a template for a new customer**) | **No.**: `NPP-HCM`; **Name**: Nhà phân phối HCM; **Gen. Bus. Posting Group**, **VAT Bus. Posting Group**, **Customer Posting Group**: `NOIDIA`; **Credit Limit (LCY)**: 3.000.000.000; **Payment Terms Code**: `30N`; **Reminder Terms Code**: `NHACNO`; **Fin. Charge Terms Code**: `LAI15` (FastTab **Payments**, có thể cần **Show more**); **Location Code**: `NM1` | |
| 5 | Tạo `DL-Q7` | **Customers** > **New** | **Name**: Đại lý Quận 7; nhóm `NOIDIA`; **Payment Terms Code**: `2%10N30`; **Location Code**: `PP-HCM`; **Application Method**: *Manual* | |
| 6 | Bật cảnh báo | Tìm "Sales & Receivables Setup" | FastTab **General**: **Credit Warnings** = *Both Warnings* | |

### Bài tập 2: Báo giá cho nhà phân phối, cảnh báo tín dụng

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo báo giá | Tìm "Sales Quotes" > **New** | **Customer**: `NPP-HCM`; dòng **Type** *Item*, **No.** `SP-800`, **Quantity** 10.000 | **Unit Price** tự lên 360.000 (từ **Unit Price** trên thẻ hàng) |
| 2 | Gặp cảnh báo | Khi rời dòng | | Hộp thoại **Check Credit Limit**: đơn 3,96 tỷ vượt hạn mức 3 tỷ. Chọn tiếp tục |
| 3 | Gửi báo giá | **Send by Email** (tùy chọn) | | |
| 4 | Khách đồng ý | **Make Order** | | Báo giá biến mất, có **Sales Order** với **Quote No.** |

Tình huống thật: bộ phận tín dụng thường nâng hạn mức tạm thời hoặc yêu cầu đặt cọc. Đặt cọc dùng **Prepayment %** trên FastTab **Prepayment** của đơn bán và **Prepayment** > **Post Prepayment Invoice**, nguyên lý giống trả trước ở Bài 12.

### Bài tập 3: Giao hai đợt, xuất một hóa đơn

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Kiểm tra đơn | **Sales Order** vừa tạo | **Location Code**: `NM1`; **Shipping Advice** không phải *Complete* | |
| 2 | Chốt đơn | **Release** | | **Status** = *Released* |
| 3 | Giao đợt 1 ngày 20/11 | Dòng SP-800: **Qty. to Ship** = 6.000; sửa **Qty. to Invoice** = 0. **Post** > *Ship*, **Posting Date** 20/11/2026 | | **Posted Sales Shipments** có phiếu 6.000 lon. **Quantity Shipped** = 6.000 |
| 4 | Giao đợt 2 và xuất hóa đơn ngày 25/11 | **Qty. to Ship** = 4.000; **Qty. to Invoice** = 10.000. **Preview Posting** rồi **Post** > *Ship and Invoice*, ngày 25/11/2026 | | Một **Posted Sales Invoice** 3.960.000.000, hạn 25/12/2026. Đơn rời khỏi **Sales Orders** |

Có thể chọn **Post and Send** để post và gửi hóa đơn theo cách gửi khách ưa thích (hộp thoại **Post and Send Confirmation**, trường **Send Document to**).

### Bài tập 4: Bán thẳng cho đại lý bằng hóa đơn

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo hóa đơn | Tìm "Sales Invoices" > **New** | **Customer Name**: `DL-Q7`; **Posting Date**: 26/11/2026; **Location Code** tự lấy `PP-HCM` | Ngày được chiết khấu 06/12, hạn 26/12 |
| 2 | Dòng nước suối | **Lines** | **Type** *Item*, **No.** `NUOC-500`, **Unit of Measure Code** `THUNG` (tự lấy từ **Sales Unit of Measure** của thẻ hàng), **Quantity** 200 | **Unit Price** = 96.000 cho mỗi thùng (**Unit Price** là giá cho mỗi đơn vị tính của dòng; **Qty. per Unit of Measure** là hệ số quy đổi từ đơn vị tính đó sang đơn vị cơ sở) |
| 3 | Dòng trà lon | **Lines** | `TRA-350`, `THUNG`, 50 | 192.000 mỗi thùng |
| 4 | Ghi sổ | **Post** | | Hóa đơn 31.680.000. Kho `PP-HCM` giảm 4.800 chai nước và 1.200 lon trà |

### Bài tập 5: Thu tiền, áp trừ từng phần, chiết khấu thanh toán

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Mở nhật ký thu | Tìm "Cash Receipt Journals" > **Edit Journal**, chọn **Batch Name** | | |
| 2 | DL-Q7 trả sớm ngày 03/12 | Dòng mới | **Posting Date**: 03/12/2026; **Document Type**: *Payment*; **Account Type**: *Customer*; **Account No.**: `DL-Q7`; **Bal. Account Type**: *Bank Account*; **Bal. Account No.**: `NH-VCB` | |
| 3 | Chọn hóa đơn | **Applies-to Doc. No.** > **Apply Customer Entries** > chọn hóa đơn 26/11 > **OK** | | **Amount** tự điền số tiền sau chiết khấu 2%: 31.680.000 - 633.600 = -31.046.400 (dấu âm). Chiết khấu tính trên số gồm VAT trong ví dụ; cơ sở tính do trường **Pmt. Disc. Excl. VAT** trên **General Ledger Setup** quyết định (bật thì chiết khấu tính trên số chưa gồm VAT) |
| 4 | NPP-HCM trả một phần ngày 15/12 | Dòng mới | `NPP-HCM`, **Amount**: -2.000.000.000; **Applies-to Doc. No.**: hóa đơn 25/11; **Amount to Apply** 2.000.000.000 trên **Apply Customer Entries** | Hóa đơn còn mở 1.960.000.000 |
| 5 | Ghi sổ | **Preview Posting** > **Post** | | Hóa đơn DL-Q7 đóng (**Open** = No) |

Nếu tiền về gộp nhiều hóa đơn: nhập tổng **Amount** âm, bấm **Apply Entries**, chọn các dòng, **Set Applies-to ID**, điền **Amount to Apply** từng dòng, xem **Applied Amount** cân rồi **OK**.

### Bài tập 6: Khách trả hàng và hoàn tiền

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo đơn trả | Tìm "Sales Return Orders" > **New** | **Customer Name**: `DL-Q7` | |
| 2 | Lấy dòng gốc | **Get Posted Document Lines to Reverse** | Chọn dòng NUOC-500 của hóa đơn 26/11; **Quantity**: 5 (thùng); **Return Reason Code**: mã "móp méo" tạo ở trang lý do trả hàng (*chưa kiểm trên Learn* tên trang) | Giá trả 96.000/thùng, giá vốn hoàn đúng lần xuất |
| 3 | Ghi sổ ngày 05/12 | **Post** (chọn phương án nhận hàng và lập credit memo cùng lúc; tên các lựa chọn trên đơn trả *chưa kiểm trên Learn*) | | Posted return receipt và posted sales credit memo 528.000. Kho `PP-HCM` tăng 120 chai |
| 4 | Hoàn tiền | Tìm "Payment Journals" | **Document Type**: *Refund*; **Account Type**: *Customer*; **Account No.**: `DL-Q7`; **Amount**: 528.000; **Bal. Account Type**: *Bank Account*; **Bal. Account No.**: `NH-VCB`; **Applies-to Doc. No.**: credit memo vừa post; **External Document No.**: số đơn trả | Số dư `DL-Q7` về 0 |

Muốn thu hồi cả **hóa đơn chưa thanh toán và chưa giao đủ** thì dùng ngay trên **Posted Sales Invoices**: **Cancel** (sinh và post credit memo đảo, đánh dấu **Canceled**), **Correct** (đảo và tạo hóa đơn mới để sửa), hoặc **Create Corrective Credit Memo** (tạo credit memo để chỉnh trước khi post). Hóa đơn đã trả một phần thì phải lập credit memo thủ công. Thêm phí nhập lại kho bằng dòng **Type** *Charge (Item)* trên đơn trả.

### Bài tập 7: Nhắc nợ, lãi chậm trả, sao kê và tuổi nợ

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo nhắc nợ hàng loạt | Tìm "Reminders" > **Create Reminders** | Ngày chứng từ 31/12/2026 | Một reminder cho `NPP-HCM` với 1.960.000.000 quá hạn 6 ngày (hạn 25/12, ân hạn 5 ngày) |
| 2 | Phát hành | Chọn reminder > **Issue** > trang **Issue Reminders** > **OK** | | Chuyển sang **Issued Reminders**; nếu mức có phí thì ghi phí vào công nợ |
| 3 | Lãi chậm trả | Tìm "Finance Charge Memos" > **New** > khách `NPP-HCM` > **Suggest Fin. Charge Memo Lines** | Ngày chứng từ 31/12/2026 | Dòng lãi khoảng 1.960.000.000 x 1,5% x số ngày quá hạn / 30. Đối chiếu số trên memo |
| 4 | Phát hành hoặc bỏ | **Issue** (trang **Issue Finance Charge Memos**) hoặc xóa memo | | Thực tế công ty chọn một trong hai: lãi trong reminder hoặc memo riêng |
| 5 | Sao kê | Tìm "Customer Statement" | Chọn `NPP-HCM`, khoảng ngày 01/11–31/12/2026; **Output Options** chọn xem trước | Sao kê: hóa đơn, thu tiền, số dư cuối |
| 6 | Tuổi nợ | Tìm "Aged Accounts Receivable" (bản Excel; bản thường bị đánh dấu lỗi thời từ phiên bản 28) | **Aged As Of**: 31/12/2026; **Aging by**: *Due Date* | `NPP-HCM` nằm ở cột quá hạn 1–30 ngày |
| 7 | Thu nốt ngày 05/01/2027 | **Cash Receipt Journals** | 1.960.000.000 áp vào hóa đơn 25/11 | `NPP-HCM` chỉ còn phí, lãi nếu đã issue |

## Bút toán và sổ phụ

| Nghiệp vụ | Nợ | Có | Entry sinh ra |
|---|---|---|---|
| *Ship* 6.000 lon (20/11) | Chỉ khi bật **Expected Cost Posting to G/L**: **COGS Account (Interim)** | **Inventory Account (Interim)** | `Item Ledger Entry` loại *Sale* -6.000, `Value Entry` giá dự kiến. Chưa có công nợ |
| Hóa đơn `NPP-HCM` (25/11) | **Receivables Account** (Customer Posting Group, ~131) 3.960.000.000 | **Sales Account** (General Posting Setup `NOIDIA` x `THANHPHAM`, ~511) 3.600.000.000; **Sales VAT Account** (~3331) 360.000.000 | `Cust. Ledger Entry`, `VAT Entry`, `G/L Entry` |
| Giá vốn (cùng lúc) | **COGS Account** (~632) 1.800.000.000 | **Inventory Account** (Inventory Posting Setup `NM1` x `TP`, ~155) 1.800.000.000 | `Value Entry` giá thực tế 180.000 x 10.000 |
| Hóa đơn `DL-Q7` (26/11) | 131: 31.680.000; 632: 21.600.000 | 511: 28.800.000; 3331: 2.880.000; 156 (`PP-HCM` x `HH`): 21.600.000 | Như trên |
| Thu tiền có chiết khấu (03/12) | Ngân hàng (~1121) 31.046.400; tài khoản chiết khấu thanh toán (**Payment Disc. Debit Acc.** trên Customer Posting Group, ~635) 633.600 | 131: 31.680.000 | `Cust. Ledger Entry` loại *Payment*, `Detailed Cust. Ledg. Entry` cho áp trừ và chiết khấu. Nếu bật **Adjust for Payment Discount** trên **VAT Posting Setup**, BC điều chỉnh giảm VAT tương ứng với chiết khấu thanh toán (và cả dung sai thanh toán, không áp riêng cho một loại được) |
| Trả hàng 5 thùng (05/12) | **Sales Credit Memo Account** (~5213) 480.000; 3331: 48.000; 156: 360.000 | 131: 528.000; 632: 360.000 | `Item Ledger Entry` dương, `Cust. Ledger Entry` âm |
| Hoàn tiền | 131: 528.000 | Ngân hàng: 528.000 | `Cust. Ledger Entry` loại *Refund* |
| Phí, lãi nhắc nợ | 131 | **Additional Fee Account**, **Interest Account** (Customer Posting Group, ~711, 515) | `Reminder/Fin. Charge Entry`, `Cust. Ledger Entry` |

## Kiểm tra

- **Customers** > `NPP-HCM` > **Ledger Entries** (trang **Cust. Ledger Entries**): hóa đơn 3.960.000.000 còn mở 1.960.000.000 sau 15/12; đóng sau 05/01.
- **Posted Sales Invoices** > hóa đơn 25/11 > **Find entries...**: thấy `G/L Entry`, `VAT Entry`, `Cust. Ledger Entry`, `Item Ledger Entry`, `Value Entry`.
- **Posted Sales Shipments**: hai phiếu xuất (6.000 và 4.000) cùng trỏ về một đơn.
- **Item Ledger Entries** lọc `SP-800`: tồn `NM1` còn 2.000 lon (12.000 đầu kỳ trừ 10.000).
- Báo cáo tuổi nợ và **Customer Statement** khớp số dư trên thẻ khách (**Balance (LCY)**, **Balance Due (LCY)**).

## Điểm dễ sai

- **Tưởng hạn mức tín dụng chặn được đơn.** **Credit Warnings** chỉ cảnh báo; người dùng bấm tiếp là xong. Cần chặn thì dùng **Blocked** hoặc duyệt.
- **Quên sửa Qty. to Invoice khi chỉ muốn giao.** Nhập **Qty. to Ship** thì giá trị chép sang **Qty. to Invoice**; post *Ship and Invoice* nhầm là ra hóa đơn đỏ sớm. Chọn đúng *Ship* hoặc đặt **Sales Invoice Posting Policy**.
- **Thu tiền không áp vào hóa đơn.** Phiếu thu nằm mở song song hóa đơn, tuổi nợ báo sai và nhắc nợ nhầm khách đã trả. Luôn dùng **Applies-to Doc. No.** hoặc **Apply Entries**; nếu áp sai thì **Unapply Entries**, bỏ lần áp mới nhất trước.
- **Dùng Cancel cho hóa đơn đã thu một phần.** Không được; phải lập credit memo thủ công rồi áp trừ.
- **Bật cả lãi trên reminder và finance charge memo.** Khách bị tính lãi hai lần. Chọn một kênh.

## Liên hệ khi tự xây ERP

- Hạn mức tín dụng nên kiểm ở **nhiều điểm** (lưu đơn, release, post) với kết quả là cảnh báo hay chặn tùy cấu hình; lưu lại ai đã vượt cảnh báo để kiểm toán.
- Công nợ khách = bảng `cust_ledger_entry` (mỗi hóa đơn, phiếu thu, credit memo một dòng, có `remaining_amount`, `due_date`, `pmt_discount_date`) và bảng chi tiết áp trừ. Tuổi nợ, sao kê, nhắc nợ đều là truy vấn trên hai bảng này, không cần bảng tổng hợp riêng.
- Đơn vị tính bán (thùng) và đơn vị cơ sở (chai) nên quy đổi ngay trên dòng bằng `qty_per_uom`, lưu cả hai số lượng; sổ kho chỉ ghi theo đơn vị cơ sở.
- Trả hàng nên trỏ về dòng xuất gốc (`applies_to_item_entry`) để hoàn đúng giá vốn và chặn trả vượt số đã bán.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `65.05.090.301` | Define customer payment processes in Dynamics 365 Business Central. [65-05](../d365-bpc/65-order-to-cash/65-05-develop-sales-policies.md) |
| `65.50.010.101` | Manually set credit limits in Dynamics 365 Business Central. [65-50](../d365-bpc/65-order-to-cash/65-50-manage-credit-and-collections.md) |
| `85.55.200.300` | Manually create or edit sales quotations in Dynamics 365 Business Central. [85-55](../d365-bpc/85-prospect-to-quote/85-55-estimate-and-quote-sales.md) |
| `65.20.025.126` | Convert a sales quotation to a sales order in Dynamics 365 Business Central. [65-20](../d365-bpc/65-order-to-cash/65-20-manage-sales-orders.md) |
| `65.20.025.300` | Create sales orders manually in Dynamics 365 Business Central (gồm `65.20.025.300.100` Create sales order, `65.20.025.300.200` Release Business Central sales order). [65-20](../d365-bpc/65-order-to-cash/65-20-manage-sales-orders.md) |
| `65.30.010.401` | Invoice sales orders in Dynamics 365 Business Central. [65-30](../d365-bpc/65-order-to-cash/65-30-manage-accounts-receivable.md) |
| `65.30.100.011` | Record a customer payment in a journal using Dynamics 365 Business Central. [65-30](../d365-bpc/65-order-to-cash/65-30-manage-accounts-receivable.md) |
| `65.30.100.041` | Process a payment with a cash discount in Dynamics 365 Business Central. [65-30](../d365-bpc/65-order-to-cash/65-30-manage-accounts-receivable.md) |
| `65.30.120.101` | Create a customer refund manually by using journal entries in Dynamics 365 Business Central. [65-30](../d365-bpc/65-order-to-cash/65-30-manage-accounts-receivable.md) |
| `65.30.030.201` | Generate a credit memo manually in Dynamics 365 Business Central. [65-30](../d365-bpc/65-order-to-cash/65-30-manage-accounts-receivable.md) |
| `65.20.400.676` | Create credit notes in Dynamics 365 Business Central. [65-20](../d365-bpc/65-order-to-cash/65-20-manage-sales-orders.md) |
| `65.50.060.101` | Create collection letters in mass in Dynamics 365 Business Central. [65-50](../d365-bpc/65-order-to-cash/65-50-manage-credit-and-collections.md) |
| `65.50.070.201` | Manually create a interest note for one account in Dynamics 365 Business Central. [65-50](../d365-bpc/65-order-to-cash/65-50-manage-credit-and-collections.md) |
| `65.50.080.501` | Manually process customer account statements in Dynamics 365 Business Central. [65-50](../d365-bpc/65-order-to-cash/65-50-manage-credit-and-collections.md) |

## Câu hỏi tự kiểm tra

1. Sau khi post *Ship* 6.000 lon, khách `NPP-HCM` đã phát sinh công nợ chưa?
<details><summary>Đáp án</summary>Chưa. *Ship* chỉ sinh phiếu xuất và `Item Ledger Entry`; `Cust. Ledger Entry` chỉ có khi post *Invoice*.</details>

2. **Credit Warnings** = *Both Warnings* kiểm tra những gì?
<details><summary>Đáp án</summary>Cả **Credit Limit** (số dư cộng chứng từ đang lập so với hạn mức) và số dư quá hạn (**Balance Due**). Vượt thì hiện **Check Credit Limit**, nhưng người dùng vẫn post được.</details>

3. `DL-Q7` trả ngày 08/12 cho hóa đơn ngày 26/11 với điều khoản `2%10N30`. Có được chiết khấu không?
<details><summary>Đáp án</summary>Không, ngày được chiết khấu là 06/12, trừ khi công ty đặt **Payment Discount Grace Period** đủ dài trên **General Ledger Setup** (ví dụ `5D`) để chấp nhận chiết khấu trễ.</details>

4. Hóa đơn đã giao đủ, chưa thu đồng nào, phát hiện sai đơn giá. Cách nhanh nhất?
<details><summary>Đáp án</summary>Trên **Posted Sales Invoices** dùng **Correct**: BC post credit memo đảo hóa đơn cũ và mở hóa đơn mới cùng nội dung để sửa giá. (Learn lưu ý nếu hóa đơn post từ đơn bán thì nên hủy rồi sửa từ đơn gốc.)</details>

5. Vì sao trả hàng nên dùng **Get Posted Document Lines to Reverse** thay vì gõ tay dòng hàng?
<details><summary>Đáp án</summary>Để dòng trả trỏ về lần xuất gốc, BC hoàn đúng giá vốn đã ghi, và chặn trả vượt số lượng đã bán (đặc biệt khi bật **Exact Cost Reversing Mandatory**).</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/sales-how-register-new-customers
- https://learn.microsoft.com/dynamics365/business-central/sales-how-make-offers
- https://learn.microsoft.com/dynamics365/business-central/sales-how-sell-products
- https://learn.microsoft.com/dynamics365/business-central/sales-how-invoice-sales
- https://learn.microsoft.com/dynamics365/business-central/ui-post-sales
- https://learn.microsoft.com/dynamics365/business-central/release-reopen-documents
- https://learn.microsoft.com/dynamics365/business-central/admin-setup-invoice-posting-policy
- https://learn.microsoft.com/dynamics365/business-central/receivables-how-apply-sales-transactions-manually
- https://learn.microsoft.com/dynamics365/business-central/finance-payment-tolerance-and-payment-discount-tolerance
- https://learn.microsoft.com/dynamics365/business-central/payables-how-post-payments-refunds
- https://learn.microsoft.com/dynamics365/business-central/sales-how-process-sales-returns-orders
- https://learn.microsoft.com/dynamics365/business-central/sales-how-correct-cancel-sales-invoice
- https://learn.microsoft.com/dynamics365/business-central/finance-setup-reminders
- https://learn.microsoft.com/dynamics365/business-central/receivables-send-reminders
- https://learn.microsoft.com/dynamics365/business-central/finance-setup-finance-charges
- https://learn.microsoft.com/dynamics365/business-central/receivables-collect-outstanding-balances
- https://learn.microsoft.com/dynamics365/business-central/reports/report-120
- https://learn.microsoft.com/dynamics365/business-central/finance-how-to-create-prepayment-invoices
- https://learn.microsoft.com/dynamics365/business-central/ui-find-entries
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.sales.customer.customer
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/enum/microsoft.sales.customer.customer-blocked
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/page/microsoft.sales.customer.check-credit-limit
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.foundation.paymentterms.payment-terms
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.sales.customer.customer-posting-group
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.sales.document.sales-line
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.finance.generalledger.setup.general-ledger-setup
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.finance.vat.setup.vat-posting-setup
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.sales.reminder.reminder-level
