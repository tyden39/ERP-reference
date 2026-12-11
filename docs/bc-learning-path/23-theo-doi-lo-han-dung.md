# Bài 23: Theo dõi lô, số serial, hạn dùng và truy xuất (Inventory to deliver 60)

[← Lộ trình](README.md) · Trước: [Bài 22](22-gia-ban-chiet-khau.md) · Tiếp: [Bài 24](24-hoach-dinh-cung-ung.md)

## Mục tiêu

- Sau bài này bạn thiết lập được **Item Tracking Codes** (mã theo dõi) cho nguyên liệu và thành phẩm theo lô có hạn dùng, và biết khi nào dùng serial.
- Sau bài này bạn nhập được số lô, hạn dùng khi nhận hàng và chọn lô khi xuất qua trang **Item Tracking Lines**.
- Sau bài này bạn bật được soạn hàng theo hạn gần nhất (**Pick According to FEFO**) và chặn một lô bằng **Lot No. Information Card**.
- Sau bài này bạn truy xuất được xuôi và ngược bằng trang **Item Tracing**, từ lô `SMP` của `V-NLC` tới khách `NPP-HCM`.

## Cần biết trước

Học xong [Bài 11](11-ton-kho-co-ban.md) (mặt hàng `SMP`, `BEO`, `LAC`, năm vi chất, `NLHH-01`, `SP-800`), [Bài 12](12-mua-hang-cong-no-phai-tra.md) và [Bài 13](13-ban-hang-cong-no-phai-thu.md), [Bài 20](20-gia-von-hang-ton-kho.md) (giá vốn) và [Bài 21](21-quan-ly-kho-van-hanh.md) (location `KTP` có bin, warehouse receipt, warehouse pick, warehouse shipment). Dữ liệu cần có: NCC `V-NLC`, khách `NPP-HCM`, location `NM1` và `KTP`, bạn là warehouse employee mặc định ở `KTP`. Bài này dùng một mã theo dõi chung cho nguyên liệu, bán thành phẩm và thành phẩm; [Bài 25](25-san-xuat-lap-rap.md) cần các mặt hàng này đã theo lô. Các mặt hàng đang có tồn không lô từ các bài trước sẽ được chuyển sang lô ở bài tập 1.

## Khái niệm

### Vì sao nhà máy sữa bột bắt buộc theo dõi lô

Sữa bột trẻ em là hàng chịu quản lý chặt: khi nhà cung cấp báo một lô `SMP` có vấn đề, nhà máy phải trả lời trong vài giờ "lô này đã vào những lô thành phẩm nào, đã giao cho ai". Khi khách khiếu nại một lon, phải đi ngược lại "lon này thuộc lô nào, dùng nguyên liệu lô nào". Hai chiều đó là **truy xuất xuôi** (từ nguồn tới nơi dùng) và **truy xuất ngược** (từ nơi dùng về nguồn). Thêm vào đó, mọi lô có hạn dùng nên xuất kho phải theo **FEFO** (hết hạn trước, xuất trước) và không được xuất lô đã hết hạn.

### Lô, serial, package

| Kiểu | Một số cho | Ví dụ | Trường trên entry |
|---|---|---|---|
| Lô (lot) | Một mẻ, nhiều đơn vị | `SMP-2611A` 600 kg, `261020A` 1.000 lon | **Lot No.** |
| Serial | Đúng một đơn vị | Máy chiết rót số `S/N-0001` | **Serial No.** |
| Package | Một kiện, pallet | Pallet chứa nhiều lon | **Package No.** |

Package number là chiều theo dõi thứ ba, khai trên thẻ **Package Tracking** của mã theo dõi, có **Package Specific Tracking**, **Package Warehouse Tracking**, và có ô **Package No. Filter** trên **Item Tracing**. Dãy số cho package khai ở trường **Package Nos.** trên **Inventory Setup**. Đừng nhầm với tính năng theo dõi kiện của hãng vận chuyển (trang Learn "Track packages"), vốn chỉ là mã vận đơn để khách tra cứu.

### Item Tracking Code

Trang **Item Tracking Codes**, mở thẻ **Item Tracking Code Card**. Các trường quan trọng:

