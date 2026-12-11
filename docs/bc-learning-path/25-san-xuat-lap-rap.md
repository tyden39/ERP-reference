# Bài 25: Sản xuất và lắp ráp: BOM, routing, lệnh sản xuất (Plan to produce 70)

[← Lộ trình](README.md) · Trước: [Bài 24](24-hoach-dinh-cung-ung.md) · Tiếp: [Bài 30](30-khoa-so-cuoi-ky.md)

## Mục tiêu

- Sau bài này bạn dựng được dữ liệu sản xuất: **Shop Calendars** (lịch xưởng), **Work Centers** (tổ máy), **Routings** (quy trình công đoạn) và **Production BOMs** (công thức) có trạng thái và version.
- Sau bài này bạn đưa một lệnh sản xuất qua các trạng thái *Firm Planned* → *Released* → *Finished*, ghi tiêu hao và sản lượng bằng **Production Journal**, và hiểu **Flushing Method** quyết định cái gì tự ghi.
- Sau bài này bạn đọc được chênh lệch (variance) giữa giá chuẩn và thực tế sau **Adjust Cost - Item Entries**.
- Sau bài này bạn biết khi nào dùng **Assembly Orders** (lắp ráp) thay cho lệnh sản xuất, và phân biệt *Assemble-to-Order* với *Assemble-to-Stock*.

## Cần biết trước

Học xong [Bài 20](20-gia-von-hang-ton-kho.md) (SP-800 và NLHH-01 dùng **Costing Method** *Standard*; NVL và bao bì dùng *Average* như [Bài 11](11-ton-kho-co-ban.md)), [Bài 23](23-theo-doi-lo-han-dung.md) (SP-800, NLHH-01, NVL chính, vi chất theo dõi lô) và [Bài 24](24-hoach-dinh-cung-ung.md) (đã có hai lệnh *Firm Planned* và đơn mua). NVL phải đã nhận về NM1 qua [Bài 12](12-mua-hang-cong-no-phai-tra.md): SMP tối thiểu 4.020 kg, BEO 2.000, LAC 1.680, năm vi chất của NLHH-01, bao bì 10.000 mỗi loại, THUNG 834. Công ty demo bật trải nghiệm **Premium**. Nếu đang học Bài 24 mà chưa có BOM, chỉ cần làm Bài tập 1 và 2 rồi quay lại Bài 24.

Số chênh lệch 4.080.000 trong bài được tính với giả định giá bình quân của NVL đúng bằng đơn giá đã dùng khi cuộn giá chuẩn (SMP 204.000 đ/kg). Trên máy của bạn, SMP có giá bình quân khác sau các lần nhập ở Bài 12 và Bài 20, nên chênh lệch vật tư sẽ gồm cả phần lệch giá mua. Cách làm và cách đọc không đổi.

## Khái niệm

### Dữ liệu nền của sản xuất

| Đối tượng | Trả lời câu hỏi | Trong ví dụ |
|---|---|---|
| **Production BOM** | Làm 1 đơn vị cần bao nhiêu thành phần | NLHH-01 (cho 1 kg), SP-800 (cho 1 lon) |
| **Routing** | Qua những công đoạn nào, trên tổ máy nào, mất bao lâu | NLHH-01: 10 Trộn premix. SP-800: 10 Trộn, 20 Đóng lon |
| **Work Center** | Nhóm năng lực (người hoặc máy), có lịch, công suất, đơn giá giờ | `MIX-P`, `MIX-1`, `CAN-1` |
| **Machine Center** | Một máy cụ thể thuộc work center, khi cần quản lý chi tiết tới từng máy | Ví dụ không dùng |
| **Shop Calendar** | Ngày giờ làm việc, ca, ngày nghỉ | `NM-2CA`: thứ Hai tới thứ Bảy, 2 ca |

**Trạng thái của Production BOM và Routing**: *New* và *Under Development* cho phép sửa; *Certified* là đang dùng (BOM phải *Certified* mới dùng được cho sản xuất và planning); *Closed* là ngưng dùng. Muốn đổi công thức theo thời gian thì tạo **Version** với **Version Code** và **Starting Date**: version có hiệu lực từ ngày bắt đầu tới ngày bắt đầu của version sau. Routing cũng có version theo cách tương tự.

