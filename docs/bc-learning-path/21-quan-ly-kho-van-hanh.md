# Bài 21: Quản lý kho vận hành: nhận, cất, soạn, xuất, bin (Inventory to deliver 60)

[← Lộ trình](README.md) · Trước: [Bài 20](20-gia-von-hang-ton-kho.md) · Tiếp: [Bài 22](22-gia-ban-chiet-khau.md)

## Mục tiêu

- Sau bài này bạn chọn được mức cấu hình kho cho một location dựa trên các công tắc **Require Receive**, **Require Shipment**, **Require Put-away**, **Require Pick**, **Bin Mandatory**, **Directed Put-away and Pick**.
- Sau bài này bạn phân biệt được luồng cơ bản (**Inventory Put-away**, **Inventory Pick**) với luồng nâng cao (**Warehouse Receipt**, **Warehouse Put-away**, **Warehouse Pick**, **Warehouse Shipment**).
- Sau bài này bạn tạo được location `KTP` kho thành phẩm có bin, nhân viên kho, nội dung bin, và chạy trọn vòng nhận, cất, soạn, xuất, di chuyển.
- Sau bài này bạn đọc được **Warehouse Entries** (sổ kho theo bin) và biết nó khác **Item Ledger Entries** ở đâu.

## Cần biết trước

Học xong [Bài 11](11-ton-kho-co-ban.md) (location, nhật ký kho, chuyển kho bằng transfer order) và [Bài 13](13-ban-hang-cong-no-phai-thu.md) (đơn bán). Dữ liệu cần có: mặt hàng `SP-800`, khách `NPP-HCM`, location `NM1` và `PP-HCM` không bật yêu cầu kho nào, location trung chuyển `DI-DUONG` và tuyến `NM1` sang `PP-HCM` từ Bài 11 (bạn sẽ thêm tuyến tới `KTP` trong bài). `SP-800` thuộc nhóm tồn kho `TP`; theo Bài 11, phần lớn tồn `SP-800` đang ở `PP-HCM`, `NM1` chỉ còn ít, nên bài tập 2 bổ sung tồn ở `NM1` trước khi chuyển. Bài này chỉ nói về số lượng và vị trí; giá trị hàng vẫn theo [Bài 20](20-gia-von-hang-ton-kho.md).

## Khái niệm

### Vì sao cần "chứng từ kho" tách khỏi đơn hàng

Ở mức đơn giản, nhân viên bán hàng post giao hàng ngay trên đơn bán, nhân viên mua post nhận ngay trên đơn mua. Khi kho có nhiều người và nhiều vị trí, cách đó gây ba vấn đề: người post không phải người cầm hàng, không biết hàng nằm ở kệ nào, và không gom được nhiều đơn vào một chuyến soạn. Business Central (BC) giải bằng các **chứng từ kho**: đơn hàng chỉ phát yêu cầu (sau khi **Release**), kho tạo chứng từ riêng để làm và post.

### Các mức cấu hình location

Công tắc nằm trên trang **Location Card** (thẻ kho), thẻ **Warehouse**. Learn chỉ ra: thay đổi cấu hình location chỉ làm được khi location chưa có item ledger entry, nên thiết kế trước khi dùng.

| Mức | Công tắc bật | Nhập hàng | Xuất hàng | Phù hợp |
|---|---|---|---|---|
| Không có hoạt động kho | Không bật gì (có thể bật **Bin Mandatory**) | Post trên đơn mua | Post trên đơn bán | `NM1` trong các bài trước, cửa hàng nhỏ |
| Cơ bản, từng đơn | **Require Put-away** và/hoặc **Require Pick** | **Inventory Put-away** (cất và post nhận một lần) | **Inventory Pick** (soạn và post giao một lần) | Kho đại lý nhỏ, ít người |
| Cơ bản, gom đơn | **Require Receive** và/hoặc **Require Shipment** | **Warehouse Receipt** (cất không có chứng từ riêng) | **Warehouse Shipment** (in ra làm phiếu soạn) | Gom nhiều đơn một chuyến xe |
| Nâng cao | Cả bốn **Require ...** (thường kèm **Bin Mandatory**) | **Warehouse Receipt** rồi **Warehouse Put-away** | **Warehouse Shipment**, **Warehouse Pick** (có thể qua **Pick Worksheet**) | Kho thành phẩm `KTP`, kho phân phối vừa |
| Nâng cao có điều hướng | **Directed Put-away and Pick** (tự bật các công tắc phụ thuộc, bin bắt buộc) | Như trên, hệ thống tự đề xuất bin theo zone, bin type, xếp hạng bin | Như trên | Trung tâm phân phối lớn |

