# Bài 36: Triển khai và dự án tổng hợp: chạy trọn luồng sữa bột và luồng phân phối trên BC (Administer to operate 99)

[← Lộ trình](README.md) · Trước: [Bài 35](35-mo-rong-cho-lap-trinh-vien.md) · Tiếp: [Phụ lục thuật ngữ](phu-luc-thuat-ngu.md)

## Mục tiêu

- Sau bài này bạn mô tả được các giai đoạn của một dự án triển khai Dynamics 365 và đặt được các bài đã học vào từng giai đoạn.
- Sau bài này bạn biết cách đưa master data và số dư đầu kỳ vào công ty mới bằng configuration package và nhật ký.
- Sau bài này bạn tự chạy được trọn luồng sữa bột trên BC trong tháng 1/2027, từ đơn bán tới khóa sổ, không cần nhìn từng bài.
- Sau bài này bạn chạy được một vòng bán hàng phân phối đồ uống có bảng giá, chiết khấu, dimension và thu tiền.
- Sau bài này bạn viết được một bảng fit-gap từ yêu cầu của nhà máy sữa hoặc công ty đồ uống của bạn.

## Cần biết trước

Đây là bài cuối, dùng dữ liệu của mọi bài trước: posting group ([Bài 10](10-tai-chinh-co-ban.md)), mặt hàng và kho ([Bài 11](11-ton-kho-co-ban.md)), NCC và khách ([Bài 12](12-mua-hang-cong-no-phai-tra.md), [Bài 13](13-ban-hang-cong-no-phai-thu.md)), giá chuẩn ([Bài 20](20-gia-von-hang-ton-kho.md)), bin ([Bài 21](21-quan-ly-kho-van-hanh.md)), bảng giá ([Bài 22](22-gia-ban-chiet-khau.md)), lô ([Bài 23](23-theo-doi-lo-han-dung.md)), chính sách đặt hàng ([Bài 24](24-hoach-dinh-cung-ung.md)), BOM và routing ([Bài 25](25-san-xuat-lap-rap.md)), dimension ([Bài 31](31-dimension-phan-tich.md)) và configuration package ([Bài 34](34-quan-tri-he-thong.md)). Dự án chạy trong **tháng 1/2027** để tách khỏi dữ liệu tháng 11 và 12 của các bài trước. Bài 10 đã đặt **Allow Posting To** tới 31/01/2027; khi tới bước thu tiền tháng 2, nới **Allow Posting To** tới 28/02/2027.

## Khái niệm

### Các giai đoạn triển khai

Microsoft mô tả phương pháp Success by Design cho Dynamics 365 với năm giai đoạn. Bảng dưới đặt các bài của lộ trình vào từng giai đoạn để bạn thấy mình đã luyện phần nào.

| Giai đoạn | Việc chính | Bài liên quan |
|---|---|---|
| Discover | Thu thập yêu cầu, chọn hướng giải pháp, chiến lược môi trường | Bài 00 (môi trường), bảng fit-gap ở bài tập 1 |
| Initiate | Chốt phạm vi, lập kế hoạch, bắt đầu Solution Blueprint | Bản đồ BPC trong repo |
| Implement | Cấu hình, phát triển phần mở rộng, chuyển dữ liệu, kiểm thử | Bài 10 đến 35 |
| Prepare | Kiểm thử chấp nhận (UAT), đào tạo, kế hoạch chuyển đổi (cutover), rà soát sẵn sàng go-live | Bài tập 3 và 4 của bài này |
| Operate | Vận hành ổn định, cải tiến tiếp | Bài 30 (khóa sổ), Bài 34 (job queue) |

### Fit-gap với BPC

Fit-gap là đi qua từng quy trình của doanh nghiệp và ghi: chuẩn đáp ứng (*fit*), cấu hình được, cần phần mở rộng (*gap*), hay đổi quy trình. Bộ BPC trong repo cho sẵn danh sách quy trình theo mã, nên một bảng fit-gap tốt có cột mã BPC để không sót và để nói chuyện cùng ngôn ngữ với đối tác triển khai.