**Công suất của work center**: trường **Capacity** là số máy hoặc người làm song song, **Efficiency** là hiệu suất thực so với chuẩn. Thời gian một công đoạn = **Run Time** / Efficiency / Capacity, cộng **Setup Time** (tính một lần mỗi lệnh), **Wait Time** và **Move Time**. Lịch thật của work center sinh ra khi chạy **Calculate Work Center Calendar** dựa trên Shop Calendar.

### Trạng thái lệnh sản xuất

| Trạng thái | Dùng để | Ghi chú |
|---|---|---|
| *Simulated* | Thử giá thành, báo giá | MPS/MRP bỏ qua, mất khi đổi trạng thái |
| *Planned* | Do planning sinh, thể hiện tải tương lai | Bị xóa ở lần chạy planning sau |
| *Firm Planned* | Đã chốt, planning không xóa | Tạo tay, từ planning hoặc từ đơn bán |
| *Released* | Giao xuống xưởng, ghi tiêu hao và sản lượng thật | Chỉ lệnh *Released* mới tự flush |
| *Finished* | Xong, dùng cho giá thành, báo cáo, truy xuất | Không sửa được. **Reopen** chỉ dùng được một lần |

Không sửa trực tiếp trường trạng thái. Dùng nút **Change Status** trên lệnh, hoặc trang **Change Production Order Status** để đổi nhiều lệnh. Mỗi trạng thái có trang riêng: **Firm Planned Prod. Orders**, **Released Prod. Orders**, **Finished Production Orders**.

**Refresh Production Order** tính lại lệnh từ dữ liệu nền: **Scheduling Direction** (*Forward* hoặc *Backward*), nhóm **Calculate** gồm **Lines**, **Routings**, **Component Need**, và **Create Inbound Request** cho kho. Tính lại component sẽ xóa mọi chỉnh sửa tay trên dòng thành phần.

### Flushing Method: ghi tiêu hao thế nào

| Giá trị | Ghi tiêu hao khi nào | Hợp với |
|---|---|---|
| *Manual* | Người dùng tự ghi bằng journal | Hàng cần cân thật: vi chất, SMP, BEO, LAC, NLHH-01 |
| *Forward* | Khi lệnh chuyển *Released* (hoặc khi bắt đầu công đoạn có cùng **Routing Link Code**) | Hàng rẻ, định mức chính xác |
| *Backward* | Khi lệnh chuyển *Finished* (hoặc khi công đoạn có cùng Routing Link Code báo xong), theo sản lượng thực | Bao bì: LON, NAP, MUONG, NHAN, THUNG |
| *Pick + Forward*, *Pick + Backward* | Như Forward/Backward nhưng ghi từ bin **To-Production Bin Code** sau khi soạn hàng | Location có bin bắt buộc hoặc kho nâng cao |
| *Pick + Manual* | Bắt buộc soạn hàng trước khi ghi tay | Location có xử lý kho |

Flushing Method đặt trên **Item Card** (FastTab Replenishment) hoặc SKU cho thành phần. Trên work center, Flushing Method quyết định sản lượng và thời gian máy tự ghi hay ghi tay. Khi refresh lệnh, dòng thành phần lấy giá trị từ mặt hàng.

### Journal sản xuất

| Journal | Ghi gì | Sinh entry |
|---|---|---|
| **Production Journal** (mở từ dòng lệnh *Released*) | Tiêu hao, sản lượng, phế phẩm, thời gian của một lệnh | Item Ledger Entry âm (tiêu hao), dương (sản lượng), Capacity Ledger Entry (thời gian) |
| **Consumption Journals** | Tiêu hao cho nhiều lệnh; **Calc. Consumption** tính theo sản lượng thực hoặc dự kiến | Item Ledger Entry, Value Entry |
| **Output Journals** | Sản lượng, thời gian cho nhiều lệnh; **Explode Routing** tạo một dòng mỗi công đoạn | Capacity Ledger Entry; công đoạn cuối mới làm tăng tồn |

### Giá thành và chênh lệch với giá chuẩn

