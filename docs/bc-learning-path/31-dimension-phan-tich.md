# Bài 31: Dimension và phân tích quản trị (Record to report 90)

[← Lộ trình](README.md) · Trước: [Bài 30](30-khoa-so-cuoi-ky.md) · Tiếp: [Bài 32](32-tai-san-co-dinh.md)

## Mục tiêu

- Sau bài này bạn thiết kế được bộ **Dimensions** (chiều phân tích) cho một doanh nghiệp phân phối: kênh bán, vùng, phòng ban, và hiểu vì sao không cần mở thêm tài khoản cho từng kênh.
- Sau bài này bạn phân biệt **Global Dimensions** với **Shortcut Dimensions**, và đặt **Default Dimensions** với **Value Posting** (*Code Mandatory*, *Same Code*, *No Code*) để chứng từ tự mang dimension đúng.
- Sau bài này bạn chặn tổ hợp sai bằng **Dimension Combinations** và hiểu dimension được lưu thành **Dimension Set Entries** ra sao.
- Sau bài này bạn phân tích lãi gộp theo kênh bằng **Analysis Views**, **Analysis by Dimensions**, **Financial Reports**, phân bổ chi phí bằng **Allocation Accounts** và so với **G/L Budgets**.

## Cần biết trước

Học xong [Bài 13](13-ban-hang-cong-no-phai-thu.md), [Bài 22](22-gia-ban-chiet-khau.md) (nhánh đồ uống: NUOC-500, TRA-350, khách DL-Q7 và ST-ABC) và [Bài 30](30-khoa-so-cuoi-ky.md) (row definition `KQ-SP`, tháng 11 đã khóa, tháng 12 mở). Có tồn tại kho `PP-HCM` tối thiểu 600 thùng NUOC-500 và 150 thùng TRA-350 (tồn đầu ở [Bài 11](11-ton-kho-co-ban.md) là 1.000 và 500 thùng; nhập thêm bằng item journal nếu thiếu). Giá bán lấy theo bảng giá [Bài 22](22-gia-ban-chiet-khau.md), giá vốn theo **Unit Cost** *Average* ở Bài 11. Nếu số của bạn khác, dùng số của bạn và tự tính lại. Đặt **Work Date** 03/12/2026.

## Khái niệm

### Vì sao cần dimension

Ban giám đốc nhánh đồ uống hỏi: *kênh nào lãi gộp tốt nhất, vùng nào bán chạy, phòng nào tiêu nhiều tiền*. Cách thủ công là mở tài khoản con 5111-NPP, 5111-DAILY, 5111-SIEUTHI... rồi nhân tiếp với vùng. Hệ thống tài khoản phình ra theo cấp số nhân. Business Central làm khác: giữ hệ thống tài khoản gọn, gắn thêm **nhãn phân tích** lên mỗi entry. Mỗi nhãn là một dimension, mỗi giá trị là một **Dimension Value**.

| Dimension | Giá trị | Gắn qua |
|---|---|---|
| `KENH` kênh bán | `NPP`, `DAILY`, `SIEUTHI` | Mặc định trên khách hàng |
| `VUNG` vùng | `MIENBAC`, `MIENNAM` | Mặc định trên khách hàng |
| `PHONGBAN` phòng ban | `BANHANG`, `SANXUAT`, `KETOAN` | Mặc định trên tài khoản chi phí, nhân viên nhập khi ghi chi phí |

Giá trị có thể xếp cây như hệ thống tài khoản, với **Dimension Value Type** *Standard*, *Begin-Total*, *End-Total*. Muốn dùng cây thì mã phải theo thứ tự chữ cái.

### Global, shortcut và dimension set

| Loại | Số lượng | Đặt ở | Dùng để |
|---|---|---|---|
| **Global Dimension 1 Code**, **Global Dimension 2 Code** | 2 | **General Ledger Setup**, FastTab Dimensions | Lưu thẳng trên entry, làm bộ lọc nhanh trên báo cáo, batch job |
| Shortcut dimension | tối đa 8 | General Ledger Setup | Hiện thành cột trên journal, dòng chứng từ, ledger entry để nhập nhanh |
| Dimension khác | Không giới hạn | Nhập qua nút **Dimensions** | Vẫn được lưu và phân tích qua analysis view |

Mỗi tổ hợp giá trị duy nhất (ví dụ KENH=DAILY, VUNG=MIENNAM) là một **dimension set**, có một **Dimension Set ID**. Bảng **Dimension Set Entry** lưu từng cặp (dimension, giá trị) của set. Journal line, header và dòng chứng từ, ledger entry chỉ mang Dimension Set ID. Vì vậy thêm dimension không cần thêm cột vào G/L Entry.

