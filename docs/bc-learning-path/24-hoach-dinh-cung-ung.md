# Bài 24: Hoạch định cung ứng: chính sách đặt hàng, planning worksheet, dự báo (Forecast to plan 50 / Plan to produce 70)

[← Lộ trình](README.md) · Trước: [Bài 23](23-theo-doi-lo-han-dung.md) · Tiếp: [Bài 25](25-san-xuat-lap-rap.md)

## Mục tiêu

- Sau bài này bạn chọn được **Replenishment System** (cách bổ sung hàng) và **Reordering Policy** (chính sách đặt hàng) phù hợp cho thành phẩm, bán thành phẩm, nguyên liệu và hàng phân phối.
- Sau bài này bạn hiểu các tham số hoạch định như **Reorder Point**, **Safety Stock Quantity**, **Lot Accumulation Period**, **Rescheduling Period**, **Time Bucket** và biết chúng nằm trên **Item Card** hay **Stockkeeping Unit Card**.
- Sau bài này bạn chạy được **Calculate Regenerative Plan** trên trang **Planning Worksheets**, đọc **Action Message** và dùng **Carry Out Action Message** để bung đơn 10.000 lon SP-800 thành lệnh sản xuất và đơn mua.
- Sau bài này bạn phân biệt được Planning Worksheet, **Requisition Worksheets** và **Order Planning**, và biết dùng **Demand Forecast**, **Item Availability by Event/Periods**, **Order Promising**.

## Cần biết trước

Học xong [Bài 11](11-ton-kho-co-ban.md) (mặt hàng, location), [Bài 20](20-gia-von-hang-ton-kho.md) (giá chuẩn) và [Bài 23](23-theo-doi-lo-han-dung.md) (lô). Công ty demo phải bật trải nghiệm **Premium**, vì tính năng sản xuất chỉ có ở Premium. Planning cần **Production BOM** ở trạng thái *Certified* cho SP-800 và NLHH-01. Nếu chưa có, làm trước Bài tập 1 và 2 của [Bài 25](25-san-xuat-lap-rap.md) (khoảng 15 phút) rồi quay lại. Dữ liệu cần có: mã hàng SP-800, NLHH-01, SMP, BEO, LAC, năm vi chất của NLHH-01 (`VIT-D3`, `VIT-MIX`, `KHOANG`, `DHA`, `MALTO`), bao bì LON, NAP, MUONG, NHAN, THUNG; NCC V-NLC, V-VICHAT, V-BAOBI; location NM1; một đơn bán **mới** của NPP-HCM 10.000 lon SP-800, ngày giao 25/11/2026, để ở trạng thái chưa giao. Đơn ở [Bài 13](13-ban-hang-cong-no-phai-thu.md) đã giao bằng tồn đầu kỳ nên không còn là nhu cầu; hãy tạo đơn mới theo cách của Bài 13 (chỉ nhập đơn, không post) để có nhu cầu cho planning. Đặt **Work Date** là 02/11/2026.

## Khái niệm

### Hoạch định trả lời câu hỏi gì

Bộ phận kế hoạch cần biết: *mua gì, sản xuất gì, bao nhiêu, khi nào*. Hệ thống hoạch định của Business Central gom mọi **nhu cầu** (đơn bán, thành phần của lệnh sản xuất và lệnh lắp ráp, chuyển kho đi, dự báo, blanket order) và mọi **nguồn cung** (tồn kho, đơn mua, lệnh sản xuất, lệnh lắp ráp, chuyển kho đến), tính ròng (gross-to-net), rồi đề xuất cân bằng bằng **Action Message**. Nhu cầu giảm thì hệ thống đề xuất lùi, giảm hoặc hủy đơn cung đã có.

Hai cách gọi quen thuộc:

- **MPS** (master production schedule, lịch sản xuất chính) tính cho mặt hàng cuối có đơn bán hoặc dự báo.
- **MRP** (material requirements planning, hoạch định nhu cầu vật tư) tính cho cấp thành phần, tức nhu cầu phụ thuộc bung ra từ BOM.

Tất cả đều tính với **công suất vô hạn**: planning không xét tải của work center. Cân tải là việc của [Bài 25](25-san-xuat-lap-rap.md).

### Replenishment System: hàng đến từ đâu