| Trường | Thẻ | Ý nghĩa |
|---|---|---|
| **Lot Specific Tracking** | **Lot No.** | Lô ghi khi nhập phải đi theo hàng tới khi xuất; mọi lần xuất phải chỉ rõ lô |
| **SN Specific Tracking** | **Serial No.** | Tương tự cho serial |
| **Lot Warehouse Tracking** | **Lot No.** | Bắt buộc để gán lô trong chứng từ kho (cất, soạn) và để soạn FEFO |
| **Use Expiration Dates** | **Misc.** | Tính và theo dõi hạn dùng |
| **Require Expiration Date Entry** | **Misc.** | Bắt nhập hạn dùng trên dòng theo dõi. Trong bảng dữ liệu, trường này tên `Man. Expir. Date Entry Reqd.`; bản cũ hiển thị tên gần giống "Man. Expiration Date Entry Reqd." |
| **Strict Expiration Posting** | **Misc.** | Hạn dùng ghi lúc nhập được tôn trọng khi xuất; khi soạn chỉ lấy lô chưa hết hạn |

Ngoài ra còn các cặp trường nhập/xuất theo loại giao dịch (mua, bán, điều chỉnh, chuyển kho) quyết định **khi nào** phải nhập số, không quyết định cách áp nhập xuất.

Gán mã cho mặt hàng trên **Item Card**, thẻ **Item Tracking**: **Item Tracking Code**, **Lot Nos.** (dãy số tự sinh lô), **Serial Nos.**. Thẻ mặt hàng còn có trường **Expiration Calculation** (công thức hạn dùng, ví dụ 24 tháng); Learn mô tả trường này là công thức tính hạn dùng trên dòng item tracking, và trường bị bỏ qua nếu mã theo dõi bật **Require Expiration Date Entry**. Mã theo dõi của bài bật trường đó, nên bài này nhập hạn dùng bằng tay.

### Item Tracking Lines và Item Tracking Summary

Trên dòng chứng từ (đơn mua, đơn bán, nhật ký, transfer), mở **Line** > **Item Tracking Lines**:

- Chiều nhập: gõ **Lot No.** (lấy đúng số lô của NCC), số lượng, **Expiration Date**; hoặc **Assign Lot No.** để BC lấy số từ **Lot Nos.**. Với serial có **Assign Serial No.** và **Create Customized SN**.
- Chiều xuất: **Select Entries** (thuộc **Process**) mở danh sách lô kèm khả dụng. Chọn vào ô **Lot No.** cũng mở trang **Item Tracking Summary** với các cột **Total Quantity** (đang tồn), **Total Requested Quantity** (đã bị chứng từ khác giữ), **Current Pending Quantity** (đang nhập trên trang này, chưa lưu), **Total Available Quantity** = tồn - (đã giữ + đang nhập). Lưu ý: khả dụng theo lô chỉ tính tồn thực, không tính hàng sắp về.
- **Refresh Availability** cập nhật lại khả dụng khi để trang mở lâu.
- **Line** > **Lot No. Information Card**: thông tin thêm cho lô (mô tả, ghi chú) và ô **Blocked**.

### Chặn lô

Bật **Blocked** trên **Lot No. Information Card** thì lô đó bị loại khỏi mọi giao dịch. Ở kho có bin, lô bị chặn cũng bị trừ khỏi **Pickable Qty.** khi tạo phiếu soạn. Đây là cách đơn giản để "cách ly" một lô đang chờ kết luận chất lượng. Muốn sửa số lô, hạn dùng hay gộp lô thì dùng **Item Reclass. Journal**, không sửa trên thẻ thông tin lô.

### FEFO

Bật **Pick According to FEFO** trên location. Điều kiện theo Learn:

- Mặt hàng có mã theo dõi bật **Lot Warehouse Tracking** (hoặc SN/Package Warehouse Tracking), và đã nhập kho **có hạn dùng**.
- **Inventory Pick** chạy FEFO có hoặc không có bin; **Warehouse Pick** cần location bật **Bin Mandatory** (như `KTP`). Với **Inventory Movement** hay **Movement Worksheet**, để trống bin lấy (From Bin) thì mới áp FEFO.
- Lô chỉ định sẵn trên đơn bán được tôn trọng trước, phần còn lại xếp theo hạn. Cùng hạn thì lấy số lô nhỏ hơn. Ở kho điều hướng, FEFO chỉ áp cho bin loại PICK.

### Item Tracing

Trang **Item Tracing**: nhập **Lot No. Filter** (hoặc **Serial No. Filter**, **Package No. Filter**), tùy chọn **Item Filter**, chọn **Show Components** (*No*, *Item-tracked Only*, *All*) và **Trace Method**:

- *Origin -> Usage*: từ nơi lô vào kho đi tới nơi dùng (truy xuất xuôi, dùng khi NCC báo lô lỗi).
- *Usage -> Origin*: từ nơi dùng về nguồn (truy xuất ngược, dùng khi khách khiếu nại).