Đổi global hoặc shortcut dimension về sau phải cập nhật mọi entry đã ghi (nút **Change Global Dimensions**, chế độ *Sequential* hoặc *Parallel*). Chọn kỹ ngay từ đầu. CRONUS thường đã dùng sẵn hai global dimension (tên tùy bản), nên trong bài này đặt KENH, VUNG, PHONGBAN làm shortcut dimension và phân tích qua analysis view.

### Default dimension và Value Posting

**Default Dimensions** gắn trên khách, NCC, mặt hàng, tài khoản... Khi tạo chứng từ, dimension tự chép xuống. Trường **Value Posting** quyết định mức bắt buộc:

| Value Posting | Khi post | Ví dụ |
|---|---|---|
| (trống) | Không ràng buộc khi post: giá trị mặc định chỉ là gợi ý, sửa được | |
| *Code Mandatory* | Phải có một giá trị bất kỳ, để trống thì lỗi | TK chi phí bán hàng bắt buộc PHONGBAN |
| *Same Code* | Phải đúng giá trị mặc định | Khách ST-ABC luôn KENH=SIEUTHI |
| *No Code* | Không được có giá trị | TK tiền gửi không mang KENH |

**Account Type Default Dim.** trên trang Dimensions đặt mặc định cho cả một loại đối tượng (ví dụ mọi khách hàng phải có KENH). Khi nhiều nguồn cùng đề xuất một dimension (khách và mặt hàng), **Default Dimension Priorities** theo **Source Code** quyết định nguồn nào thắng.

Learn cảnh báo: tài khoản dùng trong Exch. Rates Adjustment hoặc Post Inventory Cost to G/L không nên đặt *Code Mandatory* hay *Same Code*.

### Dimension Combinations

Trang **Dimension Combinations** là ma trận dimension × dimension, mỗi ô là *No limitation*, *Limited* hoặc *Blocked*. *Limited* thì vào **Dimension Value Combination** chặn từng cặp giá trị. Ví dụ: chi phí của PHONGBAN=SANXUAT không được gắn kênh bán, nên KENH × PHONGBAN = *Limited* và chặn ba cặp (NPP, DAILY, SIEUTHI) với SANXUAT.

### Công cụ phân tích

| Công cụ | Dùng khi |
|---|---|
| **Set Dimension Filter** trên Chart of Accounts | Lọc nhanh số dư theo dimension |
| **Analysis Views** + **Analysis by Dimensions** | Pivot nhanh G/L theo tối đa 4 dimension và kỳ. Bật **Update on Posting** hoặc chạy **Update** |
| **Financial Reports** gắn analysis view | Báo cáo có định dạng, lặp lại hằng tháng |
| **Allocation Accounts** | Chia một khoản (thuê kho) cho nhiều kênh khi ghi sổ |
| **G/L Budgets** | Ngân sách theo tài khoản, kỳ và budget dimension, so với thực tế |
| **Dimensions - Detail**, **Dimensions - Total** | In chi tiết hoặc tổng theo dimension |

```mermaid
flowchart LR
  C[Customer ST-ABC<br/>KENH=SIEUTHI Same Code<br/>VUNG=MIENBAC] --> SO[Sales Order]
  SO -->|post| GE[G/L Entry doanh thu<br/>Dimension Set ID]
  SO -->|post| VE[Value Entry giá vốn]
  VE -->|Post Inventory Cost to G/L| GE2[G/L Entry giá vốn<br/>cùng dimension set]
  GE & GE2 --> AV[Analysis View LAIGOP-KENH]
  AV --> AD[Analysis by Dimensions]
  AV --> FR[Financial Report KQ-SP<br/>lọc theo KENH]
```

## Thực hành trên Business Central

### Bài tập 1: tạo dimension và đặt shortcut

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo dimension | Tìm (Alt+Q) "Dimensions" | `KENH` Kênh bán, `VUNG` Vùng, `PHONGBAN` Phòng ban | |
| 2 | Tạo giá trị | Dimensions > chọn dòng > **Dimension Values** | KENH: NPP, DAILY, SIEUTHI. VUNG: MIENBAC, MIENNAM. PHONGBAN: BANHANG, SANXUAT, KETOAN. Tất cả *Standard* | |
| 3 | Đặt shortcut | Tìm "General Ledger Setup", FastTab Dimensions | Ba ô shortcut dimension còn trống = KENH, VUNG, PHONGBAN | Cột KENH, VUNG, PHONGBAN hiện trên dòng đơn bán và general journal (có thể phải bật cột bằng personalize) |
| 4 | (Tùy chọn, chỉ trên sandbox riêng) đổi global | General Ledger Setup > **Change Global Dimensions** | Global 1 = KENH, Global 2 = VUNG, chế độ *Sequential* | Mọi entry cũ được cập nhật. Không cần cho phần còn lại của bài |

