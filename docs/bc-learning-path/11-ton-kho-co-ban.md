# Bài 11: Tồn kho cơ bản: mặt hàng, ĐVT, location, nhật ký kho, kiểm kê, chuyển kho (Inventory to deliver 60)

[← Lộ trình](README.md) · Trước: [Bài 10](10-tai-chinh-co-ban.md) · Tiếp: [Bài 12](12-mua-hang-cong-no-phai-tra.md)

## Mục tiêu

- Sau bài này bạn tạo được toàn bộ mã hàng của ví dụ xuyên suốt với đúng loại hàng, đơn vị tính cơ sở, đơn vị tính phụ, nhóm hàng và các posting group.
- Sau bài này bạn dựng location, location trung chuyển (in-transit) và **Inventory Posting Setup** để mỗi tổ hợp kho x nhóm tồn kho có tài khoản.
- Sau bài này bạn ghi tăng, giảm tồn bằng **Item Journals** và **Adjust Inventory**, kiểm kê bằng **Physical Inventory Journals** với **Calculate Inventory**.
- Sau bài này bạn chuyển hàng giữa hai kho bằng **Transfer Orders** qua kho trung chuyển, và đổi kho nhanh bằng **Item Reclass. Journals**.
- Sau bài này bạn đọc được **Item Ledger Entries**, **Items by Location**, các trang khả dụng (availability) và biết khi nào cần stockkeeping unit (SKU).

## Cần biết trước

Học xong [Bài 10](10-tai-chinh-co-ban.md): đã có Gen. Product Posting Group `NVL`, `THANHPHAM`, `HANGHOA`, VAT Product Posting Group `VAT10`, và các dòng **General Posting Setup** kể cả dòng nhóm business để trống (dùng cho điều chỉnh kho). Mã hàng, kho và tồn đầu kỳ tạo ở bài này được [Bài 12](12-mua-hang-cong-no-phai-tra.md) (mua hàng) và [Bài 13](13-ban-hang-cong-no-phai-thu.md) (bán hàng) dùng lại. Ngày nghiệp vụ trong ví dụ là tháng 11/2026.

## Khái niệm

### Mặt hàng: ba loại và những trường quyết định hạch toán

Trường **Type** trên **Item Card** có ba giá trị:

| Type | Nghĩa | Có sổ kho không | Ví dụ |
|---|---|---|---|
| *Inventory* | Hàng vật lý theo dõi tồn kho | Có `Item Ledger Entry`, tính giá vốn | SP-800, SMP, LON, NUOC-500 |
| *Non-Inventory* | Hàng vật lý nhưng không theo dõi tồn | Không tính tồn | Găng tay bảo hộ mua dùng ngay |
| *Service* | Đơn vị thời gian lao động, dịch vụ | Không | Dịch vụ kiểm nghiệm thuê ngoài |

Các trường chính (tên theo bảng `Item`):

| Trường | Vai trò | Liên hệ |
|---|---|---|
| **Base Unit of Measure** | ĐVT cơ sở, mọi sổ kho ghi theo đơn vị này | `LON`, `KG`, `CAI`, `CHAI` |
| **Sales Unit of Measure**, **Purch. Unit of Measure** | ĐVT mặc định khi bán, khi mua | `NUOC-500` bán theo `THUNG` |
| **Item Category Code** | Nhóm hàng để lọc, báo cáo, gắn thuộc tính | Trang **Item Categories**, có **Parent Category** |
| **Inventory Posting Group** | Cùng location chọn **Inventory Account** trong **Inventory Posting Setup** | ~152, 155, 156 |
| **Gen. Prod. Posting Group** | Cùng nhóm đối tác chọn tài khoản doanh thu, mua, giá vốn trong **General Posting Setup** | Bài 10 |
| **VAT Prod. Posting Group** | Thuế suất | `VAT10` |
| **Costing Method** | *FIFO*, *LIFO*, *Average*, *Specific*, *Standard*. Không đổi được khi đã có sổ kho | Bài 20 học sâu |
| **Unit Cost**, **Standard Cost**, **Unit Price** | Giá vốn đơn vị, giá chuẩn, giá bán | SP-800: chuẩn 180.000, bán 360.000 |
| **Replenishment System** | Hàng mua (*Purchase*) hay sản xuất (*Prod. Order*) | Bài 24, 25 |

