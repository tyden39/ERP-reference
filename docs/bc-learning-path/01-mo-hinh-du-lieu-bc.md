# Bài 01: Mô hình dữ liệu của Business Central: master data, chứng từ, nhật ký, entry, posting group

[← Lộ trình](README.md) · Trước: [Bài 00](00-chuan-bi-moi-truong.md) · Tiếp: [Bài 10](10-tai-chinh-co-ban.md)

## Mục tiêu

- Sau bài này bạn phân biệt được bốn loại dữ liệu của Business Central: master data, chứng từ, nhật ký và entry.
- Sau bài này bạn hiểu ghi sổ (posting) làm gì và vì sao entry đã ghi không sửa, chỉ đảo hoặc bù.
- Sau bài này bạn biết posting group nối master data với tài khoản sổ cái như thế nào, trước khi cấu hình thật ở Bài 10.
- Sau bài này bạn đọc được một luồng chứng từ bất kỳ thành chuỗi: chứng từ mở > phát hành > ghi sổ > chứng từ đã ghi + entry.
- Sau bài này bạn biết số chứng từ được cấp từ đâu (**No. Series**).

## Cần biết trước

Học xong [Bài 00](00-chuan-bi-moi-truong.md): đã đặt được **Work Date**, dùng được Tell me và **Find entries**. Bài này chủ yếu là khái niệm, thực hành chỉ đọc dữ liệu demo của CRONUS, không ghi sổ gì.

## Khái niệm

### Bốn loại dữ liệu

| Loại | Ví dụ trong BC | Đặc điểm | Ví dụ sữa bột |
|---|---|---|---|
| Master data (dữ liệu gốc) | **Customer**, **Vendor**, **Item**, **G/L Account**, **Location**, **Bank Account**, **Fixed Asset** | Sống lâu, sửa được, mang các mã cấu hình (posting group, đơn vị tính, kho mặc định). | Khách `NPP-HCM`, mặt hàng `SP-800`, kho `NM1` |
| Chứng từ (document) | **Sales Order**, **Purchase Order**, **Transfer Order**, **Production Order** | Có phần đầu và dòng. Còn sửa được cho tới khi ghi sổ. Thể hiện một ý định nghiệp vụ. | Đơn bán 10.000 lon `SP-800` cho `NPP-HCM` |
| Nhật ký (journal) | **General Journals**, **Item Journals**, **Cash Receipt Journals**, **Payment Journals** | Dòng nhập tạm, không có phần đầu phức tạp. Dùng cho nghiệp vụ không cần chứng từ riêng hoặc nhập hàng loạt. | Nhập tồn đầu kỳ 12.000 lon ở Bài 11 |
| Entry (bút toán, dòng sổ) | **G/L Entry**, **Cust. Ledger Entry**, **Vendor Ledger Entry**, **Item Ledger Entry**, **Value Entry**, **Bank Account Ledger Entry**, **FA Ledger Entry** | Sinh ra khi ghi sổ. Không xóa, không sửa số tiền. Sai thì đảo hoặc ghi bù. | Dòng ghi Nợ phải thu, Có doanh thu khi xuất hóa đơn |

Ngoài ra có các bảng chi tiết như **Detailed Cust. Ledg. Entry** (lịch sử áp thanh toán, chênh lệch tỷ giá trên từng công nợ) và các bảng "đăng ký" (register) gom các entry của một lần ghi sổ, ví dụ **G/L Register**.

### Ghi sổ làm gì

```mermaid
flowchart LR
    A[Chứng từ Open] -->|Release| B[Chứng từ Released]
    B -->|Post| C[Chứng từ đã ghi sổ]
    B -->|Post| D[Entry trong các sổ]
    J[Dòng nhật ký] -->|Post| D
    C -.->|Find entries| D
```

- Ghi sổ (posting) là hành động ghi nghiệp vụ vào các sổ của công ty. Chứng từ bán và mua có các hành động **Post**, **Preview Posting**, **Post and Send** hoặc **Post and Email** tùy trang.
- **Preview Posting** cho xem trước các entry sẽ sinh ra mà không ghi gì. Dùng nó mỗi lần bạn chưa chắc về bút toán.
- Ghi sổ một đơn bán sinh ra chứng từ đã ghi như **Posted Sales Shipment** (phiếu xuất) và **Posted Sales Invoice** (hóa đơn), cùng các entry ở sổ cái, sổ công nợ khách, sổ kho.
- Trạng thái chứng từ: *Open* là đang soạn; **Release** chuyển sang *Released* để khóa phần chính và cho kho xử lý; **Reopen** để sửa lại. Khi có workflow phê duyệt (Bài 34) chứng từ có thể ở *Pending Approval*; khi yêu cầu trả trước thì có *Pending Prepayment*.

### Sửa sai sau khi ghi sổ

Business Central không cho sửa số tiền trên entry đã ghi. Cách sửa phụ thuộc nguồn:

