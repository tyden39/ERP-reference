# Bài 30: Khóa sổ cuối kỳ, đối chiếu ngân hàng, báo cáo tài chính (Record to report 90)

[← Lộ trình](README.md) · Trước: [Bài 25](25-san-xuat-lap-rap.md) · Tiếp: [Bài 31](31-dimension-phan-tich.md)

## Mục tiêu

- Sau bài này bạn chạy được trình tự khóa sổ tháng trên Business Central: chốt giá vốn, đối chiếu kho, ngân hàng, công nợ với sổ cái, kết chuyển VAT, rồi khóa ngày ghi sổ.
- Sau bài này bạn dùng được **Bank Acc. Reconciliation** (đối chiếu ngân hàng) với **Match Automatically** và **Transfer to General Journal**.
- Sau bài này bạn phân biệt được ba lớp "khóa": **Allow Posting From/To**, **Accounting Periods** với **Close Year**, và bút toán kết chuyển cuối năm **Close Income Statement**.
- Sau bài này bạn tự dựng được một **Financial Report** (trước gọi là Account Schedules) từ **Row Definition** và **Column Definition**, và biết các báo cáo **Trial Balance** để soát số.

## Cần biết trước

Học xong [Bài 10](10-tai-chinh-co-ban.md) (kỳ kế toán, VAT, nhật ký chung), [Bài 20](20-gia-von-hang-ton-kho.md) (Adjust Cost, Post Inventory Cost to G/L) và đã chạy trọn tháng 11/2026 của ví dụ: mua NVL ([Bài 12](12-mua-hang-cong-no-phai-tra.md), [Bài 24](24-hoach-dinh-cung-ung.md)), sản xuất ([Bài 25](25-san-xuat-lap-rap.md)), bán và giao 10.000 lon SP-800 cho NPP-HCM ([Bài 13](13-ban-hang-cong-no-phai-thu.md)). Bài này giả định NPP-HCM đã trả trước 1.000.000.000 vào ngày 28/11/2026 qua tài khoản ngân hàng của công ty (ghi bằng trang thu tiền đã học ở Bài 13). Khoản thu 28/11 là giả định riêng của bài này (Bài 13 thu tiền NPP-HCM ở tháng 12), và số mua hàng trong bảng số dư dưới đây là bộ số gộp giản lược, không khớp từng chứng từ của Bài 12. Nếu số của bạn khác, dùng số của bạn, cách làm không đổi.

## Khái niệm

### Khóa sổ tháng là gì

Khóa sổ không phải "ấn một nút". Đó là chuỗi việc nhằm trả lời ba câu: *mọi nghiệp vụ của tháng đã vào sổ chưa*, *sổ phụ (kho, công nợ, ngân hàng) có khớp sổ cái không*, và *từ giờ có ai ghi lùi vào tháng này được nữa không*. Trên Business Central, ba câu đó ứng với ba nhóm công cụ:

| Câu hỏi | Công cụ | Đặc điểm |
|---|---|---|
| Đã ghi đủ chưa | Rà chứng từ chưa post, **Adjust Cost - Item Entries**, **Post Inventory Cost to G/L**, **Exch. Rates Adjustment**, deferral | Sinh thêm entry |
| Có khớp không | **Inventory - G/L Reconciliation**, **Bank Acc. Reconciliation**, **Customer - Trial Balance**, **Vendor - Trial Balance**, **Reconcile Cust. and Vend. Accs**, **Trial Balance** | Chủ yếu chỉ đọc |
| Còn ghi lùi được không | **Allow Posting From** / **Allow Posting To** trên **General Ledger Setup** và **User Setup**; **Inventory Periods** | Chặn theo ngày |

Lưu ý quan trọng: **Accounting Periods** không kiểm soát ngày ghi sổ. Trường **Closed** và **Date Locked** của kỳ chỉ được đặt khi chạy **Close Year** cuối năm, và kể cả năm đã đóng vẫn ghi vào được (entry được đánh dấu **Prior-Year Entry**). Việc chặn ghi sổ hằng tháng là của Allow Posting From/To.