| Giá trị | Nghĩa | Ví dụ trong bài |
|---|---|---|
| *Purchase* | Mua từ NCC, planning đề xuất đơn mua | SMP, BEO, LAC, vi chất, bao bì |
| *Prod. Order* | Tự sản xuất theo production BOM và routing | SP-800, NLHH-01 |
| *Assembly* | Lắp ráp đơn giản theo assembly BOM | Hộp quà ở [Bài 25](25-san-xuat-lap-rap.md) |
| *Transfer* | Chuyển từ location khác, đặt trên **Stockkeeping Unit** | SP-800 tại kho thành phẩm KTP lấy từ NM1 |

Với lệnh sản xuất nhiều cấp, mỗi cấp BOM có Replenishment System là *Prod. Order* sẽ có lệnh dự kiến riêng, nối với lệnh cha. Trên Planning Worksheet, các trường **Ref. Order No.**, **Planning Level** và **MPS Order** giúp bạn lần theo cây này.

### Reordering Policy: đặt bao nhiêu

| Chính sách | Cách tính lượng đặt | Hợp với |
|---|---|---|
| *Fixed Reorder Qty.* | Khi tồn dự kiến chạm hoặc xuống dưới **Reorder Point**, đề xuất ít nhất **Reorder Quantity** | Hàng rẻ, ít rủi ro lỗi thời, nhu cầu đều |
| *Maximum Qty.* | Cùng điểm kích hoạt, nhưng lượng đặt = **Maximum Inventory** trừ tồn dự kiến | Giữ kho tới một mức trần, ví dụ NUOC-500 ở kho phân phối |
| *Order* | Mỗi nhu cầu một đơn cung, giữ liên kết đơn đối đơn (order-to-order) tới khi thực hiện, không xét tham số | Làm theo đơn (make-to-order), thuộc tính đơn hay thay đổi |
| *Lot-for-Lot* | Bằng tổng nhu cầu trong kỳ gom (time bucket), chỉ phản ứng với nhu cầu thật và dự báo | Linh hoạt nhất, khi chấp nhận có tồn nhưng muốn tránh |

Learn khuyên không dùng dự báo với *Fixed Reorder Qty.*, vì nhu cầu dự kiến đã nằm trong điểm đặt hàng. Nếu dự báo quan trọng, dùng *Lot-for-Lot*.

### Tham số trên Item Card hoặc SKU

| Trường | Ý nghĩa | Dùng với |
|---|---|---|
| **Reorder Point** | Mức tồn mà tại đó (hoặc thấp hơn) đề xuất đặt hàng | *Fixed Reorder Qty.*, *Maximum Qty.* |
| **Reorder Quantity** | Lượng đặt tối thiểu theo chính sách | *Fixed Reorder Qty.* |
| **Maximum Inventory** | Mức tồn cần đạt khi đặt | *Maximum Qty.* |
| **Overflow Level** | Ngưỡng tồn dự kiến vượt thì cảnh báo và đề xuất giảm hoặc hủy | *Fixed Reorder Qty.*, *Maximum Qty.* |
| **Time Bucket** | Chu kỳ kiểm tồn, gom nhu cầu trong kỳ thành một đơn | Hai chính sách theo điểm đặt hàng |
| **Safety Stock Quantity** | Tồn tối thiểu, xuống dưới thì bổ sung | Mọi chính sách |
| **Safety Lead Time** | Cho hàng về sớm hơn ngày cần | Mọi chính sách |
| **Lot Accumulation Period** | Gom mọi nhu cầu trong khoảng này vào một đơn, đặt ngày của nhu cầu đầu tiên | *Lot-for-Lot* |
| **Rescheduling Period** | Quyết định dời đơn cũ hay hủy đơn cũ và tạo đơn mới | *Lot-for-Lot* |
| **Dampener Period**, **Dampener Quantity** | Lọc bớt Action Message cho thay đổi nhỏ | Mọi chính sách |
| **Minimum Order Quantity**, **Maximum Order Quantity**, **Order Multiple** | Bộ điều chỉnh lượng đặt (order modifiers) | Mọi chính sách |
| **Manufacturing Policy** | *Make-to-Stock* hoặc *Make-to-Order* (bung lệnh con liên kết cho thành phần make-to-order) | Hàng sản xuất |

Một **Stockkeeping Unit** (SKU, đơn vị lưu kho) là bản sao tham số của một mặt hàng cho một location, một variant hoặc cả hai. Giá trị khác trống trên SKU ghi đè giá trị trên Item Card. SKU còn có thể mang **Production BOM No.**, **Routing No.** riêng theo location.