| Nguồn sai | Cách sửa |
|---|---|
| Bút toán từ nhật ký chung | **General Ledger Entries** > **Reverse Transaction** > **Reverse**. Chỉ đảo được một lần, sau đó ghi bút toán đúng. |
| Hóa đơn bán chưa thanh toán | Trên **Posted Sales Invoices**: **Cancel** (tự lập và ghi credit memo), **Correct** (hủy và mở hóa đơn mới để sửa) hoặc **Create Corrective Credit Memo**. |
| Hóa đơn đã thu tiền một phần hay toàn bộ | Lập credit memo, có thể qua đơn trả hàng. |
| Phiếu nhập mua chưa lên hóa đơn | **Undo Receipt** trên **Posted Purchase Receipts**. |

Chứng từ bù (credit memo, dòng đảo) để lại dấu vết kiểm toán. Đây là điểm khác lớn nhất giữa ERP và một ứng dụng CRUD thông thường.

### Posting group: cầu nối master data và sổ cái

Bạn không gắn tài khoản sổ cái trực tiếp lên khách hàng hay mặt hàng. Thay vào đó master data mang mã nhóm, và một bảng thiết lập ghép các mã thành tài khoản:

| Master data mang | Bảng thiết lập | Cho ra tài khoản |
|---|---|---|
| Khách: **Customer Posting Group** | **Customer Posting Groups** | Phải thu (~131) |
| NCC: **Vendor Posting Group** | **Vendor Posting Groups** | Phải trả (~331) |
| Mặt hàng: **Inventory Posting Group** + mã kho | **Inventory Posting Setup** | Hàng tồn kho (~152, 155, 156) |
| Khách/NCC: **Gen. Bus. Posting Group**; mặt hàng/tài khoản: **Gen. Prod. Posting Group** | **General Posting Setup** (ma trận hai chiều) | Doanh thu (~511), giá vốn (~632), mua hàng, chiết khấu... |
| Khách/NCC: **VAT Bus. Posting Group**; mặt hàng: **VAT Prod. Posting Group** | **VAT Posting Setup** | Thuế đầu ra (~3331), đầu vào (~1331) |
| Ngân hàng: **Bank Acc. Posting Group** | **Bank Account Posting Groups** | Tiền gửi (~112) |

Trên CRONUS USA, phần VAT được thay bằng sales tax (**Tax Area Code**, **Tax Group Code**), xem [Bài 00](00-chuan-bi-moi-truong.md).

### Số chứng từ

Mọi mã master data và số chứng từ lấy từ **No. Series** (dãy số). Mỗi dãy có các dòng trên **No. Series Lines** với **Starting Date**; **Default Nos.** cho phép điền số tự động; **Manual Nos.** cho phép gõ tay. Dãy số được gắn vào trang thiết lập của từng phân hệ, ví dụ FastTab **Number Series** trên **Sales & Receivables Setup**. Mặc định dãy số cho chứng từ tài chính không được có lỗ hổng; tùy chọn **Allow Gaps in Nos.** chỉ nên bật sau khi hỏi kế toán.

## Thực hành trên Business Central

Đặt **Work Date** bất kỳ. Bài này chỉ đọc.

### Bài tập 1: Lần theo một hóa đơn bán

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Mở thẻ một khách demo | Tìm (Alt+Q) "Customers" > mở trang **Customers** > chọn một khách | Không nhập gì | Trên FastTab **Invoicing** thấy **Gen. Bus. Posting Group**, **Customer Posting Group** và (bản US) **Tax Area Code**. Ghi lại các mã. |
| 2 | Xem tài khoản phải thu của nhóm | Tìm "Customer Posting Groups" > mở trang **Customer Posting Groups** | Tìm dòng mã nhóm ở bước 1 | Thấy **Receivables Account**. Đây là tài khoản mà mọi hóa đơn của khách đó ghi Nợ. |
| 3 | Mở một hóa đơn đã ghi của khách đó | Tìm "Posted Sales Invoices" > lọc theo khách | Không nhập gì | Thấy một dòng mặt hàng. Ghi lại mã mặt hàng. |
| 4 | Xem nhóm của mặt hàng | Tìm "Items" > mở thẻ mặt hàng | Không nhập gì | Thấy **Gen. Prod. Posting Group** và **Inventory Posting Group**. |
| 5 | Tìm tài khoản doanh thu và giá vốn | Tìm "General Posting Setup" | Lọc dòng có nhóm business của khách và nhóm product của mặt hàng | Thấy **Sales Account** và **COGS Account**. |
| 6 | Đối chiếu với bút toán thật | Trên hóa đơn, **Find entries** (Ctrl+Alt+Q) > chọn dòng **G/L Entry** | Không nhập gì | Các tài khoản trong G/L Entry trùng với tài khoản tìm được ở bước 2 và 5. |
| 7 | Xem sổ công nợ khách | Trên **Find Entries**, chọn dòng **Cust. Ledger Entry** | Không nhập gì | Một dòng công nợ, có **Remaining Amount** cho biết còn phải thu bao nhiêu. |
| 8 | Xem sổ kho | Chọn dòng **Item Ledger Entry** và **Value Entry** | Không nhập gì | Item Ledger Entry giữ số lượng (âm vì là xuất bán); Value Entry giữ giá trị giá vốn và doanh thu. |