### Thứ tự ưu tiên của khóa ngày

Business Central kiểm theo thứ tự: **User Setup** trước, rồi **General Ledger Setup**, rồi **General Journal Template** (nếu bật **Journal Templ. Name Mandatory**). Nghĩa là một người được khai riêng trên User Setup sẽ đi theo khoảng ngày của chính họ, bỏ qua khoảng chung. Mỗi biên có thể là ngày cố định hoặc công thức ngày (**Allow Posting From Date Formula**, **Allow Posting To Date Formula**). Công thức tính theo work date của người dùng, nên lỏng hơn ngày cố định. Deferral có cặp riêng **Allow Deferral Posting From** / **Allow Deferral Posting To**.

### Cuối năm khác cuối tháng ở đâu

| Bước | Tháng | Năm |
|---|---|---|
| Khóa ngày bằng Allow Posting From/To | Có | Có |
| **Close Year** trên Accounting Periods | Không | Có. Không mở lại được. Phải tạo năm mới trước (**Create Year**) |
| **Close Income Statement** | Không | Có. Sinh dòng nhật ký đưa số dư tài khoản kết quả về 0 và chuyển kết quả sang **Retained Earnings Acc.** |

Kế toán Việt Nam quen kết chuyển 511, 632 sang 911 hằng tháng. Business Central không có bước đó: báo cáo kết quả đọc thẳng số phát sinh của tài khoản doanh thu, chi phí. Nếu cần sổ theo chế độ Việt Nam, kiểm tra gói bản địa hóa (localization) đang dùng.

### Trình tự khóa sổ tháng trong bài

```mermaid
flowchart TD
  A[01/12 Rà chứng từ tháng 11 chưa post] --> B[Exch. Rates Adjustment<br/>nếu có ngoại tệ]
  B --> C[Adjust Cost - Item Entries]
  C --> D[Post Inventory Cost to G/L]
  D --> E[Inventory - G/L Reconciliation]
  A --> F[Bank Acc. Reconciliation]
  A --> G[Đối chiếu công nợ phải thu, phải trả]
  E & F & G --> H[Calc. and Post VAT Settlement]
  H --> I[Trial Balance, Financial Reports]
  I --> J[Allow Posting From = 01/12/2026]
```

### Excel và Power BI (giới thiệu)

Nhiều báo cáo có bản Excel, ví dụ **Trial Balance (Excel)**, **Aged Accounts Payable (Excel)**. Financial report xuất được ra Excel nhưng một số định dạng dòng không giữ nguyên. Với dashboard, Microsoft có **Power BI Finance app**: chạy hướng dẫn **Connect to Power BI**, cấu hình trên trang **Power BI Connector Setup**, và gán **Account Category**, **Account Subcategory** cho tài khoản (ánh xạ ở **Power BI Account Categories**), vì các chỉ số của app dựa trên nhóm tài khoản.

## Thực hành trên Business Central

Số dư cần giải thích ngày 30/11/2026 (chỉ tính giao dịch của ví dụ, đơn vị đồng):

| Khoản | Số dư | Vì sao |
|---|---:|---|
| Phải thu NPP-HCM ~ 131 | Nợ 2.960.000.000 | 3.960.000.000 (gồm VAT) trừ 1.000.000.000 đã thu |
| Tiền gửi ngân hàng ~ 112 | Nợ 999.945.000 | Thu 1.000.000.000, phí ngân hàng 55.000 (ghi ở Bài tập 2) |
| Tồn kho SMP ~ 152 | Nợ 97.920.000 | Mua 4.500 kg, dùng 4.020 kg, còn 480 kg × 204.000 |
| Phải trả NCC ~ 331 | Có 2.092.200.000 | NVL 1.902.000.000 + VAT 190.200.000, chưa tới hạn trả |
| VAT đầu ra ~ 3331 / đầu vào ~ 1331 | Có 360.000.000 / Nợ 190.200.000 | Trước kết chuyển VAT |
| Doanh thu ~ 511 | Có 3.600.000.000 | 10.000 lon × 360.000 |
| Giá vốn ~ 632 | Nợ 1.800.000.000 | 10.000 lon × 180.000 giá chuẩn |
| Chênh lệch vật tư | Nợ 4.080.000 | 20 kg SMP hao hụt (Bài 25) |

