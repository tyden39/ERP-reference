# Phụ lục: bảng thuật ngữ Việt – Anh và đối chiếu Business Central với Finance & Operations

[← Lộ trình](README.md) · Trước: [Bài 36](36-trien-khai-va-du-an-tong-hop.md)

Phụ lục này giúp bạn đọc song song lộ trình Business Central (BC) với các tài liệu khác trong repo, vốn viết theo Dynamics 365 Finance & Operations (F&O): [luồng sữa bột](../flows/milk-powder-order-to-delivery.md), [luồng chi tiết](../flows/milk-powder-detail/README.md) và [BPC](../d365-bpc/README.md). Tên trang, trường trong BC đã có trong các bài; cột F&O ghi tên quen dùng trong tài liệu F&O, chỉ để đối chiếu khái niệm, không phải hướng dẫn thao tác.

## 1. Thuật ngữ chung

| Tiếng Việt dùng trong lộ trình | Business Central | Ghi chú |
|---|---|---|
| Ghi sổ | Post, posting | Hành động biến chứng từ, nhật ký thành entry. |
| Xem trước bút toán | Preview Posting | Không ghi gì. |
| Bút toán, dòng sổ | Entry (G/L Entry, Cust. Ledger Entry...) | Không sửa, chỉ đảo hoặc bù. |
| Sổ cái | General ledger (G/L) | |
| Hệ thống tài khoản | Chart of Accounts | |
| Nhật ký chung | General Journals | |
| Nhật ký thu tiền / chi tiền | Cash Receipt Journals / Payment Journals | |
| Nhật ký hàng tồn kho | Item Journals | |
| Nhật ký phân loại lại | Item Reclassification Journals | Đổi kho, bin, lô, dimension. |
| Nhật ký kiểm kê | Phys. Inventory Journals | |
| Nhóm ghi sổ | Posting group | Nối master data với tài khoản. |
| Dãy số chứng từ | No. Series | |
| Ngày làm việc | Work Date | |
| Kỳ kế toán | Accounting Periods | |
| Khoảng ngày được ghi sổ | Allow Posting From / Allow Posting To | |
| Khách hàng / Nhà cung cấp | Customer / Vendor | |
| Công nợ phải thu / phải trả | Receivables / Payables | |
| Áp thanh toán vào hóa đơn | Apply entries | |
| Điều khoản thanh toán | Payment Terms | |
| Chiết khấu thanh toán | Payment discount | |
| Hạn mức nợ | Credit Limit | |
| Thư nhắc nợ / Phiếu tính lãi | Reminders / Finance Charge Memos | |
| Báo giá / Đơn bán / Hóa đơn bán | Sales Quote / Sales Order / Sales Invoice | |
| Phiếu giao hàng đã ghi | Posted Sales Shipment | |
| Đơn trả hàng / Hóa đơn giảm | Sales Return Order / Sales Credit Memo | |
| Đơn mua / Phiếu nhập mua đã ghi | Purchase Order / Posted Purchase Receipt | |
| Mặt hàng | Item | |
| Đơn vị tính | Unit of Measure | ĐVT cơ sở: Base Unit of Measure. |
| Kho (địa điểm) | Location | |
| Ô kệ | Bin | |
| Kho trung chuyển | In-transit location | |
| Lệnh chuyển kho | Transfer Order | |
| Phương pháp tính giá | Costing Method | FIFO, LIFO, Average, Standard, Specific. |
| Giá chuẩn / Giá thực tế | Standard cost / Actual cost | |
| Điều chỉnh giá vốn | Adjust Cost - Item Entries | |
| Kết chuyển giá trị kho sang sổ cái | Post Inventory Cost to G/L | |
| Theo dõi lô, số serial | Item Tracking (Lot No., Serial No.) | |
| Hạn dùng | Expiration Date | |
| Truy xuất | Item Tracing | |
| Hoạch định cung ứng | Supply planning, Planning Worksheets | |
| Chính sách đặt hàng | Reordering Policy | |
| Tồn an toàn | Safety Stock Quantity | |
| Dự báo nhu cầu | Demand Forecast | |
| Định mức nguyên vật liệu | Production BOM | |
| Quy trình công nghệ | Routing | |
| Lệnh sản xuất | Production Order | |
| Sản phẩm dở dang | WIP (Work in process) | |
| Tài sản cố định / Khấu hao | Fixed Asset / Depreciation | |
| Chiều phân tích | Dimension | |
| Ngoại tệ / Chênh lệch tỷ giá | Currency / Exchange rate adjustment | |
| Liên công ty / Hợp nhất | Intercompany / Consolidation | |
| Quyền | Permission sets, security groups | |
| Quy trình phê duyệt | Approval workflow | |
| Gói cấu hình | Configuration Package | |
| Hàng đợi tác vụ | Job Queue | |
| Phần mở rộng | Extension (AL) | |