Khi tiêu hao, giá trị NVL đi vào **WIP Account** (sản phẩm dở dang). Khi báo sản lượng, thành phẩm nhập kho theo giá chuẩn và WIP được giảm tương ứng. Hai số này hiếm khi bằng nhau. Phần chênh chỉ được tính khi lệnh đã *Finished* và chạy **Adjust Cost - Item Entries**. Business Central tách chênh lệch thành loại vật tư, năng lực (capacity), gia công ngoài (subcontracted), chi phí chung năng lực và chi phí chung sản xuất, mỗi loại vào một tài khoản trên **Inventory Posting Setup**: **Material Variance Account**, **Capacity Variance Account**, **Subcontracted Variance Account**, **Cap. Overhead Variance Account**, **Mfg. Overhead Variance Account**.

### Gia công ngoài (giới thiệu)

Có thể gắn một work center với một NCC (subcontractor) rồi dùng work center đó trong routing. Sản lượng của công đoạn gia công ngoài được ghi qua đơn mua chứ không qua Output Journal. Ứng dụng Subcontracting (extension do Microsoft phát hành, cài từ **Extension Management**) bổ sung subcontracting worksheet, đơn mua gia công tạo thẳng từ routing của lệnh *Released*, cách cấp thành phần cho NCC.

### Lắp ráp hay sản xuất

| | Assembly BOM, **Assembly Orders** | Production BOM, lệnh sản xuất |
|---|---|---|
| Quy trình | Một bước, ít hoặc không dùng nguồn lực | Nhiều công đoạn, cần routing, work center |
| Nguồn lực | Resource đơn giản hoặc không có | Work center, machine center |
| Gắn với đơn bán | Sửa được theo yêu cầu khách ngay trên đơn bán | Liên kết được nhưng không tùy biến trực tiếp |
| Ví dụ | Hộp quà Tết `COMBO-TET` = 2 lon SP-800 + 1 túi quà `TUIQUA` | SP-800 trộn và đóng lon |

**Assembly Policy** trên Item Card: *Assemble-to-Stock* (lắp sẵn để kho, bán như hàng thường) hoặc *Assemble-to-Order* (lắp cho từng đơn bán, liên kết một đối một; trường **Qty. to Assemble to Order** trên dòng đơn bán). Mặt hàng lắp ráp có **Replenishment System** = *Assembly*.

```mermaid
sequenceDiagram
  participant KH as Kế hoạch
  participant SX as Xưởng
  participant KT as Kế toán giá thành
  KH->>KH: 13/11 Lệnh NLHH-01: Firm Planned > Released
  SX->>SX: Production Journal: tiêu hao 5 vi chất, sản lượng 320 kg lô NLHH-261113-01
  KH->>KH: Change Status > Finished
  KH->>KH: 16/11 Lệnh SP-800: Firm Planned > Released
  SX->>SX: Production Journal: NLHH-01 320, SMP 4.020, BEO, LAC; sản lượng 10.000 lon lô 261117A
  KH->>KH: 17/11 Change Status > Finished (bao bì tự trừ theo Backward)
  KT->>KT: Adjust Cost - Item Entries: chênh lệch vật tư 4.080.000
```

## Thực hành trên Business Central

### Bài tập 1: lịch xưởng và work center

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo ca | Tìm (Alt+Q) "Work Shifts" | Code `1` Ca 1, `2` Ca 2 | |
| 2 | Tạo lịch xưởng | Tìm "Shop Calendars" > **Working Days** | Code `NM-2CA`. Thứ Hai tới thứ Bảy: 06:00–14:00 ca 1, 14:00–22:00 ca 2 (**Work Shift Code**) | Chủ nhật không khai báo nên công suất bằng 0 |
| 3 | Ngày nghỉ | Shop Calendars > **Holidays** | Thêm ngày nghỉ của bạn | |
| 4 | Tạo work center | Tìm "Work Centers" > **New** | `MIX-P` Máy trộn premix, `MIX-1` Máy trộn chính, `CAN-1` Dây chuyền đóng lon. **Unit of Measure Code** = phút (mã tùy bản); **Capacity** 1; **Efficiency** 100; **Shop Calendar Code** `NM-2CA`; **Direct Unit Cost** 0; **Flushing Method** *Manual* | Ví dụ chỉ tính giá NVL nên đơn giá máy để 0 |
| 5 | Tính lịch | Mỗi work center > **Calculate Work Center Calendar**, tháng 11–12/2026 | | Có công suất theo ca, xem được tải ở bài sau |