### Bài tập 2: dimension mặc định, quy tắc, tổ hợp

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Khách hàng | Customers > NPP-HCM > **Dimensions** | KENH=NPP *Same Code*; VUNG=MIENNAM | |
| 2 | | Customers > DL-Q7, ST-ABC | DL-Q7: KENH=DAILY *Same Code*, VUNG=MIENNAM. ST-ABC: KENH=SIEUTHI *Same Code*, VUNG=MIENBAC | |
| 3 | Bắt mọi khách phải có kênh | Dimensions > KENH > **Account Type Default Dim.** | Loại khách hàng, để trống **Dimension Value Code**, **Value Posting** *Code Mandatory* | Khách mới chưa gán kênh thì không post được |
| 4 | TK chi phí bán hàng | Chart of Accounts > TK chi phí bán hàng (~ 641) > **Dimensions** | PHONGBAN, để trống giá trị, *Code Mandatory* | Ghi chi phí mà quên phòng ban thì báo lỗi |
| 5 | TK tiền gửi | Chart of Accounts > TK ngân hàng (~ 112) > Dimensions | KENH *No Code* | |
| 6 | Tổ hợp | Tìm "Dimension Combinations" | Ô KENH × PHONGBAN = *Limited*; mở ô, trong **Dimension Value Combination** đặt *Blocked* cho (NPP, SANXUAT), (DAILY, SANXUAT), (SIEUTHI, SANXUAT) | |
| 7 | Thử lỗi | General Journals: dòng chi phí 1.000.000 vào TK 641, PHONGBAN=SANXUAT, KENH=NPP > **Preview Posting** | | Báo lỗi tổ hợp bị chặn. Xóa dòng |

### Bài tập 3: bán hàng tháng 12 theo ba kênh

Giá một thùng (ĐVT `THUNG`, 24 chai hoặc 24 lon): NUOC-500 bán 96.000 cho `DL-Q7` (bậc từ 50 thùng, Bài 22), 98.000 cho `ST-ABC` (giá hợp đồng, Bài 22), 92.000 cho `NPP-HCM` (giá nhà phân phối, nhập tay **Unit Price** trên dòng vì Bài 22 chưa có bảng giá cho nhà phân phối); giá vốn 72.000 (3.000/chai). TRA-350 bán 228.000 theo bảng giá chung; giá vốn 144.000 (6.000/lon). Bảng kết quả tính chưa trừ chiết khấu dòng: nếu dòng của `DL-Q7` tự điền **Line Discount %** 2 từ Bài 22 thì doanh thu đại lý thấp hơn 2%.

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Đơn đại lý | "Sales Orders" > **New** | DL-Q7, **Location Code** `PP-HCM`: NUOC-500 100 thùng, TRA-350 50 thùng (**Unit of Measure Code** `THUNG`); ngày 03/12/2026 > **Post**, chọn giao hàng và xuất hóa đơn | Dòng đơn tự có KENH=DAILY, VUNG=MIENNAM |
| 2 | Đơn siêu thị | Sales Orders | ST-ABC, `PP-HCM`: NUOC-500 200 thùng, TRA-350 100 thùng | KENH=SIEUTHI, VUNG=MIENBAC |
| 3 | Đơn nhà phân phối | Sales Orders | NPP-HCM, `PP-HCM`: NUOC-500 300 thùng, **Unit Price** 92.000 | KENH=NPP |
| 4 | Thử đổi kênh sai | Trên một đơn nháp ST-ABC, đổi KENH thành DAILY rồi **Preview Posting** | | Lỗi vì *Same Code*. Hủy đơn nháp |
| 5 | Đưa giá vốn có dimension lên sổ cái | "Adjust Cost - Item Entries", rồi "Post Inventory Cost to G/L" nếu không bật tự động | | Entry giá vốn mang dimension set của dòng bán |
| 6 | Xem dimension set | Chart of Accounts > TK doanh thu > **Ledger Entries** > chọn entry > **Dimensions** | | Trang **Ledger Entry Dimensions** hiện KENH, VUNG của entry |

