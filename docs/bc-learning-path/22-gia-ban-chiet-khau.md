# Bài 22: Giá bán, chiết khấu, khuyến mãi cho phân phối (Order to cash 65)

[← Lộ trình](README.md) · Trước: [Bài 21](21-quan-ly-kho-van-hanh.md) · Tiếp: [Bài 23](23-theo-doi-lo-han-dung.md)

## Mục tiêu

- Sau bài này bạn biết công ty mình đang dùng trải nghiệm giá nào (current hay **New sales pricing experience**) và cách kiểm tra trên trang **Feature Management**.
- Sau bài này bạn lập được bảng giá chung, bảng giá theo nhóm khách, bảng giá riêng cho một khách, có giá theo đơn vị thùng và theo số lượng tối thiểu.
- Sau bài này bạn thiết lập được chiết khấu dòng (line discount) và chiết khấu hóa đơn (invoice discount) cho đại lý và siêu thị.
- Sau bài này bạn giải thích được vì sao một dòng đơn bán ra đúng mức giá đó (quy tắc giá tốt nhất).
- Sau bài này bạn biết cách gắn giá khuyến mãi theo chiến dịch (campaign).

## Cần biết trước

Học xong [Bài 13](13-ban-hang-cong-no-phai-thu.md) (khách, đơn bán, hóa đơn) và [Bài 11](11-ton-kho-co-ban.md) (mặt hàng, ĐVT). Dữ liệu cần có, thuộc nhánh phân phối đồ uống: mặt hàng `NUOC-500` nước suối chai 500 ml (ĐVT cơ sở chai, thêm ĐVT `THUNG` = 24 chai) và `TRA-350` trà lon 350 ml (ĐVT lon, thêm `THUNG` = 24 lon); khách `DL-Q7` (đại lý, tạo ở Bài 13); khách `ST-ABC` (chuỗi siêu thị) sẽ tạo ở bài tập 1. Hàng có tồn tại `PP-HCM` từ Bài 11. Ở Bài 13, hóa đơn `DL-Q7` ra 96.000/thùng vì chưa có bảng giá nào: BC lấy **Unit Price** 4.000/chai trên thẻ hàng nhân 24. Sau bài này, cùng đơn đó sẽ ra giá theo bảng giá. Số tiền viết theo đồng Việt Nam; trong CRONUS cứ nhập nguyên số, hệ thống hiểu là tiền nội tệ của công ty demo.

## Khái niệm

### Chính sách giá của nhà phân phối đồ uống

Một nhà phân phối thường có:

- **Giá niêm yết** chung cho mọi khách, theo chai và theo thùng (thùng rẻ hơn mua lẻ 24 chai).
- **Giá theo kênh**: đại lý một giá, siêu thị một giá.
- **Giá riêng theo hợp đồng** cho khách lớn, có hiệu lực từ ngày đến ngày.
- **Bậc số lượng**: mua từ 50 thùng trở lên giá thấp hơn.
- **Chiết khấu dòng** theo nhóm khách và nhóm hàng (ví dụ đại lý được 2% trên nước suối).
- **Chiết khấu hóa đơn** khi tổng hóa đơn vượt ngưỡng.
- **Khuyến mãi theo chiến dịch** trong thời gian ngắn (Tết, hè).

Business Central (BC) gom phần lớn những thứ này vào **price list** (bảng giá), và tự tính giá tốt nhất khi bạn nhập dòng đơn.

### Hai trải nghiệm giá

| | Current experience (cũ) | **New sales pricing experience** |
|---|---|---|
| Nơi nhập giá | **Customers** > **Prices**; trang **Sales Prices**, **Sales Line Discounts**; bảng tính **Sales Price Worksheet** | **Sales Price Lists** (danh sách bảng giá), **Sales Price List** (một bảng giá), **Prices Overview**, **Price Worksheet** |
| Đối tượng | **Sales Type** + **Sales Code** (khách, nhóm giá khách, chiến dịch, mọi khách) | **Applies-to Type** + **Applies-to No.** trên đầu bảng giá |
| Giá và chiết khấu | Hai trang riêng | Chung một bảng, chọn **View Columns for** để hiện cột giá, cột chiết khấu, hoặc cả hai |