### Bài tập 1: chốt giá vốn và đối chiếu kho

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Đặt work date | My Settings | **Work Date** 30/11/2026 | |
| 2 | Rà lệnh sản xuất còn dở | Tìm (Alt+Q) "Released Prod. Orders" | Lọc ngày đến hạn ≤ 30/11 | Trống. Lệnh còn *Released* thì chưa có chênh lệch, WIP còn treo |
| 3 | Rà hàng đã nhận chưa có hóa đơn, đã giao chưa xuất hóa đơn | "Purchase Orders", "Sales Orders" | Lọc dòng đã nhận/giao một phần | Không còn. Nếu còn thì xuất hóa đơn hoặc ghi nhận theo chính sách của bạn |
| 4 | Điều chỉnh giá vốn | Tìm "Adjust Cost - Item Entries" | Để trống bộ lọc mặt hàng | Giá vốn thực tế cập nhật, chênh lệch sản xuất đã tính |
| 5 | Đưa giá trị kho lên sổ cái | Tìm "Post Inventory Cost to G/L" (bỏ qua nếu bật **Automatic Cost Posting**) | **Posting Method** theo nhóm posting; **Document No.** `KS-1126`; bật **Post** | Nếu có lỗi, báo cáo liệt kê ở phần **Skipped Entries** |
| 6 | Đối chiếu | Tìm "Inventory - G/L Reconciliation" | Lọc ngày tới 30/11, bật **Show Warning**, **Show Matrix** | Cột **Difference** = 0. **Inventory** = 97.920.000, **WIP Inventory** = 0 |
| 7 | Đóng kỳ kho | Tìm "Inventory Periods" | Tạo dòng mới với **Ending Date** 30/11/2026, rồi chọn **Close Period** | Không ghi lùi nghiệp vụ kho vào tháng 11 được nữa. Trường **Inventory Period Closed** trên Accounting Periods được đánh dấu |

### Bài tập 2: đối chiếu ngân hàng

Sao kê ngân hàng tháng 11: 28/11 nhận 1.000.000.000 từ NPP-HCM; 30/11 phí dịch vụ 55.000; số dư cuối 999.945.000.

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo phiếu đối chiếu | Tìm "Bank Account Reconciliations" > **New** | **Bank Account No.** tài khoản đã nhận tiền; **Statement Date** 30/11/2026; **Statement Ending Balance** 999.945.000 | **Balance Last Statement** tự lấy từ lần trước |
| 2 | Đưa dòng sao kê vào | **Import Bank Statement** nếu có file; không có thì nhập tay 2 dòng ở khung **Bank Statement Lines** | 28/11 +1.000.000.000; 30/11 −55.000 | |
| 3 | Khớp tự động | **Match Automatically** | **Transaction Date Tolerance (Days)** 0 | Dòng 1.000.000.000 khớp với Bank Account Ledger Entry của khoản thu |
| 4 | Xử lý dòng chưa có trong sổ | Chọn dòng phí > **Transfer to General Journal** | Chọn general journal; post dòng nhật ký vào TK chi phí ngân hàng (~ 6427) | Sinh entry ngân hàng 55.000 |
| 5 | Khớp nốt | **Match Manually** dòng phí với entry vừa post | | Không còn dòng có **Difference** |
| 6 | Xem trước và post | **Test Report** rồi **Post** | | Phiếu chuyển sang **Bank Account Statement List** |

