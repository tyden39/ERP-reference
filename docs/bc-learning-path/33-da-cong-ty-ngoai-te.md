# Bài 33: Ngoại tệ, liên công ty, hợp nhất (Record to report 90)

[← Lộ trình](README.md) · Trước: [Bài 32](32-tai-san-co-dinh.md) · Tiếp: [Bài 34](34-quan-tri-he-thong.md)

## Mục tiêu

- Sau bài này bạn thiết lập được ngoại tệ USD, nhập tỷ giá và mua nguyên liệu `SMP` bằng USD từ NCC nước ngoài.
- Sau bài này bạn phân biệt được chênh lệch tỷ giá **chưa thực hiện** (đánh giá lại cuối kỳ) và **đã thực hiện** (khi thanh toán), và chạy được batch job điều chỉnh tỷ giá.
- Sau bài này bạn hiểu **Additional Reporting Currency** (đồng tiền báo cáo bổ sung) dùng để làm gì và không dùng để làm gì.
- Sau bài này bạn dựng được luồng **Intercompany** (liên công ty) giữa công ty sản xuất và công ty phân phối nội bộ, và biết hai công ty nhận chứng từ của nhau qua đâu.
- Sau bài này bạn chạy được **Consolidation** (hợp nhất báo cáo) và biết khi nào nên tách nhiều công ty.

## Cần biết trước

Học xong [Bài 10](10-tai-chinh-co-ban.md), [Bài 12](12-mua-hang-cong-no-phai-tra.md), [Bài 13](13-ban-hang-cong-no-phai-thu.md) và [Bài 30](30-khoa-so-cuoi-ky.md). Phần liên công ty và hợp nhất cần quyền **SUPER** để tạo công ty mới trong sandbox. Dữ liệu dùng lại: nguyên liệu `SMP`, thành phẩm `SP-800`, khách `NPP-HCM`. Bài này thêm NCC nước ngoài `V-SMP-NZ` (bán bột sữa gầy bằng USD) và hai công ty mới trong sandbox: `SUA-SX` (sản xuất) và `SUA-PP` (phân phối), cộng một công ty hợp nhất `SUA-HN`.

> **Trên CRONUS USA (bản US).** Nội tệ của công ty demo là USD, nên USD không phải ngoại tệ. Làm phần ngoại tệ với **EUR** thay cho USD và giữ nguyên trình tự: hóa đơn 32.000 EUR ngày 05/12 với tỷ giá 1 EUR = 1,08 USD (ghi nhận 34.560 USD); cuối tháng tỷ giá 1,10 (lỗ chưa thực hiện 32.000 × 0,02 = 640 USD); ngày trả tỷ giá 1,09 (lỗ đã thực hiện 32.000 × 0,01 = 320 USD). Trên trang **Currency Exchange Rates** của `EUR`, nhập **Exchange Rate Amount** = 1 và **Relational Exch. Rate Amount** = 1,08. Phần liên công ty và hợp nhất không phụ thuộc nội tệ.

## Khái niệm

### Ngoại tệ

**Nghiệp vụ.** Ngày 05/12/2026 nhà máy nhận hóa đơn 10.000 kg `SMP` × 3,20 USD = **32.000 USD** từ `V-SMP-NZ`, tỷ giá 25.000 đồng/USD, tức 800.000.000 đồng. Hạn trả 15/01/2027. Ngày 31/12/2026 tỷ giá lên 25.300: khoản nợ phải trả quy ra đồng tăng 32.000 × 300 = **9.600.000 đồng**, đây là lỗ tỷ giá **chưa thực hiện** (đánh giá lại số dư cuối kỳ). Ngày 15/01/2027 trả tiền khi tỷ giá là 25.200: tính từ lúc ghi nhận ban đầu, lỗ tỷ giá thực tế là 32.000 × 200 = **6.400.000 đồng**, đây là phần **đã thực hiện**.