**Trạng thái mặc định.** Learn ghi: khách hàng mới từ bản 2020 release wave 2 dùng trải nghiệm mới; khách cũ thì tùy quản trị viên đã bật **New sales pricing experience** trên **Feature Management** hay chưa. Trang "What's new" của bản 27.1 liệt kê tính năng này trong nhóm *dự kiến bắt buộc ở bản 28.0*; tuy vậy trang **Optional features that are now mandatory** (đọc tháng 12/2026) chưa có dòng nào cho tính năng này. Vì vậy: bản dùng thử hoặc sandbox mới tạo gần như chắc chắn đã ở trải nghiệm mới, nhưng hãy tự kiểm: Tìm (Alt+Q) "Feature Management", tìm dòng **New sales pricing experience** và xem cột trạng thái. Nếu không còn thấy dòng đó, tính năng đã thành bắt buộc: Learn ghi rằng sau ngày ở trường **Automatically enabled from**, tính năng không còn hiện trên trang **Feature Management** và không tắt được nữa. Bài này viết cho trải nghiệm mới.

### Bảng giá trong trải nghiệm mới

- **Đầu bảng giá**: **Applies-to Type** và **Applies-to No.** (áp cho khách, nhóm giá khách, chiến dịch...), **Currency Code**, **Starting Date**, **Ending Date**, **View Columns for**, **Status**. Bảng mới tạo có **Status** = *Draft*; chuyển *Active* mới được dùng để tính giá. Ngoài ra có *Inactive* (không sửa, không dùng).
- **Dòng bảng giá**: **Product Type** (mặt hàng, nhóm chiết khấu hàng, tài nguyên...), **Product No.**, **Unit of Measure Code**, **Minimum Quantity**, **Unit Price**, **Line Discount %**, **Allow Line Disc.**, **Allow Invoice Disc.**, ngày hiệu lực.
- **Hành động**: **Suggest Lines** (tạo dòng từ đơn giá trên thẻ mặt hàng), **Copy Lines** (chép từ bảng khác), **Verify Lines** (kiểm trùng, kích hoạt dòng đã sửa), **Edit in Excel**.
- Bật **Allow Editing Active Price** trên **Sales & Receivables Setup** thì sửa thẳng bảng đang *Active*; dòng sửa chuyển *Draft* tới khi **Verify Lines**. Tắt thì phải chuyển cả bảng về *Draft*, sửa, rồi kích hoạt lại.
- Xem nhanh mọi giá: trang **Prices Overview**. Từ thẻ khách, hành động **Sales Price Lists**; từ thẻ mặt hàng, hành động **Sales Prices**.

### Nhóm giá khách, nhóm chiết khấu

| Khái niệm | Trang | Gắn vào khách ở đâu |
|---|---|---|
| Nhóm giá khách | **Customer Price Groups** | **Customer Price Group** trên **Customer Card**, thẻ **Invoicing** |
| Nhóm chiết khấu khách | **Customer Disc. Groups** | **Customer Disc. Group** trên **Customer Card**, thẻ **Invoicing** |
| Nhóm chiết khấu hàng | trường **Item Disc. Group** trên thẻ mặt hàng | dùng làm **Product Type** trên dòng chiết khấu |
| Chiết khấu hóa đơn | **Cust. Invoice Discounts** (mở từ **Customers** > **Invoice Discounts**) | **Invoice Disc. Code** trên thẻ khách |

### Quy tắc giá tốt nhất

Theo Learn, giá tốt nhất là **giá thấp nhất với chiết khấu dòng cao nhất** được phép tại một ngày. BC xét:

1. Khách trên **Bill-to Customer No.** (không phải sell-to) hoặc nhóm của khách có thỏa thuận giá/chiết khấu cho mặt hàng hoặc nhóm chiết khấu hàng không.
2. Ngày nằm trong khoảng hiệu lực: hóa đơn và giấy báo có dùng **Posting Date**, các chứng từ khác dùng **Order Date**.
3. ĐVT trên dòng khớp ĐVT của thỏa thuận, hoặc thỏa thuận không ghi ĐVT.
4. Đạt **Minimum Quantity**; khớp tiền tệ. Có thỏa thuận cho đúng tiền tệ của chứng từ thì dùng nó dù tiền nội tệ rẻ hơn.
5. Không có giá đặc biệt nào thì lấy đơn giá trên thẻ mặt hàng.

Phương pháp tính là trường **Price Calculation Method**: mặc định *Lowest Price* đặt trên **Sales & Receivables Setup**, có thể đổi riêng cho nhóm giá khách hoặc khách; không sửa được trên đầu hay dòng chứng từ.