### Bài tập 2: BOM, routing, gắn vào mặt hàng

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Routing NLHH-01 | Tìm "Routings" > **New** | No. `R-NLHH`; **Type** *Serial*; **Status** *Under Development*. Dòng: **Operation No.** 10, Type *Work Center*, No. `MIX-P`, **Setup Time** 30, **Run Time** 0,5 (phút mỗi kg) | Đặt **Status** *Certified* |
| 2 | Routing SP-800 | Routings | `R-SP800`: 10 `MIX-1` setup 60, run 0,02; 20 `CAN-1` setup 30, run 0,1 (phút mỗi lon) | *Certified* |
| 3 | BOM NLHH-01 cho 1 kg | Tìm "Production BOMs" > **New** | No. `B-NLHH`, đơn vị KG. Dòng Type *Item*: VIT-D3 0,005; VIT-MIX 0,095; KHOANG 0,4; DHA 0,1; MALTO 0,4 (**Quantity per**) | **Status** *Certified* |
| 4 | BOM SP-800 cho 1 lon | Production BOMs | `B-SP800`, đơn vị LON. SMP 0,4; BEO 0,2; LAC 0,168; NLHH-01 0,032; LON, NAP, MUONG, NHAN mỗi loại 1; THUNG 0,0834 | *Certified* |
| 5 | Gắn vào mặt hàng | Items > NLHH-01 và SP-800, FastTab Replenishment | **Production BOM No.** và **Routing No.** tương ứng | |
| 6 | Flushing của thành phần | Items > từng NVL | Bao bì 5 mã: **Flushing Method** *Backward*. Vi chất, SMP, BEO, LAC, NLHH-01: *Manual* | |
| 7 | Tính giá chuẩn từ dưới lên | Items > SP-800 > **Production** > **Calc. Production Std. Cost** > **All Levels** | | NLHH-01 ≈ 562.500 đ/kg, SP-800 ≈ 180.000 đ/lon (khớp Bài 20 nếu giá bình quân NVL chưa đổi). Nếu kết quả lệch vì giá bình quân đã đổi, đưa giá chuẩn về 180.000 và 562.500 bằng **Standard Cost Worksheet** như Bài 20 để các bài sau dùng chung số |
| 8 | Thử version | Production BOMs > B-SP800 > **Versions** > **New** | **Version Code** `V2`, **Starting Date** 01/01/2027, đổi NHAN sang nhãn mới (nếu có mã). Để *Under Development* | Lệnh tháng 11 vẫn dùng bản gốc. **Production BOM Version Comparison** so sánh các version |

### Bài tập 3: lệnh NLHH-01 320 kg

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Mở lệnh từ Bài 24 | Tìm "Firm Planned Prod. Orders" > lệnh NLHH-01 | Nếu tạo tay: **Source Type** *Item*, **Source No.** NLHH-01, **Quantity** 320, **Due Date** 13/11/2026, location NM1 | |
| 2 | Tính lại dòng | **Refresh** | **Scheduling Direction** *Backward*; bật **Lines**, **Routings**, **Component Need** | 5 dòng thành phần, 1 dòng routing trên MIX-P |
| 3 | Giao xuống xưởng | **Change Status** > *Released* | Ngày ghi sổ 13/11/2026 | Lệnh chuyển sang trang **Released Prod. Orders** (số lệnh mới lấy theo number series của trạng thái Released, kiểm trên máy) |
| 4 | Ghi tiêu hao và sản lượng | Lệnh > FastTab Lines > **Line** > **Production Journal** | **Posting Date** 13/11; tiêu hao 1,6 / 30,4 / 128 / 32 / 128 kg, chọn lô NCC ở **Item Tracking Lines**; dòng output **Output Quantity** 320, lô `NLHH-261113-01`, tick **Finished** | **Preview Posting** rồi **Post** |
| 5 | Kết thúc lệnh | Released Prod. Orders > **Change Status** > *Finished* | Ngày 13/11 | Lệnh sang **Finished Production Orders** |