**Cách BC mô hình hóa.** Trang **Currencies** giữ từng ngoại tệ cùng các tài khoản lãi lỗ tỷ giá. Trang **Currency Exchange Rates** giữ tỷ giá theo **Starting Date**, với hai cặp số: **Exchange Rate Amount** / **Relational Exch. Rate Amount** (tỷ giá giao dịch) và **Adjustment Exch. Rate Amount** / **Relational Adjmt Exch. Rate Amt** (tỷ giá dùng khi điều chỉnh). Công thức trên Learn: `Currency Amount = Amount / Exchange Rate Amount * Relational Exch. Rate Amount`. Với USD, nhập Exchange Rate Amount = 1, Relational Exch. Rate Amount = 25.000.

Khi NCC có mã tiền tệ USD, hóa đơn mua tính bằng USD; mỗi Vendor Ledger Entry giữ cả số tiền USD và số tiền quy đổi nội tệ (LCY). G/L Entry chỉ ghi nội tệ.

| Loại chênh lệch | Khi nào sinh | Tài khoản trên trang **Currencies** | Tương ứng TT200 |
|---|---|---|---|
| Chưa thực hiện, công nợ khách/NCC | Chạy batch job điều chỉnh tỷ giá | **Unrealized Gains Account** / **Unrealized Losses Account** | 413, cuối năm kết chuyển sang 515 / 635 |
| Đã thực hiện | Khi áp thanh toán vào hóa đơn | **Realized Gains Account** / **Realized Losses Account** | 515 / 635 |
| Tài khoản ngân hàng ngoại tệ | Batch job điều chỉnh (Learn ghi dùng tài khoản realized) | **Realized Gains Acc.** / **Realized Losses Acc.** | 413 rồi 515 / 635 |

**Tên batch job.** Learn hiện dùng hai cách gọi cho cùng một việc: **Adjust Exchange Rates** (tên hành động trên trang **Currencies**, mục *Process*) và **Exch. Rates Adjustment** (report 596, request page có **Preview Posting** và trường **Adjust per entry**). Tìm (Alt+Q) bằng một trong hai tên; trên môi trường của bạn nhãn có thể khác một chút. Batch job xử lý mọi Customer/Vendor Ledger Entry còn mở, mỗi chênh lệch sinh một Detailed Vendor (hoặc Customer) Ledger Entry mới, và ghi đối ứng vào tài khoản công nợ trên sổ cái. Dịch vụ tỷ giá tự động (**Currency Exchange Rate Services**) chỉ cập nhật bảng tỷ giá, không điều chỉnh bút toán đã ghi.

**Additional Reporting Currency (ACY).** Bật trên **General Ledger Setup**, trường **Additional Reporting Currency**, rồi chạy **Adjust Add. Reporting Currency**. Từ đó mọi G/L Entry, VAT Entry, Value Entry... mang thêm số tiền theo ACY, và báo cáo sổ cái có tùy chọn **Show Amounts in Add. Reporting Currency**. Learn lưu ý: ACY **không** dùng để quy đổi báo cáo công ty con khi hợp nhất; nó chỉ cho phép xem sổ của chính công ty bằng một đồng tiền khác. Ví dụ dùng: tập đoàn mẹ ở nước ngoài muốn đọc sổ nhà máy bằng USD.

### Liên công ty (Intercompany)

**Nghiệp vụ.** `SUA-SX` sản xuất 10.000 lon `SP-800` và bán cho `SUA-PP` theo giá chuyển nhượng nội bộ 300.000 đồng/lon (3.000.000.000 đồng). `SUA-PP` bán lại cho `NPP-HCM` giá 360.000 đồng/lon. Không có IC, kế toán hai bên nhập tay hai lần (đơn bán ở SX, đơn mua ở PP) và hay lệch. Với IC, bên bán nhập một lần, bên mua nhận chứng từ tương ứng.