```mermaid
flowchart TD
  L[Dòng đơn bán: khách, mặt hàng, ĐVT, số lượng, ngày] --> F[Lọc dòng bảng giá Active khớp khách/nhóm/mọi khách, ngày, ĐVT, tiền tệ]
  F --> Q{Đạt Minimum Quantity?}
  Q --> P[Chọn Unit Price thấp nhất]
  Q --> D[Chọn Line Discount % cao nhất<br/>nếu dòng giá cho phép Allow Line Disc.]
  P --> R[Unit Price + Line Discount % trên dòng đơn]
  D --> R
  R --> I[Tổng chứng từ >= Minimum Amount?<br/>Chiết khấu hóa đơn]
```

### Chiết khấu hóa đơn

Khai trên **Cust. Invoice Discounts** theo **Invoice Disc. Code**: mỗi dòng có **Currency Code** (trống là nội tệ), **Minimum Amount**, **Discount %**. Chỉ tính trên các dòng có **Allow Invoice Disc.** (mặc định bật). Nếu bật **Calc. Inv. Discount** trên **Sales & Receivables Setup**, đơn bán tự tính lại khi thêm dòng; nếu không, bấm **Calculate Invoice Discount** hoặc xem thống kê, in, post thì mới tính.

### Chiến dịch khuyến mãi

Trên thẻ **Campaign**, chọn **Sales Price Lists** (trải nghiệm mới) để tạo giá và chiết khấu riêng cho chiến dịch. Chiến dịch gắn với **segment** (nhóm liên hệ); phải kích hoạt giá chiến dịch và đánh dấu **Campaign Target** trên thẻ segment thì giá mới lên dòng đơn của khách thuộc segment đó. Phần này cần hiểu module quan hệ khách hàng (contacts, segments), nên bài chỉ giới thiệu và để làm thêm.

## Thực hành trên Business Central

### Bài tập 1: Kiểm tra trải nghiệm giá và thiết lập chung

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Kiểm trải nghiệm | Tìm (Alt+Q) "Feature Management" | Tìm dòng **New sales pricing experience** | Đã bật, hoặc không còn dòng này; nếu đang tắt thì bật trên sandbox |
| 2 | Thiết lập bán hàng | Tìm "Sales & Receivables Setup" | Xem **Price Calculation Method** = *Lowest Price*; bật **Allow Editing Active Price**; bật **Calc. Inv. Discount** | Đơn tự tính chiết khấu hóa đơn |
| 3 | Nhóm giá khách | Tìm "Customer Price Groups" > **New** | `DAILY` "Đại lý"; `SIEUTHI` "Siêu thị" | Hai nhóm |
| 4 | Tạo `ST-ABC` | Tìm "Customers" > **New** | **No.** `ST-ABC`; **Name** Chuỗi siêu thị ABC; **Gen. Bus. Posting Group**, **VAT Bus. Posting Group**, **Customer Posting Group** = `NOIDIA`; **Payment Terms Code** `30N`; **Location Code** `PP-HCM` | Khách mới, cùng kho với `DL-Q7` |
| 5 | Gắn nhóm | Mở **Customer Card** `DL-Q7`, thẻ **Invoicing** | **Customer Price Group** = `DAILY`. Làm tương tự `ST-ABC` = `SIEUTHI` | |

### Bài tập 2: Bảng giá chung theo chai và thùng

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo bảng giá | Tìm "Sales Price Lists" > **New** | **Description** "Giá niêm yết 2026"; **Applies-to Type** = mọi khách (tên lựa chọn cụ thể xem trong danh sách); **View Columns for** = giá và chiết khấu | Bảng *Draft* |
| 2 | Dòng NUOC-500 chai | Thẻ **Lines** | **Product Type** *Item*, **Product No.** `NUOC-500`, **Unit of Measure Code** `CHAI`, **Unit Price** 4000 | |
| 3 | Dòng NUOC-500 thùng | Thẻ **Lines** | `NUOC-500`, **Unit of Measure Code** `THUNG`, **Unit Price** 92000 | Thùng rẻ hơn 24 × 4.000 = 96.000 |
| 4 | Dòng TRA-350 | Thẻ **Lines** | `TRA-350` `LON` 8000; `TRA-350` `THUNG` 184000 (thay vì 24 × 8.000 = 192.000) | |
| 5 | Kích hoạt | **Status** = *Active* | | Bảng dùng được |