### Bài tập 4: phân tích lãi gộp theo kênh

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo analysis view | Tìm "Analysis Views" > **New** | Code `LAIGOP-KENH`; nguồn là tài khoản sổ cái, lọc dải TK doanh thu và giá vốn của CRONUS; ngày bắt đầu 01/12/2026; FastTab **Dimensions**: KENH, VUNG, PHONGBAN; **Update on Posting** bật | |
| 2 | Cập nhật | **Update** | | View có dữ liệu tháng 12 |
| 3 | Pivot | **Analysis by Dimensions** | **Show as Lines** = tài khoản sổ cái; **Show as Columns** = KENH; kỳ tháng 12/2026 > **Show Matrix** | Bảng doanh thu, giá vốn theo ba cột kênh (đổi dấu doanh thu khi đọc) |
| 4 | Đổi chiều | **Reverse Lines and Columns**, rồi thử cột VUNG | | Thấy cùng số liệu theo vùng |
| 5 | Báo cáo có định dạng | "Financial Reports" > chọn `KQ-SP` (Bài 30) > gắn analysis view `LAIGOP-KENH` cho row và column definition > **View Financial Report** | FastTab **Dimensions**: lọc KENH lần lượt NPP, DAILY, SIEUTHI | Ba bộ số khớp bảng kết quả dưới |
| 6 | (Nâng cao) một báo cáo ba cột kênh | Column definition mới, mỗi cột lọc một giá trị KENH qua các trường **Dimension 1 Totaling** đến **Dimension 4 Totaling** trên dòng cột (chọn trường ứng với vị trí của KENH) | | Một trang so sánh ba kênh |

Kết quả mong đợi tháng 12 (đồng):

| Kênh | Doanh thu | Giá vốn | Lãi gộp | Tỷ lệ |
|---|---:|---:|---:|---:|
| DAILY (DL-Q7) | 21.000.000 | 14.400.000 | 6.600.000 | 31,4% |
| SIEUTHI (ST-ABC) | 42.400.000 | 28.800.000 | 13.600.000 | 32,1% |
| NPP (NPP-HCM) | 27.600.000 | 21.600.000 | 6.000.000 | 21,7% |
| **Cộng** | **91.000.000** | **64.800.000** | **26.200.000** | **28,8%** |

Theo vùng: MIENNAM = DAILY + NPP, doanh thu 48.600.000, lãi gộp 12.600.000 (25,9%); MIENBAC = SIEUTHI. Đọc kết quả: siêu thị mang doanh thu và tỷ lệ lãi gộp cao nhất, vì giá nước suối hợp đồng 98.000 cao hơn giá bậc đại lý 96.000 và có trà lon (lãi gộp 84.000 mỗi thùng, so với 20.000 đến 26.000 của nước suối); nhà phân phối chỉ lấy nước suối giá 92.000 nên tỷ lệ thấp nhất. Câu hỏi tiếp theo cho quản trị là chi phí phục vụ từng kênh, nên cần phân bổ chi phí ở bài tập 5.

### Bài tập 5: phân bổ chi phí và ngân sách

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo allocation account | Tìm "Allocation Accounts" > **New** | No. `PB-THUEKHO`; **Account Type** *Fixed*. Ba dòng: **Destination Account Type** *G/L Account*, **Destination Account Number** = TK chi phí thuê kho; **Percent** 40 / 30 / 30; mỗi dòng **Dimensions**: KENH=NPP / DAILY / SIEUTHI, PHONGBAN=BANHANG | **Test Allocation** với 6.000.000 ra 2.400.000 / 1.800.000 / 1.800.000 |
| 2 | Ghi chi phí thuê kho tháng 12 | General Journals: **Account Type** *Allocation Account*, **Account No.** `PB-THUEKHO`, số tiền 6.000.000, đối ứng TK phải trả hoặc tiền | **Preview Posting** rồi **Post** | Ba G/L Entry chi phí, mỗi entry một kênh |
| 3 | Tạo ngân sách | Tìm "G/L Budgets" > **Edit List** | Tên `NS-2026`; budget dimension: KENH | |
| 4 | Nhập ngân sách doanh thu tháng 12 | G/L Budgets > **Edit Budget** | Chọn ô TK doanh thu, tháng 12; trên **G/L Budget Entries** nhập (số âm theo dấu doanh thu) NPP 25.000.000, DAILY 25.000.000, SIEUTHI 45.000.000 | Có thể **Export to Excel** / **Import from Excel** để nhập hàng loạt |
| 5 | So thực tế với ngân sách | Financial report `KQ-SP`, cột "Ngân sách" (**Ledger Entry Type** *Budget Entries*) với **Budget Name** `NS-2026`; hoặc Chart of Accounts > **G/L Balance/Budget** | Lọc KENH | NPP vượt ngân sách (27,6 so với 25 triệu); DAILY (21 so với 25) và SIEUTHI (42,4 so với 45) chưa đạt |