Learn đánh số bốn phương pháp nhập A, B, C, D và bốn phương pháp xuất A, B, C, D theo đúng thứ tự bốn mức đầu ở trên. Ngay cả khi đã bật **Require Pick** hay **Require Put-away**, BC vẫn cho post nhận và giao từ chứng từ gốc ở một số trường hợp; đừng coi công tắc là khóa cứng.

### Chứng từ cơ bản và nâng cao

| Nhóm | Chứng từ |
|---|---|
| Cơ bản | **Inventory Put-away**, **Inventory Pick**, **Inventory Movement**, **Internal Movement**, Item Journal, Item Reclass. Journal |
| Nâng cao | **Warehouse Receipt**, **Put-away Worksheet**, **Warehouse Put-away**, **Pick Worksheet**, **Warehouse Pick**, **Movement Worksheet**, **Warehouse Movement**, **Bin Creation Worksheet**, **Bin Content Creation Worksheet**, warehouse item journal |

Phiếu cất và phiếu soạn nâng cao có hai loại dòng theo trường **Action Type**: *Take* (lấy ra từ bin nào) và *Place* (đặt vào bin nào). Đăng ký bằng **Register Put-Away** hoặc **Register Pick**. Đăng ký chỉ đổi vị trí; việc nhận và giao (sinh item ledger entry) do **Post Receipt** và **Post Shipment** đảm nhiệm.

### Bin, nội dung bin, zone

- **Bin**: đơn vị chứa nhỏ nhất (ô kệ, vị trí sàn). Lượng hàng trong bin gọi là **bin content**.
- Nội dung bin có ba thuộc tính: *Fixed* (giữ gắn với mặt hàng kể cả khi tạm rỗng), *Dedicated* (chỉ soạn cho tài nguyên chuyên dùng), *Default* (bin mặc định, mỗi mặt hàng chỉ một bin mặc định cho mỗi location). Bin không có thuộc tính nào là bin trôi (floating).
- Ở mức điều hướng mới dùng **zone**, **bin type** (RECEIVE, SHIP, PUT AWAY, PICK, PUTPICK, QC), **warehouse class** và **bin ranking**.
- Trên thẻ **Bins** của location có **Receipt Bin Code** và **Shipment Bin Code**: bin mặc định cho khu nhận và khu xuất.

### Warehouse Employees

Người làm chứng từ kho phải được khai trên trang **Warehouse Employees** với **Location Code** và bật **Default**. Theo Learn, location mặc định là nơi duy nhất người đó làm được hoạt động kho; các chứng từ kho được lọc theo location này. Có thể gán thêm location không mặc định để xem nhưng không làm được. Khi thử nghiệm, dùng hành động **Add me as warehouse employee**.

### Warehouse Entries và Item Ledger Entries

| | **Item Ledger Entries** | **Warehouse Entries** |
|---|---|---|
| Mức chi tiết | Mặt hàng, location (và lô/serial) | Thêm **Zone Code**, **Bin Code** |
| Sinh ra khi | Post nhận, giao, điều chỉnh, chuyển kho | Mọi thay đổi trong bin, kể cả đăng ký cất, soạn, di chuyển |
| **Entry Type** | *Purchase*, *Sale*, *Transfer*, *Positive Adjmt.* ... | *Positive Adjmt.*, *Negative Adjmt.*, *Movement* |
| Mang giá trị | Có (qua Value Entry) | Không |