Rồi chọn **Trace**. Chỉ giao dịch đã áp (applied) mới hiện; dòng **Already Traced** đã được truy ở dòng trên, dùng **Go to Already Traced** để nhảy tới. Muốn xem mọi bản ghi liên quan (không theo trình tự) thì dùng **Find Entries** với **Search By** = *Search for item references* và nhập **Lot No.**.

```mermaid
flowchart LR
  A[Nhận SMP từ V-NLC<br/>lô SMP-2611A, HSD] --> B[Xuất SMP cho lệnh sản xuất<br/>Bài 25]
  B --> C[Nhập thành phẩm SP-800<br/>lô 261117A, HSD]
  C --> D[Soạn FEFO tại KTP]
  D --> E[Giao NPP-HCM]
  A -. Origin -> Usage .-> E
  E -. Usage -> Origin .-> A
```

## Thực hành trên Business Central

### Bài tập 1: Mã theo dõi lô có hạn dùng và chuyển tồn cũ sang lô

Các bài trước nhập kho không có lô. BC không cho xuất hàng có mã theo dõi theo lô mà thiếu số lô, nên phải "chuyển đổi" tồn cũ: xuất hết, gán mã, nhập lại đúng số lượng và giá trị với số lô. Ngoài thực tế đây là bước chuyển đổi dữ liệu khi lên hệ thống; trên sandbox làm một lần cho các mặt hàng [Bài 25](25-san-xuat-lap-rap.md) cần.

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo mã | Tìm (Alt+Q) "Item Tracking Codes" > **New** | **Code** `LOT-HSD` "Lô có hạn dùng"; bật **Lot Specific Tracking**, **Lot Warehouse Tracking**; thẻ **Misc.** bật **Use Expiration Dates**, **Require Expiration Date Entry**, **Strict Expiration Posting** | Có mã `LOT-HSD` |
| 2 | Ghi lại tồn cũ | Tìm "Item Ledger Entries", lọc **Item No.** là các mặt hàng ở bảng dưới, **Open** = Yes | Ghi số lượng còn (**Remaining Quantity**) theo từng location; với `KTP` ghi thêm bin (xem trang **Bin Contents**). Ghi **Unit Cost** hiện tại trên thẻ mặt hàng | Bảng tồn cũ, ví dụ `SP-800` tại `KTP`: `A-01-01` 200, `A-01-02` 200, `A-02-01` 400 (Bài 21) |
| 3 | Xuất hết tồn cũ | Tìm "Item Journals" | **Posting Date** 26/11/2026; mỗi dòng ở bước 2 một dòng *Negative Adjmt.* cùng location, cùng **Bin Code**, cùng số lượng; **Document No.** `CHUYENLO`. **Post** | Các mặt hàng tồn bằng 0 |
| 4 | Gán mã | **Item Card** từng mặt hàng, thẻ **Item Tracking** | **Item Tracking Code** `LOT-HSD` cho `SMP`, `BEO`, `LAC`, `VIT-D3`, `VIT-MIX`, `KHOANG`, `DHA`, `MALTO`, `NLHH-01`, `SP-800`. **Lot Nos.** để trống cho NVL (dùng số lô NCC) | Mười mặt hàng theo lô |
| 5 | Nhập lại có lô | "Item Journals" | **Posting Date** 26/11/2026; mỗi dòng ở bước 3 một dòng *Positive Adjmt.* cùng location, bin, số lượng, **Unit Cost** đã ghi (`SP-800` tự lấy 180.000); **Line** > **Item Tracking Lines**: **Lot No.** và **Expiration Date** theo bảng dưới. **Post** | Tồn và giá trị như cũ, mọi dòng có **Lot No.** |
| 6 | Bật FEFO cho KTP | **Location Card** `KTP` | Bật **Pick According to FEFO** (thẻ **Bin Policies** theo Learn) | Phiếu soạn tại `KTP` xếp lô theo hạn |

Số lô cho tồn cũ (lấy theo phiếu giao NCC `NLC-5521` của luồng sữa bột trong repo):

| Mặt hàng | **Lot No.** | **Expiration Date** |
|---|---|---|
| `SMP` | `SMP-2610A` | 31/10/2027 |
| `BEO` | `BEO-2610B` | 31/10/2027 |
| `LAC` | `LAC-2610C` | 31/10/2027 |
| `VIT-D3`, `VIT-MIX`, `KHOANG`, `DHA`, `MALTO` | `VD-2611`, `VM-2611`, `KM-2611`, `DHA-2611`, `MD-2611` | 30/11/2027 |
| `SP-800` (mọi location) | `SP-TONDAU` | 31/12/2027 |

