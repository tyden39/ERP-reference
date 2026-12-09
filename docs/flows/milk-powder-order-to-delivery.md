# Luồng sữa bột: từ đơn hàng → mua NVL → sản xuất → giao hàng

Ví dụ học tập cho một nhà máy sữa bột giả định, ánh xạ từng bước sang mã trong [D365 Business Process Catalog](../d365-bpc/README.md) và [APQC PCF](../apqc-pcf/README.md). Mọi mã `xx.xx.xxx` đều có trong `d365-bpc/catalog.jsonl`; mã APQC lấy từ trường `apqc_id` của catalog.

## Bối cảnh giả định

| Hạng mục | Giả định |
|---|---|
| Sản phẩm | Sữa bột trẻ em, lon 800 g, thùng 12 lon |
| Mô hình sản xuất | Process manufacturing (công thức/formula, lệnh mẻ/batch order), không phải discrete (BOM/route) |
| Công thức 2 cấp | Cấp 1: nguyên liệu hỗn hợp (NLHH) là **premix vi chất tự trộn**, tính là **nguyên liệu** chứ không phải bán thành phẩm (trữ bằng bao, không QC) = vitamin + khoáng chất + DHA... + chất mang (maltodextrin hoặc lactose). Cấp 2: sản phẩm = bột sữa gầy + dầu thực vật / bột béo + đường lactose + **NLHH (tỷ lệ nhỏ, thường < 5%)** + lon + nắp + muỗng + nhãn + thùng carton |
| Chiến lược | Luồng chính bên dưới do đơn hàng kích hoạt (make-to-order). Bản sản xuất dự trữ nằm ở mục [Biến thể: sản xuất dự trữ](#biến-thể-sản-xuất-dự-trữ-make-to-stock) |
| Tên gọi theo trạng thái | Sản phẩm vừa sản xuất xong, nhập kho nhưng **chưa QC** gọi là **BTP** (bán thành phẩm). **QC đạt** thì gọi là **thành phẩm**, được bán. Trong D365 hai tên này là cùng một mã hàng và cùng số lô, chỉ khác inventory status: BTP = cách ly, thành phẩm = khả dụng. NLHH (premix) luôn gọi là nguyên liệu |
| Ràng buộc ngành | Theo dõi số lô hai chiều, hạn dùng, xuất kho FEFO, thành phẩm phải QC đạt trước khi bán, khách có thể đòi COA. Nguyên liệu mua vào **không QC đầu vào**: nhận xong là dùng được |

## Sơ đồ tổng thể

Bản tương tác (HTML): [milk-powder-order-to-delivery.html](milk-powder-order-to-delivery.html). Mở trực tiếp bằng trình duyệt, zoom được.

Bản chi tiết từng bước (vai trò, menu path D365, trường cần nhập, trạng thái chứng từ, swimlane, một đơn 10.000 lon chạy xuyên suốt với số lô và số tiền): [milk-powder-detail/](milk-powder-detail/README.md).

Sơ đồ dưới đây chỉ có đường suôn sẻ. Các trường hợp nhận thiếu, QC không đạt, khách trả hàng, thu hồi và thu tiền không khớp hóa đơn nằm ở [milk-powder-exceptions.md](milk-powder-exceptions.md).

```mermaid
flowchart LR
  subgraph O2C["65 Order to cash"]
    SO["65.20.025 Nhận đơn hàng"]
    CR["65.50 Kiểm tra hạn mức tín dụng"]
    INV["65.30.010 Xuất hóa đơn"]
    PAY["65.30.100 Thu tiền"]
  end
  subgraph F2P["50 Forecast to plan"]
    MRP["50.35.200 / 50.35.250 Chạy master planning"]
  end
  subgraph S2P["75 Source to pay"]
    PR["75.40.010 Đề nghị mua"]
    PO["75.40.030 Đơn mua hàng"]
    VI["75.50.020 Hóa đơn NCC"]
    VP["75.50.090 Thanh toán NCC"]
  end
  subgraph I2D["60 Inventory to deliver"]
    RCV["60.30 Nhận NVL, cất hàng"]
    PICKP["60.40.030 Cấp NVL cho lệnh NLHH"]
    STORE["60.30.030 Cất bao NLHH vào kho"]
    PICK2["60.40.030 Soạn bao NLHH + NL chính + bao bì ra xưởng"]
    PICKS["60.40.015–040 Phân bổ FEFO, soạn, đóng"]
    SHIP["60.40.060–090 Xếp xe, xác nhận giao"]
    NG["60.50.060 / 60.50.090.200 Lô không đạt: giữ cách ly, hủy hoặc tái chế"]
  end
  subgraph P2P["70 Plan to produce"]
    BO["70.20 Lệnh mẻ: firm, lập lịch, release"]
    RUNA["70.30 Lệnh NLHH: tiêu hao vi chất, báo hoàn thành (bao premix)"]
    RUN["70.30 Lệnh sản phẩm: trộn, đóng lon, nhập kho BTP"]
    QCP["70.60.020 QC BTP → thành phẩm"]
    END["70.30.070 Kết thúc lệnh, tính giá thành"]
  end
  subgraph R2R["90 Record to report"]
    GL["Sổ cái: kho, WIP, giá vốn, doanh thu, công nợ"]
    CLOSE["90.60.020 Chốt giao dịch, khóa tồn kho"]
    RECON["90.60.040 Đối chiếu sổ phụ – sổ cái"]
    FS["90.60.090 / 90.60.100 Báo cáo tài chính, khóa kỳ"]
  end

  SO --> CR --> MRP
  MRP -- planned purchase order --> PR --> PO --> RCV
  MRP -- planned batch order --> BO
  RCV -- "vi chất, chất mang" --> PICKP --> RUNA --> STORE --> PICK2 --> RUN --> QCP
  RCV -- "NL chính, bao bì" --> PICK2
  BO --> PICKP
  BO --> PICK2
  QCP -- lô đạt --> PICKS --> SHIP --> INV --> PAY
  QCP -- lô không đạt --> NG
  RUN --> END
  RCV --> VI --> VP
  VP -.-> GL
  END -.-> GL
  INV -.-> GL
  PAY -.-> GL
  GL --> CLOSE --> RECON --> FS
```

## Bước 0: Dữ liệu gốc phải có trước khi chạy luồng

Phần này thuộc **40 Design to retire** và chỉ làm một lần. Thiếu dữ liệu gốc thì MRP không tính được và lệnh mẻ không tạo được.

| Việc | Mã scenario | Ghi chú sữa bột |
|---|---|---|
| Chính sách hạn dùng | 40.10.010.700 Define shelf life policies | Hạn dùng lon 24 tháng, nguyên liệu hỗn hợp 6 tháng |
| Tự cấp số lô | 40.10.010.710 Automatically assign batch numbers | Số lô in trên đáy lon, dùng để truy xuất |
| Thuộc tính lô | 40.10.010.740 Determine batch attributes policies | Độ ẩm, đạm, vi sinh: ghi từ kết quả QC |
| Công thức nhiều cấp | 40.20.090.300 Maintain multilevel formulas | NLHH (premix) → sản phẩm |
| Hướng dẫn công việc cho hồ sơ mẻ | 40.20.090.600 Maintain work instructions on formula for batch production record | Hồ sơ mẻ là yêu cầu bắt buộc của ngành thực phẩm |
| Tính giá thành chuẩn theo công thức | 40.50.300.220 Perform cost rollup calculations for formulas | Ra giá vốn chuẩn của 1 lon |
| Nhà cung cấp, hợp đồng giá | 75.30.020 Onboard new suppliers, 75.35.060 Contract suppliers for goods | Bột sữa gầy nhập khẩu thường mua theo hợp đồng khung |
| Lịch tài chính, kỳ kế toán | 90.10.020.100 Create fiscal calendars with monthly periods | Kỳ theo tháng. Bước 8 khóa sổ theo các kỳ này |
| Gắn tài khoản cho chứng từ | 90.10.035.410 Define posting profiles | Item group của từng nhóm vật tư trỏ về 1521–1524, NLHH về 1523; tài khoản WIP của lệnh sản xuất về 154; xem [Chứng từ và bút toán dọc luồng](#chứng-từ-và-bút-toán-dọc-luồng) |
| Dimension công đoạn cho 154 | 90.10.040.700 Create custom financial dimensions | Hai giá trị: NLHH, sản phẩm. Gán tự động theo lệnh, không để người dùng nhập |

## Bước 1–8: Luồng giao dịch và khóa sổ

### 1. Nhận đơn hàng (65 Order to cash)

| Việc | Mã | APQC |
|---|---|---|
| Tạo đơn bán (nhập tay, từ báo giá, hoặc từ hợp đồng khung của nhà phân phối) | 65.20.025.250, 65.20.025.125, 65.20.025.175 | 3.5.4 |
| Kiểm tra hạn mức tín dụng, giữ đơn nếu vượt | 65.50.060, 65.50.050 Manage customer holds | 9.2.1.5 |

Đơn bán là **nhu cầu**. Hệ thống chưa giữ hàng ngay mà đưa nhu cầu này vào MRP cùng với dự báo.

### 2. Lập kế hoạch (50 Forecast to plan)

| Việc | Mã | APQC |
|---|---|---|
| Chạy master planning, sinh **planned batch order** cho NLHH (premix) và sản phẩm | 50.35.250.100 Use planned production orders to plan production | |
| Cùng lần chạy, sinh **planned purchase order** cho NVL và bao bì thiếu | 50.35.200.920 Use planned purchase order to plan purchases | 4.1.2.1 |
| Điều chỉnh khi có tín hiệu thay đổi (đổi ngày, đổi số lượng) | 50.35.700.200, 50.35.700.300 | 4.3.1 |

MRP bung công thức 2 cấp. Ví dụ, 10.000 lon cần khoảng 8.000 kg bột, chia ra NLHH và các nguyên liệu khác theo tỷ lệ công thức, cộng 10.000 lon rỗng và 834 thùng; từ đó trừ đi tồn kho khả dụng (chỉ tính lô còn hạn) để ra lượng cần mua. Đây là chỗ đơn hàng "chạm" tới mua hàng.

### 3. Mua NVL và bao bì (75 Source to pay)

| Việc | Mã | APQC |
|---|---|---|
| Firm planned PO thành đề nghị mua hoặc PO | 75.40.010.100 Manage purchase requisition, 75.40.030.800 Create purchase order from requisition | 4.2.3 |
| Gom nhu cầu nhiều nhà máy hoặc nhiều đợt | 75.40.080.100 Use demand consolidation | 4.2.3 |
| Đặt hàng theo hợp đồng khung (bột sữa gầy nhập khẩu) | 75.40.030.700 Create purchase order from purchase agreement | 4.2.3 |
| Theo dõi đơn mua còn mở, nhắc NCC | 75.40.050 Manage open purchases | 4.2.3 |

### 4. Nhận hàng (60 Inventory to deliver)

Nguyên liệu không có QC đầu vào. Lô nhận xong ở trạng thái khả dụng, MRP và sản xuất dùng được ngay; không có bước cách ly, quality order hay xử lý lô đạt/không đạt.

| Việc | Mã | Ghi chú sữa bột |
|---|---|---|
| Nhận hàng theo PO tại kho | 60.30.010.100 Receive a purchase order in a warehouse | Ghi số lô và hạn dùng của NCC |
| Cất hàng vào vị trí | 60.30.030.100 Receive stocked products | |

### 5. Sản xuất (70 Plan to produce)

| Việc | Mã | Ghi chú sữa bột |
|---|---|---|
| Firm planned batch order | 70.20.020.600 Firm planned production or batch orders | Hai lệnh: lệnh NLHH trước (bỏ qua nếu kho còn đủ bao NLHH), lệnh sản phẩm sau. Chi tiết NLHH ở [mục riêng](#sản-xuất-nguyên-liệu-hỗn-hợp-nlhh) |
| Lập lịch, sắp thứ tự để giảm vệ sinh chuyển đổi | 70.20.030.300, 70.20.030.400 Optimize production sequence and plan change overs | Chạy dòng không dị ứng trước, dòng có dị ứng sau |
| Release lệnh xuống xưởng và kho | 70.20.040.100 Automatically release production to the warehouse | Sinh công việc soạn NVL |
| **5a. Lệnh NLHH:** soạn vi chất ra xưởng, cân chia | 60.40.030.400 Pick items to the production floor, 70.30.030.450 Pick dispensed production material | Vitamin, khoáng, DHA, chất mang. Vi chất dùng lượng rất nhỏ nên phải cân chính xác theo mẻ ở bước này |
| 5a. Bắt đầu, tiêu hao NVL | 70.30.010.300, 70.30.030.400 (picking list journal) | Ghi lô NVL đã dùng |
| 5a. Báo hoàn thành NLHH, cất bao vào kho | 70.30.050.200 RAF journal, 60.30.030 Put away received goods | NLHH là nguyên liệu, không QC: lô khả dụng ngay. Bao vào `NLHH-STORE` |
| **5b. Lệnh sản phẩm:** soạn bao NLHH + NL chính + bao bì ra xưởng | 60.40.030.400 Pick items to the production floor | Bao NLHH xuất theo FEFO. NL chính: bột sữa gầy, dầu/bột béo, lactose |
| 5b. Bắt đầu, tiêu hao nguyên liệu | 70.30.010.300, 70.30.030.400 hoặc 70.30.030.500 (quét bằng thiết bị cầm tay) | Ghi đúng lô bao NLHH và lô NL khác → lô BTP, phục vụ truy xuất. Số lô này giữ nguyên khi BTP thành thành phẩm |
| 5b. Báo hoàn thành, nhập kho BTP | 70.30.050.200 Record production output through RAF journal, 70.60.010.300 Use an inventory status to record the production outcome | Lô BTP sinh ra ở trạng thái cách ly, chưa được bán, MRP và phân bổ không tính tới |
| QC BTP, ghi thuộc tính lô | 70.60.020.800 Test the output of a production, 70.60.020.300 Record batch attributes | Đạt thì đổi trạng thái sang khả dụng: BTP trở thành **thành phẩm**, được bán. Không đạt: xem [nhánh QC không đạt](milk-powder-exceptions.md#2-qc-btp-không-đạt) |
| QC BTP không đạt | 60.50.060.300 Use inventory statuses to handle quarantined inventory, 60.50.090.200 Scrap inventory that failed a quality test from a quality order | Lô giữ nguyên trạng thái cách ly cho tới khi QC quyết định: hủy, hoặc tái chế nếu được phép. Đơn bán theo đơn (MTO) vẫn thiếu hàng, nên lần chạy MRP sau sẽ sinh lệnh mẻ bù |
| Kết thúc lệnh, tính giá thành thực tế | 70.30.070.300 End product and record actual costs | Chênh lệch so với giá chuẩn ở bước 0 được ghi thành variance |

### 6. Giao hàng (60 Inventory to deliver)

| Việc | Mã | Ghi chú sữa bột |
|---|---|---|
| Phân bổ tồn kho cho đơn | 65.20.600.100 Automatically allocate inventory to orders, 60.40.015.300 Use Reservations | Giữ theo FEFO, chặn lô còn hạn ngắn hơn mức khách yêu cầu |
| Release đơn ra kho, gom wave | 60.40.020, 60.40.025 | |
| Soạn hàng bằng thiết bị cầm tay | 60.40.030.800 Use the warehouse mobile device to automatically direct users for picking | Máy quét buộc quét số lô |
| Đóng gói, in chứng từ, COA theo khách | 60.40.040, 60.40.050, 60.50.040.440 Update customer-specific COA requirements | |
| Lập tải, điều xe | 60.60.010 Plan loads, 60.60.030 Route loads | |
| Xếp xe, xác nhận xuất, ghi nhận đã giao | 60.40.060, 60.40.090.100 Confirm a shipment, 60.40.090.200 Record proof of delivery | |

### 7. Tiền và hậu kiểm

| Việc | Mã | APQC |
|---|---|---|
| Xuất hóa đơn bán | 65.30.010.400 Invoice sales orders | 9.2.2 |
| Thu tiền, cấn trừ công nợ | 65.30.100, 65.30.130 | 9.2.3.2 |
| Ghi hóa đơn NCC, đối chiếu 3 chiều PO – phiếu nhận – hóa đơn | 75.50.020 Process supplier invoices | 9.6.1.3 |
| Thanh toán NCC | 75.50.090 Issue and settle supplier payments | 9.6.1.8 |
| Truy xuất lô khi có khiếu nại hoặc thu hồi | 70.70.030.100 backward trace, 70.70.030.200 forward trace | 4.3.2.5 |

### 8. Khóa sổ cuối kỳ (90 Record to report)

Bước 1–7 chạy theo từng đơn, còn bước 8 chạy **một lần mỗi kỳ** (thường là cuối tháng) và gom mọi giao dịch của kỳ đó. Mọi bút toán ở mục [Chứng từ và bút toán dọc luồng](#chứng-từ-và-bút-toán-dọc-luồng) đều đã tự ghi vào sổ cái lúc phát sinh. Bước 8 không ghi lại các bút toán đó mà làm ba việc: chốt hết giao dịch còn dở, đối chiếu xem sổ cái có khớp với sổ phụ không, rồi khóa kỳ để không ai ghi lùi được nữa. Làm theo thứ tự dưới đây, vì bước sau dùng kết quả của bước trước.

| Việc | Mã | APQC | Ghi chú sữa bột |
|---|---|---|---|
| Kết thúc các lệnh mẻ đã báo hoàn thành | 90.60.020.100 Finalize and end production | 9.3.2.8 | Cả lệnh NLHH và lệnh sản phẩm. Lệnh chưa kết thúc thì WIP còn treo trên sổ cái và variance chưa được ghi |
| Chốt mua hàng, công nợ phải trả | 90.60.020.300 Finalize purchases and AP | 9.3.2.8 | Hóa đơn NCC đã nhận phải được ghi sổ trong kỳ |
| Rà hàng đã nhận nhưng chưa có hóa đơn | 90.50.060.400 Payables accruals | 9.3.2 | Bột sữa gầy nhập khẩu thường về trước hóa đơn. Nếu đã bật ghi sổ vật lý ở phiếu nhận thì số này đã nằm trên tài khoản hàng mua chưa có hóa đơn, chỉ cần rà. Nếu không bật thì phải trích trước |
| Chốt bán hàng, công nợ phải thu | 90.60.020.400 Finalize sales and AR | 9.3.2.8 | Lô đã giao (có packing slip) phải được xuất hóa đơn trong kỳ, nếu không doanh thu và giá vốn rơi sang kỳ sau |
| Đánh giá lại ngoại tệ | 90.60.060.200 Perform vendor open transactions currency revaluation, 90.60.060.400 Perform main account (GL) currency revaluation | 9.3.2.8 | Công nợ NCC bột sữa gầy nhập khẩu thường bằng USD hoặc EUR |
| Khóa tồn kho (inventory close) | 90.60.020.500 Finalize and close inventory | 9.3.2.8 | Kết toán các giao dịch xuất với giao dịch nhập của kỳ. Vì dùng giá chuẩn (bước 0), chênh lệch đã ghi lúc kết thúc lệnh nên điều chỉnh ở đây thường nhỏ. Sau khi khóa, không ghi lùi giao dịch kho vào kỳ cũ được nữa |
| Đối chiếu sổ phụ với sổ cái | 90.60.040.300 inventory, 90.60.040.400 production, 90.60.040.200 AP, 90.60.040.100 AR | 9.3.2.5 | WIP của các lệnh đã kết thúc phải về 0. 154 của từng công đoạn (NLHH, sản phẩm) phải khớp WIP của các lệnh còn dở. 1521–1524 phải bằng giá trị tồn của từng nhóm trong sổ phụ kho, 1523 là tồn bao NLHH. 155 phải bằng giá trị lô BTP cộng thành phẩm, vì hai trạng thái này cùng mã hàng nên cùng tài khoản |
| Tìm và sửa chênh lệch | 90.70.120.100 Use the Accounting source explorer, 90.50.050.100 Create a reversing entry | 9.3.4, 9.3.2 | Lần từ số dư sổ cái về từng chứng từ: phiếu nhận, picking list, RAF, packing slip |
| Kê khai và kết chuyển thuế GTGT | 90.50.090.100 Analyze and settle taxes | 9.9.2 | Khấu trừ 1331 vào 33311, phần còn lại nộp hoặc chuyển kỳ sau. NLHH tự sản xuất không có VAT đầu vào |
| Phân tích giá thành | 90.70.065.500 Use the cost management workspace to analyze inventory costs, 90.70.065.300 Use the cost control workspace | 9.3.4 | Xem variance theo từng lệnh: hao hụt vi chất ở lệnh NLHH, hao hụt bột và lon hỏng ở lệnh sản phẩm, lô hủy do QC không đạt |
| Lập báo cáo tài chính | 90.60.090.300 Design financial statements using Financial Reporter, 90.60.090.700 Run a financial statement report ad hoc | 9.3.2.8 | |
| Khóa kỳ | 90.60.100.300 Put a period on hold, 90.60.100.100 Close periods | 9.3.4.7 | Tạm giữ kỳ (on hold) trong lúc đối chiếu, xong mới khóa hẳn |
| Đổi giá chuẩn cho kỳ mới (khi cần) | 90.50.048.100 Activate new standard costs and revalue on hand inventory | 9.1.2.1 | Khi giá bột sữa gầy nhập khẩu thay đổi: chạy lại cost rollup (40.50.300.220), kích hoạt giá mới từ đầu kỳ. Hệ thống tự đánh giá lại tồn kho đang có |

## Chứng từ và bút toán dọc luồng

Bảng dưới đây dùng số hiệu tài khoản theo chế độ kế toán Việt Nam và chỉ tính phần nguyên vật liệu, chưa có nhân công (622) và chi phí sản xuất chung (627). D365 không có sẵn các số hiệu này: chứng từ nào ghi vào tài khoản nào là do posting profile và thiết lập posting của item group quyết định (xem [bước 0](#bước-0-dữ-liệu-gốc-phải-có-trước-khi-chạy-luồng)).

**Cách tách tài khoản**

- **152 tách tài khoản cấp 2 theo nhóm vật tư**: 1521 NL chính (bột sữa gầy, dầu/bột béo, lactose), 1522 vi chất và chất mang, 1523 NLHH, 1524 bao bì. Lý do: NLHH là hàng tự sản xuất, không có VAT đầu vào, không có NCC, nên phải nằm riêng để không lẫn với hàng mua ngoài; vòng 152 → 154 → 152 của NLHH cũng hiện rõ trên 1523 thay vì làm đội số phát sinh của cả 152. Chi tiết theo mã hàng và lô đã có trong sổ phụ kho, không mở thêm tài khoản cho từng mã.
- **154 giữ một tài khoản, tách theo dimension "công đoạn"**: NLHH và sản phẩm. Chi tiết theo từng lệnh đã có trong sổ phụ sản xuất (70.70.010.200 Analyze WIP). Dimension phải được gán tự động trên lệnh, nếu để người dùng tự nhập thì số dư theo công đoạn sẽ sai.

**Ví dụ số tiền** (triệu đồng, VAT 10%, giá thực tế bằng giá chuẩn nên không có chênh lệch): mua 22 NL chính, 3 vi chất và chất mang, 5 bao bì; bán toàn bộ lô với giá 60.

| Thời điểm | Chứng từ D365 | Bút toán | Số tiền ví dụ |
|---|---|---|---|
| Nhận NVL | Product receipt | Nợ 1521, 1522, 1524 / Có 331 (chi tiết "hàng về chưa có hóa đơn", ghi theo giá tạm tính, nếu bật ghi sổ vật lý) | 22 + 3 + 5 = 30 |
| Hóa đơn NCC | Vendor invoice | Nợ 331 (chưa có hóa đơn) 30, Nợ 1331 3 / Có 331 (theo NCC) 33 | 33 |
| Thanh toán NCC | Payment journal | Nợ 331 / Có 112 | 33 |
| Tiêu hao vi chất (lệnh NLHH) | Picking list journal | Nợ 154 (công đoạn NLHH) / Có 1522 | 3 |
| Báo hoàn thành NLHH, bao khả dụng ngay | RAF journal | Nợ 1523 / Có 154 (công đoạn NLHH). NLHH là nguyên liệu nên vào 152, không vào 155 | 3 |
| Tiêu hao nguyên liệu (lệnh sản phẩm) | Picking list journal | Nợ 154 (công đoạn sản phẩm) / Có 1523 3, 1521 22, 1524 5 | 30 |
| Báo hoàn thành sản phẩm, BTP ở trạng thái cách ly | RAF journal | Nợ 155 / Có 154 (công đoạn sản phẩm) | 30 |
| QC BTP đạt, BTP thành thành phẩm | Đổi inventory status | Không có bút toán: cùng mã hàng, cùng giá trị | 0 |
| QC BTP không đạt, hủy lô | Scrap từ quality order | Nợ 632 / Có 155 (hao hụt sau khi trừ phần được bồi thường) | không xảy ra trong ví dụ |
| Kết thúc lệnh (cả lệnh NLHH và lệnh sản phẩm) | End production | Chênh lệch giá thành, thường map về 632 | 0 |
| Xác nhận giao | Packing slip | Có thể ghi giá vốn tạm (Nợ 632 / Có 155), đảo lại khi có hóa đơn | |
| Hóa đơn bán | Customer invoice | Nợ 131 66 / Có 511 60, Có 33311 6; Nợ 632 / Có 155 30 | 66 và 30 |
| Thu tiền | Payment journal | Nợ 112 / Có 131 | 66 |
| Khấu trừ VAT cuối kỳ (bước 8) | Settle taxes | Nợ 33311 / Có 1331 | 3 |
| Nộp VAT còn phải nộp | Payment journal | Nợ 33311 / Có 112 | 3 |

**Số dư sau khi chạy hết luồng.** 1521, 1522, 1523, 1524 và 154 của cả hai công đoạn đều về 0; 155, 131, 331, 1331 và 33311 cũng về 0. Tiền 112 tăng 66 − 33 − 3 = 30, đúng bằng lãi gộp 60 − 30 trên sổ (511 và 632, kết chuyển sang 911 khi khóa sổ). Trong thực tế số dư không về 0 như vậy, vì luôn còn hàng tồn, lệnh dở dang và công nợ chưa thanh toán. Bước 8 đối chiếu chính những số dư còn lại đó.

Các bút toán này tự ghi vào sổ cái ngay lúc chứng từ được ghi sổ. Cuối kỳ, [bước 8](#8-khóa-sổ-cuối-kỳ-90-record-to-report) chốt, đối chiếu và khóa chúng.

## Điểm chạm giữa các end-to-end

| Từ | Sang | Thứ được truyền |
|---|---|---|
| 65 Order to cash | 50 Forecast to plan | Dòng đơn bán là nhu cầu |
| 50 Forecast to plan | 75 Source to pay | Planned purchase order |
| 50 Forecast to plan | 70 Plan to produce | Planned batch order |
| 75 Source to pay | 60 Inventory to deliver | PO là cơ sở để nhận hàng |
| 60 Inventory to deliver | 75 Source to pay | Phiếu nhận hàng (product receipt), căn cứ đối chiếu 3 chiều với hóa đơn NCC |
| 60 Inventory to deliver | 70 Plan to produce | Lô NVL đã nhận, công việc soạn NVL |
| 70 Plan to produce | 60 Inventory to deliver | Lô thành phẩm đã QC đạt |
| 60 Inventory to deliver | 65 Order to cash | Packing slip, là căn cứ xuất hóa đơn |
| 60 Inventory to deliver | 90 Record to report | Giao dịch kho: phiếu nhận, picking list, RAF, packing slip, hủy lô |
| 70 Plan to produce | 90 Record to report | WIP và variance khi kết thúc lệnh |
| 75 Source to pay | 90 Record to report | Hóa đơn NCC, thanh toán, công nợ ngoại tệ |
| 65 Order to cash | 90 Record to report | Hóa đơn bán, thu tiền |

## Biến thể: sản xuất dự trữ (make-to-stock)

Luồng ở trên do đơn hàng kích hoạt (make-to-order): có đơn bán thì MRP mới sinh lệnh mẻ và đơn mua. Với sản xuất dự trữ, **đơn hàng không kích hoạt sản xuất**. Kho thành phẩm đứng giữa và tách luồng thành hai vòng chạy độc lập:

- **Vòng cung (chạy theo lịch, ví dụ hằng tuần):** dự báo → kế hoạch → mua NVL → sản xuất → nhập kho BTP → QC đạt thành thành phẩm.
- **Vòng cầu (chạy theo từng đơn):** đơn bán → lấy hàng có sẵn trong kho → giao → hóa đơn.

```mermaid
flowchart LR
  subgraph SUPPLY["Vòng cung: chạy theo lịch"]
    FC["50.25.600 / 50.25.625 Dự báo bán hàng"]
    SOP["50.25.650 / 50.25.750 S&OP: chốt số dự báo, cân cung cầu"]
    COV["50.25.725.300 Item coverage: tồn an toàn, min/max"]
    MRP2["50.35.250 / 50.35.200 Master planning"]
    BUY["75.40 Mua NVL"]
    MAKE["70.20–70.60 Sản xuất + QC"]
  end
  FG[("Kho thành phẩm đã QC đạt")]
  subgraph DEMAND["Vòng cầu: chạy theo đơn"]
    SO2["65.20.025 Đơn bán"]
    ALLOC["65.20.600 Phân bổ từ tồn kho, FEFO"]
    SHIP2["60.40 Soạn, giao"]
    INV2["65.30.010 Hóa đơn"]
  end
  FC --> SOP --> COV --> MRP2
  MRP2 -- planned purchase order --> BUY --> MAKE
  MRP2 -- planned batch order --> MAKE
  MAKE --> FG
  SO2 --> ALLOC
  FG --> ALLOC --> SHIP2 --> INV2
  SO2 -. "đơn bán trừ dần vào dự báo" .-> MRP2
  FG -. "tồn kho thực tế" .-> MRP2
```

### Những gì thay đổi so với luồng theo đơn

| Bước | Theo đơn (MTO) | Dự trữ (MTS) |
|---|---|---|
| Nguồn nhu cầu cho MRP | Dòng đơn bán | Dự báo, cộng phần tồn an toàn còn thiếu |
| Bước mới phải làm | — | Lập dự báo (50.25.600.100 Automatically generate a statistical forecast hoặc 50.25.625.500 dùng app Demand planning), chốt số qua S&OP (50.25.650, 50.25.750.200) |
| Dữ liệu gốc thêm | — | Item coverage cho từng mã (50.25.725.300 Define item coverage): tồn an toàn, min/max, nhóm coverage theo kỳ. Cỡ mẻ chuẩn (50.25.725.600 Establish default, min, and max production quantities) |
| Khi nhận đơn bán | Kích hoạt MRP | Chỉ phân bổ hàng có sẵn (65.20.600.100). Trong MRP, đơn bán **trừ dần vào dự báo** để không bị tính trùng (cơ chế forecast reduction của D365) |
| Lệnh mẻ | Gắn với một đơn bán cụ thể | Không gắn đơn nào, cỡ mẻ tối ưu cho dây chuyền |
| Thời gian giao cho khách | Gồm cả lead time mua và sản xuất | Chỉ còn thời gian soạn và giao |
| Rủi ro chính | Giao chậm | Tồn kho nhiều, vốn đọng, hàng **hết hạn** |

### Đặc thù khi sữa bột sản xuất dự trữ

- **Hạn dùng là giới hạn trên của tồn kho.** Nếu khách hoặc nhà phân phối chỉ nhận lô còn ≥ 18 tháng, thì với hạn 24 tháng, hàng chỉ "bán được" trong 6 tháng đầu. Tồn an toàn phải tính theo cửa sổ đó, không phải theo toàn bộ hạn dùng. Thường dùng thêm 50.25.800.100 Project inventory levels để xem trước tồn kho tương lai.
- **Hàng hết hạn phải được xử lý trong luồng:** 60.50.040.300 Inspect expired inventory, 60.20.060.500 Adjust the Product shelf life for inventory (gia hạn nếu QC cho phép), 60.20.070.100 Scrap expired inventory using journals.
- **Thường trộn cả hai mô hình theo từng cấp.** Bột sữa gầy nhập khẩu có lead time 2–3 tháng nên luôn mua dự trữ theo tồn an toàn. Nguyên liệu hỗn hợp có thể sản xuất dự trữ. Bước đóng lon có thể làm theo đơn nếu mỗi nhà phân phối cần nhãn riêng. Trong D365, mỗi mã hàng có item coverage riêng, nên trong cùng một công thức có thể có cấp chạy theo dự báo và cấp chạy theo đơn.
- **Các bước 3–8 ở trên giữ nguyên**: mua, nhận hàng, sản xuất, giao, hóa đơn, khóa sổ. Chỉ có điểm kích hoạt ở bước 1–2 là thay đổi.

## Sản xuất nguyên liệu hỗn hợp (NLHH)

Giả định đã chốt cho phần này:

- **NLHH là premix vi chất do nhà máy tự trộn:** vitamin, khoáng chất, DHA... trộn với chất mang (maltodextrin hoặc lactose). Nhà máy mua từng loại vi chất về tự trộn, không mua premix trộn sẵn.
- **NLHH chỉ là một trong các nguyên liệu** của sản phẩm, và chiếm tỷ lệ nhỏ (thường < 5%). Lệnh mẻ sản phẩm cần NLHH, cộng thêm nguyên liệu chính (bột sữa gầy, dầu/bột béo, lactose) và bao bì.
- **NLHH được trữ bằng bao.** Mỗi lệnh mẻ NLHH ra một lô, gồm nhiều bao.
- **NLHH là nguyên liệu, không phải bán thành phẩm.** Nó vẫn có công thức và lệnh mẻ riêng, nhưng được quản lý và gọi tên như nguyên liệu.
- **NLHH không cần QC.** Báo hoàn thành xong là dùng được ngay.
- **NLHH luôn vào kho trước.** Kể cả khi lệnh sản phẩm sắp chạy ngay, bao NLHH vẫn được cất vào kho `NLHH-STORE`, rồi mới được soạn ra xưởng.

```mermaid
flowchart LR
  RM1["Vi chất + chất mang<br/>vitamin, khoáng, DHA, maltodextrin<br/>cân chia 70.30.030.450"]
  B1["Lệnh mẻ NLHH<br/>70.20 / 70.30"]
  BAG[("Kho NLHH-STORE<br/>1 lô = nhiều bao<br/>khả dụng ngay, hạn 6 tháng")]
  RM2["NL chính<br/>bột sữa gầy, dầu/bột béo, lactose"]
  PK["Bao bì<br/>lon, nắp, muỗng, nhãn, thùng"]
  PICK["Soạn ra xưởng<br/>60.40.030.400"]
  B2["Lệnh mẻ sản phẩm<br/>trộn + đóng lon<br/>70.20 / 70.30"]
  FG[("Kho: BTP cách ly<br/>QC đạt → thành phẩm")]
  RM1 --> B1 -- "RAF 70.30.050.200<br/>+ cất hàng 60.30.030" --> BAG
  BAG -- "bao NLHH, FEFO" --> PICK
  RM2 --> PICK
  PK --> PICK
  PICK -- "tiêu hao 70.30.030" --> B2 --> FG
```

### Vì sao vẫn phải nhập kho dù không có QC

1. **Số lô.** Truy xuất ngược (70.70.030.100) phải đi được từ lon → lô NLHH → lô từng vi chất (vitamin, khoáng, DHA). Khi một lô vitamin bị nhà cung cấp thu hồi, đây là đường duy nhất để tìm ra các lô lon bị ảnh hưởng. Lô NLHH chỉ sinh ra khi có bước báo hoàn thành (RAF).
2. **Hạn dùng 6 tháng** gắn vào lô trong tồn kho, nhờ đó kho xuất bao theo FEFO.
3. **Giá thành tách theo cấp.** RAF ghi NLHH vào kho theo giá của lệnh NLHH, nên hao hụt ở khâu NLHH không lẫn sang khâu sản phẩm.
4. **Một luồng duy nhất.** Vì bao luôn vào kho, bao làm để dùng ngay và bao làm để dự trữ đi chung một đường: kho cất, kho soạn. Không cần hai vị trí và hai cách xử lý.

Vì không có QC, sau RAF lô NLHH ở luôn trạng thái khả dụng. Không có bước cách ly hay quality order.

### Cách khai báo NLHH trong công thức sản phẩm

Đây là thiết lập "line type" trên dòng công thức của D365 SCM. Catalog không có scenario riêng cho thiết lập này; nó nằm trong 40.20.090.300 Maintain multilevel formulas. Các dòng nguyên liệu khác và bao bì để line type Item như bình thường.

| Line type cho dòng NLHH | Cách chạy | Có lô và tồn kho NLHH? | Hợp với ví dụ này? |
|---|---|---|---|
| **Item** | NLHH là mã hàng tồn kho bình thường. MRP trừ tồn bao NLHH trước, thiếu mới lập lệnh mẻ NLHH theo item coverage | Có, có tồn dự trữ dùng chung | **Có.** Khớp với việc NLHH luôn vào kho |
| **Pegged supply** | Mỗi lệnh sản phẩm tự sinh một lệnh NLHH con, sản lượng gắn cứng cho lệnh cha | Có lô, nhưng không có tồn dự trữ dùng chung | Không. Bao thừa của lệnh này không tự động phục vụ lệnh khác |
| **Phantom** | Công thức NLHH bung thẳng vào lệnh sản phẩm, không có lệnh NLHH | Không | Không. Mất lô, hạn dùng và tồn bao |

### Thiết lập đề xuất

- **NLHH là một mã hàng thuộc nhóm nguyên liệu, quản lý theo lô.** Trong D365 nó vẫn có công thức và lệnh mẻ riêng (production type Formula), nhưng item group là nguyên liệu, nên tồn kho và tài khoản kho của NLHH đi theo nguyên liệu, không theo bán thành phẩm. Mã hàng này có hạn dùng 6 tháng (40.10.010.700, 40.10.010.710). Nếu cần đếm theo bao thì khai báo đơn vị bao, có quy đổi sang kg. Nếu trọng lượng từng bao lệch nhau đáng kể thì cân nhắc catch weight (40.10.010.730).
- **Item coverage riêng cho NLHH** (50.25.725.300): tồn an toàn hoặc min/max tính bằng số ngày dùng, không vượt hạn 6 tháng. Cỡ mẻ NLHH đặt theo công suất máy (50.25.725.600).
- **Một vị trí kho `NLHH-STORE`.** Lệnh NLHH báo hoàn thành vào vị trí nhận hàng của kho, sinh công việc cất bao vào `NLHH-STORE`. Khi lệnh sản phẩm được release, kho sinh công việc soạn bao NLHH ra xưởng cùng với các nguyên liệu khác (60.40.030.400 Pick items to the production floor).
- **Bao lẻ.** Vì NLHH chiếm tỷ lệ nhỏ, một mẻ sản phẩm có thể chỉ dùng một phần bao. Phần còn lại phải được cân và trả về `NLHH-STORE` với đúng số lô (70.30.030.400 ghi tiêu hao theo lượng thực tế, phần dư nhập lại kho). Nếu muốn tránh bao lẻ, đặt trọng lượng bao NLHH bằng đúng lượng dùng cho một mẻ sản phẩm.
- **Tiêu hao NLHH trên lệnh sản phẩm** phải ghi đúng số lô của bao đã soạn (70.30.030.400, hoặc 70.30.030.500 bằng thiết bị cầm tay quét mã bao). Vì công việc soạn đã ghi lô cụ thể, phần tiêu hao lấy theo lô đã soạn thay vì để hệ thống tự chọn.

## Cách dùng tài liệu này để học

1. Đọc sơ đồ và bảng điểm chạm trước để thấy toàn cảnh.
2. Với mỗi bước, mở file process area tương ứng trong `d365-bpc/` để xem các scenario khác mà ví dụ này bỏ qua.
3. Tra mã APQC trong `apqc-pcf/` để thấy góc nhìn nghiệp vụ không phụ thuộc phần mềm.
4. Mở trang end-to-end tương ứng trên [Dynamics 365 business process guide](https://learn.microsoft.com/en-us/dynamics365/guidance/business-processes/) để xem flow diagram chính thức.
5. Chạy thử trên môi trường demo D365 SCM, với công ty có sẵn process manufacturing, theo đúng thứ tự bước 1–7, rồi khóa một kỳ theo bước 8. Thao tác từng màn hình và số liệu mẫu nằm ở [milk-powder-detail/](milk-powder-detail/README.md).
6. Sau khi chạy xong đường suôn sẻ, chạy tiếp 5 [nhánh ngoại lệ](milk-powder-exceptions.md) trên cùng dữ liệu.