Có nhiều mặt hàng thì dùng **Suggest Lines**, lọc **Product Type** và **Product filter**, BC lấy đơn giá từ thẻ mặt hàng.

### Bài tập 3: Giá theo kênh, theo số lượng, theo hợp đồng

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Bảng giá đại lý | "Sales Price Lists" > **New** | **Applies-to Type** = nhóm giá khách, **Applies-to No.** `DAILY` | |
| 2 | Giá thùng đại lý | Thẻ **Lines** | `NUOC-500` `THUNG`: dòng 1 **Minimum Quantity** 0, **Unit Price** 90000; dòng 2 **Minimum Quantity** 50, **Unit Price** 88000 | Bậc giá theo số thùng |
| 3 | Kích hoạt | **Status** *Active* | | |
| 4 | Giá hợp đồng ST-ABC | Mở **Customer Card** `ST-ABC` > **Sales Price Lists** > **New** | **Applies-to Type** khách, **Applies-to No.** `ST-ABC`; **Starting Date** đầu tháng, **Ending Date** cuối tháng; dòng `NUOC-500` `THUNG` 89000 > *Active* | Giá riêng trong tháng |
| 5 | Xem tổng hợp | Tìm "Prices Overview" | Lọc `NUOC-500` | Thấy cả bốn mức thùng 92.000, 90.000, 88.000, 89.000 và mức chai 4.000 |

### Bài tập 4: Chiết khấu dòng và chiết khấu hóa đơn

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Nhóm chiết khấu hàng | Thẻ mặt hàng `NUOC-500` | **Item Disc. Group** = `NUOC` (tạo mới nếu chưa có; tên trang danh sách nhóm *chưa kiểm trên Learn*) | |
| 2 | Nhóm chiết khấu khách | Tìm "Customer Disc. Groups" > **New** | `CK-DL` "Chiết khấu đại lý"; gắn **Customer Disc. Group** = `CK-DL` cho `DL-Q7` (thẻ **Invoicing**) | |
| 3 | Dòng chiết khấu | Tạo bảng giá mới, **View Columns for** = chiết khấu, **Applies-to Type** = *Customer Disc. Group*, **Applies-to No.** = `CK-DL` | Dòng **Product Type** = nhóm chiết khấu hàng, **Product No.** `NUOC`, **Line Discount %** 2 > *Active* | Đại lý được 2% trên nước suối |
| 4 | Mã chiết khấu hóa đơn | **Customer Card** `ST-ABC` | **Invoice Disc. Code** = `ST-ABC` | |
| 5 | Bậc chiết khấu hóa đơn | Tìm "Customers" > chọn `ST-ABC` > **Invoice Discounts** | Dòng 1: **Minimum Amount** 50000000, **Discount %** 1; dòng 2: **Minimum Amount** 100000000, **Discount %** 1,5 | Trang **Cust. Invoice Discounts** có hai bậc |

### Bài tập 5: Nhập đơn và đọc giá

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Đơn đại lý ít thùng | "Sales Orders" > **New**, khách `DL-Q7` | `NUOC-500`, ĐVT `THUNG`, **Quantity** 20 | **Unit Price** 90.000, **Line Discount %** 2 |
| 2 | Tăng số lượng | Cùng dòng | **Quantity** 60 | **Unit Price** đổi thành 88.000 (đạt bậc 50 thùng), **Line Discount %** 2; thành tiền 60 × 88.000 × 98% = 5.174.400 |
| 3 | Đổi sang chai | Dòng mới `NUOC-500`, ĐVT `CHAI`, 10 | | **Unit Price** 4.000 (không có giá đại lý theo chai), vẫn được 2% vì chiết khấu khai theo nhóm hàng không ghi ĐVT |
| 4 | Đơn siêu thị | "Sales Orders" > **New**, khách `ST-ABC` | `NUOC-500` `THUNG` 600 | **Unit Price** 89.000; thành tiền 53.400.000 |
| 5 | Chiết khấu hóa đơn | Xem **Statistics** của đơn, hoặc **Calculate Invoice Discount** | | Chiết khấu hóa đơn 1% = 534.000 (vượt 50 triệu, chưa tới 100 triệu); còn 52.866.000 trước thuế |
| 6 | Đổi ngày ra ngoài hợp đồng | Đổi **Order Date** sang tháng sau, nhập lại dòng | | Giá về 92.000 vì bảng `ST-ABC` hết hiệu lực và `ST-ABC` không có bảng nhóm |

