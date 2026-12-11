# Bài 20: Giá vốn: phương pháp tính giá, điều chỉnh giá vốn, kết chuyển sang sổ cái (Record to report 90 / Design to retire 40)

[← Lộ trình](README.md) · Trước: [Bài 13](13-ban-hang-cong-no-phai-thu.md) · Tiếp: [Bài 21](21-quan-ly-kho-van-hanh.md)

## Mục tiêu

- Sau bài này bạn chọn được phương pháp tính giá (costing method) phù hợp cho từng loại hàng và giải thích được vì sao `SMP` dùng *Average* còn `SP-800` dùng *Standard*.
- Sau bài này bạn đọc được **Item Ledger Entries** (sổ chi tiết số lượng) và **Value Entries** (sổ chi tiết giá trị), phân biệt được giá trị dự kiến (expected) và giá trị thực tế (actual).
- Sau bài này bạn chạy được **Adjust Cost - Item Entries** và **Post Inventory Cost to G/L**, hiểu các tùy chọn tự động trên **Inventory Setup**.
- Sau bài này bạn phân bổ được chi phí vận chuyển vào giá vốn bằng item charge, đánh giá lại tồn kho bằng **Revaluation Journal** và đổi giá chuẩn bằng **Standard Cost Worksheet**.
- Sau bài này bạn đối chiếu được giá trị tồn kho với sổ cái.

## Cần biết trước

Học xong [Bài 10](10-tai-chinh-co-ban.md) (posting group, sổ cái), [Bài 12](12-mua-hang-cong-no-phai-tra.md) (đơn mua, nhận hàng, hóa đơn NCC, item charge `VC-MUA`) và [Bài 11](11-ton-kho-co-ban.md) (mặt hàng, location, nhật ký kho). Dữ liệu cần có: `SMP` (*Average*, ĐVT `KG`) và `SP-800` (*Standard* 180.000, ĐVT `LON`) như bảng mặt hàng của Bài 11, NCC `V-NLC`, location `NM1`. Bài giả định trước khi bắt đầu, `SMP` có 4.000 kg với giá trị 820.080.000 (205.020/kg) từ lần nhập 13/11/2026 của Bài 12, đã có hóa đơn và đã phân bổ phí vận chuyển. Nếu số của bạn khác, các bước vẫn đúng, chỉ cần tính lại theo công thức ở bài tập 4. Mọi ngày trong bài nằm trong tháng 11/2026; đặt **Work Date** là 16/11/2026.

## Khái niệm

### Giá vốn là gì và vì sao phải "điều chỉnh"

Khi xuất kho (bán, đưa vào sản xuất, xuất hủy), hệ thống phải gán cho lượng xuất một giá trị. Giá trị đó phụ thuộc phương pháp tính giá. Vấn đề thực tế: hàng thường được xuất **trước khi** biết chi phí cuối cùng của lô nhập (hóa đơn NCC về trễ, cước vận chuyển về sau). Business Central (BC) ghi xuất kho bằng giá tạm, rồi **điều chỉnh giá vốn** (cost adjustment) để chuyển phần chênh lệch từ lần nhập (nguồn chi phí) sang các lần xuất đã áp vào nó. Learn gọi đó là chuyển chi phí từ *cost source* sang *cost recipient*.

### Năm phương pháp tính giá

Trường **Costing Method** trên **Item Card** (thẻ mặt hàng). Giá trị mặc định cho mặt hàng mới lấy từ **Default Costing Method** trên **Inventory Setup**.

