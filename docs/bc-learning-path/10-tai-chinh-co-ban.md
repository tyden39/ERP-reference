# Bài 10: Tài chính cơ bản: hệ thống tài khoản, nhật ký chung, VAT, kỳ kế toán (Record to report 90)

[← Lộ trình](README.md) · Trước: [Bài 01](01-mo-hinh-du-lieu-bc.md) · Tiếp: [Bài 11](11-ton-kho-co-ban.md)

## Mục tiêu

- Sau bài này bạn đọc được hệ thống tài khoản (Chart of Accounts) của Business Central (BC), biết loại tài khoản *Posting*, *Heading*, *Total*, *Begin-Total*, *End-Total* và cách gắn account category để lên báo cáo.
- Sau bài này bạn ghi được bút toán bằng **General Journals** (nhật ký chung), xem trước bằng **Preview Posting**, và tạo bút toán định kỳ bằng **Recurring General Journals**.
- Sau bài này bạn dựng được bộ posting group tài chính dùng cho cả lộ trình: nhóm general business/product, nhóm VAT, nhóm khách hàng, nhóm nhà cung cấp, nhóm tài khoản ngân hàng.
- Sau bài này bạn khóa và mở kỳ ghi sổ bằng **Allow Posting From/To** trên **General Ledger Setup** và **User Setup**, và hiểu vai trò của **Accounting Periods**.
- Sau bài này bạn tạo được một tài khoản ngân hàng (**Bank Accounts**) và ghi nghiệp vụ góp vốn vào ngân hàng.

## Cần biết trước

Học xong [Bài 00](00-chuan-bi-moi-truong.md) (môi trường CRONUS, ô tìm kiếm Tell me Alt+Q, ngày làm việc) và [Bài 01](01-mo-hinh-du-lieu-bc.md) (master data, chứng từ, nhật ký, entry, posting group). Bài này tạo các posting group mà Bài 12, 12, 13__KEEP dùng lại, nên hãy làm hết phần thực hành trước khi sang bài sau. Trong ví dụ, mọi nghiệp vụ diễn ra trong tháng 11/2026. Số tiền ghi theo đồng Việt Nam; trong CRONUS bạn cứ nhập nguyên con số, hệ thống tính theo đồng tiền nội tệ của công ty demo.

> **Trên CRONUS USA (bản US).** Nội tệ là USD và thuế dùng sales tax, không có VAT. Hãy làm các posting group General, Customer, Vendor, Bank như bài tập 3; các bước VAT (bước 3 đến 5 và các trường VAT ở bước 10) thì đọc để hiểu, hoặc làm trên một sandbox bản có VAT như [Bài 00](00-chuan-bi-moi-truong.md) gợi ý. Nếu trang của bạn không có trường VAT nào, bỏ qua trường đó. Khi tạo khách và NCC ở các bài sau, để trống **Tax Area Code** để chứng từ không tính thuế (kiểm trên màn hình của bạn); số tiền khi đó không có dòng thuế 10% như bảng trong bài.

## Khái niệm

### Sổ cái là đích đến của mọi chứng từ

Kế toán Việt Nam quen với hệ thống tài khoản theo Thông tư 200 (111, 112, 131, 152, 331, 511, 632...). BC cũng có một sổ cái (general ledger) duy nhất, nhưng điểm khác lớn là: **người dùng ít khi chọn tài khoản trực tiếp**. Khi bạn ghi hóa đơn bán, hệ thống tự tìm tài khoản doanh thu, phải thu, thuế đầu ra qua các posting group (xem Bài 01). Chỉ những nghiệp vụ không đi qua chứng từ (góp vốn, chi phí trả thẳng, phân bổ, điều chỉnh) mới ghi tay bằng nhật ký chung.

| Khái niệm nghiệp vụ | Cách BC mô hình hóa | Bảng / trang |
|---|---|---|
| Hệ thống tài khoản | Danh sách tài khoản, mỗi tài khoản có **Account Type** | Trang **Chart of Accounts**, **G/L Account Card**, bảng `G/L Account` |
| Phân loại để lên báo cáo | **Account Category** (6 nhóm: *Assets*, *Liabilities*, *Equity*, *Income*, *Cost of Goods*, *Expense*) và subcategory tự định nghĩa | Trang **G/L Account Categories** |
| Chứng từ kế toán tổng hợp | Dòng nhật ký (journal line) theo template và batch | **General Journals**, bảng `Gen. Journal Line` |
| Bút toán đã ghi sổ | Dòng sổ cái bất biến | `G/L Entry`, `VAT Entry`, `Bank Account Ledger Entry` |
| Kỳ kế toán | Các kỳ tháng gom thành năm tài chính | **Accounting Periods** |
| Khóa sổ theo ngày | Khoảng ngày được phép ghi sổ | **General Ledger Setup**, **User Setup** |