Ví dụ: cất 2.000 lon từ bin nhận sang kệ không sinh thêm item ledger entry nào, chỉ sinh warehouse entry *Movement*. Với kho điều hướng, chênh lệch giữa hai sổ đi qua **Adjustment Bin Code** và được đồng bộ bằng hàm **Calculate Whse. Adjustment** trên **Item Journal**.

### Luồng nâng cao tại KTP

```mermaid
sequenceDiagram
  participant BH as Bán hàng
  participant BC as Business Central
  participant KHO as Thủ kho KTP
  Note over BC: Nhập: transfer NM1 -> KTP
  KHO->>BC: Warehouse Receipt > Get Source Documents
  KHO->>BC: Post Receipt (sinh Item Ledger Entry, hàng ở bin KTP-NHAN)
  BC-->>KHO: Warehouse Put-away (Take KTP-NHAN, Place A-01-01)
  KHO->>BC: Register Put-Away (Warehouse Entry Movement)
  Note over BC: Xuất: đơn bán NPP-HCM
  BH->>BC: Sales Order > Release
  KHO->>BC: Warehouse Shipment > Get Source Documents > Create Pick
  KHO->>BC: Warehouse Pick: Take A-01-01, Place KTP-XUAT > Register Pick
  KHO->>BC: Warehouse Shipment > Post Shipment (Item Ledger Entry Sale)
  BH->>BC: Sales Order > Post > Invoice
```

### Giới thiệu kho phân phối đồ uống

Nhánh phân phối (`NUOC-500` thùng 24 chai, `TRA-350` trà lon) có đặc điểm khác kho nhà máy: nhiều mã, quay vòng nhanh, đơn nhỏ lẻ cho đại lý `DL-Q7` và đơn lớn theo tuyến cho siêu thị `ST-ABC`, hàng có hạn dùng nên soạn theo hạn gần nhất. Gợi ý chọn mức:

- Kho đại lý một hai người: mức cơ bản từng đơn, **Require Pick** + **Bin Mandatory**, dùng **Inventory Pick**.
- Kho trung chuyển vài chục đơn mỗi ngày theo xe: mức nâng cao như `KTP`, gom đơn trên **Pick Worksheet** theo tuyến.
- Trung tâm phân phối lớn: **Directed Put-away and Pick**, bin PUT AWAY cho pallet nguyên, bin PICK cho thùng lẻ, bổ sung từ PUT AWAY sang PICK; khi cần soạn lẻ chai từ thùng thì xem trường **Allow Breakbulk** ở thẻ **Bin Policies** và bài Learn về tự động tách đơn vị (breakbulk). Soạn theo hạn dùng (**Pick According to FEFO**) để ở [Bài 23](23-theo-doi-lo-han-dung.md).

## Thực hành trên Business Central