| Phương pháp | Giá xuất kho | Khi nào dùng (theo Learn) | Ví dụ trong lộ trình |
|---|---|---|---|
| *FIFO* | Giá thực tế của lần nhập cũ nhất còn tồn | Giá ổn định; hàng có hạn dùng ngắn | Nguyên liệu giá ổn định |
| *LIFO* | Giá của lần nhập mới nhất | Bị cấm ở nhiều quốc gia vì có thể làm giảm lợi nhuận; Việt Nam không dùng | Không dùng |
| *Average* | Bình quân gia quyền trong kỳ tính bình quân | Giá biến động; hàng trộn lẫn, không phân biệt được từng lần nhập | `SMP` bột sữa gầy: giá nhập dao động theo thị trường sữa thế giới, các bao trộn chung trong silo |
| *Specific* | Đúng giá của đơn vị cụ thể đã nhập | Hàng dễ nhận diện, đơn giá cao, có quản lý theo dõi (item tracking) cả chiều nhập và xuất, thường là hàng có số serial | Máy móc theo serial |
| *Standard* | Giá chuẩn đặt trước; chênh lệch với thực tế ghi vào biến động (variance) | Cần kiểm soát chi phí; sản xuất lặp lại; có người duy trì giá chuẩn | `SP-800` giá thành chuẩn 180.000/lon |

Hai lưu ý quan trọng từ Learn:

- **Không đổi được Costing Method khi mặt hàng đã có Item Ledger Entry.** Cách Microsoft khuyên là đổi số mặt hàng cũ, tạo mặt hàng mới bằng **Copy Item**, chuyển tồn bằng lệnh lắp ráp, rồi bật **Blocked** cho mặt hàng cũ. Vì vậy chọn đúng phương pháp ngay từ đầu.
- Có thể dùng theo dõi lô/serial mà không dùng *Specific*. Khi đó giá vốn không đi theo lô mà theo phương pháp đã chọn.

### Unit Cost trên thẻ mặt hàng

| Phương pháp | Trường **Unit Cost** trên **Item Card** |
|---|---|
| *Standard* | Bằng **Standard Cost**, không sửa tay được |
| *FIFO, LIFO, Specific, Average* | Giá bình quân theo thời gian; chỉ cập nhật khi điều chỉnh giá vốn, hoặc khi post hóa đơn mua/output/điều chỉnh tăng mà số lượng đã hóa đơn chuyển từ âm/0 sang dương hoặc Unit Cost đang bằng 0 (lúc đó lấy **Last Direct Cost**) |

Bấm vào trường **Unit Cost** (với hàng *Average*) để mở trang **Average Cost Calc. Overview** xem các giao dịch tạo nên bình quân.

### Item Ledger Entry, Value Entry và Item Application Entry

Mỗi giao dịch kho sinh ra:

- **Item Ledger Entry** (bút toán sổ kho): số lượng. Các trường cần đọc: **Entry Type**, **Quantity**, **Remaining Quantity**, **Open**, **Invoiced Quantity**, **Completely Invoiced**, **Cost Amount (Expected)**, **Cost Amount (Actual)**. Hai trường cost trên Item Ledger Entry là trường tính tổng (FlowField) từ các Value Entry bên dưới.
- **Value Entry** (bút toán giá trị): một hoặc nhiều dòng cho mỗi Item Ledger Entry. Trường **Entry Type** cho biết loại giá trị (ví dụ *Direct Cost*, *Indirect Cost*, *Revaluation*, *Variance*). Trường **Adjustment** = Yes đánh dấu dòng do điều chỉnh giá vốn sinh ra. **Valuation Date** quyết định dòng thuộc kỳ bình quân nào. **Cost Posted to G/L** và **Expected Cost Posted to G/L** cho biết đã đẩy sang sổ cái bao nhiêu.
- **Item Application Entry** (bút toán áp nhập xuất): nối một lần xuất với lần nhập mà nó lấy hàng, để điều chỉnh giá vốn biết chuyển chi phí đi đâu.

### Giá trị dự kiến và thực tế

Khi nhận hàng chưa có hóa đơn, Value Entry ghi **Cost Amount (Expected)**. Khi post hóa đơn, BC ghi **Cost Amount (Actual)** và đảo phần expected. Nếu bật **Expected Cost Posting to G/L**, phần dự kiến được đẩy vào tài khoản tạm (interim) ngay lúc nhận; nếu tắt, sổ cái chỉ thấy giá trị khi có hóa đơn.