### Thiết lập chung

| Trang | Trường | Ghi chú |
|---|---|---|
| **Inventory Setup** | **Current Demand Forecast**, **Use Forecast on Locations**, **Default Safety Lead Time**, **Blank Overflow Level**, **Combined MPS/MRP Calculation**, **Default Dampener Period**, **Default Dampener Quantity** | Learn hiện ghi các trường này trên Inventory Setup. Một số trang Learn cũ và bản cũ để ở **Manufacturing Setup** (FastTab Planning). Trên công ty của bạn, tìm ở cả hai |
| **Manufacturing Setup** | **Dynamic Low-Level Code**, **Components at Location** | Tắt Dynamic Low-Level Code thì phải chạy **Calculate Low-Level Code** trước khi chạy planning |
| **Location Card** | **Missing SKU Planning Policy**, **SKU Creation Policy** | Quyết định planning làm gì khi có nhu cầu tại location chưa có SKU |

### Ba công cụ hoạch định

| Công cụ | Trang | Đầu ra | Khi dùng |
|---|---|---|---|
| Regenerative / Net Change Plan | **Planning Worksheets** | Lệnh sản xuất, lắp ráp, chuyển kho, đơn mua | Nhà máy, BOM nhiều cấp, chạy định kỳ |
| Calculate Plan cho hàng mua và chuyển kho | **Requisition Worksheets** | Chỉ đơn mua và chuyển kho | Công ty thương mại, nhánh phân phối đồ uống |
| Lập kế hoạch từng đơn | **Order Planning** | Đơn cung cho từng nhu cầu, từng cấp BOM | Làm theo đơn, nhu cầu lẻ, quyết định từng mặt hàng. Không xét nhu cầu chuyển kho |

**Calculate Regenerative Plan** xóa mọi đề xuất đang có rồi tính lại toàn bộ. **Calculate Net Change Plan** chỉ tính lại mặt hàng có thay đổi cung, cầu hoặc tham số, và cần một lần tính đầy đủ trước đó làm nền. **Get Action Messages** chỉ báo nhanh thay đổi từ lần chạy trước.

### Action Message

| Thông điệp | Khi nào |
|---|---|
| *New* | Không thể đáp ứng bằng cách sửa đơn cũ, cần đơn mới |
| *Change Qty.* | Lượng nhu cầu gắn với một đơn cung thay đổi |
| *Reschedule* | Ngày nhu cầu hoặc ngày cung thay đổi |
| *Resched. & Chg. Qty.* | Đổi cả ngày lẫn lượng |
| *Cancel* | Nhu cầu không còn, đơn cung thừa |

Dòng đề xuất có cột **Warning**: *Emergency* (tồn âm ngay ngày bắt đầu hoặc nhu cầu đã quá hạn), *Exception* (tồn dự kiến xuống dưới tồn an toàn), *Attention* (ngày bắt đầu sớm hơn work date, hoặc đề xuất sửa lệnh đã *Released*). Dòng có cảnh báo không được tick sẵn **Accept Action Message**, bạn phải xem rồi tự tick.

### Luồng của bài

```mermaid
flowchart LR
  SO[Đơn bán NPP-HCM<br/>10.000 lon SP-800] --> PW[Planning Worksheets<br/>Calculate Regenerative Plan]
  FC[Demand Forecast<br/>tháng 12] -.-> PW
  PW -->|MPS| L0[SP-800 10.000 lon<br/>Prod. Order]
  PW -->|MRP| L1[NLHH-01 320 kg<br/>Prod. Order]
  PW -->|MRP| L2[SMP, BEO, LAC<br/>bao bì: Purchase]
  L1 -->|MRP| L3[5 vi chất: Purchase]
  L0 & L1 & L2 & L3 --> CA[Carry Out Action Message]
  CA --> FP[Firm Planned Prod. Orders<br/>sang Bài 25]
  CA --> PO[Purchase Orders<br/>V-NLC, V-VICHAT, V-BAOBI]
```

## Thực hành trên Business Central