### Bài tập 1: Tạo location KTP có bin

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo location | Tìm (Alt+Q) "Locations" > **New** | **Code** `KTP`, **Name** "Kho thành phẩm" | Có thẻ **Location Card** `KTP` |
| 2 | Bật yêu cầu kho | Thẻ **Warehouse** | Bật **Require Receive**, **Require Shipment**, **Require Put-away**, **Require Pick**, **Bin Mandatory**. Để tắt **Directed Put-away and Pick** | Mức nâng cao không điều hướng |
| 3 | Tạo bin | Thẻ location > hành động **Bins** > **New** | `KTP-NHAN` (khu nhận), `KTP-XUAT` (khu xuất), `A-01-01`, `A-01-02`, `A-02-01` (kệ). Nhiều bin thì dùng **Bin Creation Worksheet** > **Calculate Bins** | 5 bin |
| 4 | Gán bin nhận, xuất | Thẻ **Bins** của location | **Receipt Bin Code** = `KTP-NHAN`; **Shipment Bin Code** = `KTP-XUAT` | Phiếu nhận, phiếu xuất tự lấy bin |
| 5 | Bin mặc định cho SP-800 | **Bins** > chọn `A-01-01` > **Contents** > **New** | **Item No.** `SP-800`, chọn **Fixed** và **Default** | Phiếu cất đề xuất `A-01-01` |
| 6 | Thiết lập hạch toán kho | Tìm "Inventory Posting Setup" | Thêm dòng **Location Code** `KTP` cho từng **Invt. Posting Group Code** (ít nhất `TP` của `SP-800`), cùng tài khoản như `NM1` | Post được ở `KTP` |
| 7 | Nhân viên kho | Tìm "Warehouse Employees" | **User ID** = bạn, **Location Code** `KTP`, bật **Default** | Bạn làm được chứng từ kho tại `KTP` |
| 8 | Tuyến chuyển | Tìm "Transfer Routes" | Ô `NM1` sang `KTP`: **In-Transit Code** `DI-DUONG` (đã có từ Bài 11) | Tạo được transfer order `NM1` sang `KTP` |

### Bài tập 2: Nhận và cất SP-800 từ nhà máy

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Đảm bảo có tồn | Tìm "Item Journals" | Nếu `NM1` chưa đủ, *Positive Adjmt.* `SP-800` 2000 lon tại `NM1` > **Post** | `NM1` có ít nhất 2.000 lon |
| 2 | Tạo transfer | Tìm "Transfer Orders" > **New** | **Transfer-from Code** `NM1`, **Transfer-to Code** `KTP`; dòng `SP-800` 2000 | Đơn chuyển kho |
| 3 | Xuất ở nhà máy | Trên transfer order: **Release**, rồi **Post** > *Ship* | | Hàng đi đường, chờ nhận ở `KTP` |
| 4 | Tạo phiếu nhận kho | Tìm "Warehouse Receipts" > **New** | **Location Code** `KTP`; **Get Source Documents** > chọn transfer order | Dòng `SP-800` 2000, **Qty. to Receive** 2000, bin `KTP-NHAN` |
| 5 | Post nhận | Trên phiếu nhận: **Posting** > **Post Receipt** | | Item Ledger Entry *Transfer* +2.000 tại `KTP`; sinh phiếu cất |
| 6 | Mở phiếu cất | Tìm "Put-aways" | Mở phiếu vừa sinh | Dòng *Take* `KTP-NHAN`, dòng *Place* `A-01-01` |
| 7 | Tách kệ | Dòng *Place*: **Qty. to Handle** 1500; **Functions** > **Split Line**; dòng mới **Bin Code** `A-01-02` | | 1.500 vào `A-01-01`, 500 vào `A-01-02` |
| 8 | Đăng ký cất | **Register Put-Away** > **Yes** | | Warehouse Entry *Movement*; hàng sẵn sàng soạn |

### Bài tập 3: Soạn và xuất cho NPP-HCM

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Đơn bán | Tìm "Sales Orders" > **New** | Khách `NPP-HCM`; dòng `SP-800`, **Location Code** `KTP`, 1200 lon > **Release** | Đơn gửi yêu cầu xuống kho |
| 2 | Phiếu xuất kho | Tìm "Warehouse Shipments" > **New** | **Location Code** `KTP`; **Get Source Documents** > chọn đơn bán | Dòng 1.200, bin `KTP-XUAT`, **Qty. to Ship** chưa có vì chưa soạn |
| 3 | Tạo phiếu soạn (đẩy) | Trên phiếu xuất: **Create Pick** | Giữ mặc định > **OK** | Sinh một **Warehouse Pick** |
| 4 | Soạn | Tìm "Warehouse Picks" > mở phiếu | **Assigned User ID** = bạn; kiểm tra dòng *Take* (bin kệ, thường `A-01-01`) và dòng *Place* `KTP-XUAT`, mỗi bên 1.200 | Đúng bin, đúng lượng |
| 5 | Đăng ký soạn | **Register Pick** | | **Qty. to Ship** trên phiếu xuất tự cập nhật 1.200 |
| 6 | Post xuất | Phiếu xuất: **Post Shipment** (xem trước bằng **Preview Posting**) | | Item Ledger Entry *Sale* -1.200 tại `KTP`; đơn bán đã giao |
| 7 | Lập hóa đơn | Mở lại đơn bán > **Post** > *Invoice* | | Công nợ `NPP-HCM`, giá vốn theo Bài 20 |