### Chuyển dữ liệu

| Loại dữ liệu | Công cụ trên BC | Ghi chú |
|---|---|---|
| Master data (khách, NCC, mặt hàng, tài khoản) | **Configuration Packages**: xuất Excel, điền, nhập, xem **No. of Package Errors**, **Apply Data** | RapidStart chỉ dùng khi dựng công ty lần đầu. Kiểm lỗi ở **Migration Overview**. |
| Số dư sổ cái đầu kỳ | Dòng nhật ký: **Create G/L Acct. Journal Lines**, điền số qua Excel, nhập lại rồi **Post** | Không ghi số dư ngân hàng thẳng vào tài khoản sổ cái gắn với ngân hàng; nhập theo ngân hàng. |
| Công nợ mở | Nhật ký với dòng theo khách, NCC (từng hóa đơn còn mở) | Giữ số hóa đơn gốc và hạn trả để tuổi nợ đúng. |
| Tồn kho đầu kỳ | **Item Journals** với số lượng, giá, lô, hạn dùng | Như bài tập tồn đầu kỳ ở Bài 11. |

### Lịch của dự án tổng hợp

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title Luồng sữa bột tháng 1/2027
    section Bán
    Đơn bán NPP-HCM 10.000 lon      :a1, 2027-01-04, 1d
    Giao và xuất hóa đơn            :a6, 2027-01-26, 1d
    section Kế hoạch và mua
    Chạy planning, firm, tạo đơn mua :a2, 2027-01-04, 2d
    Nhận vi chất                    :a3, 2027-01-12, 1d
    Nhận NVL chính và bao bì        :a4, 2027-01-14, 1d
    section Sản xuất
    Lệnh NLHH-01                    :a5, 2027-01-14, 1d
    Lệnh SP-800                     :a7, 2027-01-15, 4d
    section Tài chính
    Trả NCC, thu khách              :a8, 2027-02-05, 20d
    Khóa sổ tháng 1                 :a9, 2027-02-01, 5d