### Bài tập 1: thiết lập tham số hoạch định

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Kiểm tra thiết lập chung | Tìm (Alt+Q) "Inventory Setup" | **Combined MPS/MRP Calculation** = bật; **Default Safety Lead Time** = `1D`. Không thấy thì mở "Manufacturing Setup" | MPS và MRP chạy cùng lúc |
| 2 | Bật tính low-level code tự động | Tìm "Manufacturing Setup" | **Dynamic Low-Level Code** = bật | Không cần chạy Calculate Low-Level Code riêng |
| 3 | Thành phẩm làm theo đơn | Tìm "Items" > mở SP-800 | FastTab Replenishment: **Replenishment System** = *Prod. Order*. FastTab Planning: **Reordering Policy** = *Order*; **Manufacturing Policy** = *Make-to-Order* | Mỗi đơn bán SP-800 sinh một lệnh riêng, liên kết với đơn |
| 4 | Bán thành phẩm | Items > NLHH-01 | *Prod. Order*; **Reordering Policy** = *Lot-for-Lot* | NLHH-01 gom theo nhu cầu |
| 5 | Nguyên liệu chính có tồn an toàn | Items > SMP | *Purchase*; *Lot-for-Lot*; **Safety Stock Quantity** = 500; **Order Multiple** = 25 (bao 25 kg); NCC mặc định V-NLC ở trường **Vendor No.**, thời gian giao 7 ngày ở trường **Lead Time Calculation** (`7D`) | SMP luôn giữ ít nhất 500 kg |
| 6 | Các nguyên liệu còn lại | Items > BEO, LAC, 5 vi chất | *Purchase*; *Lot-for-Lot*. BEO, LAC: V-NLC, 7 ngày. Vi chất: V-VICHAT, 7 ngày | |
| 7 | Bao bì gom theo tuần | Items > LON, NAP, MUONG, NHAN, THUNG | *Purchase*; *Lot-for-Lot*; **Lot Accumulation Period** = `1W`; V-BAOBI, 9 ngày | Nhu cầu bao bì trong một tuần gom thành một đơn |

### Bài tập 2: xem nhu cầu trước khi chạy

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Xem tồn dự kiến theo sự kiện | Items > SP-800 > **Item Availability by** > **Event** | | Một dòng nhu cầu −10.000 ngày giao 25/11, **Projected Available Balance** âm |
| 2 | Xem theo kỳ | Items > SP-800 > **Item Availability by** > **Period**, chọn tuần | | Tuần chứa 25/11 có nhu cầu 10.000, chưa có nguồn cung |
| 3 | Xem khả năng sản xuất theo BOM | Items > SP-800 > **Item Availability by** > **BOM Level** | | Cột **Bottleneck** chỉ ra thành phần giới hạn (đang là mọi NVL, vì kho trống) |

### Bài tập 3: chạy MPS/MRP và tạo chứng từ

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Chạy hoạch định toàn bộ | Tìm "Planning Worksheets" > **Calculate Regenerative Plan** | **MPS** và **MRP** bật; **Starting Date** 02/11/2026; **Ending Date** 31/12/2026; **Use Forecast** để trống lần này. FastTab Item: lọc 15 mã của ví dụ | Planning Worksheet có các dòng *New* (bảng dưới) |
| 2 | Đọc từng dòng | Planning Worksheets | Xem **Action Message**, **Quantity**, **Due Date**, **Replenishment System**, **Warning**, **Planning Level** | Hiểu dòng nào sinh ra từ dòng nào |
| 3 | Lần ngược nhu cầu | Chọn dòng NLHH-01 > xem **Ref. Order No.** và mở order tracking | | NLHH-01 phục vụ lệnh dự kiến SP-800, SP-800 phục vụ đơn bán NPP-HCM |
| 4 | Xử lý dòng có cảnh báo | Dòng SMP có **Warning** *Exception* | Đọc lý do, tick **Accept Action Message** | Chấp nhận bổ sung tồn an toàn |
| 5 | Biến đề xuất thành chứng từ | **Carry Out Action Message** | **Production Order** = *Firm Planned*; **Purchase Order** = tạo đơn mua; **Stop and Show First Error** bật | Hai lệnh *Firm Planned* (NLHH-01, SP-800) và các đơn mua; dòng đã xử lý biến khỏi worksheet |
| 6 | Kiểm tra đơn mua | Tìm "Purchase Orders" | | Đơn cho V-NLC, V-VICHAT, V-BAOBI (cách gom đơn theo NCC và ngày: kiểm trên máy). Bài 12 hướng dẫn nhận hàng |

Kết quả dự kiến của bước 1 (kho đầu kỳ bằng 0):