### Bài tập 4: lệnh SP-800 10.000 lon

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Release | Firm Planned Prod. Orders > lệnh SP-800 > **Change Status** > *Released* | 16/11/2026 | Thành phần *Forward* (nếu có) bị trừ ngay lúc này. Ví dụ không có |
| 2 | Ghi tiêu hao NVL ghi tay | **Production Journal** | NLHH-01 320 kg lô `NLHH-261113-01`; **SMP 4.020 kg** (thực tế hao 20 kg so với định mức 4.000); BEO 2.000; LAC 1.680, kèm lô | Bao bì *Backward* không cần nhập. Dùng **Flushing Method Filter** để thấy cả dòng tự ghi |
| 3 | Ghi sản lượng | Cùng journal, dòng output công đoạn 20 | **Output Quantity** 10.000, lô `261117A`, **Finished** tick cho cả hai công đoạn | Chỉ dòng output cuối làm tăng tồn SP-800 |
| 4 | Kết thúc | **Change Status** > *Finished*, ngày 17/11 | Hộp thoại có các trường ngày ghi sổ và cập nhật giá đơn vị (tên chính xác *chưa kiểm trên Learn*) | Bao bì tự trừ: LON, NAP, MUONG, NHAN 10.000; THUNG 834 |
| 5 | Tính giá thực tế | Tìm "Adjust Cost - Item Entries", lọc SP-800 | | Chênh lệch vật tư 20 kg × 204.000 = **4.080.000** |
| 6 | Đưa giá trị vào sổ cái | Tìm "Post Inventory Cost to G/L" (bỏ qua nếu bật **Automatic Cost Posting** trên Inventory Setup) | **Posting Method** theo nhóm, bật **Post** | G/L Entry cho WIP, tồn kho, chênh lệch |

### Bài tập 5: lắp ráp hộp quà theo đơn

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo mặt hàng mới | Items > **New** | `TUIQUA` túi quà (mua, ĐVT CAI); `COMBO-TET` hộp quà, **Replenishment System** *Assembly*, **Assembly Policy** *Assemble-to-Order* | |
| 2 | Khai báo assembly BOM | Items > COMBO-TET > **Assembly** > **Assembly BOM** | SP-800 2 LON, TUIQUA 1 CAI | **Calc. Standard Cost** > *All Levels* ra 360.000 + giá túi |
| 3 | Bán theo đơn | Đơn bán NPP-HCM 200 hộp COMBO-TET | Dòng đơn tự có **Qty. to Assemble to Order** = 200 và một assembly order liên kết | |
| 4 | So sánh lắp sẵn | Tìm "Assembly Orders" > **New** | **Item No.** COMBO-TET (đổi tạm sang *Assemble-to-Stock*), **Quantity** 50, **Quantity to Assemble** 50 | Thiếu hàng thì trang **Assembly Availability** mở ra, dòng có **Avail. Warning** = *Yes* và không post được |
| 5 | Post | **Post** | | Tồn COMBO-TET tăng, SP-800 và TUIQUA giảm |
| 6 | Dọn dẹp | Xóa đơn bán thử, hoặc **Undo Assembly Posting** nếu đã post | | Không ảnh hưởng số dư bài 30 |

## Bút toán và sổ phụ

Tài khoản theo vai trò lấy từ **Inventory Posting Setup** và **General Posting Setup**. Đơn vị: đồng.

| Sự kiện | Nợ | Có | Số tiền | Entry sinh ra |
|---|---|---|---:|---|
| Tiêu hao lệnh NLHH-01 | WIP Account ~ 154 | Inventory Account của vi chất ~ 152 | 180.000.000 | Item Ledger Entry (Consumption), Value Entry |
| Sản lượng NLHH-01 320 kg | Inventory Account NLHH-01 ~ 152/154 | WIP Account | 180.000.000 | Item Ledger Entry (Output), Capacity Ledger Entry |
| Tiêu hao lệnh SP-800 (NLHH 180tr, SMP 820,08tr, BEO 420tr, LAC 84tr, bao bì 300tr) | WIP Account | Inventory Account | 1.804.080.000 | Item Ledger Entry, Value Entry |
| Sản lượng SP-800 10.000 lon theo giá chuẩn | Inventory Account thành phẩm ~ 155 | WIP Account | 1.800.000.000 | Item Ledger Entry (Output) |
| Chênh lệch sau Finished và Adjust Cost (kết quả ròng) | **Material Variance Account** ~ 632 hoặc TK chênh lệch | WIP Account | 4.080.000 | Value Entry loại variance trên entry output |