Ở trải nghiệm cũ, trên dòng đơn có hành động **Get Price** để mở danh sách giá áp dụng được và chọn tay; tên và vị trí hành động tương ứng ở trải nghiệm mới *chưa kiểm trên Learn*, hãy tìm trong menu **Line** của dòng đơn. Giá trị hệ thống tự điền vẫn theo quy tắc giá tốt nhất ở trên.

## Bút toán và sổ phụ

| Nghiệp vụ | Nợ | Có | Ghi chú |
|---|---|---|---|
| Hóa đơn đơn `ST-ABC` (bài tập 5) | Phải thu khách ~ 131: 52.866.000 + thuế GTGT 10% = 58.152.600 | Doanh thu ~ 511 | Cust. Ledger Entry, G/L Entry, Value Entry giá vốn |
| Chiết khấu dòng, chiết khấu hóa đơn | Tùy trường **Discount Posting** trên **Sales & Receivables Setup** | | Nếu chọn post chiết khấu riêng, BC dùng **Sales Line Disc. Account** và **Sales Inv. Disc. Account** trên **General Posting Setup**; nếu không, doanh thu ghi theo giá đã trừ chiết khấu |

Theo thói quen kế toán Việt Nam, chiết khấu thương mại đã trừ ngay trên hóa đơn thì doanh thu ghi theo giá sau chiết khấu, không cần tách riêng; nếu doanh nghiệp muốn theo dõi riêng (tương ứng 5211) thì cấu hình post chiết khấu ra tài khoản riêng. Các lựa chọn cụ thể của **Discount Posting** *chưa kiểm trên Learn*, xem danh sách thả xuống trên công ty demo của bạn.

## Kiểm tra

- **Prices Overview** lọc theo mặt hàng: mỗi dòng có **Status** *Active*, đúng **Applies-to** và ngày hiệu lực.
- Mở bảng giá vừa sửa: không còn dòng *Draft* treo; nếu có, chạy **Verify Lines**.
- Đơn `DL-Q7`: **Unit Price** và **Line Discount %** khớp bảng tính tay ở bài tập 5.
- Hóa đơn `ST-ABC` sau khi post: dùng **Find entries** để xem Cust. Ledger Entry và G/L Entry, đối chiếu số chiết khấu.

## Điểm dễ sai

- **Tạo bảng giá rồi quên chuyển Active.** Bảng mới là *Draft*, đơn bán vẫn ra giá niêm yết. Đây là lỗi số một khi mới chuyển sang trải nghiệm mới.
- **Giá theo thùng nhưng nhân viên nhập dòng theo chai.** ĐVT không khớp thì BC không lấy giá thùng. Đặt **Sales Unit of Measure** trên thẻ mặt hàng là `THUNG` cho kênh bán sỉ, hoặc khai giá cho cả hai ĐVT.
- **Tưởng giá lấy theo khách đặt hàng.** BC dùng **Bill-to Customer No.**. Chuỗi siêu thị có nhiều cửa hàng đặt hàng nhưng một pháp nhân thanh toán thì phải gắn giá cho khách thanh toán.
- **Dòng giá không cho chiết khấu.** Giá hợp đồng đã rất thấp, bạn tắt **Allow Line Disc.** trên dòng giá; nếu quên tắt, khách nhận cả giá thấp lẫn chiết khấu nhóm.
- **Sửa giá trực tiếp trên bảng Active trong giờ bán.** Dòng sửa chuyển *Draft* và không được tính cho tới khi **Verify Lines**; trong lúc đó đơn mới rơi về giá khác. Soạn trên **Price Worksheet** rồi áp dụng một lần.

## Liên hệ khi tự xây ERP