## Bút toán và sổ phụ

| Nghiệp vụ | Nợ | Có | Số tiền | Dimension trên entry |
|---|---|---|---:|---|
| Bán cho DL-Q7 (chưa VAT) | Phải thu ~ 131 | Doanh thu ~ 511 | 21.000.000 | KENH=DAILY, VUNG=MIENNAM |
| Giá vốn DL-Q7 | Giá vốn ~ 632 | Tồn kho ~ 156 | 14.400.000 | Cùng dimension set (từ Value Entry) |
| Phân bổ thuê kho | Chi phí thuê kho ~ 6417 | Phải trả ~ 331 | 2.400.000 / 1.800.000 / 1.800.000 | KENH=NPP / DAILY / SIEUTHI, PHONGBAN=BANHANG |

Dimension không đổi bút toán, chỉ thêm nhãn. VAT đầu ra hạch toán như Bài 13. Tài khoản cụ thể trong CRONUS khác Thông tư 200: kiểm tra trên công ty demo của bạn.

## Kiểm tra

- Tìm "General Ledger Entries", lọc tháng 12: mỗi entry doanh thu, giá vốn có cột KENH, VUNG đầy đủ, không có dòng trống kênh.
- Analysis by Dimensions và Financial report `KQ-SP` ra cùng lãi gộp theo kênh.
- Tổng ba kênh bằng số trên **Trial Balance** tháng 12 cho TK doanh thu và giá vốn.
- Nếu tìm thấy entry gắn sai kênh: General Ledger Entries > **Correct Dimensions**, nhập **Dimension Code** và **New Dimension Value Code**, **Validate Dimension Changes**, **Run**, rồi cập nhật analysis view. Chỉ **Undo** được lần sửa gần nhất.

## Điểm dễ sai

- **Đặt dimension sau khi đã có giao dịch.** Entry cũ trống kênh, báo cáo theo kênh có cột "không xác định". Thiết kế dimension trước khi go-live, và dùng Correct Dimensions cho phần sót.
- **Dùng dimension cho thứ đã có master data.** Muốn phân tích theo khách hay mặt hàng thì sổ phụ đã có sẵn. Dimension dành cho chiều không có sẵn như kênh, vùng, phòng ban, dự án.
- **Lạm dụng *Same Code*.** Một khách đôi khi mua qua kênh khác (siêu thị đặt hàng khuyến mãi qua đại lý) sẽ bị chặn cứng. Chỉ dùng *Same Code* khi quy tắc thật sự không có ngoại lệ.
- **Quên Update analysis view.** Không bật Update on Posting thì view chỉ có số tới lần Update cuối, lệch với sổ cái.
- **Phân tích lãi gộp mà quên Post Inventory Cost to G/L.** Doanh thu đã có dimension nhưng giá vốn chưa lên sổ cái, lãi gộp theo kênh bị thổi phồng.

## Liên hệ khi tự xây ERP

