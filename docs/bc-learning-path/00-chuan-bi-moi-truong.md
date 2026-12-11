# Bài 00: Chuẩn bị môi trường và làm quen giao diện

[← Lộ trình](README.md) · Tiếp: [Bài 01](01-mo-hinh-du-lieu-bc.md)

> **Đọc trước khi bắt đầu.** Bản dùng thử Business Central online sẽ bị xóa cả công ty lẫn dữ liệu sau khi hết hạn và hết thời gian chờ mua gói (chi tiết ở mục Khái niệm). Mọi thứ bạn làm trên CRONUS là để tập tay. Bộ tài liệu này trong repo mới là bản ghi lâu dài, nên hãy ghi chú kết quả của bạn vào đây nếu muốn giữ.

## Mục tiêu

- Sau bài này bạn biết bản dùng thử của mình còn bao lâu, gia hạn ở đâu và khi nào dữ liệu bị xóa.
- Sau bài này bạn biết công ty demo CRONUS USA khác kế toán Việt Nam ở đâu (nội tệ USD, sales tax thay cho VAT) và cách học các bài có VAT.
- Sau bài này bạn tìm được bất kỳ trang nào bằng **Tell me** (Alt+Q), đổi **Work Date**, vai trò và công ty trong **My Settings**.
- Sau bài này bạn tra được các bút toán của một chứng từ bằng **Find entries** và biết cách đọc thẻ, danh sách, chứng từ, bộ lọc.
- Sau bài này bạn bật được trải nghiệm *Premium* để thấy các trang sản xuất dùng ở Bài 24, 25.

## Cần biết trước

Không cần học bài nào trước. Bạn cần một tài khoản đã đăng ký dùng thử và mở được https://businesscentral.dynamics.com. Bạn không cần quyền quản trị Microsoft 365 cho phần lớn lộ trình; riêng phần tạo sandbox ở bài tập 2 cần quyền vào trang quản trị Business Central (admin center), nếu không có thì bỏ qua.

## Khái niệm

### Vòng đời bản dùng thử

| Mốc | Chuyện gì xảy ra |
|---|---|
| Đăng ký | Bạn có một môi trường *Production* dùng thử với công ty demo (ở đây là CRONUS USA). |
| 30 ngày | Hết hạn dùng thử lần đầu. |
| Gia hạn 1 lần | Bạn tự gia hạn thêm 30 ngày, một lần duy nhất, bằng thông báo **Extend Trial** trong Business Central hoặc mở trang theo địa chỉ có `?page=1828`. |
| Sau bản gia hạn | Có 90 ngày để mua gói. Không mua thì công ty và dữ liệu bị xóa. |
| Không dùng 45 ngày | Microsoft có thể xóa tenant dùng thử không hoạt động. |