### Bài tập 3: công nợ, VAT, tỷ giá

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Đối chiếu phải thu | Tìm "Customer - Trial Balance", tới 30/11 | | NPP-HCM 2.960.000.000 bằng số dư TK phải thu trên **Trial Balance** |
| 2 | Đối chiếu phải trả | "Vendor - Trial Balance" | | V-NLC, V-VICHAT, V-BAOBI cộng lại 2.092.200.000 |
| 3 | Kiểm tra sổ phụ khớp sổ cái | "Reconcile Cust. and Vend. Accs" | | Không có chênh lệch |
| 4 | Đánh giá lại ngoại tệ | Tìm "Currencies" > nhập tỷ giá ở **Currency Exchange Rates** > chạy **Exch. Rates Adjustment** (Learn gọi cả là Adjust Exchange Rates) | Dùng **Preview Posting** trước | Ví dụ không có công nợ ngoại tệ nên không sinh entry. Chênh lệch, nếu có, vào **Unrealized Gains Acc.** / **Unrealized Losses Acc.** của currency |
| 5 | Kết chuyển VAT | Tìm "Calc. and Post VAT Settlement" (trang Learn đặt tên Calculate and Post Tax Settlement) | Ngày VAT 01/11–30/11/2026; ngày ghi sổ 30/11; số chứng từ `VAT-1126`; tài khoản kết chuyển (settlement account) ~ 3331; chạy thử với **Post** tắt, rồi bật | Thử: báo cáo nháp. Thật: VAT entry tháng 11 đóng, còn phải nộp 169.800.000 |
| 6 | Deferral (nếu có) | Tìm "Deferral Templates" | Ví dụ không có. Thực tế: tiền thuê kho trả trước phân bổ theo **Calc. Method** *Straight-Line* | |

Trên CRONUS USA (bản US) không có VAT nên bước 5 không có số để kết chuyển; đọc để hiểu, hoặc làm trên sandbox bản có VAT như [Bài 00](00-chuan-bi-moi-truong.md) gợi ý. Bản US kê khai sales tax theo cách riêng, không học trong lộ trình này.

### Bài tập 4: báo cáo và khóa ngày

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Bảng cân đối số phát sinh | Tìm "Trial Balance" hoặc "Trial Balance (Excel)"; so sánh nhiều kỳ bằng "Trial Balance by Period" | Kỳ 01/11–30/11/2026 | Tổng Nợ = tổng Có. Số dư khớp bảng ở đầu phần thực hành |
| 2 | Tạo row definition kết quả rút gọn | Tìm "Financial Reports" > **New**, **Name** `KQ-SP`, **Display Title** "Kết quả kinh doanh rút gọn" > **Edit Row Definition** | Dòng `DT` Doanh thu, **Totaling Type** *Posting Accounts*, **Totaling** = dải TK doanh thu của CRONUS, **Show Opposite Sign**; `GV` Giá vốn (TK giá vốn); `CL` Chênh lệch sản xuất (TK Material Variance); `LG` Lãi gộp *Formula* `DT+GV+CL` (doanh thu mang số âm trong sổ, nên cộng là ra lãi), bật **Show Opposite Sign**; `TL` Tỷ lệ lãi gộp *Formula* `LG/DT*100`. Nếu dấu hiển thị sai, đổi công thức và kiểm cách công thức đọc dấu trên máy. Dùng **Insert G/L Accounts** để lấy tài khoản | Dòng doanh thu hiện số dương |
| 3 | Column definition | Chọn **Column Definition** mới `THANG` | Cột 1 "Tháng này" **Column Type** *Net Change*; cột 2 "Ngân sách" **Ledger Entry Type** *Budget Entries* (dùng ở Bài 31) | |
| 4 | Xem báo cáo | **View Financial Report**, FastTab **Options** đặt kỳ tháng 11 | | DT 3.600.000.000; GV 1.800.000.000; CL 4.080.000; LG 1.795.920.000; TL ≈ 49,9% |
| 5 | Báo cáo tài chính chuẩn | Financial Reports | Mở các báo cáo mẫu bảng cân đối và kết quả kinh doanh của CRONUS (tên tùy bản) > **View Financial Report** | Tổng tài sản 4.057.865.000 = nợ phải trả 2.262.000.000 + lợi nhuận tháng 1.795.865.000 (theo số liệu ví dụ) |
| 6 | Khóa tháng 11 | Tìm "General Ledger Setup" | **Allow Posting From** 01/12/2026; **Allow Posting To** 31/12/2026 | Ghi vào ngày 30/11 báo lỗi ngày ghi sổ ngoài khoảng cho phép |
| 7 | Ngoại lệ cho kế toán trưởng | Tìm "User Setup" | Người dùng của kế toán trưởng: khoảng 01/11–31/12/2026 | Chỉ người này còn điều chỉnh được tháng 11 |

