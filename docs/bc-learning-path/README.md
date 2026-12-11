# Lộ trình học nghiệp vụ ERP trên Dynamics 365 Business Central

Bộ bài này dạy nghiệp vụ ERP từ cơ bản tới nâng cao, thực hành trên **Dynamics 365 Business Central bản web** (https://businesscentral.dynamics.com) với công ty demo **CRONUS USA** của bản dùng thử. Cấu trúc bám theo các end-to-end của Microsoft Business Process Catalog (BPC) đã có trong repo ([../d365-bpc/](../d365-bpc/README.md)), và dùng lại ví dụ nhà máy sữa bột của [luồng sữa bột](../flows/milk-powder-order-to-delivery.md) (vốn viết cho Finance & Operations), thêm một nhánh phân phối đồ uống.

> **Dữ liệu dùng thử sẽ bị xóa.** Bản dùng thử có 30 ngày, tự gia hạn được một lần thêm 30 ngày; sau đó nếu không mua gói thì công ty và dữ liệu bị xóa. Những gì bạn nhập trên CRONUS chỉ để tập tay. Bộ tài liệu này trong repo là bản ghi lâu dài. Chi tiết ở [Bài 00](00-chuan-bi-moi-truong.md).

## Dành cho ai

Lập trình viên hoặc người làm triển khai muốn hiểu nghiệp vụ đủ sâu để tự thiết kế ERP/MES: biết chứng từ nào sinh bút toán gì, trạng thái nào khóa dữ liệu gì, và vì sao. Mỗi bài có mục "Liên hệ khi tự xây ERP" rút ra gợi ý thiết kế.

## Mục lục

### Cấp 0: Nhập môn

| Bài | Nội dung | End-to-end |
|---|---|---|
| [00](00-chuan-bi-moi-truong.md) | Chuẩn bị môi trường và làm quen giao diện | |
| [01](01-mo-hinh-du-lieu-bc.md) | Mô hình dữ liệu: master data, chứng từ, nhật ký, entry, posting group | |

### Cấp 1: Cơ bản

| Bài | Nội dung | End-to-end |
|---|---|---|
| [10](10-tai-chinh-co-ban.md) | Tài chính cơ bản: hệ thống tài khoản, nhật ký chung, VAT, kỳ kế toán | Record to report 90 |
| [11](11-ton-kho-co-ban.md) | Tồn kho cơ bản: mặt hàng, ĐVT, location, nhật ký kho, kiểm kê, chuyển kho | Inventory to deliver 60 |
| [12](12-mua-hang-cong-no-phai-tra.md) | Mua hàng và công nợ phải trả | Source to pay 75 |
| [13](13-ban-hang-cong-no-phai-thu.md) | Bán hàng và công nợ phải thu | Order to cash 65 |

### Cấp 2: Trung cấp

| Bài | Nội dung | End-to-end |
|---|---|---|
| [20](20-gia-von-hang-ton-kho.md) | Giá vốn: phương pháp tính giá, điều chỉnh giá vốn, kết chuyển sang sổ cái | Record to report 90, Design to retire 40 |
| [21](21-quan-ly-kho-van-hanh.md) | Quản lý kho vận hành: nhận, cất, soạn, xuất, bin | Inventory to deliver 60 |
| [22](22-gia-ban-chiet-khau.md) | Giá bán, chiết khấu, khuyến mãi cho phân phối | Order to cash 65 |
| [23](23-theo-doi-lo-han-dung.md) | Theo dõi lô, số serial, hạn dùng và truy xuất | Inventory to deliver 60 |
| [24](24-hoach-dinh-cung-ung.md) | Hoạch định cung ứng: chính sách đặt hàng, planning worksheet, dự báo | Forecast to plan 50, Plan to produce 70 |
| [25](25-san-xuat-lap-rap.md) | Sản xuất và lắp ráp: BOM, routing, lệnh sản xuất | Plan to produce 70 |

### Cấp 3: Nâng cao

| Bài | Nội dung | End-to-end |
|---|---|---|
| [30](30-khoa-so-cuoi-ky.md) | Khóa sổ cuối kỳ, đối chiếu ngân hàng, báo cáo tài chính | Record to report 90 |
| [31](31-dimension-phan-tich.md) | Dimension và phân tích quản trị | Record to report 90 |
| [32](32-tai-san-co-dinh.md) | Tài sản cố định | Acquire to dispose 10 |
| [33](33-da-cong-ty-ngoai-te.md) | Ngoại tệ, liên công ty, hợp nhất | Record to report 90 |
| [34](34-quan-tri-he-thong.md) | Quản trị: quyền, phê duyệt workflow, cấu hình và chuyển dữ liệu, job queue | Administer to operate 99 |
| [35](35-mo-rong-cho-lap-trinh-vien.md) | Mở rộng cho lập trình viên: AL, event, API, tích hợp | |
| [36](36-trien-khai-va-du-an-tong-hop.md) | Triển khai và dự án tổng hợp: chạy trọn luồng sữa bột và luồng phân phối | Administer to operate 99 |
| [Phụ lục](phu-luc-thuat-ngu.md) | Thuật ngữ Việt – Anh, đối chiếu Business Central với Finance & Operations | |

## Cách học một bài

Mỗi bài có cùng bố cục: Mục tiêu, Cần biết trước, Khái niệm, Thực hành trên Business Central, Bút toán và sổ phụ, Kiểm tra, Điểm dễ sai, Liên hệ khi tự xây ERP, Mã quy trình BPC, Câu hỏi tự kiểm tra, Tài liệu tham khảo.

1. Đọc phần Khái niệm trước khi mở BC.
2. Đặt **Work Date** theo bài tập (bánh răng > **My Settings**).
3. Làm bảng thực hành từng dòng. Cột "Ở đâu (Tell me)" ghi tên trang để gõ vào ô tìm kiếm (Alt+Q).
4. Dùng **Preview Posting** trước mỗi lần ghi sổ và so với mục Bút toán và sổ phụ.
5. Làm mục Kiểm tra, rồi trả lời câu hỏi tự kiểm tra.

## Nhịp học gợi ý

| Tuần | Bài | Ghi chú |
|---|---|---|
| 1 | 00, 01, 10 | Ghi lại ngày hết hạn dùng thử. |
| 2 | 11, 12, 13 | Hết tuần này bạn đã đi đủ một vòng mua, bán, kho. |
| 3 | 20, 21, 22 | |
| 4 | 23, 24, 25 | Bật trải nghiệm *Premium* trước Bài 24. Gia hạn dùng thử khoảng cuối tuần này. |
| 5 | 30, 31, 32 | |
| 6 | 33, 34, 35 | Bài 35 có thể làm song song nếu bạn có sandbox. |
| 7–8 | 36 | Chạy lại toàn bộ luồng không nhìn bài, làm bảng fit-gap. |

Nhịp nhanh là 30 ngày (mỗi ngày một bài, gộp các bài ngắn), nhịp thoải mái là 8 tuần, cả hai đều nằm trong 30 ngày dùng thử cộng một lần gia hạn.

## Về công ty demo CRONUS USA

- Nội tệ là USD. Các bài viết số tiền theo đồng Việt Nam để dễ hình dung; cứ nhập nguyên con số.
- Bản US dùng sales tax thay cho VAT. Các bài có VAT (10, 12, 13, 30) có ghi chú "Trên CRONUS USA (bản US)" cho biết bỏ qua bước nào. Muốn tập VAT, tạo sandbox bản có VAT như [Bài 00](00-chuan-bi-moi-truong.md).
- Bài 33 dùng EUR làm ngoại tệ vì USD đã là nội tệ.
- Mã nhóm, tài khoản có sẵn của CRONUS khác nhau theo bản. Các bài tự tạo mã riêng (`NOIDIA`, `NVL`, `TP`...) để không phụ thuộc dữ liệu demo.

## Về ngày tháng

Mỗi bài tập ghi **Work Date** cần đặt. Dữ liệu được dùng tiếp theo đúng thứ tự học, nên hãy học theo thứ tự mục lục. Các bài cấp 1 đến 3 chủ yếu nằm trong tháng 11 và 12/2026; vài bài lùi ngày (ví dụ Bài 24 lập kế hoạch từ 02/11 dù Bài 13 đã giao hàng 25/11), BC cho phép miễn là ngày nằm trong khoảng **Allow Posting From/To** đặt ở Bài 10. Nếu số tồn hoặc số dư trên máy bạn lệch với bài vì đã làm thêm, hãy đọc theo chênh lệch chứ đừng sửa entry. Bài 36 chạy lại toàn luồng trong tháng 1/2027 với lịch gọn gàng để bạn có một bộ số sạch.

## Ví dụ xuyên suốt

| Loại | Mã |
|---|---|
| Thành phẩm | `SP-800` sữa bột lon 800 g, ĐVT `LON`, giá bán 360.000, giá chuẩn 180.000 |
| Bán thành phẩm | `NLHH-01` premix vi chất, ĐVT `KG` |
| Nguyên liệu | `SMP`, `BEO`, `LAC`; vi chất `VIT-D3`, `VIT-MIX`, `KHOANG`, `DHA`, `MALTO` |
| Bao bì | `LON`, `NAP`, `MUONG`, `NHAN`, `THUNG` |
| Khách | `NPP-HCM` (nhà phân phối sữa); `DL-Q7` (đại lý), `ST-ABC` (siêu thị) cho đồ uống |
| Nhà cung cấp | `V-NLC`, `V-VICHAT`, `V-BAOBI` |
| Kho | `NM1` nhà máy, `KTP` kho thành phẩm có bin, `PP-HCM` kho phân phối, `DI-DUONG` trung chuyển |
| Đồ uống | `NUOC-500` nước suối 500 ml, `TRA-350` trà lon 350 ml |

## Độ tin cậy

Tên trang, trường, nút và các bước đã được đối chiếu với tài liệu Microsoft Learn của Business Central; mỗi bài liệt kê các trang Learn đã đọc. Một số chỗ không tìm được nguồn trên Learn được đánh dấu *chưa kiểm trên Learn* ngay tại chỗ: hãy tin giao diện thật của bạn hơn bài viết ở những chỗ đó. Business Central cập nhật hai lần một năm nên tên vài trang có thể đổi.

## Liên hệ với tài liệu khác trong repo

- [../d365-bpc/](../d365-bpc/README.md): mỗi bài có mục "Mã quy trình BPC" trỏ tới file process-area tương ứng.
- [../flows/milk-powder-detail/](../flows/milk-powder-detail/README.md): cùng luồng sữa bột nhưng thao tác trên Finance & Operations. Bài 36 đặt hai bên cạnh nhau theo từng bước.
- [Phụ lục thuật ngữ](phu-luc-thuat-ngu.md): bảng đối chiếu tên gọi giữa hai sản phẩm.