Cách kéo (pull): thay bước 3 bằng **Release** phiếu xuất, rồi tìm "Pick Worksheet" > **Get Warehouse Documents** > **Autofill Qty. to Handle** > **Create Pick**, dùng các tùy chọn gom như **Per Whse. Document** hay **Per Cust./Vend./Loc.**.

### Bài tập 4: Di chuyển trong kho

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Lập lệnh di chuyển | Tìm "Internal Movements" > **New** | **Location Code** `KTP`, **To Bin Code** `A-02-01`; dòng `SP-800`, **From Bin Code** `A-01-02`, **Quantity** 300 | Phiếu nội bộ |
| 2 | Tạo phiếu di chuyển | **Create Inventory Movement** | | Dòng phiếu nội bộ bị xóa, có **Inventory Movement** |
| 3 | Thực hiện | Mở **Inventory Movement**; điền **Qty. to Handle** cho dòng lấy và dòng đặt > **Register Invt. Movement** | | Warehouse Entry *Movement* từ `A-01-02` sang `A-02-01` |
| 4 | Cách nhanh hơn | Tìm "Item Reclass. Journal" | **Bin Code** `A-01-01`, **New Bin Code** `A-02-01`, 100 lon > **Post** | Chuyển bin không qua chứng từ di chuyển |

### Bài tập 5 (tùy chọn): Thử luồng cơ bản

Trên một location demo có sẵn của CRONUS đã bật **Require Pick** (Learn dùng ví dụ `SOUTH` hoặc `SILVER`, tên cụ thể tùy bản), tạo đơn bán, **Release**, rồi trên đơn chọn **Create Inventory Put-away/Pick** > đánh dấu **Create Invt. Pick** > **OK**. Mở **Inventory Picks**, chọn **Autofill Qty. to Handle**, **Post** > *Ship*. So sánh: một chứng từ làm luôn cả soạn và giao, không có bước đăng ký riêng.

## Kiểm tra

- Thẻ location `KTP` > **Bins** > chọn từng bin > **Contents**: `A-01-01` 200 lon (1.500 - 1.200 - 100), `A-01-02` 200 lon, `A-02-01` 400 lon, `KTP-NHAN` và `KTP-XUAT` bằng 0. Nếu ở Bài tập 3 BC đề xuất lấy từ cả hai kệ thì số từng bin khác, nhưng tổng vẫn 800.
- Trang **Warehouse Entries**, lọc **Location Code** `KTP`: thấy các dòng theo bin, **Entry Type** *Movement* cho cất, soạn, di chuyển; tổng theo location khớp tồn.
- Trang **Item Ledger Entries**, lọc `SP-800` và `KTP`: chỉ có một dòng *Transfer* +2.000 và một dòng *Sale* -1.200. Các lần cất, soạn, di chuyển không tạo dòng ở đây.
- Đơn bán của `NPP-HCM`: đã giao 1.200, đã hóa đơn 1.200.

## Điểm dễ sai