`NLHH-01` chưa có tồn, chỉ gán mã. Nếu BC không cho gán **Item Tracking Code** vì mặt hàng còn tồn hay còn chứng từ mở (đơn mua chưa nhận hết, lệnh sản xuất của Bài 24), xử lý hoặc xóa chứng từ đó rồi gán lại; điều kiện chặn chính xác *chưa kiểm trên Learn*. Bài 25 ghi sản xuất ngày 13/11 và 17/11, trước ngày chuyển đổi 26/11; nếu BC báo không đủ tồn theo lô ở ngày đó, ghi sản xuất bằng ngày sau 26/11 (*chưa kiểm trên Learn* BC có kiểm ngày khi áp lô hay không).

### Bài tập 2: Nhận SMP hai lô từ V-NLC

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Đơn mua | "Purchase Orders" > **New** | Vendor `V-NLC`, **Posting Date** 27/11/2026; dòng `SMP`, Location `NM1`, 1000 kg, **Direct Unit Cost** 204000 | |
| 2 | Nhập lô | Dòng > **Line** > **Item Tracking Lines** | Dòng 1: **Lot No.** `SMP-2611A`, 600, **Expiration Date** 30/11/2027. Dòng 2: `SMP-2611B`, 400, **Expiration Date** 31/05/2027 | Tổng theo dõi bằng 1.000, không báo lệch |
| 3 | Ghi lô NCC | Trên dòng `SMP-2611A` > **Line** > **Lot No. Information Card** (+) | **Description** "Lô NCC, phiếu giao NLC-5522" | Có hồ sơ lô |
| 4 | Post nhận | **Post** > *Receive* | | Hai Item Ledger Entry, mỗi dòng có **Lot No.** và **Expiration Date** |
| 5 | Thử thiếu hạn dùng | Tạo đơn mua thử 10 kg, nhập lô `SMP-TEST` không ghi hạn > **Post** > *Receive* | | BC không cho hoàn tất vì **Require Expiration Date Entry** bắt nhập hạn dùng (thời điểm báo lỗi, lúc đóng trang hay lúc post, *chưa kiểm trên Learn*); xóa đơn thử |

### Bài tập 3: Lô thành phẩm SP-800 mới tại KTP

Ngoài thực tế, lô thành phẩm sinh ra khi ghi nhận sản lượng (output) của lệnh sản xuất ở [Bài 25](25-san-xuat-lap-rap.md), với số lô dạng `261117A` (ngày sản xuất và mẻ). Ở đây dùng nhật ký để có thêm một lô hạn xa hơn lô tồn cũ. Đừng dùng `261117A`, số đó để cho Bài 25.

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Nhập lô | "Item Journals" | *Positive Adjmt.*, `SP-800`, Location `KTP`, **Bin Code** `A-01-01`, 1000; **Item Tracking Lines**: **Lot No.** `261020A`, **Expiration Date** 20/10/2028 | |
| 2 | Post | **Post** | | Item Ledger Entry có lô; **Warehouse Entries** ở `A-01-01` có **Lot No.** |
| 3 | Đọc tồn theo lô | Tìm "Bin Contents", lọc `KTP`, `SP-800` | | `A-01-01` 1.200 (200 `SP-TONDAU` + 1.000 `261020A`), `A-01-02` 200, `A-02-01` 400 |

### Bài tập 4: Soạn FEFO cho NPP-HCM

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Đơn bán | "Sales Orders" > **New** | `NPP-HCM`; `SP-800`, `KTP`, 1200 lon; không chọn lô > **Release** | |
| 2 | Phiếu xuất | "Warehouse Shipments" > **New** > `KTP` > **Get Source Documents** | Chọn đơn bán | |
| 3 | Tạo phiếu soạn | **Create Pick** | | Dòng *Take* lô `SP-TONDAU` 800 (hạn 31/12/2027, gần hơn) từ ba bin, rồi `261020A` 400 từ `A-01-01` |
| 4 | Đăng ký và xuất | "Warehouse Picks" > **Register Pick**; phiếu xuất > **Post Shipment** | | Item Ledger Entry *Sale* tách theo hai lô |
| 5 | Xem khả dụng lô | Đơn bán mới 10 lon tại `KTP` > **Item Tracking Lines** > **Select Entries** | Đọc **Item Tracking Summary** | `261020A` còn 600; `SP-TONDAU` không còn tại `KTP`. Xóa đơn thử |