### Các tùy chọn trên Inventory Setup

| Trường | Ý nghĩa |
|---|---|
| **Automatic Cost Posting** | Đẩy giá trị sang sổ cái ngay khi post giao dịch kho. Nếu tắt, phải chạy **Post Inventory Cost to G/L** định kỳ. Trang hướng dẫn thiết lập trên Learn ghi trường này bật mặc định, nhưng hãy kiểm tra trên công ty demo của bạn |
| **Expected Cost Posting to G/L** | Đẩy giá trị dự kiến vào tài khoản tạm |
| **Automatic Cost Adjustment** | *Never*, *Day*, *Week*, *Month*, *Quarter*, *Year*, *Always*: giao dịch nằm trong khoảng đó tính từ ngày làm việc thì tự điều chỉnh khi post. Learn ghi mặc định là *Always*. Khoảng càng dài càng chính xác nhưng càng nặng hệ thống |
| **Average Cost Calc. Type** | *Item* hoặc *Item, Variant, and Location*: tính bình quân chung cho mặt hàng hay riêng từng kho, từng biến thể |
| **Average Cost Period** | *Day*, *Week*, *Month*, *Accounting Period*: kỳ tính bình quân. Mỗi năm tài chính chỉ nên dùng một cặp kỳ và kiểu tính; đổi giữa chừng thì hỏi kiểm toán |

### Luồng giá trị từ kho sang sổ cái

```mermaid
flowchart LR
  A[Post nhận hàng / xuất kho] --> B[Item Ledger Entry + Value Entry]
  B --> C{Hóa đơn, cước về sau?}
  C -->|Có| D[Adjust Cost - Item Entries<br/>sinh Value Entry Adjustment = Yes]
  C -->|Không| E
  D --> E[Post Inventory Cost to G/L<br/>hoặc Automatic Cost Posting]
  E --> F[G/L Entry]
  F --> G[Inventory - G/L Reconciliation<br/>Inventory Valuation]
```

### Item charge, đánh giá lại, giá chuẩn

- **Item charge** (chi phí mua hàng phân bổ): cước vận chuyển, bảo hiểm, thuế nhập khẩu. Ghi trên hóa đơn mua bằng dòng **Type** = *Charge (Item)*, phân bổ vào dòng nhận hàng bằng trang **Item Charge Assignment**. Không sinh Item Ledger Entry mới, chỉ thêm Value Entry vào lần nhập gốc, với **Valuation Date** của lần nhập gốc. Với hàng *Standard*, item charge không đổi đơn giá mà ghi vào biến động giá mua (purchase variance).
- **Revaluation Journal** (nhật ký đánh giá lại): tăng hoặc giảm giá trị tồn. Hàng *Average* chỉ đánh giá lại được khi **Calculate Per** là *Item*, và vào cuối kỳ tính bình quân. Hàng *Standard* đánh giá lại cả lượng chưa hóa đơn.
- **Standard Cost Worksheet** (bảng tính giá chuẩn): soạn giá chuẩn mới (**New Standard Cost**), rồi **Implement Standard Cost Changes** cập nhật thẻ mặt hàng và sinh sẵn dòng trên **Revaluation Journal** để đánh giá lại tồn theo giá mới. Bước post nhật ký vẫn do bạn làm.

## Thực hành trên Business Central

### Bài tập 1: Thiết lập để quan sát điều chỉnh bằng tay