### Bài tập 5 (đọc, không chạy trên công ty đang học): khóa năm

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo năm sau | Tìm "Accounting Periods" > **Create Year** | **Starting Date** 01/01/2027, **No. of Periods** 12, **Period Length** `1M` | Kỳ đầu có **New Fiscal Year** |
| 2 | Đóng năm | **Close Year** > **Yes** | | Mọi kỳ 2026 có **Closed** và **Date Locked**. Không mở lại được |
| 3 | Kết chuyển kết quả | Tìm "Close Income Statement" | **Fiscal Year Ending Date** 31/12/2026; **Gen. Journal Template**, **Gen. Journal Batch**; **Document No.**; **Retained Earnings Acc.** ~ 421; **Post to Retained Earnings Acc.** *Balance*; **Close by** dimension nếu cần | Dòng nhật ký được tạo trong batch đã chọn |
| 4 | Post | Tìm "General Journals", chọn batch | **Post** | Tài khoản doanh thu, chi phí về 0, kết quả nằm ở lợi nhuận chưa phân phối |

Chỉ thử bài tập 5 trên một sandbox dùng xong bỏ, vì Close Year không đảo ngược được.

## Bút toán và sổ phụ

| Bước | Nợ | Có | Số tiền | Entry |
|---|---|---|---:|---|
| Phí ngân hàng (từ đối chiếu) | Chi phí ngân hàng ~ 6427 | Tài khoản ngân hàng (Bank Account Posting Group) ~ 112 | 55.000 | G/L Entry, Bank Account Ledger Entry |
| Kết chuyển VAT: xóa số dư VAT đầu ra | TK VAT bán hàng trên VAT Posting Setup ~ 33311 | | 360.000.000 | G/L Entry; VAT Entry tháng 11 được đóng |
| Kết chuyển VAT: xóa số dư VAT đầu vào | | TK VAT mua hàng trên VAT Posting Setup ~ 1331 | 190.200.000 | G/L Entry |
| Số còn phải nộp | | TK kết chuyển chọn khi chạy batch (settlement account) ~ 3331 | 169.800.000 | G/L Entry |
| Kết chuyển cuối năm (minh họa) | Doanh thu ~ 511 | Giá vốn, chi phí ~ 632, 642; phần còn lại vào lợi nhuận chưa phân phối ~ 421 | theo số năm | G/L Entry từ Close Income Statement |

Adjust Cost và Post Inventory Cost to G/L đã giải thích ở Bài 20 và 25: trong tháng này chúng chỉ sinh chênh lệch vật tư 4.080.000 và đưa giá trị kho, giá vốn lên sổ cái.

## Kiểm tra

- **Inventory - G/L Reconciliation**: cột Difference = 0 cho mọi dòng.
- **Bank Account Statement List**: có sao kê 30/11 với số dư 999.945.000.
- Tìm "VAT Entries": các entry tháng 11 đã đóng (closed) và có entry kết chuyển.
- Thử post một nhật ký chung ngày 29/11 bằng user thường: bị chặn. Bằng user kế toán trưởng: được phép.
- Financial report `KQ-SP` và **Trial Balance** ra cùng con số lãi gộp.