## 2. Đối chiếu Business Central với Finance & Operations

| Khái niệm | Business Central | Finance & Operations | Ghi chú |
|---|---|---|---|
| Đơn vị pháp nhân | Company | Legal entity | |
| Điều hướng | Tell me (Alt+Q), Role Center | Menu module, workspace | Tài liệu F&O ghi đường dẫn menu; BC ghi tên trang. |
| Mặt hàng | Item | Product, Released product | F&O tách sản phẩm dùng chung và sản phẩm phát hành cho từng pháp nhân. |
| Tính giá vốn | **Costing Method** trên thẻ Item | Item model group | |
| Nối với tài khoản | Posting groups, General Posting Setup | Posting profiles, Inventory posting | |
| Chiều phân tích | Dimensions (Global, Shortcut) | Financial dimensions | |
| Dãy số | No. Series | Number sequences | |
| Nhận hàng mua | Posted Purchase Receipt | Product receipt | |
| Giao hàng bán | Posted Sales Shipment | Packing slip | |
| Hóa đơn NCC | Purchase Invoice | Vendor invoice | |
| Áp thanh toán | Apply entries | Settle transactions | |
| Lô | Lot No. | Batch number | |
| Công thức sản xuất | Production BOM | BOM; Formula (sản xuất theo mẻ) | Luồng sữa bột F&O dùng Formula. |
| Trạng thái lệnh sản xuất | *Simulated*, *Planned*, *Firm Planned*, *Released*, *Finished* | Created, Estimated, Scheduled, Released, Started, Reported as finished, Ended | BC gộp nhiều bước F&O vào *Released* và *Finished*. |
| Báo sản lượng | Output trong Production Journal / Output Journal | Report as finished | |
| Kết thúc lệnh | **Change Status** > *Finished* | End | |
| Hoạch định | Planning Worksheets, Calculate Regenerative Plan | Master planning, planned orders | |
| Kho nâng cao | Warehouse Receipt, Put-away, Pick, Warehouse Shipment, bin | Warehouse management (WMS), work, license plate | BC không có license plate. |
| Khóa hàng | Blocked trên Item, lot information | Inventory status, Inventory blocking | |
| Đối chiếu kho với sổ cái | Inventory - G/L Reconciliation | Ledger reconciliation report | |
| Khóa sổ | Accounting Periods, Close Income Statement | Period close workspace, Ledger calendar | |
| Mở rộng | AL extensions, events | X++ extensions, Chain of Command | |
| Chuyển dữ liệu | Configuration Packages (RapidStart) | Data management, data entities | |

## 3. Đối chiếu số hiệu tài khoản theo Thông tư 200

Các bài ghi số hiệu Thông tư 200 dạng "tương ứng" vì CRONUS dùng hệ tài khoản riêng.

| Vai trò trong BC | Lấy từ | Tương ứng TT200 |
|---|---|---|
| Receivables Account | Customer Posting Groups | 131 |
| Payables Account | Vendor Posting Groups | 331 |
| Inventory Account | Inventory Posting Setup | 152 (NVL), 153 (bao bì, công cụ), 155 (thành phẩm), 156 (hàng hóa) |
| WIP Account | Inventory Posting Setup | 154 |
| Sales Account | General Posting Setup | 511 |
| COGS Account | General Posting Setup | 632 |
| Sales VAT Account / Purchase VAT Account | VAT Posting Setup | 3331 / 1331 |
| Bank account (G/L Account No.) | Bank Account Posting Groups | 112 |
| Fixed asset acquisition cost / accumulated depreciation | FA Posting Groups | 211 / 214 |
| Depreciation expense | FA Posting Groups | 627, 641, 642 tùy bộ phận |

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/finance-posting-groups
- https://learn.microsoft.com/dynamics365/business-central/production-about-production-orders