Để thấy rõ từng bước, tạm tắt tự động trong sandbox. Làm xong bài thì trả về như cũ.

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Ghi lại thiết lập hiện tại | Tìm (Alt+Q) "Inventory Setup" > mở trang **Inventory Setup** | Chụp màn hình các trường **Automatic Cost Posting**, **Expected Cost Posting to G/L**, **Automatic Cost Adjustment**, **Average Cost Calc. Type**, **Average Cost Period** | Biết giá trị gốc để trả lại |
| 2 | Tắt tự động | Trang **Inventory Setup** | **Automatic Cost Adjustment** = *Never*; **Automatic Cost Posting** = tắt; **Expected Cost Posting to G/L** = bật; **Average Cost Period** = *Month*; **Average Cost Calc. Type** = *Item* | Giao dịch kho không tự điều chỉnh, không tự lên sổ cái |
| 3 | Kiểm tra phương pháp | Tìm "Items" > mở `SMP`, rồi `SP-800` | `SMP`: **Costing Method** *Average*. `SP-800`: *Standard*, **Standard Cost** 180.000, **Unit Cost** bằng 180.000 và bị khóa | Đúng như Bài 11. Nếu sai mà đã có giao dịch thì BC không cho đổi: xem quy trình thay mặt hàng trên Learn |
| 4 | Kiểm tra tài khoản | Tìm "Inventory Posting Setup"; tìm "General Posting Setup" | Dòng `NM1` x `NVL` có **Inventory Account** và **Inventory Account (Interim)**; tổ hợp nhóm posting của SMP có **Invt. Accrual Acc. (Interim)**, **Inventory Adjmt. Account**, **Direct Cost Applied Account** | Không thiếu tài khoản, tránh lỗi khi post |

Đổi **Average Cost Period** giữa năm tài chính là việc kế toán phải cân nhắc; ở sandbox thì không sao.

### Bài tập 2: Lần nhập thứ hai chưa có hóa đơn, xuất trước khi có hóa đơn

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Đơn mua, chỉ nhận hàng | Tìm "Purchase Orders" > **New** | Vendor `V-NLC`, **Posting Date** 16/11/2026; dòng Item `SMP`, Location `NM1`, Quantity 1000, **Direct Unit Cost** 210000. **Release** > **Post** > *Receive* | Item Ledger Entry +1.000 kg, **Cost Amount (Expected)** 210.000.000, **Cost Amount (Actual)** 0 |
| 2 | Xuất 200 kg mẫu kiểm nghiệm | Tìm "Item Journals" | **Posting Date** 18/11/2026, **Entry Type** *Negative Adjmt.*, `SMP`, `NM1`, Quantity 200. **Post** | Item Ledger Entry -200 kg, giá tạm 200 × 205.020 = 41.004.000 (theo **Unit Cost** lúc post) |
| 3 | Hóa đơn cho lần nhập 16/11 | Mở lại đơn mua | **Vendor Invoice No.** `0000620`, **Posting Date** 19/11/2026. **Post** > *Invoice* | Value Entry mới: **Cost Amount (Actual)** 210.000.000, **Cost Amount (Expected)** -210.000.000 |
| 4 | Xem giá xuất trước điều chỉnh | Tìm "Item Ledger Entries", lọc **Item No.** = `SMP`; chọn dòng -200 > **Value Entries** | | Vẫn -41.004.000, chưa phản ánh lần nhập 210.000 |

### Bài tập 3: Phí bốc xếp về sau, phân bổ bằng item charge

Khác Bài 12 (phí về trước khi xuất), ở đây phí về **sau** khi đã có lần xuất áp vào kỳ bình quân, nên phải điều chỉnh giá vốn.

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Hóa đơn phí | Tìm "Purchase Invoices" > **New** | Vendor `V-NLC`, **Vendor Invoice No.** `0000625`, **Posting Date** 23/11/2026; dòng **Type** *Charge (Item)*, **No.** `VC-MUA` (đã tạo ở Bài 12), **Quantity** 1, **Direct Unit Cost** 3000000 | Ô **Qty. to Assign** hiện màu đỏ vì chưa phân bổ |
| 2 | Gắn vào lần nhập 16/11 | Thẻ **Lines** > **Item Charge Assignment** > **Get Receipt Lines** | Chọn phiếu nhận `SMP` ngày 16/11 > **OK**; **Suggest Item Charge Assignment** | **Qty. to Assign** về 0 |
| 3 | Post hóa đơn | **Post** | | Value Entry mới gắn vào Item Ledger Entry nhập 16/11, **Item Charge No.** = `VC-MUA`, **Valuation Date** = 16/11 |