## Điểm dễ sai

- **Khóa ngày trước khi chạy Adjust Cost.** Entry điều chỉnh có ngày trong tháng cũ, bị chặn với lỗi "Posting Date is not within your range of allowed posting dates". Chạy xong mọi điều chỉnh rồi mới khóa, hoặc cho user chạy batch một ngoại lệ trên User Setup.
- **Tưởng Close Year là khóa sổ.** Năm đã đóng vẫn nhận entry (đánh dấu Prior-Year Entry). Khóa thật là Allow Posting From/To. Ngược lại, Close Year không làm lại được, đừng bấm để "thử".
- **Đặt *Code Mandatory* dimension trên TK chênh lệch tỷ giá hoặc TK kho.** Learn cảnh báo các TK dùng trong Exch. Rates Adjustment và Post Inventory Cost to G/L không nên đặt *Code Mandatory* hoặc *Same Code*, vì batch job sẽ vấp lỗi.
- **Đối chiếu ngân hàng bằng cách sửa số dư cuối cho khớp.** Phải tìm dòng lệch (phí, lãi, khoản chưa ghi) và đưa vào sổ bằng Transfer to General Journal.
- **Financial report doanh thu ra số âm.** Doanh thu là số dư Có. Bật Show Opposite Sign để hiển thị số dương, và viết công thức lãi gộp theo dấu gốc trong sổ (doanh thu âm, chi phí dương).

## Liên hệ khi tự xây ERP