**Đơn vị tính**: trang **Units of Measure** là danh mục chung; mỗi mặt hàng có trang **Item Units of Measure** (từ action **Units of Measure** trên thẻ hàng) liệt kê các ĐVT dùng được với **Qty. per Unit of Measure** quy về ĐVT cơ sở. ĐVT cơ sở luôn có hệ số 1. **Quantity Rounding Precision** làm tròn số lượng sau quy đổi.

### Location, nhóm tồn kho và Inventory Posting Setup

**Location** là kho vật lý (hoặc kho logic). Một location đặc biệt có **Use As In-Transit** bật dùng làm "hàng đang đi đường" khi chuyển kho. **Transfer Routes** định nghĩa tuyến từ kho này sang kho kia kèm kho trung chuyển, hãng vận chuyển.

**Inventory Posting Setup** là bảng tổ hợp **Location Code** x **Invt. Posting Group Code**, chỉ ra **Inventory Account** (tài khoản hàng tồn kho) và **Inventory Account (Interim)** (tài khoản tạm khi ghi giá dự kiến), cùng các tài khoản sản xuất (**WIP Account**, các tài khoản chênh lệch) học ở Bài 25. Mỗi location mới, kể cả location trung chuyển, cần đủ dòng cho mọi nhóm tồn kho sẽ đi qua nó (kinh nghiệm thực tế; *chưa kiểm trên Learn* câu chữ). Dòng **Location Code** trống dùng cho giao dịch không ghi kho.

### Nhật ký kho và sổ kho

| Công cụ | Trang | Khi dùng | Entry sinh ra |
|---|---|---|---|
| Điều chỉnh từng mặt hàng | **Item Card** > **Adjust Inventory** (trường **New Inventory** theo từng location) | Sửa nhanh một mã | `Item Ledger Entry` *Positive Adjmt.* hoặc *Negative Adjmt.* |
| Điều chỉnh nhiều dòng | **Item Journals** | Nhập tồn đầu kỳ, hủy hàng, nhập hàng không qua đơn | Như trên |
| Kiểm kê | **Physical Inventory Journals** > **Prepare** > **Calculate Inventory** | Đếm thực tế, ghi chênh lệch | `Item Ledger Entry` điều chỉnh và `Phys. Inventory Ledger Entry` |
| Đổi kho, đổi thuộc tính | **Item Reclass. Journals** (**Location Code** > **New Location Code**) | Chuyển nhanh không qua đường | Hai dòng *Transfer* |
| Chuyển kho có theo dõi đường đi | **Transfer Orders** | Hai kho xa nhau, cần chứng từ xuất và nhận | Bốn dòng *Transfer* qua kho trung chuyển |

Các loại dòng sổ kho (enum `Item Ledger Entry Type`): *Purchase*, *Sale*, *Positive Adjmt.*, *Negative Adjmt.*, *Transfer*, *Consumption*, *Output*, *Assembly Consumption*, *Assembly Output*. Mỗi `Item Ledger Entry` (số lượng) có một hoặc nhiều `Value Entry` (giá trị). Sổ kho cũng bất biến như sổ cái.

```mermaid
flowchart LR
  subgraph NM1[Kho NM1]
    A[SP-800 12.000 lon]
  end
  subgraph DD[DI-DUONG<br/>Use As In-Transit]
    B[2.000 lon đang đi]
  end
  subgraph PP[Kho PP-HCM]
    C[SP-800 2.000 lon<br/>NUOC-500, TRA-350]
  end
  A -- "Transfer Order: Post Ship" --> B
  B -- "Post Receive" --> C
  C -- "Item Reclass. Journal (24 lon)" --> A
```

## Thực hành trên Business Central