### Bài tập 4: Điều chỉnh giá vốn và kết chuyển sổ cái

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Xem trạng thái điều chỉnh | Tìm "Inventory Cost Adjustment" | Lọc mặt hàng `SMP` | `SMP` cần điều chỉnh |
| 2 | Chạy điều chỉnh | Tìm "Adjust Cost - Item Entries" | Lọc mặt hàng `SMP` để học; thực tế luôn chạy cho mọi mặt hàng. **OK** | Dòng -200 có thêm Value Entry **Adjustment** = Yes, ngày 18/11 |
| 3 | Kiểm tra số | Trang **Item Ledger Entries**, lọc `SMP` | Dòng -200 | **Cost Amount (Actual)** = -41.323.200 (điều chỉnh thêm -319.200) |
| 4 | Thử trước khi kết chuyển | Tìm "Post Inventory Cost to G/L" | **Posting Method** theo posting group; bỏ chọn **Post** | Báo cáo ghi *Test Report (not posted)*; xem phần **Skipped Entries** nếu có |
| 5 | Kết chuyển thật | Tìm "Post Inventory Cost to G/L" | Chọn **Post**, **Document No.** `GV-1126` | **Cost Posted to G/L** trên Value Entry được điền |

Vì sao 206.616? Kỳ bình quân là *Month*, mọi lần nhập tháng 11 gộp lại: (820.080.000 + 210.000.000 + 3.000.000) / (4.000 + 1.000) kg = 1.033.080.000 / 5.000 = 206.616/kg. Xuất 200 kg = 41.323.200; tồn 4.800 kg = 991.756.800; cộng lại đúng 1.033.080.000. Các bài sau (ví dụ Bài 25 tiêu hao SMP trong tháng 11) nhập hay xuất thêm trong tháng thì bình quân đổi tiếp, và lần chạy điều chỉnh sau sẽ sinh thêm dòng điều chỉnh cho dòng -200 này. Đó là hành vi đúng của *Average*.

### Bài tập 5: Đổi giá chuẩn SP-800 và đánh giá lại tồn

Các bài sau cần giá chuẩn 180.000, nên bài tập làm hai vòng: tăng lên 185.000 để xem đánh giá lại, rồi trả về 180.000.

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Xem tồn SP-800 | Tìm "Item Ledger Entries", lọc `SP-800`, cộng **Remaining Quantity** (gọi là Q) | | Ví dụ Q = 2.000 lon nếu đã làm Bài 11 |
| 2 | Đề xuất giá chuẩn | Tìm "Standard Cost Worksheet" > **Suggest Item Standard Cost** | Lọc `SP-800` | Dòng `SP-800`, **Standard Cost** 180.000 |
| 3 | Nhập giá mới | Trên dòng | **New Standard Cost** = 185000 | |
| 4 | Áp dụng | **Implement Standard Cost Changes** | **Posting Date** 25/11/2026, **Document No.** `GC-1126`, chọn **Item Journal Template** và **Item Journal Batch Name** của nhật ký đánh giá lại | **Standard Cost** trên Item Card = 185.000; có dòng trên **Revaluation Journal** |
| 5 | Post đánh giá lại | Tìm "Revaluation Journal" | Kiểm tra **Inventory Value (Calculated)** = Q × 180.000, **Inventory Value (Revalued)** = Q × 185.000, **Amount** = Q × 5.000 (10.000.000 nếu Q = 2.000). **Post** | Value Entry **Entry Type** = *Revaluation* |
| 6 | Trả về 180.000 | Lặp bước 2 đến 5 với **New Standard Cost** 180000, **Document No.** `GC-1126B` | | **Amount** âm đúng bằng vòng trước; giá chuẩn về 180.000 |
| 7 | Kết chuyển và trả thiết lập | Chạy lại **Post Inventory Cost to G/L**; trả **Inventory Setup** về giá trị đã ghi ở Bài tập 1 | | Sổ cái khớp kho |