| Mã | Lượng | Từ đâu | Ghi chú |
|---|---:|---|---|
| SP-800 | 10.000 LON | Đơn bán | *Order*: liên kết đơn đối đơn |
| NLHH-01 | 320 KG | 10.000 × 0,032 | *Prod. Order* cấp 1 |
| SMP | 4.500 KG | 4.000 + 500 tồn an toàn | Có thể tách 2 dòng: 500 (cảnh báo *Exception*) và 4.000. 4.500 là bội số của 25 |
| BEO / LAC | 2.000 / 1.680 KG | 10.000 × 0,2 / 0,168 | |
| VIT-D3, VIT-MIX, KHOANG, DHA, MALTO | 1,6 / 30,4 / 128 / 32 / 128 KG | Bung từ NLHH-01 320 kg | Cấp 2 |
| LON, NAP, MUONG, NHAN | 10.000 CAI mỗi mã | 10.000 × 1 | |
| THUNG | 834 CAI | 10.000 × 0,0834 | Kiểm **Rounding Precision** của THUNG nếu ra số lẻ (*chưa kiểm trên Learn*) |

Ngày trên từng dòng tùy lịch làm việc, lead time và thời gian routing. Hãy tự giải thích vì sao vi chất có ngày đặt sớm nhất: chúng nằm ở cấp 2, phải về trước khi trộn NLHH-01, mà NLHH-01 lại phải xong trước khi trộn SP-800.

### Bài tập 4: dự báo và tính lại

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo dự báo | Tìm "Demand Forecast" | **Demand Forecast Name** = `DB-2026`; **Location Filter** = NM1; **View by** = *Month*; **Forecast Type** = *Sales Item*; ô SP-800 tháng 12/2026 = 8.000 | Dự báo nằm ngày 01/12 (ngày đầu kỳ) |
| 2 | Đặt dự báo hiện hành | Inventory Setup | **Current Demand Forecast** = `DB-2026` | |
| 3 | Tính lại | Planning Worksheets > **Calculate Regenerative Plan** | **Use Forecast** = `DB-2026` | Thêm đề xuất SP-800 cho tháng 12 và bung NVL tương ứng |
| 4 | Thử đơn bán tiêu dùng dự báo | Tạo đơn bán nháp NPP-HCM 3.000 lon giao 10/12, chạy lại | | Tổng đề xuất SP-800 tháng 12 là 8.000 (3.000 cho đơn, 5.000 phần dự báo còn lại) chứ không phải 11.000: đơn bán đã tiêu dùng (consume) một phần dự báo. Cách tách dòng với chính sách *Order*: kiểm trên máy |
| 5 | Dọn dẹp | Xóa đơn nháp và các dòng worksheet của tháng 12 | | Không ảnh hưởng các bài sau |

### Bài tập 5: Order Promising, Order Planning và Requisition Worksheets

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Thiết lập hứa ngày giao | Tìm "Order Promising Setup" | **Offset (Time)** = `1D`; **Order Promising Nos.**; **Order Promising Template** và **Order Promising Worksheet** chọn một requisition worksheet | |
| 2 | Đánh dấu mặt hàng quan trọng | Items > SP-800, FastTab Planning | **Critical** = bật | |
| 3 | Khách hỏi thêm 2.000 lon | Đơn bán mới NPP-HCM 2.000 lon, giao sớm nhất có thể > **Order Promising** > **Order Promising Lines** | Chọn dòng > **Available-to-Promise** | Không có hàng chưa giữ chỗ, ATP không hứa được |
| 4 | Hỏi khả năng sản xuất | Cùng trang > **Capable-to-Promise** > **Accept** | | **Earliest Shipment Date** tính theo việc mua và sản xuất thêm; ngày giao trên dòng đơn được cập nhật |
| 5 | Lập kế hoạch riêng cho đơn này | Tìm "Order Planning" > **Calculate Plan** > mở dấu + ở **Demand Date** | Xem **Replenishment System**, **Qty. to Order**, **Quantity Available**; **Make Orders** > *The Active Order* | Đơn cung cho riêng đơn 2.000 lon. Chọn **Calculate Plan** lại để thấy nhu cầu cấp dưới vừa phát sinh |
| 6 | Nhánh phân phối: hàng chỉ mua | Items > NUOC-500 | *Purchase*; *Maximum Qty.*; **Reorder Point** 4.800; **Maximum Inventory** 24.000; NCC nước của bạn | Hai mức tính theo ĐVT cơ sở `CHAI` (Bài 11), tức 200 và 1.000 thùng. Tồn ở kho phân phối `PP-HCM` |
| 7 | Tính đề xuất mua | Tìm "Requisition Worksheets" > **Calculate Plan**, lọc NUOC-500, location `PP-HCM` | | Nếu tồn 3.600 chai (150 thùng): đề xuất *New* 20.400 chai, tức 850 thùng, đưa tồn lên 24.000. Dòng có hiện theo ĐVT mua `THUNG` hay không tùy **Purch. Unit of Measure** (*chưa kiểm trên Learn*) |
| 8 | Tạo đơn mua | **Carry Out Action Message** | | Đơn mua NUOC-500 |
| 9 | Xóa các đơn thử ở bước 3–8 nếu không cần | | | Dữ liệu sạch cho Bài 25 |