**Loại tài khoản** (trường **Account Type**): chỉ tài khoản *Posting* mới nhận bút toán. *Heading* là dòng tiêu đề, *Total* cộng theo trường **Totaling**, còn cặp *Begin-Total* / *End-Total* bao một khối tài khoản. Sau khi thêm tài khoản, chạy **Indent Chart of Accounts** (nhóm **Process**) để hệ thống thụt lề và tự điền **Totaling** cho dòng *End-Total*. Lưu ý: hành động này ghi đè mọi giá trị **Totaling** bạn đã gõ tay trên dòng *End-Total*.

**Trường quan trọng trên G/L Account Card** (tên lấy theo bảng `G/L Account`):

| Trường | Ý nghĩa | Gợi ý cho ví dụ |
|---|---|---|
| **Income/Balance** | Tài khoản kết quả kinh doanh hay bảng cân đối | Chi phí thuê kho: kết quả kinh doanh |
| **Account Category**, **Account Subcategory Descript.** | Nhóm lên báo cáo | *Expense* |
| **Direct Posting** | Cho phép ghi tay từ nhật ký. Tắt với tài khoản đối ứng tự động (131, 331, 152...) để người dùng không ghi thẳng vào đó | Bật cho tài khoản chi phí, tắt cho tài khoản công nợ |
| **Gen. Posting Type** | *Purchase* hoặc *Sale*, quyết định VAT đầu vào hay đầu ra khi ghi từ nhật ký | *Purchase* |
| **Gen. Bus./Prod. Posting Group**, **VAT Bus./Prod. Posting Group** | Giá trị mặc định đổ xuống dòng nhật ký | `NOIDIA` / `VAT10` |
| **Blocked** | Chặn dùng tài khoản | Dùng khi ngừng một tài khoản cũ |

### Posting group tài chính

Bài 01 đã giới thiệu ý tưởng. Bảng dưới là bộ posting group mà bài này tạo, dùng xuyên suốt lộ trình. Mã do ta tự đặt; CRONUS có sẵn các mã khác (tên cụ thể tùy bản), bạn không cần xóa chúng.

| Loại | Trang | Mã tạo trong bài | Tài khoản cần chỉ (tương ứng TT200) |
|---|---|---|---|
| General business | **Gen. Business Posting Groups** | `NOIDIA` (đối tác trong nước) | |
| General product | **Gen. Product Posting Groups** | `NVL` (nguyên liệu, bao bì), `THANHPHAM` (thành phẩm, bán thành phẩm), `HANGHOA` (hàng phân phối) | |
| Kết hợp hai nhóm trên | **General Posting Setup** | Các dòng `NOIDIA` x từng nhóm sản phẩm, và dòng nhóm business để trống x từng nhóm sản phẩm | **Sales Account** ~ 511, **Purch. Account** ~ 611/152, **COGS Account** ~ 632, **Inventory Adjmt. Account** ~ 632/811, **Direct Cost Applied Account**, **Sales Credit Memo Account** ~ 5213, **Purch. Credit Memo Account** |
| VAT business | **VAT Business Posting Groups** | `NOIDIA` | |
| VAT product | **VAT Product Posting Groups** | `VAT10` | |
| Kết hợp VAT | **VAT Posting Setup** | `NOIDIA` x `VAT10`, *Normal VAT*, 10% | **Sales VAT Account** ~ 3331, **Purchase VAT Account** ~ 1331 |
| Khách hàng | **Customer Posting Groups** | `NOIDIA` | **Receivables Account** ~ 131 |
| Nhà cung cấp | **Vendor Posting Groups** | `NOIDIA` | **Payables Account** ~ 331 |
| Ngân hàng | **Bank Account Posting Groups** | `NH-VND` | Tài khoản tiền gửi ~ 1121 |

Ba bảng khác nhau (Gen. Business, VAT Business, Customer/Vendor posting group) có thể dùng trùng mã `NOIDIA` vì chúng là các bảng độc lập. Nhóm tồn kho (**Inventory Posting Groups**) sẽ tạo ở [Bài 11](11-ton-kho-co-ban.md).