Muốn đánh giá lại hàng không phải giá chuẩn (ví dụ hạ giá SMP do giá thị trường giảm), trên **Revaluation Journal** chọn **Calculate Inventory Value**, rồi sửa **Unit Cost (Revalued)** hoặc **Inventory Value (Revalued)**. Với `SMP` (*Average*), chỉ đánh giá lại được khi **Calculate Per** là *Item* và vào cuối kỳ bình quân.

## Bút toán và sổ phụ

Tên tài khoản theo vai trò trong BC; số TT200 chỉ để đối chiếu "tương ứng". Các dòng phía kho chỉ sinh khi chạy **Post Inventory Cost to G/L** (hoặc khi bật **Automatic Cost Posting**).

| Nghiệp vụ | Nợ | Có | Số tiền | Entry sinh ra |
|---|---|---|---|---|
| Nhận SMP 16/11, chưa hóa đơn | **Inventory Account (Interim)** ~ 151/152 tạm | **Invt. Accrual Acc. (Interim)** ~ 331 chưa hóa đơn | 210.000.000 | Value Entry expected, G/L Entry |
| Hóa đơn 19/11, phía kho | **Inventory Account** ~ 152; **Invt. Accrual Acc. (Interim)** | **Direct Cost Applied Account**; **Inventory Account (Interim)** | 210.000.000 | Value Entry actual, G/L Entry |
| Hóa đơn 19/11, phía công nợ | **Purch. Account** (General Posting Setup) | Phải trả NCC ~ 331 | 210.000.000 (+ VAT) | Vendor Ledger Entry, G/L Entry |
| Xuất mẫu 200 kg (giá tạm) | **Inventory Adjmt. Account** ~ 632/642 tùy chính sách | **Inventory Account** ~ 152 | 41.004.000 | Item Ledger Entry, Value Entry |
| Phí bốc xếp gắn vào lần nhập | **Inventory Account** ~ 152 | **Direct Cost Applied Account** | 3.000.000 | Value Entry có **Item Charge No.** |
| Điều chỉnh giá vốn lần xuất | **Inventory Adjmt. Account** | **Inventory Account** | 319.200 | Value Entry **Adjustment** = Yes, ngày 18/11 |
| Đánh giá lại SP-800 | **Inventory Account** ~ 155 | **Inventory Adjmt. Account** | Q × 5.000 | Value Entry *Revaluation* |
| Khi bán (để so sánh) | **COGS Account** ~ 632 | **Inventory Account** ~ 155/156 | theo giá vốn | Value Entry của dòng *Sale* |

Bên Nợ **Purch. Account** (từ hóa đơn mua) và bên Có **Direct Cost Applied Account** (từ kết chuyển kho) bù trừ nhau trong phần chi phí, nên nhìn tổng thể vẫn là Nợ 152 / Có 331 như kế toán Việt Nam quen. Cách bù trừ này là diễn giải của bài, *chưa kiểm trên Learn*; mở **G/L Entries** sau khi post để thấy trên công ty demo của bạn.

## Kiểm tra