- Mô hình **dimension set**: bảng `dimension_set(id)` và `dimension_set_entry(set_id, dimension_code, value_code)`, mọi bảng giao dịch chỉ giữ `dimension_set_id`. Tìm hoặc tạo set bằng hash của các cặp đã sắp xếp. Với PostgreSQL, có thể thêm cột `jsonb` để lọc nhanh, nhưng giữ bảng chuẩn hóa làm nguồn sự thật.
- Quy tắc Value Posting và tổ hợp bị chặn là **validation lúc post**, đặt ở một chỗ trong tầng posting, không rải ở từng màn hình.
- Hai global dimension lưu thẳng thành cột trên entry là một tối ưu đọc. Hệ của bạn cũng nên chọn 1 tới 2 chiều phân tích chính và đánh index riêng.
- Analysis view là bảng tổng hợp sẵn (materialized) theo kỳ và dimension. Với dữ liệu lớn, tính sẵn rồi cập nhật tăng dần rẻ hơn nhiều so với group by trên toàn bộ sổ cái mỗi lần xem.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `90.10.040.701` | Create custom financial dimensions in Dynamics 365 Business Central ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `90.10.040.926` | Add or update existing financial dimensions in Dynamics 365 Business Central ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `90.10.040.901` | Add or update allowed combinations of financial dimensions in Dynamics 365 Business Central ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `90.10.040.876` | Update account and dimension combinations in the account structure in Dynamics 365 Business Central ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `90.50.080.101` | Define main account allocation terms in Dynamics 365 Business Central ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `90.50.080.201` | Process ledger allocation journals in Dynamics 365 Business Central ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `90.30.050.101` | Enter budget amounts manually into Dynamics 365 Business Central ([90-30](../d365-bpc/90-record-to-report/90-30-manage-budgets.md)) |
| `90.30.040.101` | Allocate budget amounts across dimensions in Dynamics 365 Business Central ([90-30](../d365-bpc/90-record-to-report/90-30-manage-budgets.md)) |
| `90.70.070.101` | Use Financial reporter in Dynamics 365 Business Central ([90-70](../d365-bpc/90-record-to-report/90-70-analyze-financial-performance.md)) |
| `90.25.300.401` | Export financial data for analysis in Dynamics 365 Business Central ([90-25](../d365-bpc/90-record-to-report/90-25-manage-cash.md)) |
| `65.60.500.176` | Analyze revenue by customer in Dynamics 365 Business Central ([65-60](../d365-bpc/65-order-to-cash/65-60-analyze-sales-performance.md)) |
| `65.60.500.126` | Analyze revenue by product/service in Dynamics 365 Business Central ([65-60](../d365-bpc/65-order-to-cash/65-60-analyze-sales-performance.md)) |

## Câu hỏi tự kiểm tra

1. Vì sao không mở tài khoản 5111-NPP, 5111-DAILY, 5111-SIEUTHI?
<details><summary>Đáp án</summary>Mỗi chiều phân tích mới sẽ nhân số tài khoản lên. Dimension giữ hệ thống tài khoản gọn, và cắt được theo nhiều chiều cùng lúc (kênh × vùng × phòng ban).</details>

2. *Code Mandatory* và *Same Code* khác nhau thế nào?
<details><summary>Đáp án</summary>*Code Mandatory* chỉ yêu cầu có một giá trị bất kỳ. *Same Code* yêu cầu đúng giá trị đặt sẵn.</details>

3. Giá vốn bán cho ST-ABC lấy dimension từ đâu, và cần bước nào để nó lên sổ cái?
<details><summary>Đáp án</summary>Từ dòng đơn bán, chép vào Value Entry. Post Inventory Cost to G/L (hoặc Automatic Cost Posting) đưa lên G/L Entry với dimension của value entry.</details>

4. G/L Entry lưu dimension như thế nào để thêm dimension mới không phải đổi cấu trúc bảng?
<details><summary>Đáp án</summary>Entry chỉ lưu Dimension Set ID. Các cặp dimension, giá trị nằm trong Dimension Set Entry. Global dimension 1 và 2 được lưu thêm thành cột để lọc nhanh.</details>

5. Khi nào dùng Allocation Account thay cho nhiều dòng nhật ký tự chia?
<details><summary>Đáp án</summary>Khi cùng một khoản chi (thuê kho hằng tháng) cần chia theo tỷ lệ cố định hoặc theo số liệu thống kê lặp lại. Quy tắc chia nằm một chỗ, kiểm thử được bằng Test Allocation.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/finance-dimensions
- https://learn.microsoft.com/dynamics365/business-central/finance-troubleshooting-correcting-dimensions
- https://learn.microsoft.com/dynamics365/business-central/bi-how-analyze-data-dimension
- https://learn.microsoft.com/dynamics365/business-central/bi-how-work-account-schedule
- https://learn.microsoft.com/dynamics365/business-central/bi-design-financial-reports
- https://learn.microsoft.com/dynamics365/business-central/bi-row-definitions
- https://learn.microsoft.com/dynamics365/business-central/finance-allocate-revenue-costs
- https://learn.microsoft.com/dynamics365/business-central/finance-how-create-budgets
- https://learn.microsoft.com/dynamics365/business-central/bi-how-analyze-actual-versus-budget
- https://learn.microsoft.com/dynamics365/business-central/finance-how-to-post-inventory-costs-to-the-general-ledger
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/enum/microsoft.finance.dimension.default-dimension-value-posting-type
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.finance.financialreports.column-layout