Dòng **General Posting Setup** có nhóm business để trống dùng cho giao dịch không có đối tác, ví dụ điều chỉnh tồn kho bằng **Item Journals** ở Bài 11 (kinh nghiệm thực tế; *chưa kiểm trên Learn* câu chữ chính thức). Learn gợi ý sao chép tài khoản từ một dòng có sẵn để đỡ nhập tay; tên action sao chép cụ thể *chưa kiểm trên Learn*, bạn xem trên thanh action của trang.

### VAT và bản US dùng sales tax

Một dòng hóa đơn hay dòng nhật ký mang hai mã: **VAT Bus. Posting Group** (từ khách/NCC) và **VAT Prod. Posting Group** (từ mặt hàng hoặc tài khoản). Tổ hợp hai mã tra trong **VAT Posting Setup** ra **VAT Calculation Type**, **VAT %** và tài khoản thuế. **VAT Calculation Type** có các giá trị *Normal VAT*, *Reverse Charge VAT*, *Full VAT*, *Sales Tax*. Ví dụ dùng *Normal VAT* 10%. **VAT Identifier** nên khác nhau cho mỗi mức thuế suất.

Learn khuyên dùng trình hướng dẫn **Set up Value-Added Tax (VAT)** trong **Assisted Setup**, nhưng nó chỉ chạy được khi công ty chưa có giao dịch VAT. CRONUS đã có giao dịch, nên bài này tạo tay.

Nếu bạn mở môi trường bản **US**, công ty không dùng VAT mà dùng sales tax: thiết lập trên trang **Tax Setup** (tài khoản **Tax Account (Sales)**, **Tax Account (Purchases)**) và trang **Tax Details** (thuế suất theo tax jurisdiction, tax group, ngày hiệu lực), có trình **Set Up Sales Tax**. Tax area gán cho khách hàng và location, tax group gán cho mặt hàng và tài khoản. Trên khách hàng có trường **Tax Area Code** (mã tax area để tính sales tax) và **Tax Liable** (khách có chịu sales tax hay không). Học kế toán Việt Nam thì nên tạo sandbox bản có VAT (ví dụ bản W1 hoặc một nước châu Âu), *kiểm tra trên công ty demo của bạn*.

### Kỳ kế toán và khóa sổ là hai việc khác nhau

| Công cụ | Làm gì | Không làm gì |
|---|---|---|
| **Accounting Periods** (**Create Year**, **Close Year**) | Chia năm tài chính thành kỳ; đánh dấu **New Fiscal Year** cho kỳ đầu năm; dùng cho báo cáo và khóa năm | Không chặn ghi sổ. **Closed** và **Date Locked** không ngăn posting |
| **General Ledger Setup**: **Allow Posting From**, **Allow Posting To** | Khoảng ngày cả công ty được ghi sổ | |
| **User Setup**: **Allow Posting From**, **Allow Posting To** (theo **User ID**) | Ghi đè khoảng ngày cho từng người, ưu tiên cao hơn General Ledger Setup | |

Thứ tự ưu tiên: **User Setup**, rồi **General Ledger Setup**, rồi **General Journal Templates** (khi bật **Journal Templ. Name Mandatory**). Mỗi biên có thể nhập ngày cố định hoặc công thức ngày (**Allow Posting From Date Formula**); nhập cái này sẽ xóa cái kia. Năm đã **Close Year** không mở lại được, và luôn phải còn ít nhất một năm tài chính mở.

### Số chứng từ và chứng từ gốc

Mỗi batch nhật ký có dãy số (number series) cấp **Document No.**. Các dòng cùng **Document No.** và cùng ngày phải cân Nợ/Có thì mới post được; nếu số bị nhảy, dùng **Renumber Document Numbers**. Số hóa đơn hay số séc của bên ngoài ghi vào **External Document No.**. Mặc định dãy số tài chính không cho phép nhảy số (**Allow Gaps in Nos.** tắt) vì yêu cầu kiểm toán. Đây chính là chứng từ gốc theo nghĩa kế toán Việt Nam: một số chứng từ, nhiều dòng Nợ/Có.

### Luồng ghi sổ một dòng nhật ký

```mermaid
flowchart LR
  A[General Journals<br/>dòng nhật ký] -->|Preview Posting| P[G/L Entries Preview]
  A -->|Post| G[G/L Entry]
  A -->|Account Type = Bank Account| B[Bank Account Ledger Entry]
  A -->|Gen. Posting Type + VAT groups| V[VAT Entry]
  G --> R[G/L Register]
  G --> F[Báo cáo tài chính theo Account Category]
```