- Khóa sổ nên là **khoảng ngày được phép ghi** kiểm tại tầng posting, có ngoại lệ theo người dùng, không phải cờ "đã khóa" trên từng chứng từ.
- Sổ cái bất biến: đóng năm không xóa hay sửa entry, chỉ thêm bút toán kết chuyển. Sai thì ghi bút toán điều chỉnh, không update.
- Báo cáo đối chiếu (sổ phụ so với sổ cái) nên là truy vấn chỉ đọc, có cột chênh lệch và đường dẫn ngược về entry. Đây là thứ kế toán mở đầu tiên mỗi kỳ.
- Báo cáo tài chính dạng **định nghĩa dòng × định nghĩa cột** (giống Row/Column Definition) cho phép kế toán tự sửa mẫu, lập trình viên không phải viết lại query.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `90.60.020.101` | Finalize and end production in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.020.501` | Finalize and close inventory in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.040.101` | Reconcile the customer subledger to the ledger (Accounts receivable) in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.040.201` | Reconcile the vendor subledger to the ledger (Accounts payable) in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.040.301` | Reconcile the inventory subledger to the ledger in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.060.101` | Perform customer open transactions currency revaluations in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.060.301` | Perform bank balance currency revaluation in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.090.101` | Prepare financial statements in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.090.801` | Use Power BI to view financial statements in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.100.101` | Close periods in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.100.601` | Make year end adjustments in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.25.200.101` | Perform basic bank reconciliation in Dynamics 365 Business Central ([90-25](../d365-bpc/90-record-to-report/90-25-manage-cash.md)) |
| `90.25.200.300` | Match bank statement lines using bank reconciliation assist in Dynamics 365 Business Central ([90-25](../d365-bpc/90-record-to-report/90-25-manage-cash.md)) |
| `90.50.070.201` | Process deferrals in Dynamics 365 Business Central ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `90.50.090.301` | Pay tax authorities in Dynamics 365 Business Central ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `90.10.020.101` | Create fiscal calendars with monthly periods in Dynamics 365 Business Central ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `90.70.070.101` | Use Financial reporter in Dynamics 365 Business Central ([90-70](../d365-bpc/90-record-to-report/90-70-analyze-financial-performance.md)) |
| `90.70.120.501` | View the online trial balance in Dynamics 365 Business Central ([90-70](../d365-bpc/90-record-to-report/90-70-analyze-financial-performance.md)) |

## Câu hỏi tự kiểm tra

1. Vì sao phải chạy Adjust Cost - Item Entries trước Post Inventory Cost to G/L?
<details><summary>Đáp án</summary>Để giá trị đưa lên sổ cái là giá đã điều chỉnh. Chạy ngược thì sổ cái nhận giá cũ, lần sau lại phải post phần điều chỉnh.</details>

2. Một user vẫn ghi được vào ngày 15/11 dù General Ledger Setup đã đặt Allow Posting From 01/12. Vì sao?
<details><summary>Đáp án</summary>User đó có khoảng ngày riêng trên User Setup, và User Setup được ưu tiên hơn General Ledger Setup.</details>

3. Close Year có chặn ghi sổ vào năm cũ không?
<details><summary>Đáp án</summary>Không. Entry vẫn vào được và được đánh dấu Prior-Year Entry. Sau đó chạy lại Close Income Statement cho phần mới.</details>

4. Dòng phí ngân hàng 55.000 trên sao kê không có trong sổ. Xử lý thế nào trên trang đối chiếu?
<details><summary>Đáp án</summary>Dùng Transfer to General Journal để tạo dòng nhật ký, post vào chi phí ngân hàng, rồi khớp dòng sao kê với entry vừa tạo.</details>

5. Lãi gộp trong financial report là 1.795.920.000 chứ không phải 1.800.000.000. Phần chênh nằm ở đâu?
<details><summary>Đáp án</summary>Chênh lệch vật tư 4.080.000 từ lệnh SP-800 (20 kg SMP hao hụt), nằm trên Material Variance Account.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/year-close-years-periods
- https://learn.microsoft.com/dynamics365/business-central/year-how-complete-period-end-processes
- https://learn.microsoft.com/dynamics365/business-central/year-close-account-periods
- https://learn.microsoft.com/dynamics365/business-central/year-close-income-statement
- https://learn.microsoft.com/dynamics365/business-central/year-how-post-year-end-close-entry
- https://learn.microsoft.com/dynamics365/business-central/year-prepare-preclose-reports
- https://learn.microsoft.com/dynamics365/business-central/year-prepare-close-statement
- https://learn.microsoft.com/dynamics365/business-central/finance-accounting-periods-and-fiscal-years
- https://learn.microsoft.com/dynamics365/business-central/finance-how-specify-posting-periods
- https://learn.microsoft.com/dynamics365/business-central/design-details-inventory-adjustment-value-entry-allowed-posting-dates
- https://learn.microsoft.com/dynamics365/business-central/finance-how-to-post-inventory-costs-to-the-general-ledger
- https://learn.microsoft.com/dynamics365/business-central/bank-how-reconcile-bank-accounts-separately
- https://learn.microsoft.com/dynamics365/business-central/reports/report-20
- https://learn.microsoft.com/dynamics365/business-central/finance-how-update-currencies
- https://learn.microsoft.com/dynamics365/business-central/finance-how-defer-revenue-expenses
- https://learn.microsoft.com/dynamics365/business-central/finance-dimensions
- https://learn.microsoft.com/dynamics365/business-central/bi-how-work-account-schedule
- https://learn.microsoft.com/dynamics365/business-central/bi-row-definitions
- https://learn.microsoft.com/dynamics365/business-central/bi-column-definitions
- https://learn.microsoft.com/dynamics365/business-central/bi-design-financial-reports
- https://learn.microsoft.com/dynamics365/business-central/bi-examples-custom-financial-reports
- https://learn.microsoft.com/dynamics365/business-central/finance-powerbi-app-setup
- https://learn.microsoft.com/dynamics365/business-central/finance-how-to-work-with-inventory-periods
- https://learn.microsoft.com/dynamics365/business-central/finance-how-report-vat