- Trang **Item Ledger Entries** lọc `SMP`: dòng -200 có **Cost Amount (Actual)** -41.323.200; mở **Value Entries** thấy dòng **Adjustment** = Yes mang ngày 18/11 (ngày của lần xuất gốc).
- Trang **Inventory Cost Adjustment**: `SMP` không còn ở trạng thái cần điều chỉnh.
- Trang **Inventory - G/L Reconciliation**: điền bộ lọc ngày và location `NM1`, chọn **Show Matrix**. Cột **Difference** bằng 0 cho dòng tồn kho. Có chênh lệch thì bật **Show Warning** để đọc lý do.
- Báo cáo **Inventory Valuation**: cột **Ending Date Value** phải bằng cột **Cost Posted to G/L**; lệch thường do chưa chạy **Post Inventory Cost to G/L**. Báo cáo này không có ở bản US, Canada, Mexico; bản đó dùng báo cáo **Inventory Valuation** địa phương hóa. Báo cáo **Inventory to G/L Reconcile** của bản US: *chưa kiểm trên Learn*.
- **Invt. Valuation - Cost Spec.**: giá trị tồn tách thực tế và dự kiến tại một ngày.

## Điểm dễ sai

- **Chọn sai phương pháp rồi mới phát hiện.** Đã có giao dịch là không đổi được, phải làm quy trình thay mặt hàng khá dài. Đặt **Default Costing Method** trước khi nhập danh mục hàng.
- **Báo cáo tài chính chạy trước khi điều chỉnh giá vốn.** Giá vốn tháng sai, lợi nhuận gộp sai. Thứ tự cuối kỳ luôn là: post hết hóa đơn mua và cước, **Adjust Cost - Item Entries**, **Post Inventory Cost to G/L**, rồi mới đối chiếu và khóa sổ.
- **Cước về sau mà ghi thẳng vào chi phí bằng dòng G/L Account.** Giá vốn SMP thiếu phần cước, giá thành sữa bột thấp giả tạo. Dùng *Charge (Item)* và gắn đúng phiếu nhận.
- **Kỳ điều chỉnh đã đóng.** Value Entry điều chỉnh lấy ngày của giao dịch gốc; nếu kỳ đó đã khóa (inventory period hoặc **Allow Posting From**), BC đẩy sang ngày đầu kỳ mở kế tiếp. Số tháng cũ và tháng mới khác với kỳ vọng.
- **Đặt Automatic Cost Adjustment = Always trên dữ liệu lớn.** Mỗi lần post có thể kéo theo điều chỉnh dây chuyền, làm chậm. Doanh nghiệp lớn thường để khoảng ngắn và chạy batch job ban đêm bằng job queue.

## Liên hệ khi tự xây ERP

- Tách hai sổ: sổ số lượng (item ledger) và sổ giá trị (value entry), quan hệ một nhiều. Điều chỉnh giá vốn chỉ thêm dòng giá trị mới, không sửa dòng cũ: giữ sổ bất biến và vẫn sửa được giá vốn quá khứ.
- Lưu bảng áp nhập xuất (application) ngay lúc post. Không có nó, lúc hóa đơn hoặc cước về bạn không biết đẩy chênh lệch cho lần xuất nào.
- Mỗi dòng giá trị nên có cờ "đã lên sổ cái" (như **Cost Posted to G/L**) để việc kết chuyển chạy lại được nhiều lần mà không trùng.
- Kỳ tính bình quân là tham số hệ thống, không phải hằng số trong code; thay đổi nó là quyết định kế toán có hiệu lực theo năm tài chính.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `90.50.048.101` | Activate new standard costs and revalue on hand inventory ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `90.50.048.201` | Adjust on hand inventory moving average value ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `90.50.048.301` | Manually adjust on hand inventory values ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `90.50.048.401` | Manually adjust specific receipt values for on hand inventory ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `90.70.065.401` | Inquire on inventory costs ([90-70](../d365-bpc/90-record-to-report/90-70-analyze-financial-performance.md)) |
| `90.70.065.601` | Print inventory costing reports ([90-70](../d365-bpc/90-record-to-report/90-70-analyze-financial-performance.md)) |
| `60.60.060.101` | Process freight invoice ([60-60](../d365-bpc/60-inventory-to-deliver/60-60-manage-freight-and-transportation.md)) |