- **Quên khai Warehouse Employees.** Danh sách phiếu cất, phiếu soạn trống trơn dù đã post nhận. Hoặc người dùng có `KTP` nhưng không bật **Default** nên không thao tác được.
- **Quên Release đơn gốc.** Phiếu nhận, phiếu xuất **Get Source Documents** không thấy đơn. Đơn mua, đơn bán, transfer phải ở trạng thái *Released*.
- **Post Receipt xong tưởng hàng đã sẵn sàng.** Ở mức nâng cao, hàng nằm ở bin nhận, chưa soạn được cho tới khi **Register Put-Away**. Phiếu cất bỏ quên là nguyên nhân hay gặp của "có tồn mà không soạn được".
- **Bật cấu hình kho sau khi đã chạy giao dịch.** Learn ghi đổi cấu hình location chỉ làm được khi chưa có item ledger entry. Muốn nâng cấp kho đang chạy thì phải theo bài chuyển đổi location trên Learn, nên thiết kế mức kho từ đầu.
- **Dùng Item Reclass. Journal để "sửa nhanh" bin ở kho điều hướng.** Kho có **Directed Put-away and Pick** phải dùng chứng từ kho và warehouse journal; nhật ký hàng tồn kho thường bỏ qua logic bin type và xếp hạng.

## Liên hệ khi tự xây ERP