## Thực hành trên Business Central

### Bài tập 1: Đọc hệ thống tài khoản và tạo tài khoản chi phí

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Xem cấu trúc tài khoản | Tìm (Alt+Q) "Chart of Accounts" > mở trang **Chart of Accounts** | Đọc cột **Account Type**, **Income/Balance**, **Direct Posting** | Thấy các khối *Begin-Total*/*End-Total* thụt lề |
| 2 | Xem nhóm báo cáo | Tìm "G/L Account Categories" > mở **G/L Account Categories** | Đọc 6 nhóm và subcategory | Hiểu tài khoản nào lên bảng cân đối, tài khoản nào lên kết quả kinh doanh |
| 3 | Tìm số tài khoản sẽ dùng | **Chart of Accounts** | Ghi lại số của: tiền gửi ngân hàng (~1121), vốn góp chủ sở hữu (~4111), phải thu (~131), phải trả (~331), doanh thu (~511), giá vốn (~632), thuế GTGT đầu ra (~3331) và đầu vào (~1331), hàng tồn kho (~152, 155, 156) | Bảng tra 10 tài khoản của riêng bạn. Số trong CRONUS khác số TT200, *kiểm tra trên công ty demo của bạn* |
| 4 | Tạo tài khoản mới | **Chart of Accounts** > **New** | **No.**: một số chưa dùng trong khối chi phí; **Name**: Chi phí thuê kho NM1; **Account Type**: *Posting*; **Income/Balance**: kết quả kinh doanh; **Account Category**: *Expense*; **Direct Posting**: bật | Tài khoản xuất hiện trong khối chi phí |
| 5 | Thụt lề lại | **Chart of Accounts** > **Process** > **Indent Chart of Accounts** | | Tài khoản mới nằm đúng khối, tổng cộng đúng |
| 6 | Xem nơi dùng tài khoản | **G/L Account Card** > **Where-Used** | | Danh sách posting group đang trỏ vào tài khoản (tài khoản mới thì trống) |

### Bài tập 2: Kỳ kế toán và khoảng ngày được ghi sổ

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Kiểm tra năm 2026 | Tìm "Accounting Periods" > **Accounting Periods** | Tìm dòng **Starting Date** 01/01/2026 có **New Fiscal Year** | Nếu đã có thì bỏ qua bước 2 |
| 2 | Tạo năm nếu thiếu | **Accounting Periods** > **Create Year** | **Starting Date**: 01/01/2026; **No. of Periods**: 12; **Period Length**: 1M | 12 kỳ tháng, kỳ đầu có **New Fiscal Year** |
| 3 | Tạo trước năm 2027 | **Create Year** | 01/01/2027, 12, 1M | Bài 13 có nghiệp vụ nhắc nợ cuối năm cần năm sau mở |
| 4 | Đặt khoảng ngày công ty | Tìm "General Ledger Setup" > **General Ledger Setup** | **Allow Posting From**: 01/11/2026; **Allow Posting To**: 31/01/2027 | Ngày ngoài khoảng sẽ bị chặn khi post |
| 5 | Đặt khoảng ngày cho chính bạn | Tìm "User Setup" > **User Setup** > **New** | **User ID**: tài khoản của bạn; **Allow Posting From** / **Allow Posting To** giống bước 4 | Sau này thu hẹp dòng này để thử việc bị chặn |

Không bấm **Close Year** trong lúc học: năm đã đóng không mở lại được. Đóng năm thuộc [Bài 30](30-khoa-so-cuoi-ky.md).

### Bài tập 3: Dựng bộ posting group tài chính

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Nhóm đối tác | Tìm "Gen. Business Posting Groups" | **New**: `NOIDIA`, mô tả "Đối tác trong nước" | |
| 2 | Nhóm sản phẩm | Tìm "Gen. Product Posting Groups" | `NVL` (nguyên liệu, bao bì), `THANHPHAM` (thành phẩm, bán thành phẩm), `HANGHOA` (hàng phân phối) | |
| 3 | Nhóm VAT đối tác | Tìm "VAT Business Posting Groups" | `NOIDIA` | |
| 4 | Nhóm VAT sản phẩm | Tìm "VAT Product Posting Groups" | `VAT10`, mô tả "Thuế GTGT 10%" | |
| 5 | Tổ hợp VAT | Tìm "VAT Posting Setup" > **New** | **VAT Bus. Posting Group**: `NOIDIA`; **VAT Prod. Posting Group**: `VAT10`; **VAT Calculation Type**: *Normal VAT*; **VAT %**: 10; **VAT Identifier**: `VAT10`; **Sales VAT Account** ~ 3331; **Purchase VAT Account** ~ 1331 | Một dòng VAT dùng chung cho mua và bán |
| 6 | Tổ hợp hạch toán | Tìm "General Posting Setup" > **New** (mỗi tổ hợp một dòng) | `NOIDIA` x `NVL`, `NOIDIA` x `THANHPHAM`, `NOIDIA` x `HANGHOA`, và (trống) x 3 nhóm trên. Điền **Sales Account**, **Purch. Account**, **COGS Account**, **Inventory Adjmt. Account**, **Direct Cost Applied Account**, **Sales Credit Memo Account**, **Purch. Credit Memo Account** theo bảng tra ở Bài tập 1 | 6 dòng đủ tài khoản. Có thể chép tài khoản từ một dòng có sẵn của CRONUS rồi sửa |
| 7 | Nhóm phải thu | Tìm "Customer Posting Groups" | `NOIDIA`, **Receivables Account** ~ 131 | |
| 8 | Nhóm phải trả | Tìm "Vendor Posting Groups" | `NOIDIA`, **Payables Account** ~ 331 | |
| 9 | Nhóm ngân hàng | Tìm "Bank Account Posting Groups" | `NH-VND`, tài khoản sổ cái ~ 1121 | |
| 10 | Gắn mặc định cho tài khoản chi phí | **G/L Account Card** của "Chi phí thuê kho NM1" | **Gen. Posting Type**: *Purchase*; **Gen. Bus. Posting Group**: `NOIDIA`; **Gen. Prod. Posting Group**: `NVL` (tạm dùng, không ảnh hưởng tài khoản vì dòng nhật ký đã chỉ thẳng tài khoản); **VAT Bus. Posting Group**: `NOIDIA`; **VAT Prod. Posting Group**: `VAT10` | Dòng nhật ký ghi vào tài khoản này tự tách VAT đầu vào |

### Bài tập 4: Tài khoản ngân hàng và nghiệp vụ góp vốn

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo ngân hàng | Tìm "Bank Accounts" > **New** | **No.**: `NH-VCB`; **Name**: Tiền gửi VND; **Bank Acc. Posting Group**: `NH-VND`; **Bank Account No.**: số tài khoản giả định | **Bank Account Card** mới, **Balance** = 0 |
| 2 | Mở nhật ký chung | Tìm "General Journals" > **General Journals** | Chọn một batch (ví dụ batch mặc định của CRONUS). Bấm **Show More Columns** để thấy **Account Type** | |
| 3 | Ghi dòng góp vốn | **General Journals** | **Posting Date**: 01/11/2026; **Document No.**: số batch cấp; **Account Type**: *Bank Account*; **Account No.**: `NH-VCB`; **Description**: Góp vốn đợt 1; **Amount**: 20.000.000.000; **Bal. Account Type**: *G/L Account*; **Bal. Account No.**: tài khoản vốn ~4111 | Amount dương ghi Nợ tài khoản chính, Có tài khoản đối ứng |
| 4 | Xem trước | **Preview Posting** | Trên trang **Posting Preview** chọn **G/L Entry** > **Show Related Entries** | **G/L Entries Preview**: Nợ 1121 / Có 4111 20 tỷ, kèm **Bank Account Ledger Entry** |
| 5 | Ghi sổ | **Post** | | Batch trống. **Bank Account Card** có **Balance** 20.000.000.000 |

Learn nhắc: **không** đưa số dư đầu kỳ của ngân hàng vào sổ cái bằng bút toán ghi thẳng tài khoản G/L, vì sẽ không đối chiếu được ngân hàng. Số dư đầu kỳ ngân hàng nhập qua bank account reconciliation hoặc công cụ **Migrate Business Data**. Ở đây ta ghi một *nghiệp vụ* góp vốn đi qua tài khoản ngân hàng (**Account Type** = *Bank Account*), nên vẫn đối chiếu được.

### Bài tập 5: Chi phí có VAT và bút toán nhiều dòng

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Bật gợi ý cân đối | Tìm "General Journal Batches" (hoặc từ ô batch trên nhật ký) | Trên batch đang dùng, bật **Suggest Balancing Amount** | Dòng đối ứng được điền sẵn số cân |
| 2 | Dòng chi phí | **General Journals** | **Posting Date**: 05/11/2026; **Document No.**: số mới; **External Document No.**: số hóa đơn thuê kho; **Account Type**: *G/L Account*; **Account No.**: Chi phí thuê kho NM1; **Amount**: 55.000.000 | **Gen. Posting Type** và nhóm VAT tự đổ từ tài khoản |
| 3 | Dòng ngân hàng | Dòng kế tiếp, cùng **Document No.** | **Account Type**: *Bank Account*; **Account No.**: `NH-VCB`; **Amount**: -55.000.000 (hoặc để hệ thống gợi ý) | Chứng từ cân |
| 4 | Xem trước và ghi sổ | **Preview Posting** > **Post** | | 3 dòng G/L: Nợ chi phí 50.000.000, Nợ VAT đầu vào 5.000.000, Có ngân hàng 55.000.000. Một **VAT Entry** |

Ghi chú: trên dòng nhật ký có tính VAT, BC hiểu **Amount** là số tiền **gồm** VAT (Learn mô tả trường này là số tiền giao dịch gồm VAT nếu có) và tự tách phần thuế. Hãy luôn xem **Preview Posting** trước khi post để chắc chắn.

### Bài tập 6: Bút toán định kỳ (recurring)

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Mở nhật ký định kỳ | Tìm "Recurring General Journals" | Chọn hoặc tạo batch | |
| 2 | Dòng thuê kho hằng tháng | **Recurring General Journals** | **Recurring Method**: *F Fixed*; **Recurring Frequency**: `1M`; **Posting Date**: 05/12/2026; **Account No.**: Chi phí thuê kho NM1; **Amount**: 55.000.000; **Bal. Account Type**: *Bank Account*; **Bal. Account No.**: `NH-VCB`; **Expiration Date**: 31/12/2027 | |
| 3 | Ghi sổ tháng 12 | **Post** | | Bút toán ngày 05/12/2026. Dòng **vẫn nằm lại**, **Posting Date** nhảy sang 05/01/2027 |
| 4 | Thử kiểu trích trước | Thêm dòng | **Recurring Method**: *RV Reversing Variable*; tiền điện ước tính 30.000.000 cuối tháng | Bút toán đảo tự sinh vào ngày hôm sau, dòng bị xóa số tiền sau khi post |

Các giá trị **Recurring Method**: *F Fixed* (giữ số tiền), *V Variable* (xóa số tiền sau khi post), *B Balance* (phân bổ số dư qua **Allocations**), các biến thể đảo *RF*, *RV*, *RB*, và *BD*, *RBD* phân bổ theo dimension. Phân bổ chi phí cho nhiều bộ phận bằng **Allocations** và **Allocation %** sẽ học ở [Bài 31](31-dimension-phan-tich.md).

## Bút toán và sổ phụ

| Nghiệp vụ | Nợ | Có | Entry sinh ra |
|---|---|---|---|
| Góp vốn 20 tỷ (Bài tập 4) | TK ngân hàng (từ **Bank Account Posting Groups** `NH-VND`) ~ 1121: 20.000.000.000 | TK vốn (chỉ trực tiếp trên dòng) ~ 4111: 20.000.000.000 | 2 `G/L Entry`, 1 `Bank Account Ledger Entry` |
| Thuê kho có VAT (Bài tập 5) | TK chi phí thuê kho ~ 627 hoặc 642: 50.000.000; **Purchase VAT Account** (từ **VAT Posting Setup**) ~ 1331: 5.000.000 | TK ngân hàng ~ 1121: 55.000.000 | 3 `G/L Entry`, 1 `VAT Entry`, 1 `Bank Account Ledger Entry` |
| Thuê kho định kỳ tháng 12 (Bài tập 6) | Như trên | Như trên | Như trên, **Document No.** mới |

Sổ cái của BC là sổ chỉ thêm (append-only): không sửa hay xóa `G/L Entry`. Sai thì ghi bút toán đảo. Learn mô tả việc đảo và sửa bút toán ở bài "Reverse Journal Postings and Undo Receipts/Shipments"; cách làm: mở trang **General Ledger Entries**, chọn bút toán, chọn **Reverse Transaction**, rồi trên trang **Reverse Transaction Entries** chọn **Reverse** (bút toán phải đến từ nhật ký và chỉ đảo được một lần). Muốn chép một bút toán cũ để sửa, bật **Copy to Posted Jnl. Lines** trên template/batch, rồi dùng **Copy Selected Lines to Journal** trên trang **Posted General Journal** (có tùy chọn đổi dấu).

## Kiểm tra

- **Chart of Accounts**: cột số dư của tài khoản 1121 bằng 20.000.000.000 trừ 55.000.000 x 2 = 19.890.000.000 (sau Bài tập 6).
- Trên dòng tài khoản, mở các dòng sổ cái (G/L entries) để xem từng bút toán và **Document No.**
- Bấm Ctrl+Alt+Q (hoặc **Find entries** trên một chứng từ đã post) để mở **Find Entries**, chọn **Search for documents**, nhập **Document No.** của bút toán thuê kho: thấy `G/L Entry`, `VAT Entry`, `Bank Account Ledger Entry` cùng số.
- **Bank Account Card** `NH-VCB`: **Balance** khớp số dư tài khoản 1121 nếu bạn không ghi thẳng vào 1121 từ nơi khác.
- Thu hẹp **Allow Posting To** trên **User Setup** về 30/11/2026, thử post dòng định kỳ ngày 05/01/2027: phải bị chặn với thông báo ngày ghi sổ nằm ngoài khoảng cho phép.

## Điểm dễ sai

- **Tưởng Close Year là khóa sổ tháng.** **Accounting Periods** không chặn ghi sổ; thứ chặn là **Allow Posting From/To**. Đóng năm khi chưa xong là không quay lại được.
- **Bật Direct Posting cho tài khoản công nợ và tồn kho.** Người dùng ghi tay vào 131/331/152 làm sổ cái lệch với sổ chi tiết khách hàng, nhà cung cấp, tồn kho; cuối tháng không đối chiếu nổi.
- **Thiếu dòng General Posting Setup.** Hóa đơn báo lỗi thiếu tài khoản cho một tổ hợp nhóm. Mỗi khi thêm một Gen. Product Posting Group mới, nhớ thêm đủ dòng cho mọi Gen. Business Posting Group đang dùng, kể cả dòng business trống.
- **Nhập số dư ngân hàng đầu kỳ thẳng vào tài khoản G/L.** Learn cảnh báo việc này làm hỏng đối chiếu ngân hàng.
- **Quên Show More Columns.** Ở chế độ ít cột, mọi dòng dùng chung một ngày ghi sổ và bạn không thấy **Account Type**, nên dễ ghi nhầm vào tài khoản G/L thay vì ngân hàng.

## Liên hệ khi tự xây ERP

- Tách **sổ cái bất biến** (bảng entry chỉ insert) khỏi **dòng nhật ký nháp** (bảng sửa thoải mái). Post là một transaction: kiểm tra cân Nợ/Có theo `document_no` + `posting_date`, insert entry, xóa dòng nháp.
- Không bắt người dùng chọn tài khoản: dùng bảng ánh xạ kiểu posting group (khóa ghép `bus_group` x `prod_group` → các cột tài khoản). Đây là chỗ giúp đổi hệ tài khoản mà không sửa code.
- Khóa sổ nên là **khoảng ngày cho phép** theo công ty và theo người dùng, kiểm ở tầng service khi post; danh mục kỳ kế toán chỉ phục vụ báo cáo và đóng năm.
- Dãy số chứng từ tài chính không được nhảy số: cấp số trong cùng transaction với việc post, không cấp lúc mở form.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `90.10.040.201` | Define country-specific chart of accounts in Dynamics 365 Business Central. [90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md) |
| `90.10.040.826` | Add main accounts to an existing chart of accounts in Dynamics 365 Business Central. [90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md) |
| `90.10.040.851` | Disable an account for use in Dynamics 365 Business Central. [90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md) |
| `90.10.020.101` | Create fiscal calendars with monthly periods in Dynamics 365 Business Central. [90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md) |
| `90.10.035.201` | Configure general journal names in Dynamics 365 Business Central. [90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md) |
| `90.10.035.301` | Define general journal number sequences in Dynamics 365 Business Central. [90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md) |
| `90.10.035.511` | Set up posting definitions in Dynamics 365 Business Central. [90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md) |
| `90.10.200.201` | Configure tax rates in Dynamics 365 Business Central. [90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md) |
| `90.25.100.101` | Create bank accounts in Dynamics 365 Business Central. [90-25](../d365-bpc/90-record-to-report/90-25-manage-cash.md) |
| `90.50.040.251` | Manually record journal entries in Dynamics 365 Business Central. [90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md) |
| `90.50.040.301` | Post journals manually in Dynamics 365 Business Central. [90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md) |
| `90.50.040.476` | Record periodic journals in Dynamics 365 Business Central. [90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md) |
| `90.50.040.501` | Reverse journal entries in Dynamics 365 Business Central. [90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md) |
| `90.60.100.301` | Put a period on hold in Dynamics 365 Business Central. [90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md) |

## Câu hỏi tự kiểm tra

1. Bạn đánh dấu **Closed** cho kỳ tháng 10 trên **Accounting Periods**. Người dùng còn ghi sổ được vào ngày 15/10 không?
<details><summary>Đáp án</summary>Còn, nếu 15/10 nằm trong **Allow Posting From/To** của **User Setup** (hoặc **General Ledger Setup** khi người đó không có dòng User Setup). Kỳ kế toán không chặn ghi sổ.</details>

2. Tại sao tài khoản phải thu 131 nên tắt **Direct Posting**?
<details><summary>Đáp án</summary>Vì phải thu phải đi qua `Cust. Ledger Entry` (sổ chi tiết khách hàng). Ghi tay vào 131 tạo bút toán sổ cái không có dòng sổ chi tiết tương ứng, làm lệch đối chiếu công nợ.</details>

3. Một dòng hóa đơn bán có khách thuộc VAT business `NOIDIA` và hàng thuộc VAT product `VAT10`. Hệ thống tìm thuế suất ở đâu?
<details><summary>Đáp án</summary>Trên **VAT Posting Setup**, dòng tổ hợp `NOIDIA` x `VAT10`: lấy **VAT Calculation Type**, **VAT %** và **Sales VAT Account**.</details>

4. Recurring Method *F Fixed* và *V Variable* khác nhau thế nào sau khi post?
<details><summary>Đáp án</summary>*Fixed* giữ nguyên số tiền trên dòng để kỳ sau post lại; *Variable* xóa số tiền, kỳ sau bạn nhập số mới. Cả hai đều dời **Posting Date** theo **Recurring Frequency**.</details>

5. Bạn có hai dòng cùng **Document No.** nhưng tổng không bằng 0. Chuyện gì xảy ra khi post và xử lý ra sao?
<details><summary>Đáp án</summary>Post bị từ chối vì chứng từ không cân. Thêm dòng đối ứng, hoặc bật **Suggest Balancing Amount** trên batch để hệ thống gợi ý số cân; nếu số chứng từ bị lẫn, dùng **Renumber Document Numbers**.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/finance-chart-of-accounts
- https://learn.microsoft.com/dynamics365/business-central/finance-setup-chart-accounts
- https://learn.microsoft.com/dynamics365/business-central/bi-account-categories
- https://learn.microsoft.com/dynamics365/business-central/ui-work-general-journals
- https://learn.microsoft.com/dynamics365/business-central/finance-how-post-transactions-directly
- https://learn.microsoft.com/dynamics365/business-central/ui-how-preview-post-results
- https://learn.microsoft.com/dynamics365/business-central/ui-post-documents-journals
- https://learn.microsoft.com/dynamics365/business-central/ui-find-entries
- https://learn.microsoft.com/dynamics365/business-central/finance-how-reverse-journal-posting
- https://learn.microsoft.com/dynamics365/business-central/finance-posting-groups
- https://learn.microsoft.com/dynamics365/business-central/finance-setup-vat
- https://learn.microsoft.com/dynamics365/business-central/finance-work-with-vat
- https://learn.microsoft.com/dynamics365/business-central/localfunctionality/unitedstates/us-tax-setup
- https://learn.microsoft.com/dynamics365/business-central/localfunctionality/unitedstates/us-sales-tax
- https://learn.microsoft.com/dynamics365/business-central/finance-accounting-periods-and-fiscal-years
- https://learn.microsoft.com/dynamics365/business-central/finance-how-specify-posting-periods
- https://learn.microsoft.com/dynamics365/business-central/ui-create-number-series
- https://learn.microsoft.com/dynamics365/business-central/bank-how-setup-bank-accounts
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.finance.generalledger.account.g-l-account
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.finance.generalledger.setup.general-posting-setup
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.finance.vat.setup.vat-posting-setup
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/enum/microsoft.foundation.enums.tax-calculation-type
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.finance.generalledger.journal.gen.-journal-line
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/system.security.user.user-setup
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.sales.customer.customer-posting-group
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.purchases.vendor.vendor-posting-group
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.sales.customer.customer