### Bài tập 1: Kho, nhóm tồn kho, tài khoản kho

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Xem thiết lập kho | Tìm (Alt+Q) "Inventory Setup" | Đọc **Automatic Cost Posting** (nên bật), **Expected Cost Posting to G/L**, **Automatic Cost Adjustment** | Biết giao dịch kho có tự lên sổ cái không |
| 2 | Nhóm tồn kho | Tìm "Inventory Posting Groups" > **New** | `NVL` (nguyên liệu, vi chất), `BAOBI` (bao bì), `BTP` (bán thành phẩm), `TP` (thành phẩm), `HH` (hàng hóa phân phối) | 5 nhóm |
| 3 | Kho nhà máy | Tìm "Locations" > **New** > **Location Card** | **Code**: `NM1`; **Name**: Kho nhà máy 1 | |
| 4 | Kho phân phối | **Locations** > **New** | `PP-HCM` Kho phân phối HCM | |
| 5 | Kho trung chuyển | **Locations** > **New** | `DI-DUONG` Hàng đi đường; bật **Use As In-Transit** | Không bán hay nhận trực tiếp vào kho này được |
| 6 | Tài khoản kho | Tìm "Inventory Posting Setup" > **New** | Với mỗi **Location Code** `NM1`, `PP-HCM`, `DI-DUONG` và trống, mỗi **Invt. Posting Group Code** trên, điền **Inventory Account** (NVL ~1521, BAOBI ~1524 hoặc 1522 theo cách công ty chia, BTP ~154, TP ~155, HH ~156) và **Inventory Account (Interim)** | 20 dòng. Số tài khoản lấy từ bảng tra ở Bài 10 |
| 7 | Tuyến chuyển | Tìm "Transfer Routes" > ô giao `NM1` (từ) x `PP-HCM` (đến) > trang **Trans. Route Spec.** | In-transit location: `DI-DUONG` | Lệnh chuyển NM1 → PP-HCM tự điền **In-Transit Code** |

### Bài tập 2: Đơn vị tính và nhóm hàng

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Danh mục ĐVT | Tìm "Units of Measure" > **New** | `LON` lon, `KG` kilogam, `CAI` cái, `THUNG` thùng, `CHAI` chai | Mã ĐVT `THUNG` trùng mã hàng `THUNG` (thùng carton) là bình thường vì khác bảng |
| 2 | Nhóm hàng | Tìm "Item Categories" > **New** > **Item Category Card** | `NGUYENLIEU`, `VICHAT`, `BAOBI`, `THANHPHAM`, `DOUONG`; tùy chọn: `VICHAT` có **Parent Category** = `NGUYENLIEU` | Thuộc tính gắn ở nhóm cha tự áp cho nhóm con |

### Bài tập 3: Tạo mã hàng của ví dụ xuyên suốt

Cách nhanh: tạo một mã mẫu cho mỗi nhóm, bấm **Save as Template** trên **Item Card**, các mã sau chọn template ở trang **Select a template for a new item**. Mọi mã có **Type** *Inventory* và **VAT Prod. Posting Group** `VAT10`.

| Mã | Tên | Base UoM | Item Category | Inventory Posting Group | Gen. Prod. Posting Group | Costing Method | Giá (đ) | Replenishment System |
|---|---|---|---|---|---|---|---|---|
| `SP-800` | Sữa bột lon 800 g | `LON` | `THANHPHAM` | `TP` | `THANHPHAM` | *Standard* | **Standard Cost** 180.000; **Unit Price** 360.000 | *Prod. Order* |
| `NLHH-01` | Premix vi chất | `KG` | `THANHPHAM` | `BTP` | `THANHPHAM` | *Standard* | **Standard Cost** 562.500 | *Prod. Order* |
| `SMP`, `BEO`, `LAC` | Bột sữa gầy, bột béo, lactose | `KG` | `NGUYENLIEU` | `NVL` | `NVL` | *Average* | **Unit Cost** 204.000 / 210.000 / 50.000 | *Purchase* |
| `VIT-D3`, `VIT-MIX`, `KHOANG`, `DHA`, `MALTO` | Vi chất và chất mang | `KG` | `VICHAT` | `NVL` | `NVL` | *Average* | 2.000.000 / 1.500.000 / 250.000 / 2.900.000 / 50.000 | *Purchase* |
| `LON`, `NAP`, `MUONG`, `NHAN`, `THUNG` | Bao bì | `CAI` | `BAOBI` | `BAOBI` | `NVL` | *Average* | 20.000 / 3.000 / 2.000 / 2.915 / 25.000 | *Purchase* |
| `NUOC-500` | Nước suối chai 500 ml | `CHAI` | `DOUONG` | `HH` | `HANGHOA` | *Average* | **Unit Cost** 3.000; **Unit Price** 4.000 | *Purchase* |
| `TRA-350` | Trà lon 350 ml | `LON` | `DOUONG` | `HH` | `HANGHOA` | *Average* | **Unit Cost** 6.000; **Unit Price** 8.000 | *Purchase* |