## Kiểm tra

- **Firm Planned Prod. Orders**: có lệnh NLHH-01 320 kg và SP-800 10.000 lon, location NM1, ngày đến hạn trước 25/11.
- **Purchase Orders**: tổng lượng từng mã khớp bảng kết quả ở Bài tập 3 (SMP 4.500 kg, THUNG 834 cái).
- Chạy lại **Calculate Regenerative Plan** với cùng tham số: worksheet không còn dòng *New* cho đơn NPP-HCM, vì nguồn cung đã là lệnh và đơn mua thật.
- **Item Availability by Event** của SP-800: dòng nhu cầu −10.000 giờ được bù bằng lệnh sản xuất, **Projected Available Balance** về 0.

## Điểm dễ sai

- **BOM chưa Certified.** Planning bỏ qua cấu trúc và chỉ đề xuất SP-800 mà không bung NVL. Lỗi hiện trong **Planning Error Log** nếu tắt **Stop and Show First Error**.
- **Horizon quá ngắn.** **Ending Date** sớm hơn ngày giao thì nhu cầu không được xét. Horizon quá dài thì kế hoạch viên mất thời gian rà dòng sẽ còn thay đổi.
- **Quên Work Date.** CRONUS thường để work date ở năm demo. Ngày bắt đầu sớm hơn work date sinh cảnh báo *Attention*, ngày cần đã qua sinh *Emergency*.
- **Dùng *Fixed Reorder Qty.* cho hàng làm theo đơn.** Hàng về theo lô cố định và nằm kho, trong khi đơn khách lại cần liên kết. Hàng theo đơn dùng *Order* hoặc *Lot-for-Lot*.
- **Sửa tay lệnh *Planned*.** Lệnh *Planned* bị xóa ở lần chạy sau. Muốn giữ thì Carry Out ra *Firm Planned*, hoặc đặt **Planning Flexibility** = *None* trên dòng cung để planning không đụng tới.

## Liên hệ khi tự xây ERP

- Tách rõ **đề xuất** (planning line, có thể xóa và tính lại) với **chứng từ cam kết** (lệnh firm, đơn mua). Bảng đề xuất nên được xóa và sinh lại toàn bộ mỗi lần chạy, đừng cập nhật từng dòng.
- Tham số hoạch định nên có hai tầng: mặc định theo mặt hàng và ghi đè theo (mặt hàng, kho, biến thể), giống Item và SKU. Hàm lấy tham số đọc tầng chi tiết trước, giá trị trống thì rơi xuống tầng trên.
- Lưu **low-level code** (cấp thấp nhất của mặt hàng trong mọi BOM) để MRP xử lý từ trên xuống một lần là đủ, không phải duyệt lại.
- Mỗi dòng đề xuất nên lưu liên kết tới nhu cầu gốc (pegging). Không có liên kết thì không trả lời được câu hỏi "lô vi chất này mua cho đơn nào".

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `70.20.020.601` | Firming planned orders in Dynamics 365 Business Central ([70-20](../d365-bpc/70-plan-to-produce/70-20-plan-production-operations.md)) |
| `70.20.020.301` | Create production orders from sales order in Dynamics 365 Business Central ([70-20](../d365-bpc/70-plan-to-produce/70-20-plan-production-operations.md)) |
| `75.40.030.801` | Create purchase order from requisition in Dynamics 365 Business Central ([75-40](../d365-bpc/75-source-to-pay/75-40-procure-goods-and-services.md)) |
| `75.40.010.201` | Add an item to purchase requisition in Dynamics 365 Business Central ([75-40](../d365-bpc/75-source-to-pay/75-40-procure-goods-and-services.md)) |
| `75.30.040.351` | Review of forecasted supply and vendor capacity in Dynamics 365 Business Central ([75-30](../d365-bpc/75-source-to-pay/75-30-manage-supplier-relationships.md)) |
| `75.80.040.301` | Analyze the supply schedule in Dynamics 365 Business Central ([75-80](../d365-bpc/75-source-to-pay/75-80-analyze-procurement-and-sourcing.md)) |
| `60.40.015.301` | Use Reservations to allocate inventory to specific orders in Dynamics 365 Business Central ([60-40](../d365-bpc/60-inventory-to-deliver/60-40-process-outbound-goods.md)) |
| `50.35.200.910` | Use planned purchase order to plan purchases ([50-35](../d365-bpc/50-forecast-to-plan/50-35-execute-sales-and-operations.md)); scenario chung, catalog chưa có bản riêng cho Business Central |
| `50.35.250.100` | Use planned production orders to plan production ([50-35](../d365-bpc/50-forecast-to-plan/50-35-execute-sales-and-operations.md)); scenario chung |