- Mô hình hóa giá bằng một bảng dòng giá duy nhất có các chiều: đối tượng áp dụng (mọi khách, nhóm, khách, chiến dịch), sản phẩm hoặc nhóm sản phẩm, ĐVT, số lượng tối thiểu, tiền tệ, khoảng ngày, trạng thái. Dễ mở rộng hơn nhiều bảng giá rời.
- Tách giá và chiết khấu dòng thành hai kết quả độc lập (giá thấp nhất, chiết khấu cao nhất), cộng cờ "cho phép chiết khấu" trên dòng giá. Viết thành một hàm thuần có test, không rải trong UI.
- Lưu giá đã chọn vào dòng đơn ngay lúc nhập (snapshot), kèm nguồn giá, để sau này bảng giá đổi không làm thay đổi đơn cũ và dễ giải thích với khách.
- Vòng đời *Draft*, *Active*, *Inactive* cho bảng giá giúp duyệt trước khi áp dụng; nối với workflow phê duyệt ở [Bài 34](34-quan-tri-he-thong.md).

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `65.05.050.501` | Define sale pricing strategy for orders ([65-05](../d365-bpc/65-order-to-cash/65-05-develop-sales-policies.md)) |
| `65.05.050.401` | Define discount strategy for sales orders ([65-05](../d365-bpc/65-order-to-cash/65-05-develop-sales-policies.md)) |
| `65.05.030.101` | Define customer classifications ([65-05](../d365-bpc/65-order-to-cash/65-05-develop-sales-policies.md)) |
| `65.20.025.300` | Create sales orders manually ([65-20](../d365-bpc/65-order-to-cash/65-20-manage-sales-orders.md)) |
| `30.45.100.600` | Maintain campaigns ([30-45](../d365-bpc/30-concept-to-market/30-45-manage-marketing-campaigns.md)) |
| `40.60.300.150` | End pricing agreements ([40-60](../d365-bpc/40-design-to-retire/40-60-retire-products.md)) |

## Câu hỏi tự kiểm tra

1. Bạn tạo bảng giá đại lý nhưng đơn của `DL-Q7` vẫn ra 92.000/thùng. Kiểm tra những gì?
<details><summary>Đáp án</summary>**Status** của bảng giá đã *Active* chưa; `DL-Q7` đã gắn **Customer Price Group** `DAILY` chưa; ĐVT trên dòng đơn có là `THUNG` không; ngày đơn có nằm trong hiệu lực; khách thanh toán (**Bill-to Customer No.**) có phải `DL-Q7` không.</details>

2. `DL-Q7` đặt 60 thùng. Có hai dòng giá 90.000 (không tối thiểu) và 88.000 (tối thiểu 50). Giá nào lên đơn?
<details><summary>Đáp án</summary>88.000, vì cả hai đều thỏa và BC chọn giá thấp nhất.</details>

3. Giá hợp đồng `ST-ABC` 89.000 hết hạn cuối tháng. Đơn lập ngày đầu tháng sau ra giá bao nhiêu và vì sao?
<details><summary>Đáp án</summary>92.000 từ bảng giá chung, vì bảng của `ST-ABC` hết hiệu lực theo **Order Date** và nhóm `SIEUTHI` chưa có bảng giá riêng.</details>

4. Chiết khấu hóa đơn khác chiết khấu dòng thế nào trong BC?
<details><summary>Đáp án</summary>Chiết khấu dòng gắn với tổ hợp khách, hàng, ĐVT, số lượng, ngày và tính trên từng dòng. Chiết khấu hóa đơn là phần trăm trên tổng chứng từ khi vượt **Minimum Amount**, khai theo **Invoice Disc. Code**, chỉ tính trên dòng có **Allow Invoice Disc.**.</details>

5. Vì sao nên soạn thay đổi giá trên **Price Worksheet** thay vì sửa trực tiếp bảng *Active*?
<details><summary>Đáp án</summary>Sửa trên bảng *Active* làm dòng chuyển *Draft* và bị bỏ qua cho tới khi **Verify Lines**; soạn trên worksheet rồi áp dụng một lần tránh khoảng trống giá và dễ kiểm tra trước.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/across-prices-and-discounts
- https://learn.microsoft.com/dynamics365/business-central/sales-how-record-sales-price-discount-payment-agreements
- https://learn.microsoft.com/dynamics365/business-central/sales-how-to-set-up-customer-discount-groups
- https://learn.microsoft.com/dynamics365/business-central/sales-how-to-set-up-customer-price-groups
- https://learn.microsoft.com/dynamics365/business-central/marketing-campaigns
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-extending-best-price-calculations
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/whatsnew/whatsnew-update-27-1
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/whatsnew/whatsnew-update-28-0
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/administration/feature-management-mandatory-features
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.pricing.pricelist.price-list-line
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.sales.setup.sales-&-receivables-setup
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.finance.generalledger.setup.general-posting-setup
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.item.item
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/enum/microsoft.pricing.source.price-source-type