Sau khi tạo, thêm ĐVT phụ:

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Thùng 12 lon cho SP-800 | **Item Card** `SP-800` > **Units of Measure** > trang **Item Units of Measure** > **New** | **Code**: `THUNG`; **Qty. per Unit of Measure**: 12 | Bán được theo thùng |
| 2 | Thùng 24 chai cho nước | `NUOC-500` > **Units of Measure** | `THUNG`, 24. Trên thẻ hàng: **Sales Unit of Measure** = `THUNG` (FastTab **Invoicing**), **Purch. Unit of Measure** = `THUNG` (FastTab **Replenishment**) | Đơn bán tự lấy ĐVT thùng |
| 3 | Thùng 24 lon cho trà | `TRA-350` | `THUNG`, 24; ĐVT bán và mua = `THUNG` | |
| 4 | Thử loại *Service* | **Items** > **New** | `DV-KN` Dịch vụ kiểm nghiệm; **Type**: *Service*; **Base Unit of Measure**: một ĐVT giờ (tạo thêm nếu thiếu) | Không có tồn kho, không cần **Inventory Posting Group** |

Mặt hàng NVL đã có **Unit Cost** khởi điểm; với *Average*, giá này được tính lại sau mỗi lần nhập. Với *Standard*, giá chuẩn cố định và chênh lệch đi vào tài khoản chênh lệch (Bài 20, 25).

### Bài tập 4: Nhập tồn đầu kỳ

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Mở nhật ký | Tìm "Item Journals" | Chọn batch mặc định | |
| 2 | Tồn SP-800 tại nhà máy | Dòng mới | **Posting Date**: 01/11/2026; **Entry Type**: *Positive Adjmt.* (giá trị theo enum `Item Ledger Entry Type`); **Item No.**: `SP-800`; **Location Code**: `NM1`; **Quantity**: 12.000 | Giá tự lấy giá chuẩn 180.000, thành tiền 2.160.000.000 |
| 3 | Tồn nước tại kho phân phối | Dòng mới | *Positive Adjmt.*, `NUOC-500`, `PP-HCM`, **Quantity** 24.000 (chai) hoặc 1.000 với ĐVT `THUNG`; giá 3.000/chai | 72.000.000 |
| 4 | Xem trước và ghi sổ | **Preview Posting** > **Post** | | 2 `Item Ledger Entry` *Positive Adjmt.* |
| 5 | Trà lon bằng cách nhanh | **Item Card** `TRA-350` > **Adjust Inventory** | **New Inventory** dòng `PP-HCM`: 12.000 > **OK** | **Quantity on Hand** = 12.000. Giá theo **Unit Cost** 6.000 = 72.000.000 |

Đây là cách tạm để có hàng mà học bán. Khi triển khai thật, tồn đầu kỳ nhập kèm giá trị qua công cụ chuyển dữ liệu và một tài khoản đối ứng tạm ([Bài 36](36-trien-khai-va-du-an-tong-hop.md)). Muốn sửa giá trị tồn mà không đổi số lượng thì dùng revaluation ở Bài 20.

### Bài tập 5: Kiểm kê kho phân phối

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tính tồn sổ sách | Tìm "Physical Inventory Journals" > **Prepare** > **Calculate Inventory** | Lọc **Location** `PP-HCM`; **Posting Date** 30/11/2026; chọn có lấy cả mã tồn bằng 0 hay không | Mỗi mã một dòng, **Qty. (Phys. Inventory)** = **Qty. (Calculated)** |
| 2 | In phiếu đếm | **Home** > **Print** > trang **Physical Inventory List** | Nên in không kèm số tính toán để người đếm không nhìn số sổ sách (tên tùy chọn trên báo cáo *chưa kiểm trên Learn*) | Phiếu đếm |
| 3 | Nhập số đếm | Dòng `NUOC-500` | **Qty. (Phys. Inventory)** = **Qty. (Calculated)** trừ 48 (2 thùng vỡ) | Cột chênh lệch -48 |
| 4 | Ghi sổ | **Post** | | `Item Ledger Entry` *Negative Adjmt.* 48 chai, `Phys. Inventory Ledger Entry` |