Nếu work center có **Direct Unit Cost** khác 0, thời gian máy sinh thêm cặp WIP Account / **Direct Cost Applied** (từ General Posting Setup), và chi phí chung sinh WIP Account / **Overhead Applied**. Trong CRONUS, số tài khoản cụ thể khác Thông tư 200: kiểm tra trên công ty demo của bạn.

## Kiểm tra

- **Finished Production Orders**: hai lệnh, trạng thái *Finished*.
- Tìm "Item Ledger Entries", lọc **Document No.** = số lệnh SP-800: SMP −4.020, bao bì −10.000 mỗi loại, THUNG −834, SP-800 +10.000 lô 261117A.
- Tìm "Value Entries" của entry output SP-800: có dòng chênh lệch 4.080.000 sau khi chạy Adjust Cost.
- Tìm "Inventory - G/L Reconciliation" > **Show Matrix**: cột **WIP Inventory** về 0; tồn SMP giảm đúng 4.020 kg so với trước lệnh.
- **Item Tracing** (Bài 23): lô 261117A truy ngược ra NLHH-261113-01 và lô vi chất.

## Điểm dễ sai

- **Sửa BOM đang *Certified*.** Phải chuyển về *Under Development* mới sửa được, và lệnh đã refresh không tự cập nhật. Đổi công thức theo thời gian thì dùng version với Starting Date, đừng sửa đè bản gốc.
- **Post Production Journal với sản lượng điền sẵn khi chưa làm xong.** Journal có thể điền trước Output Quantity theo **Preset Output Quantity**. Post sớm là nhập kho thành phẩm chưa có thật.
- **Đặt *Forward* cho hàng có hao hụt thật.** Hệ thống trừ đúng định mức lúc Release, hao hụt thực tế không bao giờ hiện ra, chênh lệch vật tư luôn bằng 0 và giá thành đẹp giả.
- **Quên Change Status sang *Finished*.** WIP treo mãi, Adjust Cost không tính chênh lệch cho lệnh đó, bao bì *Backward* cũng chưa bị trừ.
- **Dùng lệnh sản xuất cho việc đóng hộp quà.** Phải dựng routing, work center cho một thao tác một bước. Assembly gọn hơn và tùy biến được theo đơn.

## Liên hệ khi tự xây ERP

- Trạng thái lệnh là một máy trạng thái một chiều, mỗi bước chuyển là một nghiệp vụ có kiểm tra (Release thì flush forward, Finish thì flush backward và khóa lệnh). Đừng cho sửa cột status trực tiếp.
- BOM cần version theo ngày hiệu lực. Lệnh sản xuất nên **chụp lại** thành phần và công đoạn lúc refresh, để sửa BOM sau đó không làm đổi lệnh đang chạy.
- Tách sổ năng lực (capacity ledger: thời gian máy, người) khỏi sổ kho (item ledger). MES của bạn báo thời gian và sản lượng; ERP chỉ cần nhận hai luồng này.
- Chênh lệch giá thành chỉ đúng khi lệnh đã đóng. Thiết kế một bước "đóng lệnh" rõ ràng, sau đó mới chạy tính giá.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `70.20.020.501` | Create production order manually in Dynamics 365 Business Central ([70-20](../d365-bpc/70-plan-to-produce/70-20-plan-production-operations.md)) |
| `70.20.020.601` | Firming planned orders in Dynamics 365 Business Central ([70-20](../d365-bpc/70-plan-to-produce/70-20-plan-production-operations.md)) |
| `70.20.030.201` | Schedule production in Dynamics 365 Business Central ([70-20](../d365-bpc/70-plan-to-produce/70-20-plan-production-operations.md)) |
| `70.20.040.201` | Release a production or batch order manually in Dynamics 365 Business Central ([70-20](../d365-bpc/70-plan-to-produce/70-20-plan-production-operations.md)) |
| `70.30.020.201` | Modify the BOM/Formula in Dynamics 365 Business Central ([70-30](../d365-bpc/70-plan-to-produce/70-30-run-production-operations.md)) |
| `70.30.030.101` | Automatically based on flushing principle in Dynamics 365 Business Central ([70-30](../d365-bpc/70-plan-to-produce/70-30-run-production-operations.md)) |
| `70.30.030.801` | Report scrap materials in Dynamics 365 Business Central ([70-30](../d365-bpc/70-plan-to-produce/70-30-run-production-operations.md)) |
| `70.30.040.601` | Record production resource consumption in Dynamics 365 Business Central ([70-30](../d365-bpc/70-plan-to-produce/70-30-run-production-operations.md)) |
| `70.30.050.801` | Report production output in Dynamics 365 Business Central ([70-30](../d365-bpc/70-plan-to-produce/70-30-run-production-operations.md)) |
| `90.60.020.101` | Finalize and end production in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |
| `90.60.040.401` | Reconcile the production subledger to the ledger in Dynamics 365 Business Central ([90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md)) |