### Bài tập 2: Dãy số

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Xem dãy số của đơn bán | Tìm "Sales & Receivables Setup" > FastTab **Number Series** | Không nhập gì | Thấy mã dãy số cho đơn bán, hóa đơn, hóa đơn đã ghi. |
| 2 | Mở dãy số đó | Tìm "No. Series" > chọn mã > **Lines** | Không nhập gì | Thấy dòng có **Starting Date** và số đã dùng gần nhất. |
| 3 | Nhận ra chứng từ nháp và chứng từ đã ghi dùng hai dãy khác nhau | So sánh dãy của đơn bán và hóa đơn đã ghi | Không nhập gì | Số đơn bán và số hóa đơn đã ghi không trùng nhau. |

## Kiểm tra

- Bạn vẽ được trên giấy đường đi từ mã nhóm trên khách và mặt hàng tới từng tài khoản trong G/L Entry của bài tập 1.
- Bạn nói được entry nào giữ số lượng, entry nào giữ giá trị.

## Điểm dễ sai

- Tìm cách sửa số trên entry. Không có cách đó; hãy dùng chứng từ bù hoặc đảo bút toán.
- Thiếu một dòng trong **General Posting Setup** cho cặp nhóm business và product mới. Lỗi chỉ hiện ra lúc ghi sổ, nên mỗi khi tạo nhóm mới hãy thêm dòng ngay.
- Nghĩ rằng Item Ledger Entry có giá trị đầy đủ. Giá trị thật nằm ở Value Entry, và có thể được điều chỉnh sau (Bài 20).
- Gắn sai nhóm cho khách hoặc mặt hàng rồi sửa thẻ, tưởng các bút toán cũ đổi theo. Sửa thẻ chỉ ảnh hưởng nghiệp vụ ghi sổ sau đó.

## Liên hệ khi tự xây ERP

- Tách bốn lớp như BC: bảng master, bảng chứng từ (header/lines, có trạng thái), bảng nhật ký tạm, bảng entry chỉ thêm mới. Trong PostgreSQL, bảng entry nên chặn `UPDATE` và `DELETE` bằng quyền hoặc trigger.
- Hàm "post" nên là một transaction duy nhất: kiểm tra, cấp số, sinh mọi entry, đánh dấu chứng từ đã ghi. Lỗi ở bất kỳ bước nào thì không ghi gì, như BC.
- Đừng gắn tài khoản cứng lên master. Một bảng ánh xạ kiểu posting group cho phép đổi hệ tài khoản mà không sửa dữ liệu nghiệp vụ.
- Mọi entry mang `document_no`, `posting_date`, `entry_no` tăng dần và một bảng register gom theo lần ghi; đó là xương sống của truy vết và đối chiếu.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `90.10.040.101` | Configure the ledger for a single company in Dynamics 365 Business Central, xem [90-10-define-accounting-policies.md](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md) |

## Câu hỏi tự kiểm tra

1. Hóa đơn bán đã ghi sổ nhưng sai đơn giá và khách chưa trả tiền. Bạn làm gì?
<details><summary>Đáp án</summary>Trên **Posted Sales Invoices** chọn **Correct**: BC ghi credit memo hủy hóa đơn cũ và mở hóa đơn mới để bạn sửa rồi ghi. Hóa đơn cũ có đánh dấu **Canceled**.</details>

2. Vì sao khách hàng không có trường "tài khoản doanh thu"?
<details><summary>Đáp án</summary>Tài khoản doanh thu phụ thuộc cả khách lẫn mặt hàng, nên BC dùng ma trận **General Posting Setup** theo cặp **Gen. Bus. Posting Group** và **Gen. Prod. Posting Group**.</details>

3. Khác nhau giữa chứng từ và nhật ký?
<details><summary>Đáp án</summary>Chứng từ có phần đầu, dòng, trạng thái và sinh ra chứng từ đã ghi; nhật ký là các dòng nhập tạm, ghi sổ xong thì dòng biến mất và chỉ còn entry.</details>

4. Muốn xem trước bút toán của một đơn mua trước khi ghi, dùng gì?
<details><summary>Đáp án</summary>**Preview Posting** trên đơn.</details>

5. Bảng nào cho biết khách còn nợ bao nhiêu trên từng hóa đơn?
<details><summary>Đáp án</summary>**Cust. Ledger Entry**, trường **Remaining Amount**. Lịch sử áp thanh toán nằm ở **Detailed Cust. Ledg. Entry**.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/ui-post-documents-journals
- https://learn.microsoft.com/dynamics365/business-central/finance-posting-groups
- https://learn.microsoft.com/dynamics365/business-central/finance-how-reverse-journal-posting
- https://learn.microsoft.com/dynamics365/business-central/sales-how-correct-cancel-sales-invoice
- https://learn.microsoft.com/dynamics365/business-central/ui-create-number-series
- https://learn.microsoft.com/dynamics365/business-central/ui-find-entries
