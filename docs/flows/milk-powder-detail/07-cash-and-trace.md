# Bước 7 chi tiết: tiền và hậu kiểm

[← Mục lục](README.md) · Tổng quan: [bước 7 ở luồng chính](../milk-powder-order-to-delivery.md#7-tiền-và-hậu-kiểm) · Trước: [bước 6](06-shipping.md) · Tiếp: [bước 8](08-period-close.md)

Bước này gồm bốn việc chạy ở các thời điểm khác nhau: **7a** ghi hóa đơn NCC (11/11, 14/11, chạy song song với bước 4–5), **7b** xuất hóa đơn bán (25/11), **7c** thanh toán (tháng 12, sau khi đã khóa sổ tháng 11), **7d** truy xuất lô (khi cần).

## Swimlane

```mermaid
sequenceDiagram
  participant NCC as NCC
  participant AP as Kế toán phải trả
  participant D365 as D365
  participant BH as Bán hàng
  participant TD as Kế toán phải thu
  participant KHG as Khách NPP-HCM
  participant NH as Ngân hàng
  NCC->>AP: Hóa đơn GTGT (11/11, 14/11)
  AP->>D365: Pending vendor invoice từ PO, khớp product receipt
  D365-->>AP: Đối chiếu 3 chiều PO – phiếu nhận – hóa đơn: khớp
  AP->>D365: Post VI-26-0601/0602/0603
  BH->>D365: Xuất hóa đơn SO-26-0412 theo packing slip (25/11)
  D365-->>KHG: Hóa đơn INV-26-0412, 3.960.000.000 đ
  Note over AP,NH: Tháng 12, sau khi khóa sổ tháng 11
  AP->>NH: Payment proposal theo ngày đến hạn (11/12, 14/12)
  KHG->>NH: Chuyển khoản 3.960.000.000 đ (25/12)
  NH-->>TD: Sổ phụ ngân hàng
  TD->>D365: Payment journal, cấn trừ vào INV-26-0412
```

## 7a. Hóa đơn NCC và đối chiếu 3 chiều

| Hóa đơn | Ngày | NCC | Khớp với | Trước thuế (đ) | VAT (đ) | Tổng (đ) |
|---|---|---|---|---:|---:|---:|
| VI-26-0601 | 11/11 | V-VICHAT | PO-26-1102 / PRC-26-2201 | 180.000.000 | 18.000.000 | 198.000.000 |
| VI-26-0602 | 14/11 | V-NLC | PO-26-1101 / PRC-26-2202 | 1.320.000.000 | 132.000.000 | 1.452.000.000 |
| VI-26-0603 | 14/11 | V-BAOBI | PO-26-1103 / PRC-26-2203 | 300.000.000 | 30.000.000 | 330.000.000 |

Bút toán mỗi hóa đơn: Nợ 331 chưa có hóa đơn (trước thuế), Nợ 1331 (VAT) / Có 331 chi tiết theo NCC (tổng). Sau 14/11: 331 chưa có hóa đơn = 0, 331 theo NCC = 1.980.000.000, 1331 = 180.000.000.

| # | Vai trò | Menu path | Làm gì, trường chính | Kết quả |
|---|---|---|---|---|
| 1 | AP | Accounts payable > Invoices > **Pending vendor invoices** > New (75.50.020.200); hoặc từ PO > Invoice > **Invoice** | **Purchase order** = PO-26-1102, **Number** = số hóa đơn NCC (ký hiệu + số), **Invoice date** = 11/11. *Default quantity for lines* = **Product receipt quantity** | Hóa đơn chờ, các dòng lấy theo số đã nhận, không theo số đặt |
| 2 | AP | Cùng hóa đơn > **Review** > **Matching details** (75.50.020.300) | Xem kết quả đối chiếu 3 chiều: đơn giá hóa đơn với PO (trong dung sai giá), số lượng hóa đơn với product receipt. Nếu lệch quá dung sai thì không post được, phải hỏi mua hàng hoặc NCC | *Matched* |
| 3 | AP | **Post** | Kiểm tổng VAT khớp số trên hóa đơn giấy hoặc hóa đơn điện tử | Vendor invoice journal. PO chuyển status **Invoiced** |

## 7b. Hóa đơn bán

| # | Vai trò | Menu path | Làm gì, trường chính | Kết quả |
|---|---|---|---|---|
| 1 | BH | SO-26-0412 > **Invoice** tab > **Generate** > **Invoice** (65.30.010.400); xuất nhiều đơn một lúc thì dùng Accounts receivable > Invoices > Invoice > Select | **Quantity** = *Packing slip* (chỉ xuất hóa đơn cho phần đã giao). Ngày 25/11 | Hóa đơn **INV-26-0412** |
| 2 | BH | Gửi hóa đơn cho khách | Phát hành hóa đơn điện tử theo quy định (nằm ngoài catalog) | |

| Bút toán khi post INV-26-0412 | Số tiền (đ) |
|---|---:|
| Đảo giá vốn tạm của packing slip: Nợ 155 / Có 632 | 1.800.000.000 |
| Giá vốn chính thức: Nợ 632 / Có 155 | 1.800.000.000 |
| Doanh thu: Nợ 131 / Có 511 | 3.600.000.000 |
| VAT đầu ra: Nợ 131 / Có 33311 | 360.000.000 |

SO chuyển sang **Invoiced**, document status **Invoice**. Dư nợ của NPP-HCM là 800.000.000 + 3.960.000.000 = 4.760.000.000, đúng con số đã kiểm hạn mức ở bước 1.

## 7c. Thanh toán (tháng 12)

Điều khoản thanh toán 30 ngày, nên mọi khoản thanh toán rơi sang tháng 12. Khi [khóa sổ tháng 11](08-period-close.md), các khoản này vẫn còn là công nợ treo.

| Ngày | Việc | Vai trò | Menu path | Bút toán (đ) |
|---|---|---|---|---|
| 11/12 | Trả V-VICHAT | AP | Accounts payable > Payments > **Vendor payment journal** > Payment proposal theo ngày đến hạn (75.50.090.200) | Nợ 331 V-VICHAT / Có 112: 198.000.000 |
| 14/12 | Trả V-NLC, V-BAOBI | AP | Như trên | Nợ 331 / Có 112: 1.452.000.000 + 330.000.000 |
| 20/12 | Nộp VAT tháng 11 | TH | General ledger > Journal entries > General journals | Nợ 33311 / Có 112: 180.000.000 (xem [bước 8](08-period-close.md)) |
| 25/12 | NPP-HCM trả tiền | TD | Accounts receivable > Payments > **Customer payment journal** (65.30.100.010). Trên dòng, **Settle transactions** chọn INV-26-0412 (65.30.130.200) | Nợ 112 / Có 131: 3.960.000.000 |

Không cấn trừ (settle) thì 131 vẫn đúng tổng số, nhưng INV-26-0412 trên sổ chi tiết vẫn hiện là chưa thu. Báo cáo tuổi nợ sẽ sai, và hạn mức tín dụng của khách không được giải phóng.

Khách trả thiếu, trả trước, trả thừa, trả sớm để hưởng chiết khấu, hoặc bù trừ với công nợ phải trả: xem [nhánh ngoại lệ 5](../milk-powder-exceptions.md#5-thu-tiền-không-khớp-hóa-đơn).

## 7d. Truy xuất lô

| Câu hỏi | Vai trò | Menu path | Làm gì | Kết quả trong ví dụ |
|---|---|---|---|---|
| Lon lô 261117A làm từ những gì? | QA | Inventory management > Inquiries and reports > Tracing > **Item tracing**, hướng **backward** (70.70.030.100) | Item = SP-800, Batch = 261117A | 261117A ← NLHH-261113-01 ← VD-2611, VM-2611, KM-2611, DHA-2611, MD-2611; ← SMP-2610A, BEO-2610B, LAC-2610C. Kèm số PO và NCC của từng lô |
| Lô vitamin D VD-2611 đã đi tới đâu? | QA | Item tracing, hướng **forward** (70.70.030.200) | Item = VIT-D3, Batch = VD-2611 | VD-2611 → NLHH-261113-01 → 261117A → SO-26-0412 → NPP-HCM, 10.000 lon |

Khi NCC báo VD-2611 có vấn đề, kết quả truy xuôi ở trên chính là phạm vi phải chặn và thu hồi. Các bước tiếp theo nằm ở [nhánh ngoại lệ 4](../milk-powder-exceptions.md#4-thu-hồi-do-ncc-báo-lô-vi-chất-có-vấn-đề).

## Trạng thái chứng từ

| Chứng từ | Trước | Sau |
|---|---|---|
| PO-26-1101/1102/1103 | Received / Product receipt | **Invoiced** / **Invoice** |
| SO-26-0412 | Delivered / Packing slip | **Invoiced** / **Invoice** |
| INV-26-0412 | | Open (chưa thu) → 25/12 **Closed** (đã settle) |
| VI-26-0601/0602/0603 | | Open → 11/12, 14/12 **Closed** |

## Kiểm tra

- Accounts payable > Vendors > V-NLC > **Transactions**: hóa đơn 1.452.000.000 còn mở tới 14/12.
- Accounts receivable > Customers > NPP-HCM > **Transactions**: INV-26-0412 còn mở. Báo cáo tuổi nợ ngày 30/11: 3.960.000.000 ở cột *chưa đến hạn*.
- INV-26-0412 > **Voucher**: đủ 4 cặp bút toán ở bảng 7b.

## Điểm dễ sai

- **Hóa đơn NCC nhập thẳng vào invoice journal, không liên kết PO.** Không có đối chiếu 3 chiều, PO mãi ở trạng thái *Received*, và 331 chưa có hóa đơn không bao giờ về 0.
- **Xuất hóa đơn bán với Quantity = All thay vì Packing slip.** Nếu chỉ giao một phần, khách bị xuất hóa đơn cả phần chưa giao.
- **Ghi thu tiền mà không cấn trừ.** Xem đoạn cuối mục 7c.