## Câu hỏi tự kiểm tra

1. Vì sao SP-800 dùng *Order* còn bao bì dùng *Lot-for-Lot* với **Lot Accumulation Period**?
<details><summary>Đáp án</summary>SP-800 làm theo đơn khách, cần liên kết đơn đối đơn để mỗi đơn có lệnh riêng. Bao bì dùng chung cho mọi lệnh, gom nhu cầu một tuần thành một đơn mua giúp giảm số đơn và phí giao hàng.</details>

2. Calculate Regenerative Plan và Calculate Net Change Plan khác nhau thế nào?
<details><summary>Đáp án</summary>Regenerative xóa mọi đề xuất rồi tính lại toàn bộ mặt hàng. Net Change chỉ tính mặt hàng có thay đổi cung, cầu hoặc tham số, và cần một lần chạy regenerative làm nền.</details>

3. Dòng SMP 500 kg có cảnh báo *Exception*. Vì sao, và vì sao **Accept Action Message** không được tick sẵn?
<details><summary>Đáp án</summary>Tồn dự kiến (0) thấp hơn **Safety Stock Quantity** (500). Dòng có cảnh báo luôn để trống Accept Action Message để kế hoạch viên chủ động xem xét.</details>

4. Công ty phân phối đồ uống không sản xuất nên dùng trang nào để đề xuất mua?
<details><summary>Đáp án</summary>**Requisition Worksheets**, vì nó chỉ tính cho hàng *Purchase* và *Transfer*, đầu ra là đơn mua và chuyển kho.</details>

5. Available-to-Promise và Capable-to-Promise khác nhau ra sao?
<details><summary>Đáp án</summary>ATP kiểm hàng chưa giữ chỗ trong tồn và các đơn cung đã lên lịch. CTP giả định "nếu mua hoặc sản xuất thêm thì sớm nhất bao giờ có", dùng khi hàng đang hết.</details>

6. Thêm đơn bán 3.000 lon tháng 12 nhưng tổng đề xuất tháng 12 vẫn là 8.000 chứ không phải 11.000. Cơ chế nào?
<details><summary>Đáp án</summary>Đơn bán tiêu dùng dự báo loại *Sales Item*: nhu cầu tháng 12 là phần lớn hơn giữa dự báo và đơn thật, không cộng dồn.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/production-planning
- https://learn.microsoft.com/dynamics365/business-central/production-about-planning-functionality
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-run-mps-and-mrp
- https://learn.microsoft.com/dynamics365/business-central/design-details-planning-parameters
- https://learn.microsoft.com/dynamics365/business-central/design-details-handling-reordering-policies
- https://learn.microsoft.com/dynamics365/business-central/design-details-transfers-in-planning
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-create-a-forecast
- https://learn.microsoft.com/dynamics365/business-central/production-how-to-plan-for-new-demand
- https://learn.microsoft.com/dynamics365/business-central/sales-how-to-calculate-order-promising-dates
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-availability-overview
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-to-set-up-stockkeeping-units
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-register-new-items
- https://learn.microsoft.com/dynamics365/business-central/production-configure-production-processes
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/enum/microsoft.inventory.item.replenishment-system
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.item.item