## Câu hỏi tự kiểm tra

1. Vì sao `SMP` hợp với *Average* hơn *FIFO*?
<details><summary>Đáp án</summary>Giá bột sữa gầy biến động theo thị trường và các bao được đổ trộn chung, không phân biệt được từng lần nhập. Learn khuyên dùng Average cho hàng giá không ổn định và hàng trộn lẫn.</details>

2. Bạn post nhận 1.000 kg SMP nhưng chưa có hóa đơn. Item Ledger Entry hiển thị gì ở hai cột cost?
<details><summary>Đáp án</summary>**Cost Amount (Expected)** có giá trị theo đơn giá trên đơn mua, **Cost Amount (Actual)** bằng 0 cho tới khi post hóa đơn.</details>

3. Phí bốc xếp 3.000.000 về sau khi SMP đã xuất một phần. Cần chạy gì để giá vốn phần đã xuất được cập nhật, và Value Entry điều chỉnh mang ngày nào?
<details><summary>Đáp án</summary>Chạy **Adjust Cost - Item Entries** (hoặc để **Automatic Cost Adjustment** bao được ngày đó). Dòng điều chỉnh mang ngày của giao dịch xuất gốc, trừ khi kỳ đó đã khóa thì sang ngày đầu kỳ mở kế tiếp.</details>

4. Báo cáo **Inventory Valuation** có **Ending Date Value** khác **Cost Posted to G/L**. Nguyên nhân thường gặp?
<details><summary>Đáp án</summary>Chưa chạy **Post Inventory Cost to G/L** (khi **Automatic Cost Posting** tắt), hoặc có dòng bị bỏ qua và nằm trong phần **Skipped Entries**.</details>

5. Với `SP-800` giá chuẩn, khi đổi giá chuẩn từ 180.000 lên 185.000, tồn kho hiện có xử lý thế nào?
<details><summary>Đáp án</summary>**Implement Standard Cost Changes** cập nhật thẻ mặt hàng và tạo dòng trên **Revaluation Journal**; bạn kiểm tra rồi post để sinh Value Entry *Revaluation* cho chênh lệch.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/design-details-costing-methods
- https://learn.microsoft.com/dynamics365/business-central/setup-best-practices-costing-method
- https://learn.microsoft.com/dynamics365/business-central/design-details-changing-costing-methods
- https://learn.microsoft.com/dynamics365/business-central/finance-about-calculating-unit-cost
- https://learn.microsoft.com/dynamics365/business-central/finance-manage-inventory-costs
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-setup-general
- https://learn.microsoft.com/dynamics365/business-central/design-details-inventory-posting
- https://learn.microsoft.com/dynamics365/business-central/design-details-expected-cost-posting
- https://learn.microsoft.com/dynamics365/business-central/design-details-cost-adjustment
- https://learn.microsoft.com/dynamics365/business-central/design-details-average-cost
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-adjust-item-costs
- https://learn.microsoft.com/dynamics365/business-central/finance-track-inventory-costs
- https://learn.microsoft.com/dynamics365/business-central/finance-how-to-post-inventory-costs-to-the-general-ledger
- https://learn.microsoft.com/dynamics365/business-central/design-details-accounts-in-the-general-ledger
- https://learn.microsoft.com/dynamics365/business-central/payables-how-assign-item-charges
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-revalue-inventory
- https://learn.microsoft.com/dynamics365/business-central/design-details-revaluation
- https://learn.microsoft.com/dynamics365/business-central/finance-about-calculating-standard-cost
- https://learn.microsoft.com/dynamics365/business-central/reports/report-1001
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.ledger.item-ledger-entry
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.ledger.value-entry
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.manufacturing.standardcost.standard-cost-worksheet
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.finance.generalledger.setup.general-posting-setup
