# Luồng sữa bột: các nhánh ngoại lệ

Phần tiếp theo của [luồng chính](milk-powder-order-to-delivery.md). Luồng chính chỉ đi theo đường suôn sẻ: hàng về đủ, QC đạt, khách nhận hàng. Tài liệu này nói về 5 trường hợp lệch khỏi đường đó, theo thứ tự xảy ra trong luồng:

1. [Nhận thiếu, giao trễ, hàng hỏng ở cửa kho](#1-nhận-thiếu-giao-trễ-hàng-hỏng-ở-cửa-kho) (bước 3–4)
2. [QC BTP không đạt](#2-qc-btp-không-đạt) (bước 5)
3. [Khách trả hàng hoặc khiếu nại](#3-khách-trả-hàng-hoặc-khiếu-nại) (sau bước 6)
4. [Thu hồi do NCC báo lô vi chất có vấn đề](#4-thu-hồi-do-ncc-báo-lô-vi-chất-có-vấn-đề) (bất kỳ lúc nào)
5. [Thu tiền không khớp hóa đơn](#5-thu-tiền-không-khớp-hóa-đơn): trả một phần, trả trước hoặc trả thừa, chiết khấu thanh toán, bù trừ hai chiều (bước 7)

Giả định giữ nguyên như luồng chính. NVL **không QC đầu vào**. BTP và thành phẩm là cùng một mã hàng và cùng số lô, chỉ khác inventory status. NLHH (premix) là nguyên liệu, không QC. Mọi mã `xx.xx.xxx` đều có trong `d365-bpc/catalog.jsonl`.

## Công cụ dùng chung: chặn tồn kho

Ba nhánh sau cùng dùng một cơ chế là đưa lô về trạng thái không dùng được. D365 có 4 cách làm việc này. Ví dụ sữa bột dùng **inventory status**, vì luồng chính đã dùng nó để phân biệt BTP với thành phẩm.

| Cách | Mã | Khi nào dùng |
|---|---|---|
| **Inventory status** (ví dụ `Cách ly`, `Chặn`) | 60.50.060.300, 70.60.010.300 | Mặc định. MRP và phân bổ đơn bán đều bỏ qua lô ở status bị chặn |
| Inventory blocking | 60.50.060.200, 70.60.010.200 | Chặn tạm một lượng cụ thể mà không đổi status |
| Batch disposition code | 60.50.060.100, 70.60.010.100 | Chặn theo cả lô, ghi kèm lý do trên lô |
| Quarantine order | 60.50.060.500, 70.60.010.400 | Khi phải chuyển hàng sang kho cách ly riêng |

Trong ví dụ này có ba status: `Khả dụng`, `Cách ly` (BTP chờ QC, hàng trả về chờ QA kết luận) và `Chặn` (đã có kết luận không dùng, chờ hủy hoặc trả NCC).

## 1. Nhận thiếu, giao trễ, hàng hỏng ở cửa kho

Vì NVL không có QC đầu vào, **cửa kho là chốt kiểm duy nhất**. Thủ kho đếm số lượng và nhìn bao bì: bao rách, ướt, không có nhãn lô hoặc hạn dùng. Thủ kho không kiểm chất lượng bên trong bao.

```mermaid
flowchart LR
  PO["75.40.030 PO bột sữa gầy<br/>20.000 kg"]
  DOCK{"Kiểm ở cửa kho<br/>đếm + nhìn bao bì"}
  OK["60.30.010.100 Nhận<br/>khả dụng ngay"]
  SHORT["Nhận 15.000 kg<br/>PO còn mở 5.000 kg"]
  DMG["Bao rách / ướt / thiếu nhãn lô"]
  WAIT["75.40.050 Theo dõi phần còn lại"]
  CANCEL["75.40.050.200 Hủy phần còn lại"]
  MRP["50.35.700 MRP nhận tín hiệu thay đổi"]
  MOVE["70.20.010.200 Dời ngày lệnh mẻ"]
  REFUSE["Từ chối, không nhận"]
  RTV["75.40.070.300 PO return<br/>60.40.080.200 xuất trả NCC"]
  CR["75.50.080.100 Ghi có từ NCC"]
  PO --> DOCK
  DOCK -- "đủ, nguyên vẹn" --> OK
  DOCK -- "thiếu" --> SHORT
  DOCK -- "hỏng" --> DMG
  SHORT --> WAIT --> MRP
  SHORT --> CANCEL --> MRP
  MRP --> MOVE
  DMG -- "phát hiện trước khi nhận" --> REFUSE
  DMG -- "phát hiện sau khi đã nhận" --> RTV --> CR
```

| Việc | Mã | Ghi chú sữa bột |
|---|---|---|
| Nhận một phần theo PO | 60.30.010.100 Receive a purchase order in a warehouse | Chỉ nhận số thực tế. Dòng PO vẫn mở cho phần còn thiếu |
| NCC hẹn giao bù, đổi ngày hoặc số lượng | 75.40.050.600 Create change orders for open purchases | Bột sữa gầy nhập khẩu có thể trễ vài tuần |
| NCC không giao bù | 75.40.050.200 Cancel the remaining quantity on a purchase order | Đóng dòng PO, MRP sẽ sinh planned PO mới nếu vẫn thiếu |
| MRP tính lại | 50.35.700.200 Change dates on existing orders, 50.35.700.300 Change quantities on existing orders | Lần chạy MRP sau thấy lượng cung giảm hoặc đến trễ |
| Dời lệnh mẻ phụ thuộc | 70.20.010.200 Change dates on existing production or batch orders | Với MTO, ngày giao cho khách cũng phải dời. Báo khách sớm |
| Trả hàng hỏng đã nhận | 75.40.070.300 Create a purchase order return, 60.40.080.200 Use a product receipt on the purchase order to return goods to the vendor | Trước khi trả, chuyển lô sang status `Chặn` để không ai soạn nhầm |
| Nhận ghi có của NCC | 75.50.080.100 Manage supplier credits | Đối chiếu 3 chiều theo số nhận thực tế, không theo số trên PO |
| Ghi nhận cho đánh giá NCC | 75.30.040.700 Analyze supplier quality outcomes | Đầu vào để chọn NCC cho hợp đồng khung sau |

**Từ chối hay nhận rồi trả?** Từ chối ngay ở cửa kho thì không có giao dịch kho và không có bút toán. Nếu đã nhận rồi mới phát hiện, ví dụ bao ướt nằm giữa pallet, thì phải ghi PO return và chờ NCC ghi có.

| Thời điểm | Bút toán |
|---|---|
| Từ chối trước khi nhận | Không có |
| Xuất trả hàng đã nhận | Nợ Hàng mua chưa có hóa đơn / Có Kho NVL (đảo phiếu nhận) |
| NCC ghi có (nếu đã có hóa đơn) | Nợ Phải trả NCC / Có Hàng mua chưa có hóa đơn |

## 2. QC BTP không đạt

Đây là nhánh "✗ Không đạt" ở bước 5 của luồng chính. Lô BTP đã báo hoàn thành và đang nằm trong kho ở status `Cách ly`. Lô không đạt thì **không bao giờ chuyển sang `Khả dụng`**. Thay vào đó phải quyết định xử lý lô.

```mermaid
flowchart LR
  QC{"70.60.020 QC BTP<br/>không đạt"}
  NC["70.60.070.100 Ghi non-conformance"]
  RE{"Kiểm lại mẫu?"}
  OK2["Đạt khi kiểm lại<br/>→ thành phẩm"]
  WHY{"Lỗi loại gì?"}
  RW["70.60.060.100 Lệnh mẻ tái chế<br/>đổi nhãn, in lại số lô"]
  SC["60.50.090.200 / 70.60.065.500<br/>Hủy theo quality order"]
  CAPA["70.60.080.120 CAPA"]
  MRP["MRP: lô bị chặn không còn là cung<br/>→ planned batch order bù"]
  QC --> NC --> RE
  RE -- "đạt" --> OK2
  RE -- "vẫn không đạt" --> WHY
  WHY -- "lỗi bao bì, nhãn, in số lô" --> RW
  WHY -- "vi sinh, chỉ tiêu dinh dưỡng" --> SC
  RW --> QC
  SC --> CAPA
  SC --> MRP
```

**Lỗi nào thì tái chế được?** Với sữa bột trẻ em, lỗi nằm **trong bột** thì không tái chế: vi sinh vượt ngưỡng, độ ẩm, đạm hoặc vi chất lệch chuẩn. Lon đã ghép mí không thể mở ra trộn lại để bán cho trẻ em. Chỉ những lỗi **ở bên ngoài lon** mới làm lại được: nhãn sai, in sai số lô hoặc hạn dùng, móp lon, thiếu muỗng.

| Việc | Mã | Ghi chú sữa bột |
|---|---|---|
| Ghi nhận lỗi | 70.60.070.100 Report production quality non-conformance | Gắn với lệnh mẻ và số lô BTP |
| Giữ lô ở trạng thái cách ly | 70.60.010.300 Use an inventory status to record the production outcome | Đã làm từ lúc RAF. Đổi sang `Chặn` khi đã kết luận hủy |
| Kiểm lại mẫu | 70.60.020.200 Perform a routine production quality inspection | Chỉ được kiểm lại **một lần**. Kiểm lại vẫn không đạt thì phải xử lý lô, không kiểm tiếp |
| Tái chế lỗi ngoài lon | 70.60.060.100 Use a rework batch order to rework production | Lệnh tái chế tiêu hao lô BTP lỗi + nhãn mới, ra lô BTP mới. Lô mới phải QC lại từ đầu |
| Hủy lỗi trong bột | 70.60.065.500 Use a Quality order to scrap production, 60.50.090.200 Scrap inventory that failed a quality test from a quality order | Hủy cả lô, có biên bản |
| Ghi chi phí chất lượng | 70.60.030.100 Record the cost of quality manually on a non conformance | Để báo cáo tổng thiệt hại do lỗi |
| Tìm nguyên nhân, khắc phục | 70.60.080.120 Use CAPA management to record details about CAPA cases | Truy xuất ngược (70.70.030.100) xem lô NVL và lô NLHH nào đã dùng. Hồ sơ mẻ (70.70.020.300) xem thông số máy |
| Bù hàng cho đơn | 70.20.020.600 Firm planned batch order | MRP không còn tính lô bị chặn là cung, nên tự sinh planned batch order bù. Với MTO, phải báo khách giao trễ |

**Nếu phát hiện lỗi ngay trên chuyền, trước khi báo hoàn thành:** có thể ghi số lon lỗi là phế phẩm ngay trên RAF journal (70.60.065.600 Use a Report as Finished Journal to scrap production). Khi đó lon lỗi không vào kho, và chi phí của chúng nằm trong giá thành lệnh, nên sẽ hiện ra ở variance khi kết thúc lệnh.

**Hủy sau khi đã RAF thì không sửa giá thành lệnh.** Lô đã nhập kho với giá của lệnh. Hủy là một giao dịch kho riêng, ghi vào chi phí hủy hàng. Vì vậy báo cáo variance của lệnh có thể trông bình thường dù cả lô bị hủy. Phải xem thêm báo cáo chi phí chất lượng.

| Thời điểm | Bút toán |
|---|---|
| Hủy lô BTP | Nợ Chi phí hủy hàng / Có Kho thành phẩm |
| Lệnh tái chế tiêu hao lô lỗi + nhãn mới | Nợ WIP / Có Kho thành phẩm, Có Kho bao bì |
| Lệnh tái chế báo hoàn thành | Nợ Kho thành phẩm / Có WIP |

## 3. Khách trả hàng hoặc khiếu nại

Khách (thường là nhà phân phối) trả lại lon vì giao nhầm, giao dư, đặt dư, hàng sắp hết hạn, lon móp hoặc hở mí, hoặc người tiêu dùng khiếu nại chất lượng. Hàng trả về **không mặc định cách ly**. Status lúc nhận phụ thuộc vào lý do trả. Ai được quyết định status đó là một phần của quy trình, nên phải chốt trước.

### Ai quyết định

| Vai trò | Làm gì | Trong D365 |
|---|---|---|
| **CSKH / admin bán hàng** | Nhận yêu cầu của khách, lập đơn trả hàng, chọn **mã lý do** | Return reason code trên đơn trả hàng |
| **QA (đảm bảo chất lượng)** | Ban hành bảng quy tắc "lý do → status khi nhận" bên dưới. Kết luận bán lại hay hủy với mọi lô bị cách ly | Duyệt quality order, đổi status từ `Cách ly` sang `Khả dụng` hoặc `Chặn` |
| **Thủ kho** | Nhận hàng, đối chiếu số lô, đặt status theo bảng quy tắc. Nếu lon thực tế không khớp lý do (ví dụ lý do "giao dư" nhưng lon móp) thì nhận vào `Cách ly` và báo QA | Chọn inventory status và disposition code khi đăng ký hàng về |

Thủ kho chỉ làm theo bảng, không tự phán đoán chất lượng. QA là người duy nhất được đưa hàng trả về từ `Cách ly` sang `Khả dụng`. Nguyên tắc: **người lập đơn trả hàng không phải là người quyết định bán lại**.

### Bảng quy tắc: lý do → status khi nhận

| Lý do trả | Ví dụ | Status khi nhận | Xử lý tiếp |
|---|---|---|---|
| Lỗi giao hàng, hàng chưa nằm ở kho khách | Giao nhầm mã hoặc lô, giao dư, khách từ chối nhận ngay khi xe tới | `Khả dụng` | Cất lại kho, bán tiếp. Lô vẫn được FEFO bình thường |
| Lý do thương mại, hàng đã nằm ở kho khách | Đặt dư, hạn còn ngắn hơn mức khách nhận, ngừng phân phối | `Cách ly` | QA xem hồ sơ bảo quản của khách và hạn còn lại, rồi quyết định bán lại hay hủy |
| Hư hỏng bao bì | Lon móp, hở mí, rách nhãn | `Chặn` | Hủy. Nếu nhiều lon cùng lô bị lỗi giống nhau thì QA mở non-conformance |
| Khiếu nại chất lượng | Vón cục, mùi lạ, trẻ dùng bị phản ứng | `Cách ly` | QA kiểm mẫu lưu và mẫu trả về, truy xuất ngược. Có thể dẫn tới [nhánh 4](#4-thu-hồi-do-ncc-báo-lô-vi-chất-có-vấn-đề) |

```mermaid
flowchart LR
  CASE["Yêu cầu trả / khiếu nại<br/>20.30.040.100 (nếu dùng Customer Service)"]
  RMA["CSKH: 65.20.400.175 / 65.20.400.200<br/>Lập đơn trả hàng, mã lý do, số lô"]
  RCV{"Thủ kho: 60.30.010.300<br/>Nhận hàng, đặt status theo bảng"}
  AV["Khả dụng<br/>bán tiếp"]
  Q["Cách ly"]
  BL["Chặn"]
  INSP{"QA: 65.20.400.400<br/>Kiểm hàng trả"}
  SCRAP["60.20.070.200 Hủy"]
  CN["65.20.400.675 Credit note"]
  REP["65.20.400.300 Đơn bán thay thế"]
  TRACE["70.70.030.100 Truy xuất ngược<br/>→ CAPA"]
  CASE --> RMA --> RCV
  RCV -- "lỗi giao hàng" --> AV
  RCV -- "thương mại, đã ở kho khách<br/>khiếu nại chất lượng" --> Q
  RCV -- "hư bao bì" --> BL --> SCRAP
  Q --> INSP
  INSP -- "đạt" --> AV
  INSP -- "không đạt" --> SCRAP
  INSP -- "lỗi chất lượng" --> TRACE
  RCV --> CN
  RCV --> REP
```

| Việc | Mã | Ghi chú sữa bột |
|---|---|---|
| Thiết lập luồng nhận hàng trả | 60.10.010.600 Define return order receiving flow | Mã lý do, disposition code, các status `Khả dụng` / `Cách ly` / `Chặn` theo bảng quy tắc trên |
| Ghi nhận khiếu nại | 20.30.040.100 Create a case manually for a customer complaint | Scenario này thuộc D365 Customer Service. Nếu không dùng app đó thì ghi khiếu nại ngay trên đơn trả hàng |
| Lập đơn trả hàng (RMA) | 65.20.400.175 Process item arrivals for product returns, 65.20.400.200 Create a warehouse return for items received at the warehouse | CSKH chọn mã lý do. Ghi đúng số lô khách trả, đối chiếu với lô đã giao trên packing slip |
| Nhận hàng trả vào kho | 60.30.010.300 Receive returned goods in a warehouse | Thủ kho đặt status theo bảng quy tắc. Hàng `Cách ly` và `Chặn` để ở vị trí riêng |
| Kiểm hàng trả bị cách ly | 65.20.400.400 Use quality order to inspect returned products, 65.20.400.425 Use quarantine to inspect returned products | QA kết luận. Chỉ bán lại khi lon nguyên vẹn, có hồ sơ bảo quản, và hạn còn đủ dài theo yêu cầu khách |
| Hủy hàng trả | 60.20.070.200 Scrap inventory that failed a quality test from a quality order | |
| Ghi có cho khách | 65.20.400.675 Create credit notes | Trên đơn trả hàng, disposition code quyết định ghi có, đổi hàng hay hủy |
| Gửi hàng thay thế | 65.20.400.300 Create a new sales order to replace products | Đơn mới đi lại luồng chính từ bước 6: phân bổ FEFO, soạn, giao |
| Nếu là lỗi chất lượng | 70.70.030.100 Perform a backward trace, 70.60.080.120 CAPA | Từ số lô khách trả, tìm lệnh mẻ, lô NLHH, lô NVL. Nếu lỗi có thể lan sang lô khác thì chuyển sang [nhánh 4](#4-thu-hồi-do-ncc-báo-lô-vi-chất-có-vấn-đề) |

| Thời điểm | Bút toán |
|---|---|
| Nhận hàng trả | Nợ Kho thành phẩm / Có Giá vốn (theo giá vốn lúc bán) |
| Credit note | Nợ Hàng bán bị trả lại (giảm doanh thu) / Có Phải thu |
| Hủy hàng trả | Nợ Chi phí hủy hàng / Có Kho thành phẩm |

## 4. Thu hồi do NCC báo lô vi chất có vấn đề

Đây là nhánh nặng nhất. Nó cho thấy **cái giá của giả định "NVL không QC đầu vào"**: nhà máy không tự phát hiện được lô vitamin lỗi, nên chỉ biết khi NCC báo. Lúc đó lô vitamin có thể đã đi qua NLHH, vào lon, và tới tay khách.

Ví dụ: NCC báo lô vitamin D `VD-2611` bị nhiễm. Một lô vitamin chạy qua 2 lệnh NLHH, mỗi lô NLHH chạy qua nhiều lệnh sản phẩm.

```mermaid
flowchart LR
  N["65.20.400.475<br/>NCC báo thu hồi lô VD-2611"]
  T["70.70.030.200 Truy xuất xuôi<br/>65.20.400.525 truy xuất nâng cao"]
  subgraph HIT["Phạm vi bị ảnh hưởng"]
    R1["Vitamin VD-2611 còn trong kho"]
    R2["Bao NLHH trong NLHH-STORE<br/>và bao lẻ ở xưởng"]
    R3["Lon BTP / thành phẩm trong kho"]
    R4["Lon đã giao cho khách"]
  end
  B["60.50.060.300 Chuyển tất cả sang status Chặn<br/>bỏ phân bổ khỏi đơn bán đang mở"]
  NOTI["65.20.400.550 / 65.20.400.600<br/>Báo khách"]
  RET["Nhánh 3: khách trả hàng"]
  SC["60.20.070.300 Hủy"]
  RTV["75.40.070.300 Trả vitamin cho NCC<br/>75.50.080.100 đòi bồi hoàn"]
  EV["75.30.040.300 Đánh giá NCC"]
  N --> T --> HIT
  R1 --> B
  R2 --> B
  R3 --> B
  R4 --> NOTI --> RET --> SC
  B --> SC
  B --> RTV --> EV
```

| Việc | Mã | Ghi chú sữa bột |
|---|---|---|
| Nhận thông báo thu hồi từ NCC | 65.20.400.475 Receive notice from a supplier about product recall | NCC báo số lô của họ. Lô này đã được ghi lúc nhận hàng ở bước 4 |
| Truy xuất xuôi | 70.70.030.200 Perform a forward trace, 65.20.400.525 Perform an advanced product trace | Từ lô vitamin → các lô NLHH → các lô lon → các đơn bán và khách. Đây là lý do NLHH phải có lô riêng và tiêu hao phải ghi đúng lô bao |
| Chặn mọi tồn kho bị ảnh hưởng | 60.50.060.300 Use inventory statuses to handle quarantined inventory | Gồm cả 3 loại: vitamin còn lại, bao NLHH (cả bao lẻ ở xưởng), lon trong kho. Lô bị chặn tự rơi khỏi MRP và phân bổ |
| Gỡ phân bổ của đơn đang mở | 60.40.015.300 Use Reservations | Đơn đã giữ lô bị chặn phải phân bổ lại sang lô khác. Với MTO có thể phải sản xuất lại |
| Lập danh sách khách và báo | 65.20.400.550 Export a list of customers in a product call and send to third party for notification, 65.20.400.600 Use Outlook to send notice to customers about product recalls | Danh sách lấy từ kết quả truy xuất, theo số lô trên packing slip |
| Thu hồi hàng từ khách | Như [nhánh 3](#3-khách-trả-hàng-hoặc-khiếu-nại) | Đơn trả hàng theo từng khách, credit note, không kiểm để bán lại: hủy hết |
| Hủy | 60.20.070.300 Scrap inventory | Lon, bao NLHH và vitamin còn lại nếu NCC không nhận lại |
| Trả NCC và đòi bồi hoàn | 75.40.070.300 Create a purchase order return, 75.50.080.100 Manage supplier credits | Bồi hoàn thường gồm cả chi phí thu hồi, không chỉ giá lô vitamin. Phần này theo hợp đồng |
| Đánh giá NCC | 75.30.040.300 Evaluate and review supplier recalls, 75.30.040.720 Review vendor CAPA cases | |
| Xem lại giả định không QC đầu vào | 60.30.060.200 Use an inventory status to quarantine inventory (lúc nhận hàng) | Nếu NCC hay có sự cố, có thể chuyển riêng vi chất sang "nhận vào `Cách ly`, chờ COA của NCC mới mở". Bột sữa gầy và bao bì vẫn giữ như cũ |

**Vì sao NLHH làm phạm vi thu hồi lớn hơn.** Một bao NLHH chỉ chiếm dưới 5% mỗi mẻ, nhưng một lô NLHH chạy qua nhiều mẻ sản phẩm. Vì vậy một lô vitamin có thể lan ra hàng chục lô lon. Cỡ lô NLHH càng lớn thì phạm vi thu hồi càng rộng. Đây là một lý do để giữ cỡ mẻ NLHH vừa phải (50.25.725.600), đổi lại phải chạy lệnh NLHH nhiều lần hơn.

**Nhà máy tự phát hiện** (ví dụ khiếu nại ở nhánh 3 cho thấy lỗi có hệ thống) thì bắt đầu từ 65.20.400.450 Determine a product requires a recall. Truy xuất ngược trước để tìm nguyên nhân, rồi mới truy xuất xuôi để tìm phạm vi. Các bước sau đó giống như trên.

| Thời điểm | Bút toán |
|---|---|
| Hủy tồn kho bị ảnh hưởng | Nợ Chi phí hủy hàng / Có Kho NVL, Kho thành phẩm |
| Hàng khách trả về, credit note | Như nhánh 3 |
| Trả vitamin cho NCC | Nợ Phải trả NCC (hoặc Hàng mua chưa có hóa đơn) / Có Kho NVL |
| NCC bồi hoàn chi phí thu hồi | Nợ Phải thu NCC (hoặc trừ vào Phải trả) / Có Thu nhập khác hoặc giảm chi phí |

## 5. Thu tiền không khớp hóa đơn

Ở luồng chính, ngày 25/12 NPP-HCM chuyển đúng 3.960.000.000 đ, đúng hạn, và kế toán cấn trừ toàn bộ vào INV-26-0412 ([bước 7c](milk-powder-detail/07-cash-and-trace.md#7c-thanh-toán-tháng-12)). Nhánh này gồm 4 trường hợp số tiền hoặc thời điểm nhận tiền không khớp với hóa đơn. Nhánh này không đụng tới tồn kho. Nó chỉ thay đổi công nợ 131/331, cách cấn trừ, và hạn mức tín dụng còn lại của khách.

**Trả thiếu khác trả sau.** Mua chịu 30 ngày đã là trả sau, và đó là đường suôn sẻ. Trả thiếu là tới hạn khách trả ít hơn số trên hóa đơn. Phần còn lại hoặc được trả sau (5a), hoặc khách tự trừ vì có tranh chấp, hoặc không bao giờ thu được. Vì vậy tên đúng của trường hợp hay gặp nhất là "trả một phần, phần còn lại trả sau".

| Trường hợp | Khi nào | Số tiền khách chuyển (đ) | Cấn trừ thế nào |
|---|---|---:|---|
| 5a. Trả một phần | Tới hạn 25/12 | 2.000.000.000 | Cấn trừ một phần, hóa đơn còn mở 1.960.000.000 |
| 5b. Trả trước, trả thừa | Trước khi có hóa đơn, hoặc chuyển dư | 1.188.000.000 trước, sau đó 2.812.000.000 | Tiền về trước nằm treo, cấn trừ khi có hóa đơn. Phần thừa nằm chờ |
| 5c. Chiết khấu thanh toán | Trả sớm, trước 5/12 | 3.920.400.000 | Cấn trừ đủ hóa đơn, 1% chiết khấu ghi vào chi phí tài chính |
| 5d. Bù trừ hai chiều | Khách cũng là NCC | 3.850.000.000 | Phần phải trả cho NPP-HCM được trừ vào phần phải thu |

```mermaid
flowchart LR
  INV["INV-26-0412<br/>3.960.000.000, hạn 25/12"]
  PAY{"Tiền về<br/>65.30.100.010"}
  FULL["Đủ, đúng hạn<br/>luồng chính"]
  PART["5a. Thiếu<br/>cấn trừ một phần"]
  OPEN["Còn mở 1.960.000.000<br/>quá hạn từ 26/12"]
  DISP["65.50.080.100<br/>Đánh dấu tranh chấp"]
  WO["65.30.200.100<br/>Xóa nợ"]
  PRE["5b. Về trước hóa đơn<br/>65.30.110.100"]
  OVER["5b. Thừa<br/>dư có 131"]
  REF["65.30.120.400<br/>Hoàn qua AP"]
  CD["5c. Sớm trước 5/12<br/>65.30.100.040"]
  NET["5d. Bù trừ với 331<br/>65.30.130.100"]
  INV --> PAY
  PAY -- "đủ" --> FULL
  PAY -- "thiếu" --> PART --> OPEN
  OPEN -- "khách trả nốt" --> FULL
  OPEN -- "khách không đồng ý số nợ" --> DISP
  OPEN -- "không thu được" --> WO
  PRE --> PAY
  PAY -- "thừa" --> OVER --> REF
  PAY -- "sớm" --> CD
  PAY -- "có công nợ ngược" --> NET
```

### 5a. Trả một phần, phần còn lại trả sau

Ngày 25/12, NPP-HCM chuyển 2.000.000.000 đ và hứa trả nốt 1.960.000.000 đ vào 10/1.

| # | Vai trò | Menu path | Làm gì, trường chính | Kết quả |
|---|---|---|---|---|
| 1 | TD | Accounts receivable > Payments > **Customer payment journal** (65.30.100.010) | Dòng thanh toán: Account = NPP-HCM, **Credit** = 2.000.000.000 | |
| 2 | TD | Trên dòng > **Settle transactions** (65.30.130.200) | Đánh dấu INV-26-0412, sửa **Amount to settle** = 2.000.000.000. Để nguyên số mặc định là sai: D365 sẽ đề xuất cấn trừ toàn bộ số dư hóa đơn | INV-26-0412 còn mở 1.960.000.000 |
| 3 | TD | Post | | Nợ 112 / Có 131: 2.000.000.000 |
| 4 | TD | Credit and collections > **Collections** > NPP-HCM | Ghi lời hứa trả nợ vào activity hoặc collection note, ngày 10/1 | Người phụ trách thu nợ thấy được |

Phần còn lại ảnh hưởng tới ba chỗ:

- **Tuổi nợ.** Từ 26/12, 1.960.000.000 nằm ở cột *quá hạn 1–30 ngày*.
- **Hạn mức.** Dư nợ còn 800.000.000 (đơn cũ) + 1.960.000.000 = 2.760.000.000, nên hạn mức còn trống 2.240.000.000. Đơn mới lớn hơn số này sẽ bị giữ ở checkpoint confirm.
- **Quy tắc chặn đơn.** Setup chặn đơn khi có nợ quá hạn trên 15 ngày (65.50.050.100). Nếu tới 10/1 NPP-HCM chưa trả nốt thì mọi đơn mới tạo từ ngày 10/1 đều vào hàng chờ duyệt tín dụng, kể cả đơn nhỏ.

Nếu phần còn lại không về theo hứa:

| Tình huống | Mã | Xử lý |
|---|---|---|
| Khách tự trừ vì có lý do: hàng móp, thiếu lon, khuyến mãi chưa được trả | 65.30.100.060 Manage customer deductions on payments | Ghi phần chênh lệch thành deduction, chuyển cho bán hàng hoặc CSKH xác minh. Nếu khách đúng: lập credit note theo [nhánh 3](#3-khách-trả-hàng-hoặc-khiếu-nại), rồi cấn trừ credit note với phần còn mở |
| Khách không đồng ý với số nợ | 65.50.080.100 Manually change transaction status to disputed | Hóa đơn ở trạng thái tranh chấp, tách riêng khỏi danh sách đòi nợ thông thường |
| Lệch vài nghìn đồng do phí chuyển khoản | Accounts receivable parameters > Settlement > **Maximum penny difference** | Phần lệch không vượt mức này được ghi vào tài khoản *Penny difference* khi cấn trừ. Tài khoản này khai ở General ledger > Posting setup > **Accounts for automatic transactions**, map tới 6427: Nợ 6427 / Có 131 |
| Không thu được, đủ điều kiện xóa nợ | 65.30.200.100 Write off a single transaction | Nợ 2293 (phần đã lập dự phòng), Nợ 6426 (phần chưa lập) / Có 131. Sau khi xóa vẫn theo dõi ngoài bảng ít nhất 10 năm |

### 5b. Trả trước và trả thừa

**Trả trước.** Hợp đồng yêu cầu NPP-HCM đặt cọc 30% giá trị đơn khi confirm SO-26-0412 (30% × 3.960.000.000 = 1.188.000.000). Ở Việt Nam, khi nhận tiền trước để bán hàng hóa thì chưa phải xuất hóa đơn GTGT. Hóa đơn xuất khi giao hàng, như luồng chính.

| # | Vai trò | Menu path | Làm gì, trường chính | Kết quả |
|---|---|---|---|---|
| 1 | TD | Customer payment journal (65.30.110.100) | Dòng: Account = NPP-HCM, Credit = 1.188.000.000, tick **Prepayment journal voucher**. **Posting profile** = profile trả trước, map tới 131 chi tiết "khách trả trước". Không tính thuế trên khoản trả trước | Nợ 112 / Có 131 trả trước: 1.188.000.000 |
| 2 | BH | SO-26-0412 > **Sell** > **Settle transactions** (65.30.130.300) | Đánh dấu khoản trả trước ngay trên SO | Khi post hóa đơn, D365 tự cấn trừ |
| 3 | BH | Post INV-26-0412 ngày 25/11 | Như luồng chính | Hóa đơn 3.960.000.000 được cấn trừ ngay 1.188.000.000, còn mở 2.772.000.000 |

Khoản trả trước làm giảm dư nợ, nên hạn mức lúc confirm đơn rộng hơn: 800.000.000 + 3.960.000.000 − 1.188.000.000 = 3.572.000.000. Nếu khách là khách mới hoặc đã vượt hạn mức, đặt cọc là cách mở đơn mà không cần nâng hạn mức.

**Trả thừa.** Ngày 25/12, NPP-HCM chuyển 2.812.000.000 thay vì 2.772.000.000, thừa 40.000.000. Kế toán cấn trừ đủ 2.772.000.000 vào INV-26-0412. Phần 40.000.000 còn lại nằm thành dư có trên tài khoản NPP-HCM. Có hai cách xử lý:

| Cách | Mã | Bút toán |
|---|---|---|
| Để lại, cấn trừ vào hóa đơn kế tiếp | 65.30.130.200 | Không có bút toán mới. Báo cáo tài chính trình bày khoản này ở *Người mua trả tiền trước*, không được bù trừ với 131 dư nợ của khách khác |
| Hoàn tiền | 65.30.120.400 Transfer customer credit balances to a vendor account and refund through Accounts Payable | Kỳ chạy *Reimbursement* chuyển 40.000.000 sang tài khoản NCC gắn với NPP-HCM, rồi AP chi trả như một khoản phải trả. Tổng hợp lại: Nợ 131 / Có 112: 40.000.000 |

### 5c. Chiết khấu thanh toán

Hợp đồng ghi điều khoản *1% nếu trả trong 10 ngày, còn lại trả trong 30 ngày*. Hóa đơn ngày 25/11, nên hạn hưởng chiết khấu là 5/12. NPP-HCM chuyển tiền ngày 3/12.

**Không nhầm với chiết khấu thương mại.** Chiết khấu thương mại giảm giá bán ngay trên hóa đơn, ghi vào 5211 và làm giảm VAT đầu ra. Chiết khấu thanh toán là chi phí tài chính để thu tiền sớm. Nó ghi vào 635 và **không** làm thay đổi VAT đã kê khai.

| # | Vai trò | Menu path | Làm gì, trường chính | Kết quả |
|---|---|---|---|---|
| 1 | TD | Accounts receivable > Payments setup > **Cash discounts** (65.05.090.100) | Mã `1%10`: 1%, 10 ngày. **Main account for customer discounts** = 635 | |
| 2 | TD | Khách NPP-HCM, FastTab Payment | **Cash discount** = `1%10`. Hóa đơn sẽ mang theo mã này và ngày hạn chiết khấu | INV-26-0412: hạn chiết khấu 5/12, mức 39.600.000 |
| 3 | TH | General ledger parameters > Sales tax | **Deduct cash discount before sales tax calculation** = No | Chiết khấu tính trên tổng gồm VAT và không đổi thuế, đúng như quy định ở Việt Nam |
| 4 | TD | Customer payment journal, Settle transactions (65.30.100.040) | Ngày thanh toán 3/12. D365 tự điền **Cash discount amount** = 39.600.000 vì còn trong hạn | |
| 5 | TD | Post | | Nợ 112: 3.920.400.000, Nợ 635: 39.600.000 / Có 131: 3.960.000.000. Hóa đơn **Closed** |

Nếu khách trả ngày 6/12 nhưng vẫn tự trừ 1% thì D365 không cho chiết khấu, và hóa đơn còn mở 39.600.000. Phần này quay về trường hợp 5a: hoặc đòi tiếp, hoặc người có thẩm quyền đồng ý cho hưởng và ghi tay.

**Phía mua cũng như vậy.** Nếu V-NLC cho 1% khi trả trong 10 ngày, payment proposal (75.50.090.200) có thể chọn theo **ngày hạn chiết khấu** thay vì ngày đến hạn. Trả ngày 24/11: Nợ 331 V-NLC 1.452.000.000 / Có 112 1.437.480.000, Có 515 14.520.000. Chiết khấu được hưởng là doanh thu tài chính, không giảm giá nhập kho.

### 5d. Bù trừ công nợ hai chiều

NPP-HCM vừa là khách vừa là NCC: nhà máy thuê NPP-HCM trưng bày sản phẩm ở cửa hàng tháng 11, phí 100.000.000 đ cộng VAT 10%. Hai bên ký biên bản bù trừ, nên NPP-HCM chỉ chuyển phần chênh lệch.

| # | Vai trò | Menu path | Làm gì, trường chính | Bút toán (đ) |
|---|---|---|---|---|
| 1 | AP | Tạo NCC `V-NPPHCM`. Trên khách NPP-HCM, FastTab **Miscellaneous details**, điền **Vendor account** = `V-NPPHCM` | Cần hai mã vì 131 và 331 là hai sổ riêng. Liên kết này cũng là thứ *Reimbursement* ở 5b dùng | |
| 2 | AP | Hóa đơn dịch vụ trưng bày từ NPP-HCM (invoice journal hoặc pending invoice không có PO) | Ngày 30/11 | Nợ 6418: 100.000.000, Nợ 1331: 10.000.000 / Có 331 V-NPPHCM: 110.000.000 |
| 3 | TD + AP | Biên bản đối chiếu và bù trừ công nợ, hai bên ký | Ghi rõ số hóa đơn hai bên, số tiền bù trừ 110.000.000 | |
| 4 | TD | Netting agreement (65.30.130.100) hoặc net payments (75.50.090.800). Cách thủ công: General journal, một dòng ghi Nợ 331 V-NPPHCM, dòng kia ghi Có 131 NPP-HCM, mỗi dòng cấn trừ vào hóa đơn của mình | | Nợ 331 V-NPPHCM / Có 131 NPP-HCM: 110.000.000 |
| 5 | TD | Customer payment journal ngày 25/12 | Cấn trừ phần còn lại của INV-26-0412 | Nợ 112 / Có 131: 3.850.000.000 |

Phải có biên bản bù trừ vì hai lý do. Thứ nhất, kiểm toán cần chứng từ cho bút toán Nợ 331 / Có 131. Thứ hai, VAT đầu vào 10.000.000 chỉ được khấu trừ khi hóa đơn từ 20 triệu trở lên được thanh toán không dùng tiền mặt. Bù trừ công nợ được tính là thanh toán không dùng tiền mặt nếu hợp đồng có điều khoản bù trừ và có biên bản bù trừ.

### Các trường hợp thu tiền khác không đi sâu

| Trường hợp | Mã | Ghi chú |
|---|---|---|
| Ghi thu nhầm khách, hoặc ngân hàng trả lại khoản thu | 75.50.110.200 Reverse a payment using a payment journal, 65.50.080.300 Handle NSF payments | Đảo khoản thu. Hóa đơn tự mở lại, tuổi nợ tính tiếp từ ngày hóa đơn |
| Hóa đơn bằng ngoại tệ | 90.60.060.100 Perform customer open transactions currency revaluations | Khi cấn trừ, D365 tự ghi chênh lệch tỷ giá đã thực hiện: lãi ghi Có 515, lỗ ghi Nợ 635. Cuối kỳ đánh giá lại phần còn mở ([bước 8](milk-powder-detail/08-period-close.md)) |
| Phía mua trả nhầm, phải hủy lệnh chi | 75.50.110.100 Cancel supplier payments, 75.50.120.100 Correct a payment | |

## Nhánh ngoại lệ đổi gì trong MRP

Nhánh 1 đến 4 đều tác động lên MRP qua cùng một đường: **lượng cung khả dụng giảm**. MRP không cần biết lý do. Lô bị chặn, PO bị hủy phần còn lại, hoặc lô bị hủy đều làm cung giảm, và lần chạy MRP sau sẽ sinh planned order bù (50.35.700). Việc của người lập kế hoạch là xem lại các planned order bù này trước khi firm, vì chúng thường cần làm gấp và có thể làm xáo trộn lịch sản xuất đã tối ưu (70.20.030.400).

Nhánh 5 không làm thay đổi MRP. Ảnh hưởng gián tiếp duy nhất là qua tín dụng: nếu nợ quá hạn làm đơn mới bị giữ, nhu cầu của đơn đó vẫn nằm trong MRP nhưng chưa được giao.

## Tóm tắt các nhánh

| Nhánh | Phát hiện ở | Status chặn | Kết thúc bằng | Ai chịu chi phí |
|---|---|---|---|---|
| 1. Nhận thiếu, hỏng | Cửa kho | `Chặn` (nếu đã nhận) | Trả NCC, MRP bù | NCC |
| 2. QC BTP không đạt | QC sau RAF | `Cách ly` → `Chặn` | Tái chế hoặc hủy, CAPA | Nhà máy |
| 3. Khách trả hàng | Khách | Tùy lý do: `Khả dụng`, `Cách ly` hoặc `Chặn` | Bán lại hoặc hủy, credit note | Nhà máy hoặc khách, tùy nguyên nhân |
| 4. Thu hồi do NCC | NCC báo | `Chặn` toàn phạm vi | Hủy, trả NCC, đòi bồi hoàn | NCC, theo hợp đồng |
| 5. Thu tiền không khớp | Kế toán phải thu, lúc cấn trừ | Không đụng tồn kho. Nợ quá hạn có thể chặn đơn mới | Cấn trừ một phần, hoàn tiền, chiết khấu, bù trừ hoặc xóa nợ | Nhà máy (chiết khấu, nợ xấu) |