Không bấm **Calculate Inventory** lại sau khi đã nhập số đếm, vì số tồn dự kiến có thể đã thay đổi và dẫn tới sai mức tồn kho; Learn yêu cầu giữ nguyên các dòng nhật ký đã tính ban đầu. Nếu chênh lệch do hàng ghi nhầm kho thì không sửa bằng kiểm kê mà dùng reclass hoặc lệnh chuyển kho.

### Bài tập 6: Chuyển 2.000 lon SP-800 từ nhà máy về kho phân phối

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo lệnh chuyển | Tìm "Transfer Orders" > **New** > trang **Transfer Order** | **Transfer-from Code**: `NM1`; **Transfer-to Code**: `PP-HCM`; **In-Transit Code** tự điền `DI-DUONG` từ tuyến; tắt **Direct Transfer** | |
| 2 | Dòng hàng | **Lines** | `SP-800`, **Quantity** 2.000 | |
| 3 | Chốt | **Release** (action trên lệnh chuyển *chưa kiểm trên Learn*; Learn dùng **Status** *Released* làm điều kiện post hàng loạt) | | **Status** *Released* |
| 4 | Xuất 27/11 | **Post** > *Ship* > **OK** | | Hàng nằm ở `DI-DUONG`, không khả dụng ở cả hai kho |
| 5 | Nhận 28/11 | **Post** > *Receive* > **OK** | Dòng nhận khớp dòng xuất, không sửa được | `PP-HCM` có 2.000 lon. Lệnh chuyển biến mất |
| 6 | Xuất nhầm thì sao | Trang **Posted Transfer Shipment** > **Undo Shipment** (chỉ khi chưa nhận) | | Lệnh chuyển mở lại để sửa |

Sau lệnh này `NM1` còn 10.000 lon, vừa đủ cho đơn 10.000 lon của `NPP-HCM` ở [Bài 13](13-ban-hang-cong-no-phai-thu.md).

### Bài tập 7: Đưa 2 thùng về nhà máy dán lại nhãn (reclass)

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Mở nhật ký | Tìm "Item Reclass. Journals" | | |
| 2 | Dòng đổi kho | Dòng mới | **Posting Date** 29/11/2026; **Item No.** `SP-800`; **Location Code** `PP-HCM`; **New Location Code** `NM1`; **Quantity** 24 | |
| 3 | Xem trước và ghi | **Preview Posting** > **Post** | | 2 `Item Ledger Entry` *Transfer*: -24 tại `PP-HCM`, +24 tại `NM1` |

### Bài tập 8: Đọc tồn kho và khả dụng

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tồn theo kho | **Items** > **Items by Location** | | Ma trận mã hàng x kho |
| 2 | Khả dụng theo kho | **Item Card** `SP-800` > **Item Availability by** > **Location** | | Trang **Item Availability by Location** |
| 3 | Khả dụng theo sự kiện | **Item Availability by** > **Event** | | Trang **Item Availability by Event**: tồn hiện có, cộng hàng sắp nhận, trừ nhu cầu, ra số dự kiến khả dụng theo ngày (cột **Projected Available Balance**: tồn hiện có cộng hàng sắp nhận trừ nhu cầu; chọn giá trị này để xem entry hoặc chứng từ tạo nên nó) |
| 4 | Sổ kho | Tìm "Item Ledger Entries", lọc `SP-800` | | Đủ các loại: *Positive Adjmt.*, *Sale*, *Transfer* |
| 5 | Sổ kiểm kê | **Item Card** `NUOC-500` > **Phys. Inventory Ledger Entries** | | Dòng kiểm kê 30/11 |
| 6 | Giới thiệu SKU | Tìm "Stockkeeping Units" > **New** | **Item No.** `SP-800`; **Location Code** `PP-HCM` | Trên thẻ hàng bật **Stockkeeping Unit Exists**. Thông tin trên **Stockkeeping Unit Card** ưu tiên hơn **Item Card** cho kho đó (ví dụ cách bổ sung hàng khác nhau giữa nhà máy và kho phân phối). Dùng ở Bài 24 |
| 7 | Hàng thay thế (tùy chọn) | **Item Card** `TRA-350` > **Substitutions** | Thêm một mã trà khác làm hàng thay thế (trang **Item Substitution Entry**, chọn mã thay thế ở trường **Substitute No.**) | Khi bán hết trà, người bán thấy gợi ý hàng thay thế |