### Bài tập 5: Chặn lô nghi ngờ

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Chặn | Mở **Lot No. Information Card** của `SMP-2611B` (từ **Item Tracking Lines** của một dòng `SMP` > **Line**) | Bật **Blocked** | Lô bị loại khỏi giao dịch |
| 2 | Thử xuất | "Item Journals": *Negative Adjmt.* `SMP` `NM1` 10 kg, chọn lô `SMP-2611B` > **Post** | | BC từ chối vì lô bị chặn |
| 3 | Mở chặn | Tắt **Blocked**; xóa dòng nhật ký thử | | Lô dùng lại được |

### Bài tập 6: Truy xuất

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Truy xuôi lô thành phẩm | Tìm "Item Tracing" | **Lot No. Filter** `261020A`, **Trace Method** *Origin -> Usage*, **Show Components** *No* > **Trace** | Dòng nhập lô, mở rộng thấy giao hàng cho `NPP-HCM` |
| 2 | Truy ngược | Cùng trang | **Lot No. Filter** `SP-TONDAU`, *Usage -> Origin* > **Trace** | Các dòng giao hàng ở trên, dòng nhập chuyển đổi ở dưới |
| 3 | Truy xuôi lô SMP | Cùng trang | **Lot No. Filter** `SMP-2611A`, *Origin -> Usage* | Hiện phiếu nhận từ `V-NLC`; chưa có nơi dùng vì chưa sản xuất |
| 4 | Tìm mọi bản ghi | Tìm "Find Entries" | **Search By** *Search for item references*, **Lot No.** `261020A` > **Find** | Danh sách entry và chứng từ liên quan |
| 5 | Sau Bài 25 | **Lot No. Filter** `261117A`, *Usage -> Origin*, **Show Components** *Item-tracked Only* | | Lô `261117A` về `NLHH-261113-01`, các lô SMP, BEO, LAC và vi chất đã chọn ở Bài 25. Khi lô `261117A` giao cho `NPP-HCM`, truy xuôi từ lô SMP sẽ ra tới khách |

## Kiểm tra

- **Item Ledger Entries** lọc mười mặt hàng ở bài tập 1, **Open** = Yes: mọi dòng có **Lot No.** và **Expiration Date**; tổng **Remaining Quantity** bằng tồn trước chuyển đổi cộng các lần nhập sau.
- Báo cáo **Inventory Valuation** (Bài 20) cho `SMP` trước và sau ngày 26/11 không đổi giá trị: chuyển đổi chỉ đổi lô, không đổi tiền.
- **Warehouse Entries** lọc `KTP`: dòng soạn ghi lô `SP-TONDAU` trước `261020A`.
- **Item Tracing** trả về chuỗi như mô tả; nếu thiếu dòng, kiểm tra giao dịch có thật sự được áp (applied) hay chưa.

## Điểm dễ sai

- **Gán mã theo dõi khi đã có tồn không lô.** Tồn cũ không có lô, mã mới lại bắt chỉ rõ lô khi xuất, nên kẹt. Thiết kế mã theo dõi trước khi nhập kho lần đầu.
- **Tự đặt số lô nội bộ thay cho số lô NCC.** NCC thu hồi theo số lô của họ. Dùng số lô NCC làm **Lot No.**, hoặc ít nhất ghi vào **Description** của **Lot No. Information Card**.
- **Bật FEFO mà quên Lot Warehouse Tracking hoặc nhập kho không có hạn.** Phiếu soạn vẫn tạo nhưng không xếp theo hạn; với **Inventory Pick** còn không tự điền lô nếu lô thiếu hạn.
- **Dùng Blocked như công cụ hủy hàng.** Chặn chỉ cách ly; lô hết hạn vẫn nằm trong tồn và giá trị kho. Quy trình hủy hàng hết hạn với **Strict Expiration Posting** cần làm riêng (*chưa kiểm trên Learn* các bước cụ thể).
- **Chọn lô tay trên đơn bán cho mọi đơn.** Lô chỉ định trên đơn được ưu tiên trước FEFO; chọn tay tràn lan sẽ phá thứ tự hạn dùng. Chỉ chỉ định khi khách yêu cầu lô cụ thể.

## Liên hệ khi tự xây ERP