Catalog chưa có scenario Business Central riêng cho lắp ráp (assembly).

## Câu hỏi tự kiểm tra

1. Vì sao bao bì đặt *Backward* còn SMP đặt *Manual*?
<details><summary>Đáp án</summary>Bao bì dùng đúng 1 cái mỗi lon, trừ theo sản lượng thực lúc kết thúc là đủ và đỡ nhập liệu. SMP có hao hụt thật, phải cân và ghi tay để chênh lệch vật tư hiện ra.</details>

2. Lệnh *Planned* và *Firm Planned* khác nhau điểm nào quan trọng nhất?
<details><summary>Đáp án</summary>Lệnh *Planned* bị xóa và tạo lại ở lần chạy planning sau. *Firm Planned* được planning giữ nguyên, chỉ đề xuất action message.</details>

3. Chênh lệch 4.080.000 sinh ra lúc nào và vì sao không phải lúc post Production Journal?
<details><summary>Đáp án</summary>Khi lệnh đã *Finished* và chạy Adjust Cost - Item Entries. Trước đó lệnh còn có thể tiêu hao thêm, nên hệ thống chưa chốt giá thực tế.</details>

4. Refresh lệnh sau khi đã sửa tay một dòng thành phần thì sao?
<details><summary>Đáp án</summary>Tính lại **Component Need** xóa mọi chỉnh sửa tay trên dòng thành phần. Muốn giữ thì tắt Component Need khi refresh.</details>

5. Khi nào chọn *Assemble-to-Order* thay vì *Assemble-to-Stock*?
<details><summary>Đáp án</summary>Khi hàng tùy biến theo khách hoặc muốn giảm vốn nằm ở tồn kho. Hàng chuẩn, bán đều thì lắp sẵn để kho.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/production-configure-production-processes
- https://learn.microsoft.com/dynamics365/business-central/production-manage-manufacturing
- https://learn.microsoft.com/dynamics365/business-central/production-about-production-orders
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-create-production-orders
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-replan-refresh-production-orders
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-create-production-boms
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-create-routings
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-set-up-work-and-machine-centers
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-create-work-center-calendars
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-flush-components-according-to-operation-output
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-register-consumption-and-output
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-post-consumption
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-post-output-quantity
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-subcontract-manufacturing
- https://learn.microsoft.com/dynamics365/business-central/finance-about-finished-production-order-costs
- https://learn.microsoft.com/dynamics365/business-central/design-details-accounts-in-the-general-ledger
- https://learn.microsoft.com/dynamics365/business-central/finance-how-to-post-inventory-costs-to-the-general-ledger
- https://learn.microsoft.com/dynamics365/business-central/assembly-assemble-items
- https://learn.microsoft.com/dynamics365/business-central/assembly-assemble-to-order-or-assemble-to-stock
- https://learn.microsoft.com/dynamics365/business-central/assembly-how-to-assemble-items
- https://learn.microsoft.com/dynamics365/business-central/assembly-how-work-assembly-boms
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-work-BOMs
- https://learn.microsoft.com/dynamics365/business-central/walkthrough-selling-assembling-and-shipping-kits
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/enum/microsoft.manufacturing.productionbom.bom-status
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-to-trace-item-tracked-items