## Bút toán và sổ phụ

Với **Automatic Cost Posting** bật, mỗi giao dịch kho lên sổ cái ngay. Tài khoản theo bảng thiết kế của Learn: điều chỉnh và chuyển kho ghi **Inventory** đối ứng **Inventory Adjmt.**

| Nghiệp vụ | Nợ | Có | Entry sinh ra |
|---|---|---|---|
| Tồn đầu SP-800 12.000 lon | **Inventory Account** (`NM1` x `TP`, ~155) 2.160.000.000 | **Inventory Adjmt. Account** (General Posting Setup nhóm business trống x `THANHPHAM`) 2.160.000.000 | `Item Ledger Entry` *Positive Adjmt.*, `Value Entry`, `G/L Entry` |
| Tồn đầu NUOC-500, TRA-350 | **Inventory Account** (`PP-HCM` x `HH`, ~156) 72.000.000 + 72.000.000 | **Inventory Adjmt. Account** (trống x `HANGHOA`) | Như trên |
| Kiểm kê thiếu 48 chai | **Inventory Adjmt. Account** (~632 hoặc 1381 chờ xử lý) 144.000 | ~156: 144.000 | `Item Ledger Entry` *Negative Adjmt.*, `Phys. Inventory Ledger Entry` |
| Chuyển kho (mỗi chân) | Chân nhận: **Inventory Account** kho đến; **Inventory Adjmt. Account** | Chân xuất: **Inventory Account** kho đi; **Inventory Adjmt. Account** | 4 `Item Ledger Entry` *Transfer* (NM1 -, DI-DUONG +, DI-DUONG -, PP-HCM +) |

Phần **Inventory Adjmt. Account** của hai chân chuyển kho triệt tiêu nhau. Nếu `NM1` và `PP-HCM` cùng trỏ một **Inventory Account** (155) thì sổ cái không đổi số dư, chỉ sổ kho đổi vị trí. Muốn theo dõi riêng giá trị hàng đi đường, cho `DI-DUONG` trỏ tài khoản 151 (hàng mua đang đi đường) hoặc một tài khoản con của 155.

Tồn đầu kỳ ghi Có **Inventory Adjmt. Account** chỉ là cách học; nếu đối ứng là tài khoản giá vốn thì báo cáo kết quả bị méo. Hãy đảo hoặc kết chuyển trước khi chạy báo cáo tài chính ở Bài 30.

## Kiểm tra

- **Items by Location** cuối bài: `SP-800` tại `NM1` = 12.000 - 2.000 + 24 = 10.024, tại `PP-HCM` = 1.976; `NUOC-500` tại `PP-HCM` = 24.000 - 48 = 23.952 chai. Sau khi làm thêm Bài 12 và 13 (mua NVL, bán 10.000 lon và 200 thùng nước, nhận trả 5 thùng): `SP-800` tại `NM1` = 24, `NUOC-500` = 24.000 - 4.800 + 120 - 48 = 19.272 chai, NVL tại `NM1` theo số đã mua ở Bài 12.
- **Item Ledger Entries** lọc **Location Code** `DI-DUONG`: tổng số lượng bằng 0 sau khi nhận.
- Trang **Inventory - G/L Reconciliation** (từ bài Learn về đối chiếu giá trị kho với sổ cái): không có chênh lệch giữa sổ kho (value entries) và sổ cái nếu **Automatic Cost Posting** bật. Nếu tắt, chạy **Adjust Cost - Item Entries** rồi **Post Inventory Cost to G/L**.
- Báo cáo **Inventory Valuation**: giá trị tồn theo mã, khớp số dư các tài khoản kho.

## Điểm dễ sai