- Tách "yêu cầu kho" (đơn đã release) khỏi "chứng từ thực hiện" (phiếu nhận, cất, soạn, xuất). Mỗi chứng từ có vòng đời riêng và có thể gom nhiều đơn; đừng nhét trạng thái kho vào bảng đơn hàng.
- Hai sổ: sổ kho theo mặt hàng/location mang giá trị, sổ vị trí theo bin chỉ mang số lượng. Di chuyển nội bộ chỉ ghi sổ vị trí, nên không ảnh hưởng kế toán.
- Mô hình dòng *Take*/*Place* rất hợp cho app cầm tay: mỗi dòng là một lần quét. Khi thiết kế MES, dùng đúng cặp này cho cấp phát nguyên liệu ra chuyền.
- Cấu hình mức kho là thuộc tính của location, cố định sớm; viết code đọc cấu hình đó để quyết định luồng, thay vì rẽ nhánh theo mã kho.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `60.10.010.301` | Define inventory movement flow ([60-10](../d365-bpc/60-inventory-to-deliver/60-10-manage-warehouse-operations.md)) |
| `60.10.010.401` | Define purchase order receiving flow ([60-10](../d365-bpc/60-inventory-to-deliver/60-10-manage-warehouse-operations.md)) |
| `60.10.010.701` | Define sales order picking flow ([60-10](../d365-bpc/60-inventory-to-deliver/60-10-manage-warehouse-operations.md)) |
| `60.10.010.901` | Define transfer order receiving flow ([60-10](../d365-bpc/60-inventory-to-deliver/60-10-manage-warehouse-operations.md)) |
| `60.10.020.101` | Define warehouse locations ([60-10](../d365-bpc/60-inventory-to-deliver/60-10-manage-warehouse-operations.md)) |
| `60.10.020.301` | Define warehouses ([60-10](../d365-bpc/60-inventory-to-deliver/60-10-manage-warehouse-operations.md)) |
| `60.10.020.401` | Define warehouse zones ([60-10](../d365-bpc/60-inventory-to-deliver/60-10-manage-warehouse-operations.md)) |
| `60.10.040.201` | Assign picking work to a specific user ([60-10](../d365-bpc/60-inventory-to-deliver/60-10-manage-warehouse-operations.md)) |
| `60.20.020.101` | Use movement journal to process inventory movements ([60-20](../d365-bpc/60-inventory-to-deliver/60-20-maintain-inventory-levels.md)) |
| `60.30.010.401` | Receive transferred goods in a warehouse ([60-30](../d365-bpc/60-inventory-to-deliver/60-30-process-inbound-goods.md)) |
| `60.30.010.101` | Receive a purchase order in a warehouse ([60-30](../d365-bpc/60-inventory-to-deliver/60-30-process-inbound-goods.md)) |
| `60.40.020.300` | Manually release picking work to the warehouse ([60-40](../d365-bpc/60-inventory-to-deliver/60-40-process-outbound-goods.md)) |
| `60.40.030.601` | Pick items on a sales order manually ([60-40](../d365-bpc/60-inventory-to-deliver/60-40-process-outbound-goods.md)) |
| `40.10.010.101` | Define how products are stored in the warehouse by location, zones, and so on ([40-10](../d365-bpc/40-design-to-retire/40-10-develop-product-strategy.md)) |

## Câu hỏi tự kiểm tra

1. Location bật **Require Pick** nhưng không bật **Require Shipment**. Xuất hàng bằng chứng từ nào?
<details><summary>Đáp án</summary>**Inventory Pick**: soạn và post giao trên cùng một chứng từ (phương pháp B, mức cơ bản từng đơn).</details>

2. Sau **Post Receipt** ở `KTP`, vì sao chưa soạn được hàng cho đơn bán?
<details><summary>Đáp án</summary>Hàng đang ở bin nhận `KTP-NHAN`; ở mức nâng cao phải **Register Put-Away** trên phiếu cất thì hàng mới vào kệ soạn được.</details>

3. Cất 2.000 lon từ bin nhận lên kệ sinh entry nào?
<details><summary>Đáp án</summary>Chỉ sinh **Warehouse Entries** (*Movement*). Không có item ledger entry hay value entry mới, vì location và giá trị không đổi.</details>

4. Bạn được khai ở `KTP` nhưng không bật **Default**. Bạn làm được gì?
<details><summary>Đáp án</summary>Truy cập được location nhưng không thực hiện được hoạt động kho ở đó; Learn ghi location mặc định là nơi duy nhất nhân viên làm được hoạt động kho.</details>

5. Kho phân phối đồ uống lớn cần hệ thống tự gợi ý bin cất theo loại kệ và soạn từ bin PICK. Bật gì?
<details><summary>Đáp án</summary>**Directed Put-away and Pick** trên location, kèm zone, bin type (PUT AWAY, PICK...), xếp hạng bin và mẫu cất (put-away template).</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/design-details-warehouse-management
- https://learn.microsoft.com/dynamics365/business-central/design-details-warehouse-setup
- https://learn.microsoft.com/dynamics365/business-central/warehouse-setup-warehouse
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-setup-locations
- https://learn.microsoft.com/dynamics365/business-central/warehouse-how-to-set-up-locations-to-use-bins
- https://learn.microsoft.com/dynamics365/business-central/warehouse-how-to-create-individual-bins
- https://learn.microsoft.com/dynamics365/business-central/warehouse-how-to-set-up-bin-contents
- https://learn.microsoft.com/dynamics365/business-central/warehouse-how-to-set-up-warehouse-employees
- https://learn.microsoft.com/dynamics365/business-central/walkthrough-receiving-and-putting-away-in-basic-warehousing
- https://learn.microsoft.com/dynamics365/business-central/walkthrough-receiving-and-putting-away-in-advanced-warehousing
- https://learn.microsoft.com/dynamics365/business-central/walkthrough-picking-and-shipping-in-basic-warehousing
- https://learn.microsoft.com/dynamics365/business-central/warehouse-how-receive-items
- https://learn.microsoft.com/dynamics365/business-central/warehouse-how-ship-items
- https://learn.microsoft.com/dynamics365/business-central/warehouse-how-to-pick-items-for-warehouse-shipment
- https://learn.microsoft.com/dynamics365/business-central/warehouse-how-to-pick-items-with-inventory-picks
- https://learn.microsoft.com/dynamics365/business-central/warehouse-how-to-put-items-away-with-inventory-put-aways
- https://learn.microsoft.com/dynamics365/business-central/design-details-internal-warehouse-flows
- https://learn.microsoft.com/dynamics365/business-central/warehouse-move-items
- https://learn.microsoft.com/dynamics365/business-central/warehouse-how-to-move-items-ad-hoc-in-basic-warehousing
- https://learn.microsoft.com/dynamics365/business-central/design-details-integration-with-inventory
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.location.location
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.warehouse.ledger.warehouse-entry