- Đưa lô, serial, package thành chiều của dòng sổ kho (cột trên ledger), không phải bảng phụ rời; khi đó tồn theo lô, truy xuất và FEFO chỉ là truy vấn trên một sổ.
- Lưu hạn dùng ngay lúc nhập và coi nó là thuộc tính của lô, không phải của dòng chứng từ; sửa hạn phải qua nghiệp vụ điều chỉnh có vết.
- Truy xuất xuôi và ngược là duyệt đồ thị qua bảng áp nhập xuất và quan hệ tiêu hao/sản lượng của lệnh sản xuất. Thiết kế MES để mỗi lần cấp phát nguyên liệu ghi lô, thì truy xuất chỉ là đệ quy SQL.
- Trạng thái "chặn" nên là cờ trên lô được kiểm ở tầng post (một chỗ), để mọi luồng (bán, chuyển, sản xuất) đều tôn trọng.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `40.10.010.201` | Define how products are tracked with lot (batch) or serial number ([40-10](../d365-bpc/40-design-to-retire/40-10-develop-product-strategy.md)) |
| `60.30.010.101` | Receive a purchase order in a warehouse ([60-30](../d365-bpc/60-inventory-to-deliver/60-30-process-inbound-goods.md)) |
| `60.20.060.501` | Adjust the Product shelf life for inventory ([60-20](../d365-bpc/60-inventory-to-deliver/60-20-maintain-inventory-levels.md)) |
| `60.20.070.101` | Scrap expired inventory using journals ([60-20](../d365-bpc/60-inventory-to-deliver/60-20-maintain-inventory-levels.md)) |
| `70.60.010.201` | Inventory blocking ([70-60](../d365-bpc/70-plan-to-produce/70-60-control-production-quality.md)) |
| `65.20.400.501` | Perform a basic product trace ([65-20](../d365-bpc/65-order-to-cash/65-20-manage-sales-orders.md)) |

## Câu hỏi tự kiểm tra

1. Khác nhau giữa **Lot Specific Tracking** và **Lot Warehouse Tracking**?
<details><summary>Đáp án</summary>**Lot Specific Tracking** bắt lô đi theo hàng từ nhập tới xuất và mọi lần xuất phải chỉ rõ lô. **Lot Warehouse Tracking** cho phép (và bắt) gán lô trong chứng từ kho như cất, soạn; nó cũng là điều kiện để soạn FEFO.</details>

2. `KTP` bật **Pick According to FEFO** nhưng phiếu soạn không xếp theo hạn. Nguyên nhân có thể?
<details><summary>Đáp án</summary>Mã theo dõi chưa bật **Lot Warehouse Tracking**, hàng nhập kho không có hạn dùng, hoặc đơn bán đã chỉ định lô sẵn (lô chỉ định được ưu tiên trước).</details>

3. NCC `V-NLC` báo lô `SMP-2611A` có vấn đề. Bạn chạy gì, với tùy chọn nào?
<details><summary>Đáp án</summary>**Item Tracing**, **Lot No. Filter** `SMP-2611A`, **Trace Method** *Origin -> Usage*, **Show Components** *Item-tracked Only* để thấy lô thành phẩm và các lần giao hàng. Đồng thời bật **Blocked** cho lô để chặn dùng tiếp.</details>

4. Trên **Item Tracking Summary**, lô có **Total Quantity** 800 nhưng **Total Available Quantity** 300. Vì sao?
<details><summary>Đáp án</summary>500 đã bị chứng từ khác giữ (**Total Requested Quantity**) hoặc đang nhập dở trên trang hiện tại (**Current Pending Quantity**).</details>

5. Khi nào dùng serial thay vì lô?
<details><summary>Đáp án</summary>Khi cần theo dõi từng đơn vị riêng, ví dụ thiết bị, máy móc có bảo hành. Sữa bột theo mẻ thì dùng lô; serial cho từng lon là quá chi tiết so với nhu cầu truy xuất.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/inventory-how-setup-item-tracking
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-work-item-tracking
- https://learn.microsoft.com/dynamics365/business-central/design-details-item-tracking-availability
- https://learn.microsoft.com/dynamics365/business-central/warehouse-picking-by-fefo
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-to-trace-item-tracked-items
- https://learn.microsoft.com/dynamics365/business-central/warehouse-how-to-pick-items-for-warehouse-shipment
- https://learn.microsoft.com/dynamics365/business-central/design-details-warehouse-setup
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.tracking.item-tracking-code
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.item.item
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.ledger.item-ledger-entry
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.warehouse.ledger.warehouse-entry
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.setup.inventory-setup