- **Thiếu dòng Inventory Posting Setup cho kho trung chuyển.** Lệnh chuyển post *Ship* báo lỗi thiếu tài khoản. Mỗi location mới phải có đủ dòng cho mọi nhóm tồn kho đi qua nó.
- **Chọn sai ĐVT cơ sở.** ĐVT cơ sở không nên là đơn vị lớn (thùng) khi bạn có lúc bán lẻ từng chai; đổi ĐVT cơ sở khi đã có sổ kho rất phiền. Chọn đơn vị nhỏ nhất thường dùng.
- **Chọn Costing Method vội.** Không đổi được khi đã có `Item Ledger Entry`. Nhà máy dùng giá chuẩn cho thành phẩm, hàng phân phối thường dùng *Average* hoặc *FIFO*; quyết định trước khi nhập tồn đầu.
- **Kiểm kê để sửa hàng ghi nhầm kho.** Một kho thừa, một kho thiếu sẽ thành hai bút toán điều chỉnh có giá trị; đúng ra là reclass hoặc chuyển kho, không ảnh hưởng lãi lỗ.
- **Tính lại Calculate Inventory sau khi đã nhập số đếm**, hoặc để hàng phát sinh giữa lúc tính và lúc post. Chênh lệch sai. Khóa giao dịch kho trong lúc đếm.

## Liên hệ khi tự xây ERP

- Thiết kế `item` với `base_uom` và bảng `item_uom(item, uom, qty_per_uom)`; mọi bảng sổ kho chỉ lưu số lượng theo ĐVT cơ sở, chứng từ lưu thêm ĐVT và số lượng hiển thị.
- Tách `item_ledger_entry` (số lượng, bất biến) và `value_entry` (giá trị, có thể thêm dòng điều chỉnh về sau). Tồn kho = tổng số lượng theo `item_id`, `location_id`; không lưu cột tồn trên bảng item mà dùng view hoặc bảng tổng hợp được tính lại.
- Chuyển kho có đường đi nên mô hình bằng một location trung chuyển thật, để "hàng đang đi" xuất hiện trong mọi truy vấn tồn mà không cần logic riêng.
- Kiểm kê là chụp số sổ sách tại một thời điểm rồi ghi chênh lệch; lưu cả số tính toán và số đếm (`phys_inventory_ledger_entry`) để kiểm toán, không chỉ lưu chênh lệch.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `70.10.010.101` | Define Units of measures (UOMs), tolerances, and so on in Dynamics 365 Business Central. [70-10](../d365-bpc/70-plan-to-produce/70-10-develop-production-strategies.md) |
| `40.20.040.101` | Clone or copy a product in Dynamics 365 Business Central. [40-20](../d365-bpc/40-design-to-retire/40-20-introduce-products.md) |
| `30.25.100.505` | Create items with a type of Service in Dynamics 365 Business Central. [30-25](../d365-bpc/30-concept-to-market/30-25-manage-service-offerings.md) |
| `40.10.010.101` | Define how products are stored in the warehouse by location, zones, and so on in Dynamics 365 Business Central. [40-10](../d365-bpc/40-design-to-retire/40-10-develop-product-strategy.md) |
| `60.10.020.101` | Define warehouse locations in Dynamics 365 Business Central. [60-10](../d365-bpc/60-inventory-to-deliver/60-10-manage-warehouse-operations.md) |
| `60.10.010.201` | Define inventory counting policy in Dynamics 365 Business Central. [60-10](../d365-bpc/60-inventory-to-deliver/60-10-manage-warehouse-operations.md) |
| `60.20.040.401` | Use cycle counting journals to count inventory in Dynamics 365 Business Central. [60-20](../d365-bpc/60-inventory-to-deliver/60-20-maintain-inventory-levels.md) |
| `60.20.060.401` | Use movement journals to adjust inventory levels in Dynamics 365 Business Central. [60-20](../d365-bpc/60-inventory-to-deliver/60-20-maintain-inventory-levels.md) |
| `60.20.060.701` | Account for shrinkages in the warehouse in Dynamics 365 Business Central. [60-20](../d365-bpc/60-inventory-to-deliver/60-20-maintain-inventory-levels.md) |
| `60.20.020.301` | Transfer inventory between sites in Dynamics 365 Business Central. [60-20](../d365-bpc/60-inventory-to-deliver/60-20-maintain-inventory-levels.md) |
| `60.20.020.401` | Use transfer journals to move inventory in Dynamics 365 Business Central. [60-20](../d365-bpc/60-inventory-to-deliver/60-20-maintain-inventory-levels.md) |
| `60.30.010.401` | Receive transferred goods in a warehouse in Dynamics 365 Business Central. [60-30](../d365-bpc/60-inventory-to-deliver/60-30-process-inbound-goods.md) |
| `90.60.040.301` | Reconcile the inventory subledger to the ledger in Dynamics 365 Business Central. [90-60](../d365-bpc/90-record-to-report/90-60-close-financial-periods.md) |
| `90.70.065.401` | Inquire on inventory costs in Dynamics 365 Business Central. [90-70](../d365-bpc/90-record-to-report/90-70-analyze-financial-performance.md) |