Lộ trình này được chia để làm trong khoảng 30 đến 60 ngày, vừa với thời hạn dùng thử cộng lần gia hạn. Xem gợi ý nhịp học ở [README](README.md#nhịp-học-gợi-ý).

### CRONUS USA khác ví dụ Việt Nam ở đâu

Các bài dùng ví dụ nhà máy sữa bột ở Việt Nam, số tiền viết theo đồng. Công ty demo của bạn là bản US nên:

| Điểm | CRONUS USA | Cách làm trong lộ trình |
|---|---|---|
| Nội tệ (LCY) | USD | Cứ nhập nguyên con số trong bài, hệ thống coi là USD. Số lớn không sao. |
| Thuế gián thu | Sales tax: **Tax Area Code** trên khách hàng, kho và công ty; **Tax Group Code** trên mặt hàng và tài khoản; trang **Tax Setup** giữ tài khoản thuế bán và thuế mua. | Các bước VAT trong Bài 10, 12, 13, 30 có ghi chú "Trên CRONUS USA (bản US)". Để trống **Tax Area Code** thì tổng tiền bằng tiền trước thuế. |
| Hệ tài khoản | Hệ tài khoản mẫu của CRONUS | Bài đối chiếu với số hiệu Thông tư 200 theo kiểu "tương ứng". |
| Ngoại tệ ví dụ | USD là nội tệ | Bài 33 đổi ví dụ sang EUR. |

Nếu muốn tập VAT đúng kiểu Việt Nam, xem bài tập 2: tạo một sandbox bản quốc gia có VAT. Việt Nam là bản địa hóa do đối tác làm, chạy trên ứng dụng gốc W1, nên lựa chọn gần nhất là sandbox với **Country** là Việt Nam nếu trang quản trị cho chọn, hoặc một bản có VAT khác.

### Giao diện cần biết

| Thành phần | Dùng để làm gì |
|---|---|
| **Role Center** (trang chủ theo vai trò) | Trang đầu tiên khi đăng nhập. Nội dung đổi theo **Role** trong **My Settings**. |
| **Tell me** (Alt+Q, biểu tượng kính lúp) | Tìm trang, báo cáo, hành động theo tên. Mọi bài ghi thao tác theo mẫu: Tìm (Alt+Q) "Sales Orders" > mở trang **Sales Orders**. |
| **My Settings** (bánh răng > **My Settings**) | Đổi **Role**, **Company**, **Work Date**, **Region**, **Language**, **Time Zone**. |
| **Work Date** (ngày làm việc) | Ngày mặc định điền vào chứng từ và nhật ký. Mỗi bài tập đều ghi Work Date cần đặt. Work Date quay về mặc định khi bạn đăng xuất hoặc đổi công ty. Trong ô ngày, gõ `t` là hôm nay, `w` là Work Date. |
| **Find entries** (Ctrl+Alt+Q) | Từ một chứng từ đã ghi sổ hoặc một entry, mở trang **Find Entries** để xem mọi entry cùng số chứng từ và ngày ghi sổ. |
| Danh sách, thẻ, chứng từ | Danh sách (list) cho nhiều bản ghi; thẻ (card) cho một master data như khách hàng; chứng từ (document) có phần đầu và các dòng. Trường bắt buộc có dấu sao đỏ. |
| Bộ lọc | Mở Filter pane bằng biểu tượng lọc hoặc Shift+F3. |
| Đổi công ty | Ctrl+O, hoặc trường **Company** trong **My Settings**. |

## Thực hành trên Business Central

### Bài tập 1: Kiểm tra bản dùng thử và cài đặt cá nhân

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Đăng nhập và xem còn bao nhiêu ngày dùng thử | Thanh thông báo trên Role Center | Không nhập gì | Thấy số ngày còn lại. Ghi lại ngày hết hạn vào lịch của bạn. |
| 2 | Gia hạn khi gần hết 30 ngày đầu | Thông báo **Extend Trial**, hoặc thêm `?page=1828` vào cuối địa chỉ trang | Làm theo hướng dẫn trên trang | Thêm 30 ngày. Chỉ làm được một lần nên đừng gia hạn quá sớm. |
| 3 | Đổi Work Date | Bánh răng > **My Settings** | **Work Date** = ngày bài tập yêu cầu, ví dụ 01/11 năm hiện tại | Chứng từ mới mặc định ngày này. |
| 4 | Đổi vai trò | **My Settings** | **Role** = *Business Manager* (tên vai trò tùy bản) | Role Center đổi theo. Thử thêm vai trò kế toán, kho để xem khác nhau. |
| 5 | Kiểm tra định dạng số và ngày | **My Settings** | **Region** = vùng bạn quen đọc | Dấu phân cách hàng nghìn và thập phân hiển thị theo vùng. Bài viết dùng dấu chấm cho hàng nghìn và dấu phẩy cho thập phân. |
| 6 | Bật trải nghiệm Premium | Tìm (Alt+Q) "Company Information" > mở trang **Company Information** | **Experience** = *Premium* | Các trang sản xuất như **Production BOM**, **Released Production Orders** tìm thấy được bằng Tell me. |

### Bài tập 2 (tùy chọn): Sandbox có VAT

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Mở trang quản trị | Trang quản trị Business Central (admin center), mục **Environments** | Không nhập gì | Thấy môi trường *Production* dùng thử của bạn. Nếu không vào được thì dừng bài tập này. |
| 2 | Tạo môi trường mới | **Environments** > **New** | **Environment Type** = *Sandbox*; **Name** = `VAT-TEST`; **Country** = Việt Nam nếu có, không thì một nước dùng VAT; **Version** = bản mới nhất | Có thêm một sandbox. Gói trả phí cho 1 production và 3 sandbox; bản dùng thử có cho tạo hay không thì kiểm tra trên trang của bạn. |
| 3 | Mở sandbox và xem công ty | Đường dẫn sandbox trên trang quản trị | Không nhập gì | Có hoặc không có công ty CRONUS tùy bản. Nếu không có, bạn tự tạo công ty và nhập cấu hình, xem Bài 34. |

Sandbox chặn gọi HTTP ra ngoài theo mặc định. Điều này chỉ ảnh hưởng Bài 35.

### Bài tập 3: Làm quen bằng một chứng từ có sẵn

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Mở danh sách hóa đơn bán đã ghi sổ | Tìm (Alt+Q) "Posted Sales Invoices" > mở trang **Posted Sales Invoices** | Không nhập gì | Thấy các hóa đơn demo của CRONUS. |
| 2 | Lọc theo khách | Filter pane (Shift+F3) | Lọc **Sell-to Customer No.** = một khách bất kỳ | Danh sách chỉ còn hóa đơn của khách đó. |
| 3 | Mở một hóa đơn | Chọn số hóa đơn | Không nhập gì | Thấy phần đầu và các dòng. Không sửa được vì đã ghi sổ. |
| 4 | Tra bút toán của hóa đơn | Trên hóa đơn, chọn **Find entries** (Ctrl+Alt+Q) | Không nhập gì | Trang **Find Entries** liệt kê các bảng entry có dòng: **G/L Entry**, **Cust. Ledger Entry**, **Item Ledger Entry**, **Value Entry**... Chọn từng dòng để xem chi tiết. |
| 5 | Cá nhân hóa danh sách | Bánh răng > **Personalize** | Thêm hoặc ẩn một cột | Bố cục chỉ đổi cho bạn, không ảnh hưởng người khác. |

## Kiểm tra

- Bạn đã ghi ngày hết hạn dùng thử và ngày dự kiến gia hạn.
- Tell me tìm thấy **Released Production Orders**: trải nghiệm *Premium* đã bật.
- Từ một hóa đơn đã ghi sổ, **Find Entries** cho thấy ít nhất các dòng G/L Entry và Cust. Ledger Entry.

## Điểm dễ sai

- Quên đặt **Work Date** rồi ghi sổ chứng từ vào ngày hôm nay. Đăng xuất là Work Date về mặc định, nên đầu mỗi buổi học hãy kiểm tra lại.
- Gia hạn dùng thử quá sớm. Bạn chỉ có một lần gia hạn 30 ngày.
- Đi tìm menu kiểu Finance & Operations. Business Central điều hướng bằng Tell me; vai trò khác nhau thì Role Center khác nhau, còn Tell me tìm được mọi trang bạn có quyền.
- Tưởng thiếu trang sản xuất là do quyền, trong khi thật ra trải nghiệm đang là *Essential*.
- Tạo dữ liệu thật quan trọng trong bản dùng thử. Nó sẽ bị xóa.

## Liên hệ khi tự xây ERP

- Work Date là một ý hay: tách "ngày nghiệp vụ" khỏi đồng hồ hệ thống giúp nhập lùi, kiểm thử và đào tạo dễ hơn. Trong ERP của bạn, cho phép người dùng đặt ngày làm việc nhưng vẫn kiểm theo kỳ kế toán mở.
- Tìm theo tên trang và hành động (kiểu Tell me) có ích hơn menu nhiều tầng khi hệ thống có hàng trăm màn hình.
- Find entries cho thấy cách nối dữ liệu: mọi entry mang cùng **Document No.** và **Posting Date**. Giữ hai khóa này trên mọi bảng sổ của bạn để truy vết.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `99.01.250.300` | Create a Business Central environment in the Business Central admin center, xem [99-01-implement-solutions.md](../d365-bpc/99-administer-to-operate/99-01-implement-solutions.md) |

Bộ BPC trong repo ([../d365-bpc/README.md](../d365-bpc/README.md)) là danh mục quy trình chung của Dynamics 365. Mã có dạng `EE.AA.PPP.SSS`: hai số đầu là end-to-end (ví dụ `65` Order to cash), tiếp theo là process area, process và scenario. Mỗi bài trong lộ trình có mục "Mã quy trình BPC" trỏ tới các scenario Business Central liên quan.

## Câu hỏi tự kiểm tra

1. Bản dùng thử của bạn có thể kéo dài tối đa bao lâu nếu không mua gói, và khi nào dữ liệu bị xóa?
<details><summary>Đáp án</summary>30 ngày đầu, gia hạn một lần thêm 30 ngày, sau đó có 90 ngày để mua gói. Không mua thì công ty và dữ liệu bị xóa. Tenant không dùng 45 ngày cũng có thể bị xóa.</details>

2. Bạn tạo đơn bán nhưng ngày chứng từ lại là hôm nay thay vì 02/11. Sửa ở đâu để các chứng từ sau đúng ngày?
<details><summary>Đáp án</summary>Bánh răng > **My Settings** > **Work Date**. Nhớ rằng đăng xuất hoặc đổi công ty sẽ đưa Work Date về mặc định.</details>

3. Vì sao không tìm thấy trang **Production BOM** trên CRONUS?
<details><summary>Đáp án</summary>Công ty đang ở trải nghiệm *Essential*. Đổi **Experience** = *Premium* trên **Company Information**.</details>

4. Trên CRONUS USA, các bước khai báo VAT trong bài xử lý thế nào?
<details><summary>Đáp án</summary>Bỏ qua bước VAT theo ghi chú "Trên CRONUS USA (bản US)", để trống **Tax Area Code** để tổng tiền bằng tiền trước thuế. Muốn tập VAT thì dùng sandbox bản có VAT.</details>

5. Làm sao xem mọi bút toán mà một hóa đơn bán đã sinh ra?
<details><summary>Đáp án</summary>Mở hóa đơn đã ghi sổ, chọn **Find entries** (Ctrl+Alt+Q). Trang **Find Entries** liệt kê từng bảng entry và số dòng.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/trial-signup
- https://learn.microsoft.com/dynamics365/business-central/admin-extend-trial
- https://learn.microsoft.com/dynamics365/business-central/admin-sandbox-environments
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/administration/tenant-admin-center-environments
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/compliance/apptest-countries-and-translations
- https://learn.microsoft.com/dynamics365/business-central/ui-search
- https://learn.microsoft.com/dynamics365/business-central/ui-find-entries
- https://learn.microsoft.com/dynamics365/business-central/ui-change-basic-settings
- https://learn.microsoft.com/dynamics365/business-central/ui-enter-data
- https://learn.microsoft.com/dynamics365/business-central/localfunctionality/unitedstates/us-sales-tax
- https://learn.microsoft.com/dynamics365/business-central/localfunctionality/unitedstates/us-tax-setup