**Cách BC mô hình hóa.** Mỗi công ty có mã đối tác IC riêng trên **Intercompany Setup**. Các đối tác khai trên trang **Intercompany Partner** (kèm **Customer No.**, **Vendor No.** đại diện cho đối tác trong công ty mình). Hai bên dùng chung **IC Chart of Accounts** và **IC Dimensions**, mỗi bên ánh xạ tài khoản của mình sang tài khoản IC (theo cả hai chiều). Giao dịch gửi đi nằm ở **Intercompany Outbox Transactions**, giao dịch nhận về nằm ở **Intercompany Inbox Transactions**; xử lý xong chuyển sang các trang *Handled*. Nếu hai công ty cùng một environment và đối tác bật **Auto. Accept Transactions**, BC tự nhận. Nếu khác environment hoặc khác tenant, Learn mô tả cách kết nối qua API với một ứng dụng đăng ký trong Microsoft Entra ID (trang **Connection Details** trên **Intercompany Setup**).

```mermaid
sequenceDiagram
  participant SX as SUA-SX (bán)
  participant OUT as Outbox SX
  participant IN as Inbox PP
  participant PP as SUA-PP (mua)
  SX->>SX: Sales Order cho khách IC (IC Partner Code ICPP)
  SX->>OUT: Send IC Sales Order
  OUT->>IN: Send to Intercompany Partner (hoặc tự gửi)
  IN->>PP: Accept, tạo Purchase Order
  SX->>SX: Post giao hàng và hóa đơn bán
  PP->>PP: Nhận hàng, post hóa đơn mua
  PP->>PP: Bán lại cho NPP-HCM
```

### Hợp nhất (Consolidation)