## Câu hỏi tự kiểm tra

1. `NUOC-500` có ĐVT cơ sở `CHAI`, ĐVT `THUNG` hệ số 24. Bán 200 thùng thì sổ kho ghi số lượng bao nhiêu?
<details><summary>Đáp án</summary>-4.800 (chai). Sổ kho luôn ghi theo ĐVT cơ sở; chứng từ bán giữ thông tin 200 thùng.</details>

2. Hệ thống lấy tài khoản hàng tồn kho cho một lần nhập SMP vào `NM1` từ đâu?
<details><summary>Đáp án</summary>Từ **Inventory Posting Setup**, dòng **Location Code** `NM1` x **Invt. Posting Group Code** `NVL` (nhóm trên thẻ hàng SMP), trường **Inventory Account**.</details>

3. Khác nhau giữa **Item Reclass. Journals** và **Transfer Orders** khi đổi kho?
<details><summary>Đáp án</summary>Reclass ghi xuất và nhập cùng lúc, không có chứng từ xuất/nhận và không có hàng đi đường. Transfer order có post *Ship* và *Receive* riêng, hàng nằm ở kho trung chuyển giữa hai lần post, phù hợp khi hai kho xa nhau.</details>

4. Vì sao **Qty. (Phys. Inventory)** được điền sẵn bằng **Qty. (Calculated)**?
<details><summary>Đáp án</summary>Để người nhập chỉ sửa những dòng có chênh lệch; dòng không sửa coi như đếm khớp sổ sách và không sinh điều chỉnh.</details>

5. Một mã hàng đã có giao dịch, kế toán muốn đổi từ *Average* sang *FIFO*. Được không?
<details><summary>Đáp án</summary>Không đổi trực tiếp được khi đã có `Item Ledger Entry`. Learn khuyên: đổi số mã cũ, dùng **Copy Item** tạo mã mới (lấy lại số cũ) với phương pháp mới, chuyển tồn sang bằng assembly order, rồi bật **Blocked** cho mã cũ khi tồn về 0; học ở Bài 20.</details>

6. Muốn kho `PP-HCM` bổ sung `SP-800` bằng cách chuyển từ nhà máy, còn nhà máy thì sản xuất. Dùng gì?
<details><summary>Đáp án</summary>Stockkeeping unit `SP-800` tại `PP-HCM` với cách bổ sung riêng; thông tin trên **Stockkeeping Unit Card** ưu tiên hơn **Item Card** cho kho đó. Chi tiết ở Bài 24.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/inventory-how-register-new-items
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-setup-units-of-measure
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-categorize-items
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-setup-locations
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-setup-general
- https://learn.microsoft.com/dynamics365/business-central/finance-posting-groups
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-count-adjust-reclassify
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-transfer-between-locations
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-availability-overview
- https://learn.microsoft.com/dynamics365/business-central/inventory-how-to-set-up-stockkeeping-units
- https://learn.microsoft.com/dynamics365/business-central/suggest-item-substitutions-copilot
- https://learn.microsoft.com/dynamics365/business-central/design-details-costing-methods
- https://learn.microsoft.com/dynamics365/business-central/design-details-accounts-in-the-general-ledger
- https://learn.microsoft.com/dynamics365/business-central/finance-how-to-post-inventory-costs-to-the-general-ledger
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.item.item
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.item.inventory-posting-setup
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.location.location
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/enum/microsoft.inventory.ledger.item-ledger-entry-type
- https://learn.microsoft.com/dynamics365/business-central/design-details-changing-costing-methods
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.journal.item-journal-line
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.inventory.transfer.transfer-header