```

## Thực hành trên Business Central

### Bài tập 1: Bảng fit-gap

Không làm trên BC. Lập một bảng trong repo hoặc bảng tính với các cột: Mã BPC, Quy trình, Yêu cầu của nhà máy, BC đáp ứng thế nào (bài số mấy), Fit / Cấu hình / Gap, Ghi chú. Điền ít nhất 15 dòng, ví dụ:

| Mã BPC | Quy trình | Yêu cầu | BC đáp ứng | Kết luận |
|---|---|---|---|---|
| `65.20.025.300` | Nhận đơn bán | Nhận đơn nhà phân phối, kiểm hạn mức nợ | Đơn bán, hạn mức nợ (Bài 13) | Fit |
| `70.20.020.301` | Tạo lệnh sản xuất từ đơn bán | Sản xuất theo đơn | Planning, lệnh sản xuất (Bài 24, 25) | Cấu hình |
| `40.10.010.201` | Theo dõi lô | Lô và hạn dùng cho sữa bột, truy xuất hai chiều | Item tracking, Item Tracing (Bài 23) | Fit |
| (tự tra) | Hóa đơn điện tử Việt Nam | Xuất hóa đơn điện tử theo quy định | Không có trong bản US | Gap: phần mở rộng hoặc tích hợp nhà cung cấp hóa đơn điện tử (Bài 35) |

### Bài tập 2: Chạy trọn luồng sữa bột

Mỗi bước ghi kèm bước tương ứng trong [luồng sữa bột chi tiết](../flows/milk-powder-detail/README.md) (viết cho Finance & Operations) để bạn so sánh hai sản phẩm.

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Kiểm tra thiết lập (bước 0) | **General Ledger Setup**, **Inventory Setup**, **Manufacturing Setup** | **Allow Posting To** ≥ 31/01/2027; giá chuẩn SP-800 180.000 và NLHH-01 562.500 trên thẻ hàng | Mọi thứ của Bài 10 đến 25 còn nguyên. Đối chiếu [00-setup.md](../flows/milk-powder-detail/00-setup.md). |
| 2 | Nhận đơn (bước 1) | Work Date 04/01/2027. Tìm "Sales Orders" > **New** | `NPP-HCM`; `SP-800` 10.000 lon; **Shipment Date** 26/01/2027; **Location Code** `NM1` | Đơn *Open*, kiểm hạn mức nợ nếu Bài 13 đã đặt. **Release**. Đối chiếu [01-sales-order.md](../flows/milk-powder-detail/01-sales-order.md). |
| 3 | Lập kế hoạch (bước 2) | Tìm "Planning Worksheets" > **Calculate Regenerative Plan** | Khoảng ngày 04/01/2027 đến 31/01/2027 | Đề xuất lệnh SP-800, NLHH-01 và các dòng mua. Đọc **Action Message** như Bài 24. **Carry Out Action Message**: lệnh sản xuất *Firm Planned*, đơn mua. Đối chiếu [02-planning.md](../flows/milk-powder-detail/02-planning.md). |
| 4 | Mua NVL, bao bì (bước 3) | Work Date 05/01/2027. "Purchase Orders" | Kiểm NCC, giá, ngày nhận dự kiến; **Release** | Đơn cho `V-NLC`, `V-VICHAT`, `V-BAOBI`. Đối chiếu [03-purchasing.md](../flows/milk-powder-detail/03-purchasing.md). |
| 5 | Nhận hàng (bước 4) | Đơn `V-VICHAT` ngày 12/01, `V-NLC` và `V-BAOBI` ngày 14/01: **Post** > *Receive* | Nhập lô NCC và hạn dùng trên **Item Tracking Lines** | **Posted Purchase Receipts**. Nếu kho dùng phiếu nhập kho như Bài 21 thì đi qua **Warehouse Receipts**. Đối chiếu [04-receiving.md](../flows/milk-powder-detail/04-receiving.md). |
| 6 | Hóa đơn NCC | Cùng các đơn: **Post** > *Invoice* | **Vendor Invoice No.** theo hóa đơn giả định | Công nợ phải trả mở, hạn theo `30N`. |
| 7 | Sản xuất NLHH-01 (bước 5) | Work Date 14/01. "Firm Planned Prod. Orders" > **Change Status** > *Released* > **Production Journal** | Tiêu hao vi chất theo lô, output 320 kg lô `NLHH-270114-01`, tick **Finished** | Lệnh *Finished* cùng ngày. Đối chiếu [05-production.md](../flows/milk-powder-detail/05-production.md). |
| 8 | Sản xuất SP-800 | Release 15/01, ghi tiêu hao và output, **Change Status** > *Finished* 18/01 | Output 10.000 lon lô `270118A`, hạn dùng theo Bài 23 | Bao bì trừ theo *Backward* như Bài 25. Tồn SP-800 tại `NM1` tăng 10.000. |
| 9 | Giao và xuất hóa đơn (bước 6) | Work Date 26/01. Đơn bán > **Post** > *Ship and Invoice* (hoặc qua **Warehouse Shipment** nếu dùng `KTP`) | Chọn lô `270118A` | **Posted Sales Invoice**. Đối chiếu [06-shipping.md](../flows/milk-powder-detail/06-shipping.md). |
| 10 | Truy xuất (bước 7) | "Item Tracing" | **Lot No. Filter** = `270118A`, **Trace Method** = *Usage -> Origin* | Thấy NCC và lô nguyên liệu đã dùng. |
| 11 | Trả NCC và thu khách (bước 7) | Nới **Allow Posting To** 28/02/2027. "Suggest Vendor Payments" trên **Payment Journals**; **Cash Receipt Journals** cho `NPP-HCM` | Thanh toán theo hạn; thu và áp vào hóa đơn 26/01 | Công nợ đóng. Đối chiếu [07-cash-and-trace.md](../flows/milk-powder-detail/07-cash-and-trace.md). |
| 12 | Khóa sổ tháng 1 (bước 8) | Work Date 01/02/2027. Làm theo danh sách Bài 30: **Adjust Cost - Item Entries**, **Post Inventory Cost to G/L**, đối chiếu ngân hàng, báo cáo | Kỳ 01/2027 | Chênh lệch giá chuẩn trên lệnh sản xuất ra tài khoản variance. Đối chiếu [08-period-close.md](../flows/milk-powder-detail/08-period-close.md). |

### Bài tập 3: Vòng phân phối đồ uống

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Kiểm bảng giá còn hiệu lực | "Sales Price Lists" | Giá hợp đồng `ST-ABC` ở Bài 22 chỉ có hiệu lực trong tháng của bài đó | Tạo lại giá hợp đồng cho tháng 1/2027 nếu cần. |
| 2 | Đơn đại lý | Work Date 08/01/2027. "Sales Orders" > **New** | `DL-Q7`; `NUOC-500` 50 `THUNG`; location `PP-HCM` | Giá theo nhóm `DAILY`, chiết khấu dòng theo `CK-DL`; dimension `KENH` = `DAILY` lên từ thẻ khách. |
| 3 | Đơn siêu thị | Cùng ngày | `ST-ABC`; `NUOC-500` 100 `THUNG`, `TRA-350` 50 `THUNG` | Giá hợp đồng; dimension `KENH` = `SIEUTHI`. |
| 4 | Giao hàng | "Sales Orders" > **Post** > *Ship and Invoice* ngày 09/01 | | Hai hóa đơn. Tồn `PP-HCM` giảm đúng. |
| 5 | Phân tích | Analysis view của Bài 31 > **Update** | | Doanh thu tháng 1 tách theo kênh. |
| 6 | Thu tiền | "Cash Receipt Journals" | Thu đúng hạn, áp từng hóa đơn | Công nợ đóng; nếu có chiết khấu thanh toán thì xem Bài 13. |

### Bài tập 4: Diễn tập chuyển dữ liệu

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo gói khách hàng | "Configuration Packages" > **New** | **Code** `MIG-KH`; bảng Customer | Gói có một bảng. |
| 2 | Xuất Excel | **Export to Excel** (tên hành động xem trên trang) | | File Excel có đúng cột của bảng. |
| 3 | Điền 3 khách mới | Trong Excel | `DL-Q1`, `DL-TD`, `ST-XYZ` với posting group như `DL-Q7` | |
| 4 | Nhập và kiểm lỗi | **Import from Excel**, xem **No. of Package Errors**, mở bản ghi lỗi > **Show Error** | Cố ý để một khách thiếu posting group để thấy lỗi | Thấy lỗi, sửa rồi nhập lại. |
| 5 | Áp dụng | **Apply Data** | | 3 khách xuất hiện trên **Customers**. |

Làm việc này trên một sandbox nếu có (Bài 00, bài tập 2), vì RapidStart chỉ dành cho công ty dựng lần đầu.

## Bút toán và sổ phụ

Bài tập 2 sinh lại đúng các bút toán của Bài 12, 13, 20, 25 và 30, chỉ khác ngày. Hãy tự lập bảng Nợ/Có cho cả luồng, rồi so với [docs/flows/milk-powder-order-to-delivery.md](../flows/milk-powder-order-to-delivery.md) để thấy chỗ hai sản phẩm giống và khác nhau (ví dụ F&O dùng posting profile, BC dùng posting group).

## Kiểm tra

- **Item Ledger Entries** lọc `SP-800`, ngày 01/01/2027 đến 31/01/2027: một dòng *Output* +10.000 và một dòng *Sale* −10.000.
- Tìm "Value Entries" của entry output SP-800 sau khi chạy **Adjust Cost - Item Entries**: có dòng chênh lệch giữa chi phí thực tế và giá chuẩn, như Bài 25.
- **Trial Balance** tháng 1/2027: phải thu và phải trả về 0 cho các chứng từ đã thanh toán.
- **Item Tracing** từ lô `270118A` ra được lô `NLHH-270114-01`, lô SMP và lô vi chất.

## Điểm dễ sai

- Chạy planning khi còn đơn bán cũ chưa giao từ Bài 24. Kiểm danh sách **Sales Orders** và đóng hoặc xóa đơn thừa trước khi chạy.
- Quên nới **Allow Posting To** khi sang tháng 2 rồi tưởng lỗi ở chứng từ.
- Dùng RapidStart cho công ty đang chạy thật. Microsoft khuyên dùng cho lần dựng đầu; công ty đang chạy nên dùng XMLport hoặc API.
- Làm fit-gap theo menu của hệ thống thay vì theo quy trình của doanh nghiệp. Bắt đầu từ quy trình (mã BPC), không từ màn hình.
- Không diễn tập cutover. Số dư đầu kỳ phải khớp từng tài khoản với hệ thống cũ trước ngày go-live.

## Liên hệ khi tự xây ERP

- Dữ liệu chuyển đổi đi qua đúng đường ghi sổ như nghiệp vụ thường (nhật ký rồi post). Đừng `INSERT` thẳng vào bảng entry, vì sẽ mất kiểm tra và mất register.
- Có một công cụ nhập Excel theo bảng, có kiểm lỗi từng dòng và bước "apply" riêng, sẽ tiết kiệm rất nhiều thời gian khi go-live.
- Viết kịch bản kiểm thử theo luồng đầu cuối như bài tập 2, không chỉ unit test từng API. Mỗi bước có kết quả mong đợi đo được (tồn, công nợ, sổ cái).
- Dùng mã BPC làm khóa cho tài liệu yêu cầu và kiểm thử của bạn để nối yêu cầu, chức năng và test case.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `99.01.300.200` | Plan configuration data and data migration, xem [99-01-implement-solutions.md](../d365-bpc/99-administer-to-operate/99-01-implement-solutions.md) |
| `99.01.340.100` | Plan testing strategy, cùng file |
| `99.01.340.300` | Plan and execute a mock cutover, cùng file |
| `99.01.400.100` | Assess go live readiness, cùng file |
| `99.01.400.250` | Complete user acceptance testing, cùng file |
| `99.01.400.400` | Validate data migration readiness, cùng file |
| `99.01.400.950` | Execute cutover to production, cùng file |

Các mã của từng bước nghiệp vụ trong bài tập 2 và 3 nằm ở mục BPC của bài tương ứng.

## Câu hỏi tự kiểm tra

1. Khi go-live, bạn đưa số dư tài khoản ngân hàng vào thế nào?
<details><summary>Đáp án</summary>Không ghi thẳng vào tài khoản sổ cái gắn với ngân hàng; nhập theo ngân hàng (dòng nhật ký với tài khoản loại ngân hàng) như hướng dẫn thiết lập tài khoản ngân hàng, để sổ phụ ngân hàng và sổ cái khớp nhau.</details>

2. Vì sao dự án tổng hợp chạy trong tháng 1/2027?
<details><summary>Đáp án</summary>Để tách khỏi dữ liệu tháng 11 và 12 của các bài trước, nên tồn kho, giá vốn, công nợ và khóa sổ của luồng này đọc được riêng.</details>

3. Trong Success by Design, kiểm thử chấp nhận và đánh giá sẵn sàng go-live nằm ở giai đoạn nào?
<details><summary>Đáp án</summary>Prepare.</details>

4. Lỗi "XX is not a valid option" khi nhập gói cấu hình xem ở đâu?
<details><summary>Đáp án</summary>Trường **No. of Package Errors** trên gói, mở bản ghi lỗi và chọn **Show Error**; sau khi áp dụng, xem thêm **Migration Overview**.</details>

5. Hóa đơn điện tử Việt Nam trên bản US là fit hay gap, và hướng xử lý?
<details><summary>Đáp án</summary>Gap. Cần bản địa hóa của đối tác hoặc phần mở rộng tích hợp với nhà cung cấp hóa đơn điện tử, xây theo cách của Bài 35.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/guidance/implementation-guide/success-by-design
- https://learn.microsoft.com/dynamics365/business-central/admin-migrate-customer-data
- https://learn.microsoft.com/dynamics365/business-central/trial-signup