Công ty hợp nhất `SUA-HN` không giao dịch, chỉ nhận số dư. Mỗi công ty con là một **Business Unit** (đơn vị kinh doanh) trên trang **Business Units**, với **Consolidation %** (tỷ lệ sở hữu), **Starting Date**, **Ending Date**, và cách lấy dữ liệu **Default Data Import**: *Database* (cùng environment), *API* (khác environment, điền **API's Endpoint**), hoặc *File Format* (xuất file .xml). Tài khoản công ty con có thể ánh xạ sang tài khoản công ty hợp nhất bằng **Consol. Debit Acc.** / **Consol. Credit Acc.**, quy đổi ngoại tệ theo **Consol. Translation Method** (*Average Rate (Manual)*, *Closing Rate*, *Historical Rate*, *Composite Rate*, *Equity Rate*), và loại khỏi hợp nhất bằng **Exclude from Consolidation**. Bút toán loại trừ giao dịch nội bộ làm thủ công bằng nhật ký chung trong công ty hợp nhất; báo cáo **G/L Consolidation Eliminations** cho xem trước ảnh hưởng.

**Khi nào tách nhiều công ty.** Mỗi pháp nhân (mã số thuế riêng, báo cáo tài chính riêng) là một công ty BC. Nhà máy và kho trong cùng pháp nhân thì dùng location và dimension, đừng tách công ty. Công ty cùng quốc gia có thể chung một environment; khác quốc gia (khác bản địa hóa) phải khác environment.

## Thực hành trên Business Central

### Bài tập 1: Ngoại tệ USD và hóa đơn mua SMP

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Kiểm tra USD | *Tìm (Alt+Q) "Currencies"* | Dòng `USD`: điền **Realized Gains Account** ~ 515, **Realized Losses Account** ~ 635, **Unrealized Gains Account** và **Unrealized Losses Account** ~ 413 | USD đủ tài khoản. Nếu công ty demo của bạn dùng nội tệ USD (bản US), chọn ngoại tệ khác, ví dụ `EUR`, và đổi số liệu tương ứng |
| 2 | Nhập tỷ giá | **Currencies** > *Process* > **Exch. Rates** | **Starting Date** 05/12/2026; Exchange Rate Amount 1; Relational Exch. Rate Amount 25.000; Adjustment Exch. Rate Amount 1; Relational Adjmt Exch. Rate Amt 25.000 | Dòng tỷ giá trên **Currency Exchange Rates** |
| 3 | Tạo NCC nước ngoài | *Tìm "Vendors"* > **New** | `V-SMP-NZ`, mã tiền tệ `USD`, nhóm posting NCC nước ngoài (tên tùy bản, kiểm tra trên công ty demo của bạn) | NCC giao dịch bằng USD |
| 4 | Lập hóa đơn mua | *Tìm "Purchase Invoices"* > **New** | NCC `V-SMP-NZ`, ngày 05/12/2026, dòng Item `SMP` 10.000 KG × 3,20, location `NM1` | Hóa đơn 32.000 USD |
| 5 | Ghi sổ | **Post** | | Vendor Ledger Entry: 32.000 USD, quy đổi 800.000.000 |

### Bài tập 2: Đánh giá lại cuối tháng

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Nhập tỷ giá cuối tháng | **Currency Exchange Rates** | **Starting Date** 31/12/2026; Relational Exch. Rate Amount và Relational Adjmt Exch. Rate Amt 25.300 | Tỷ giá mới |
| 2 | Xem trước | *Tìm "Exch. Rates Adjustment"* (hoặc **Currencies** > **Adjust Exchange Rates**) | Ngày kết thúc 31/12/2026; ngày ghi sổ 31/12/2026; số chứng từ `DGTG-2612`; lọc tiền tệ `USD`; chọn **Preview Posting** | Thấy dòng lỗ chưa thực hiện 9.600.000 |
| 3 | Chạy thật | Cùng request page > **OK** | | Detailed Vendor Ledger Entry mới loại chênh lệch chưa thực hiện |

### Bài tập 3: Thanh toán và chênh lệch đã thực hiện

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Nhập tỷ giá ngày trả | **Currency Exchange Rates** | **Starting Date** 15/01/2027; 25.200 | Tỷ giá mới |
| 2 | Lập dòng trả tiền | *Tìm "Payment Journals"* | Ngày 15/01/2027; tài khoản NCC `V-SMP-NZ`; mã tiền tệ `USD`; số tiền 32.000; áp vào hóa đơn ngày 05/12 | Dòng thanh toán đã áp |
| 3 | Ghi sổ | **Post** | | Hóa đơn đóng; tổng lỗ tỷ giá của khoản nợ là 6.400.000 |
| 4 | Xem chi tiết | *Tìm "Vendor Ledger Entries"* > dòng hóa đơn > **Detailed Ledger Entries** | | Thấy dòng chênh lệch chưa thực hiện và dòng đã thực hiện. Khi áp thanh toán, BC đảo phần chênh lệch chưa thực hiện đã ghi lúc đánh giá lại và ghi phần chênh lệch đã thực hiện thay vào; hãy đọc kỹ các dòng trên sandbox |

### Bài tập 4: Dựng hai công ty và thiết lập IC

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo công ty | *Tìm "Companies"* > hướng dẫn **Create New Company** | `SUA-SX`, `SUA-PP`, `SUA-HN`, mẫu **Production - Setup Data Only** (hoặc **Copy** từ CRONUS để có sẵn dữ liệu) | Ba công ty trong cùng sandbox |
| 2 | Thiết lập IC ở `SUA-SX` | *Tìm "Intercompany Setup"* | Mã đối tác IC của mình `ICSX` | Công ty có mã IC |
| 3 | Sơ đồ tài khoản IC | **Intercompany Setup** > **IC Chart of Accounts** > **Copy from Chart of Accounts**, rồi **Chart of Accounts Mapping** > **Map to Acc. with Same No** | Chọn các tài khoản doanh thu, giá vốn, công nợ, hàng tồn kho | Tài khoản IC ánh xạ hai chiều |
| 4 | Khai đối tác | FastTab **Intercompany Partners** > **Add** | Đối tác `ICPP`; **Customer No.** = khách đại diện cho `SUA-PP` (tạo khách `IC-PP`) | Đối tác IC |
| 5 | Lặp lại ở `SUA-PP` | Đăng nhập công ty `SUA-PP` (đổi công ty ở **My Settings**) | Mã IC `ICPP`; đối tác `ICSX` với **Vendor No.** = NCC `IC-SX`; bật **Auto. Accept Transactions** | Hai bên khai báo nhau |
| 6 | Gắn mã IC | **Customer Card** `IC-PP` ở SX; **Vendor Card** `IC-SX` ở PP | **IC Partner Code** | Chứng từ với khách/NCC này đi qua IC |
| 7 | Chẩn đoán | **Intercompany Setup** | Xem các ô **Intercompany Setup Diagnostics** | Không còn thành phần thiếu |

### Bài tập 5: Đơn bán liên công ty

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Lập đơn bán ở `SUA-SX` | *Tìm "Sales Orders"* > **New** | Khách `IC-PP`; dòng `SP-800` 10.000 `LON` × 300.000 | Đơn 3.000.000.000 |
| 2 | Gửi chứng từ IC | **Send IC Sales Order** | | Giao dịch vào outbox của SX |
| 3 | Gửi cho đối tác | *Tìm "Intercompany Outbox Transactions"* > **Send to Intercompany Partner** (bỏ qua nếu đã tự gửi) | | Giao dịch sang inbox của PP |
| 4 | Nhận ở `SUA-PP` | *Tìm "Intercompany Inbox Transactions"* > **Accept** > **Complete IC Inbox Action** > **OK** (bỏ qua nếu tự nhận) | | Purchase Order mới với NCC `IC-SX` |
| 5 | Ghi sổ hai bên | SX: post giao hàng và hóa đơn; PP: nhận hàng, post hóa đơn mua | | SX doanh thu nội bộ 3 tỷ; PP tồn kho 3 tỷ |

Nhật ký liên công ty: *tìm "Intercompany General Journals"*, điền **IC Partner G/L Acc. No.** là tài khoản IC bên đối tác sẽ ghi. Dùng cho phí dịch vụ nội bộ, ví dụ SX tính phí quản lý cho PP. Learn ghi chú dòng nhật ký IC quy đổi sang nội tệ theo tỷ giá hiện hành và không mang mã tiền tệ.

### Bài tập 6: Hợp nhất

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Khai đơn vị | Đăng nhập `SUA-HN` > *Tìm "Business Units"* > **New** | Hai đơn vị `SX`, `PP`; **Consolidate** bật; **Consolidation %** 100; **Default Data Import** *Database* | Hai Business Unit |
| 2 | Kiểm tra dữ liệu | **Business Units** > **Test Database** | | Không lệch số tài khoản hay mã dimension |
| 3 | Chạy hợp nhất | **Business Units** > **Consolidate** (batch **Run Consolidation**) | Kỳ 01/12/2026 đến 31/12/2026 | Số dư hai công ty vào `SUA-HN` |
| 4 | Loại trừ nội bộ | Nhật ký chung trong `SUA-HN`; xem trước bằng **G/L Consolidation Eliminations** | Nợ doanh thu nội bộ 3.000.000.000 / Có giá vốn nội bộ 3.000.000.000; Nợ công nợ phải trả nội bộ / Có công nợ phải thu nội bộ | Doanh thu tập đoàn chỉ còn phần bán cho `NPP-HCM` |
| 5 | Xem báo cáo | **Consolidated Trial Balance** | | Bảng cân đối thử hợp nhất |

Learn cũng có hướng dẫn **Company Consolidation** trong **Assisted Setup** (mục **Process Consolidations**) cho trường hợp sở hữu 100% và không loại trừ công ty nào.

## Bút toán và sổ phụ

| Nghiệp vụ | Nợ | Có | Số tiền (đồng) | Entry |
|---|---|---|---|---|
| Hóa đơn SMP 05/12 | TK tồn kho (Inventory Posting Setup) ~ 152 | Công nợ NCC ~ 331 | 800.000.000 | Item Ledger Entry, Value Entry, Vendor Ledger Entry (USD + LCY), G/L Entry |
| Đánh giá lại 31/12 | **Unrealized Losses Account** ~ 413 | ~ 331 | 9.600.000 | Detailed Vendor Ledg. Entry, G/L Entry |
| Trả tiền 15/01 (theo TT200, gộp) | ~ 331 | Ngân hàng ~ 1122 | 806.400.000 | Bank Account Ledger Entry, Detailed Vendor Ledg. Entry |
| Lỗ tỷ giá thuần của khoản nợ | ~ 635 | | 6.400.000 | G/L Entry |
| IC: SX bán cho PP | ~ 131 (khách `IC-PP`) | ~ 511 nội bộ | 3.000.000.000 | Cust. Ledger Entry ở SX |
| IC: PP mua của SX | ~ 156 | ~ 331 (NCC `IC-SX`) | 3.000.000.000 | Vendor Ledger Entry ở PP |

VAT của giao dịch nội bộ và thuế nhập khẩu SMP (thuế, phí hải quan phân bổ bằng item charge) không đưa vào bảng để giữ ví dụ gọn; xem [Bài 12](12-mua-hang-cong-no-phai-tra.md) và [Bài 20](20-gia-von-hang-ton-kho.md).

## Kiểm tra

- **Vendor Ledger Entries** của `V-SMP-NZ`: cột số tiền USD và số tiền LCY; sau đánh giá lại, số tiền LCY còn lại = 809.600.000.
- **Currencies**: trường **Last Date Adjusted** = 31/12/2026 sau khi chạy batch job.
- Ở `SUA-PP`: **Handled Intercompany Inbox Transactions** có giao dịch đã nhận; Purchase Order có số chứng từ IC của SX.
- Báo cáo **Intercompany Transactions** (ID 512) liệt kê bán, mua, nhật ký nội bộ để đối chiếu hai bên.
- Ở `SUA-HN`: **Consolidated Trial Balance** cân; sau loại trừ, doanh thu = doanh thu PP bán cho `NPP-HCM`.

## Điểm dễ sai

- **Nhập tỷ giá ngược chiều.** Exchange Rate Amount là số đơn vị ngoại tệ, Relational là số đồng tương ứng. Nhập 25.000 vào ô ngoại tệ và 1 vào ô relational làm mọi hóa đơn sai 625 triệu lần.
- **Nghĩ dịch vụ tỷ giá tự đánh giá lại.** **Update Exchange Rates** chỉ lấy tỷ giá mới; vẫn phải chạy batch job điều chỉnh tỷ giá trước khi khóa sổ.
- **Dùng ACY để hợp nhất công ty con nước ngoài.** Learn nói rõ ACY không phải công cụ quy đổi báo cáo; dùng **Consol. Translation Method** trên công ty hợp nhất.
- **Ánh xạ IC chỉ một chiều.** Chứng từ gửi đi dùng ánh xạ từ tài khoản của mình sang tài khoản IC; chứng từ nhận về dùng chiều ngược lại. Thiếu một chiều thì inbox báo lỗi khi **Accept**.
- **Quên loại trừ.** Hợp nhất xong mà không ghi bút toán loại trừ thì doanh thu tập đoàn bị cộng hai lần (3 tỷ nội bộ + 3,6 tỷ bán ra). Nếu PP còn tồn kho mua của SX, phải loại trừ cả lãi chưa thực hiện trong hàng tồn.

## Liên hệ khi tự xây ERP

- Mọi dòng công nợ ngoại tệ lưu cả `amount` (nguyên tệ), `currency_code`, `amount_lcy`, và chênh lệch tỷ giá là **dòng chi tiết mới** (giống Detailed Ledger Entry), không sửa `amount_lcy` của dòng gốc.
- Bảng tỷ giá có khóa `(currency, starting_date)`, truy vấn lấy dòng có `starting_date <= ngày giao dịch` gần nhất. Tách tỷ giá giao dịch và tỷ giá đánh giá lại nếu luật cho phép khác nhau.
- Liên công ty là bài toán **outbox/inbox**: bên gửi ghi giao dịch vào bảng outbox trong cùng transaction với chứng từ, một worker đẩy sang bên nhận, bên nhận chấp nhận rồi mới sinh chứng từ. Đây chính là mẫu transactional outbox quen thuộc khi làm microservice NestJS.
- Đa công ty trong một database: mọi bảng nghiệp vụ có `company_id` và mọi truy vấn lọc theo nó (row-level security trong PostgreSQL là một lựa chọn). Công ty hợp nhất chỉ đọc số dư, không ghi giao dịch.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `90.10.050.101` | Define accounting and reporting currencies ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `90.10.050.701` | Use a custom exchange rate provider ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `90.60.060.201` | Perform vendor open transactions currency revaluation ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.060.301` | Perform bank balance currency revaluation ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.060.401` | Perform main account (GL) currency revaluation ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.10.010.201` | Create and manage companies (legal entities) ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `90.10.010.101` | Configure intercompany relationships ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `65.20.025.676` | Create an intercompany sales order ([65-20](../d365-bpc/65-order-to-cash/65-20-manage-sales-orders.md)) |
| `90.50.043.101` | Process intercompany transactions ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `90.10.010.401` | Define consolidation companies ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `90.60.080.101` | Consolidate online ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.080.501` | Manual eliminations ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |

## Câu hỏi tự kiểm tra

1. Hóa đơn 32.000 USD ghi nhận ở tỷ giá 25.000, cuối tháng tỷ giá 25.300. Batch job điều chỉnh ghi gì?
<details><summary>Đáp án</summary>Lỗ tỷ giá chưa thực hiện 9.600.000 đồng vào Unrealized Losses Account, đối ứng tăng công nợ phải trả trên sổ cái; sinh một Detailed Vendor Ledger Entry mới cho hóa đơn.</details>

2. Bật dịch vụ tỷ giá tự động rồi thì có cần chạy batch job điều chỉnh không?
<details><summary>Đáp án</summary>Có. Dịch vụ chỉ cập nhật bảng Currency Exchange Rates; các bút toán đã ghi chỉ được đánh giá lại khi chạy Adjust Exchange Rates / Exch. Rates Adjustment.</details>

3. Additional Reporting Currency khác Consolidation thế nào?
<details><summary>Đáp án</summary>ACY ghi thêm một cột số tiền theo đồng tiền khác cho chính công ty đó. Consolidation gom số dư nhiều công ty vào công ty hợp nhất, có quy đổi theo Consol. Translation Method và tỷ lệ sở hữu. ACY không thay được hợp nhất.</details>

4. Bên bán gửi đơn IC, bên mua thấy chứng từ ở đâu và làm gì?
<details><summary>Đáp án</summary>Ở Intercompany Inbox Transactions. Chọn Accept, hoàn tất trên Complete IC Inbox Action để BC tạo Purchase Order; nếu đối tác bật Auto. Accept Transactions thì tự tạo và giao dịch nằm ở Handled Intercompany Inbox Transactions.</details>

5. Hai công ty ở hai environment khác nhau thì hợp nhất bằng cách nào?
<details><summary>Đáp án</summary>Trên Business Unit chọn Default Data Import = API và điền API's Endpoint lấy từ trang Consolidation Setup của công ty con; hoặc dùng File Format để xuất, nhập file .xml.</details>

6. Nhà máy và kho thành phẩm thuộc cùng một pháp nhân có nên tách hai công ty BC?
<details><summary>Đáp án</summary>Không. Dùng location và dimension. Chỉ tách công ty khi là pháp nhân riêng cần sổ sách, báo cáo tài chính riêng.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/finance-set-up-currencies
- https://learn.microsoft.com/dynamics365/business-central/finance-how-update-currencies
- https://learn.microsoft.com/dynamics365/business-central/finance-how-setup-additional-currencies
- https://learn.microsoft.com/training/modules/adjust-exchange-rates-dynamics-365-business-central/3-exercise
- https://learn.microsoft.com/dynamics365/business-central/intercompany-manage
- https://learn.microsoft.com/dynamics365/business-central/intercompany-how-setup
- https://learn.microsoft.com/dynamics365/business-central/intercompany-how-work-documents-journals
- https://learn.microsoft.com/dynamics365/business-central/intercompany-how-manage-intercompany-inbox
- https://learn.microsoft.com/dynamics365/business-central/finance-consolidated-company-reporting
- https://learn.microsoft.com/dynamics365/business-central/finance-consolidated-company-reporting-setup
- https://learn.microsoft.com/dynamics365/business-central/about-new-company
