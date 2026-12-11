# Bài 34: Quản trị: quyền, phê duyệt workflow, cấu hình và chuyển dữ liệu, job queue (Administer to operate 99)

[← Lộ trình](README.md) · Trước: [Bài 33](33-da-cong-ty-ngoai-te.md) · Tiếp: [Bài 35](35-mo-rong-cho-lap-trinh-vien.md)

## Mục tiêu

- Sau bài này bạn hiểu người dùng và giấy phép (license) đến từ đâu, và phân quyền được bằng **Permission Sets** và **Security Groups**.
- Sau bài này bạn gán được **Profile (Role)** để mỗi người thấy đúng **Role Center** (trang chủ theo vai trò).
- Sau bài này bạn dựng được workflow phê duyệt: đơn mua (PO) trên 500 triệu đồng phải được trưởng phòng mua duyệt.
- Sau bài này bạn bật được **Change Log**, lên lịch **Job Queue Entries**, và biết dùng **Configuration Packages** / Excel để chuyển dữ liệu.
- Sau bài này bạn phân biệt được environment *Production* và *Sandbox*, biết **Feature Management** và Copilot nằm ở đâu.

## Cần biết trước

Học xong [Bài 00](00-chuan-bi-moi-truong.md) và [Bài 12](12-mua-hang-cong-no-phai-tra.md) (đơn mua). Bạn cần quyền **SUPER** trên sandbox. Để thử workflow với hai người, bạn cần ít nhất hai user có license trong tenant thử nghiệm; nếu chỉ có một user, vẫn làm được bằng cách tự đặt mình làm người duyệt, như bài walkthrough trên Learn. Dữ liệu dùng lại: NCC `V-NLC`, nguyên liệu `SMP`, location `NM1`.

## Khái niệm

### Người dùng, license, quyền

**Người dùng (user).** Với BC online, user được tạo trong Microsoft 365 admin center và gán license. User vào BC lần đầu thì tự được nhập; admin cũng có thể chủ động nhập bằng **Update Users from Microsoft 365** trên trang **Users**. License quyết định quyền tối đa: *Essentials*, *Premium* (gắn với trường **Experience** trên **Company Information**), *Team Member* (chủ yếu đọc và sửa nhẹ). Trang **License Configuration** cho phép đổi bộ quyền mặc định của từng license, chỉ áp cho user mới. Trên **User Card**, trường **Status** là *Enabled* hoặc *Disabled*; user online đã đăng nhập thì không xóa được, chỉ tắt.

**Quyền (permission).** Đơn vị phân quyền là **permission set**: tập các dòng quyền trên từng đối tượng (**Object Type**, **Object ID**) với mức **Read Permission**, **Insert Permission**, **Modify Permission**, **Delete Permission**, **Execute Permission**. Giá trị *Yes* là trực tiếp, *Indirect* là chỉ được qua code của hệ thống (ví dụ được ghi G/L Entry khi post chứng từ nhưng không sửa tay). Một set có thể bao gồm set khác (**Type** *Include*) hoặc loại trừ (*Exclude*). Hành động **Record Permissions** > **Start** / **Stop** ghi lại những quyền mà thao tác của bạn cần, giúp dựng set tối thiểu.

| Cơ chế | Tình trạng | Ghi chú |
|---|---|---|
| Permission set gán thẳng cho user | Dùng được | Trên **User Card**, FastTab **User Permission Sets** |
| **Security Groups** | Khuyên dùng | Gắn với nhóm bảo mật Microsoft Entra; gán permission set cho nhóm, ai vào nhóm thì có quyền |
| **User Groups** | Đã ngừng phát triển (deprecated) từ 2023 release wave 1 | Learn gọi là *legacy*; có **User Groups Migration Guide** để chuyển sang permission set |

**Profile (Role).** Profile quyết định Role Center và cách bố trí trang, không cấp quyền. Admin quản lý trên **Profiles (Roles)**, đặt profile mặc định bằng **Use as default profile**; người dùng tự đổi ở **My Settings**, trường **Role**.

### Workflow phê duyệt

**Nghiệp vụ.** Quy chế mua hàng của nhà máy: PO trên 500.000.000 đồng phải được trưởng phòng mua duyệt trước khi gửi NCC. PO nhỏ hơn thì nhân viên mua tự phát hành (release).

**Cách BC mô hình hóa.** Một **Workflow** gồm các bước, mỗi bước là **When Event** (sự kiện), **On Condition** (điều kiện), **Then Response** (phản hồi). Learn có sẵn mẫu **Purchase Order Approval Workflow** trên trang **Workflow Templates**. Ai duyệt cho ai khai trên **Approval User Setup** (**User ID**, **Approver ID**, **Purchase Amount Approval Limit**, **Unlimited Purchase Approval**, **Substitute**, **Approval Administrator**). Tùy chọn phản hồi **Approver Limit Type** gồm *Approver Chain*, *Direct Approver*, *First Qualified Approver*, *Specific Approver*. Mỗi yêu cầu sinh dòng trên **Approval Request Entries**; người duyệt xử lý ở **Requests to Approve** (**Approve**, **Reject**, **Delegate**).

```mermaid
sequenceDiagram
  participant MH as Nhân viên mua (MUAHANG)
  participant BC as Business Central
  participant TP as Trưởng phòng mua (TRUONGPMH)
  MH->>BC: PO 620 triệu, Send Approval Request
  BC->>BC: Status Open -> Pending Approval
  BC->>TP: Thông báo, dòng trên Requests to Approve
  TP->>BC: Approve
  BC->>BC: Status -> Released
  MH->>BC: Gửi PO cho NCC, nhận hàng
```

Trạng thái chứng từ: *Open* > *Pending Approval* > *Released*. **Cancel Approval Request** đưa chứng từ về *Open*. Dòng phê duyệt đi từ *Created* > *Open* > *Approved* (hoặc *Rejected*, *Canceled*).

### Các công cụ quản trị khác

| Công cụ | Trang / nơi | Dùng khi |
|---|---|---|
| Thông báo trong ứng dụng | **My Settings** > **Notifications** > **Change when I receive notifications** | Bật tắt từng loại thông báo (công nợ quá hạn, tồn kho thấp...) |
| Thông báo phê duyệt | **Notification Setup**, **Notification Schedule** | Người duyệt nhận thông báo ngay hay theo lịch |
| **Change Log** | **Change Log Setup** > **Tables**; xem ở **Change Log Entries** | Kiểm toán ai đổi giá, hạn mức tín dụng, tài khoản ngân hàng NCC |
| Theo dõi trường nhạy cảm | Hướng dẫn **Monitor Field Change Setup**, trang **Field Monitoring Setup** | Gửi email khi trường quan trọng đổi |
| **Configuration Packages** (RapidStart) | **Configuration Worksheet**, **Configuration Packages**, **Configuration Templates** | Dựng công ty mới, nạp dữ liệu gốc lần đầu |
| Excel | Biểu tượng Share > **Open in Excel** / **Edit in Excel** | Sửa hàng loạt danh sách, rồi **Publish** từ add-in |
| **Job Queue Entries** | **Job Queue Entries** | Chạy report, codeunit theo lịch (gửi báo cáo tuần, ghi sổ nền) |
| Environment | Business Central admin center, tab **Environments** | Tạo *Sandbox* để thử, giữ *Production* để chạy thật |
| **Feature Management** | **Feature Management**, trường **Enabled for** | Bật sớm tính năng mới, thử trên sandbox trước |
| Copilot | **Copilot & agent capabilities** | Bật tắt từng tính năng AI |

## Thực hành trên Business Central

### Bài tập 1: Xem quyền và tạo permission set

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Xem user | *Tìm (Alt+Q) "Users"* > chọn user > **Edit** | | **User Card**: **Status**, FastTab **User Permission Sets** |
| 2 | Xem quyền thực tế | **User Card** > **Effective Permissions** | | Thấy quyền tổng hợp theo từng bảng và set nào cấp |
| 3 | Tạo set mua hàng | *Tìm "Permission Sets"* > **New** | Tên `MUAHANG-NM1`; ở pane **Permission Sets** thêm dòng **Type** *Include* một set mua hàng có sẵn (tên tùy bản, kiểm tra trên công ty demo của bạn) | Set mới bao gồm set chuẩn |
| 4 | Loại trừ quyền xóa PO | Trên **Permission Set**, pane **Result** > **Show more options** > **Exclude** với bảng Purchase Header | Chỉ loại **Delete Permission** | **Inclusion Status** hiện *Partial* |
| 5 | Gán cho nhóm | *Tìm "Security Groups"* > **New** (chọn nhóm Entra nếu có) > **Permissions** | Permission Set `MUAHANG-NM1`; **Company** để trống hoặc công ty sữa bột | Thành viên nhóm nhận quyền |
| 6 | Đổi Role Center | **My Settings** > **Role** | Thử vai trò mua hàng, rồi đổi lại | Trang chủ đổi theo vai trò |

### Bài tập 2: Workflow duyệt PO trên 500 triệu

Giả định có hai user: `MUAHANG` (nhân viên mua) và `TRUONGPMH` (trưởng phòng mua). Nếu chỉ có một user, đặt chính bạn ở cả hai vai theo cách bài walkthrough trên Learn làm.

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Khai người duyệt trước | *Tìm "Approval User Setup"* > **New** | **User ID** `TRUONGPMH`; **Unlimited Purchase Approval** bật; **Email** của trưởng phòng | Người duyệt không giới hạn |
| 2 | Khai người yêu cầu | Cùng trang | **User ID** `MUAHANG`; **Approver ID** `TRUONGPMH`; **Purchase Amount Approval Limit** 500.000.000 | Chuỗi duyệt hai cấp |
| 3 | Cách nhận thông báo | Chọn dòng `TRUONGPMH` > **Notification Setup** | **Notification Type** *Approval*; **Notification Method** *Note*; **Notification Schedule** > **Recurrence** *Instantly* | Người duyệt được báo ngay |
| 4 | Tạo workflow từ mẫu | *Tìm "Workflows"* > *Actions* > **New** > **New Workflow from Template** > **Purchase Order Approval Workflow** | Giữ các bước mặc định | Workflow mới, **Code** có đuôi *-01* |
| 5 | Thêm điều kiện số tiền | Trên dòng sự kiện đầu tiên (yêu cầu phê duyệt chứng từ mua), mở **On Condition** | Trên trang **Event Conditions**, thêm trường lọc **Amount** của Purchase Header (tổng tiền các dòng, chưa gồm thuế) rồi nhập `>500000000`, giống cách Learn lọc **Pending Approvals** bằng `>0` | Workflow chỉ áp dụng PO trên 500 triệu |
| 6 | Chọn người duyệt | Dòng phản hồi tạo yêu cầu phê duyệt > tùy chọn phản hồi | **Approver Type** *Approver*; **Approver Limit Type** *Approver Chain*; **Due Date Formula** 2D | Yêu cầu đi lên tới người có hạn mức đủ |
| 7 | Bật | Đầu trang **Workflow** | **Enabled** bật | Workflow hoạt động |
| 8 | Thử PO lớn | Đăng nhập `MUAHANG` > *Tìm "Purchase Orders"* > **New** | `V-NLC`, `SMP` 20.000 KG × 31.000 = 620.000.000; *Actions* > **Request Approval** > **Send Approval Request** | **Status** *Pending Approval* |
| 9 | Duyệt | Đăng nhập `TRUONGPMH` > **Requests to Approve** (vùng **Self Service** trên Role Center) | Chọn dòng > **Approve** | PO **Status** *Released* |
| 10 | Thử PO nhỏ | `MUAHANG` tạo PO `SMP` 5.000 KG × 31.000 = 155.000.000 > **Release** | | Kỳ vọng phát hành được ngay vì không khớp điều kiện; hãy kiểm chứng trên sandbox của bạn |

Ghi chú: giá trị trong điều kiện là số tiền trước hay sau VAT tùy trường bạn chọn ở bước 5; quy chế công ty phải nói rõ.

### Bài tập 3: Change Log và Job Queue

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Bật nhật ký thay đổi | *Tìm "Change Log Setup"* | Bật change log; **Tables**: bảng Vendor và Item, kiểu theo dõi *Some Fields*, chọn các trường giá, tài khoản ngân hàng | Thiết lập xong |
| 2 | Làm mới phiên | Đăng xuất, đăng nhập lại (hoặc đổi công ty) | | Learn ghi thay đổi chỉ hiện sau khi phiên được làm mới |
| 3 | Thử | Đổi **Unit Cost** của `SMP` | | Dòng mới trên **Change Log Entries**: ai đổi, giá trị cũ, giá trị mới |
| 4 | Lên lịch báo cáo | *Tìm "Job Queue Entries"* > **New** | Đối tượng: một report tồn kho hoặc công nợ; chạy lặp lại hằng tuần sáng thứ Hai | Dòng mới ở trạng thái *On Hold* |
| 5 | Kích hoạt | **Set Status to Ready** | | Trạng thái *Ready*; khi chạy xong, **Earliest Start Time** nhảy sang lần kế |
| 6 | Xem lỗi | Nếu *Error*: **Show Error**, **Log Entries** | | Sửa nguyên nhân rồi **Set Status to Ready** lại |

### Bài tập 4: Chuyển dữ liệu và Excel

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Sửa hàng loạt bằng Excel | *Tìm "Items"*, lọc nhóm nguyên liệu > Share > **Edit in Excel** | Đổi mô tả tiếng Việt cho `SMP`, `BEO`, `LAC`; bấm **Publish** trong pane **Excel Add-in** | Dữ liệu cập nhật trên BC |
| 2 | Dựng gói cấu hình | *Tìm "Configuration Worksheet"* > dòng *Area* "Dữ liệu gốc sữa bột" > **Get Tables** | Bảng Item, Vendor, Customer, Unit of Measure; chọn trường bằng **Fields** > **Clear Included** / **Set Included**; **Assign Package** tạo gói `SUA-MASTER` | Gói trên **Configuration Packages** |
| 3 | Xuất ra Excel, điền, nhập lại | **Configuration Package Card** của `SUA-MASTER` | Xuất workbook, mỗi bảng một sheet; điền `NUOC-500`, `TRA-350`, khách `DL-Q7`, `ST-ABC`; nhập lại | Dữ liệu nằm trong gói, chưa vào bảng thật |
| 4 | Kiểm lỗi rồi áp dụng | Gói `SUA-MASTER` | Xem **No. of Package Errors**, **Show Error**, sửa; rồi áp dụng gói (nhãn chính xác của các hành động xuất, nhập, kiểm, áp dụng gói *chưa kiểm trên Learn*) | Mặt hàng, khách mới xuất hiện |

Learn lưu ý: gói cấu hình RapidStart dành cho thiết lập công ty lần đầu; công ty đang chạy thật nên dùng XMLport hoặc API (Bài 35). Dữ liệu từ Dynamics GP, NAV, QuickBooks có công cụ chuyển đổi riêng. Không đổi cột trong workbook xuất ra, nếu không sẽ không nhập lại được.

### Bài tập 5: Environment, Feature Management, Copilot

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Xem environment | Business Central admin center > **Environments** | | Thấy *Production* và *Sandbox*, **State**, phiên bản, cửa sổ cập nhật |
| 2 | Tạo sandbox mới (nếu được) | **Environments** > **New** > **Create Environment** | **Environment Type** *Sandbox*; **Country** VN hoặc quốc gia của bạn; **Version** | Chờ **State** *Active* |
| 3 | Xem tính năng sắp bắt buộc | *Tìm "Feature Management"* | Xem cột **Automatically enabled from**; với một tính năng, chọn **Enabled for** *All Users* trên sandbox | Bắt đầu hướng dẫn **Feature Data Update** nếu tính năng cần cập nhật dữ liệu |
| 4 | Xem Copilot | *Tìm "Copilot & agent capabilities"* | Chọn một tính năng > **Activate** / **Deactivate** | Trạng thái *Active* / *Inactive* |

Gói Premium hoặc Essentials có một environment production và ba sandbox miễn phí. Bản sandbox chặn các lời gọi HTTP ra ngoài của extension cho tới khi bật **Allow HttpClient Requests** trên **Extension Settings**.

## Kiểm tra

- **Approval Request Entries**: PO 620 triệu có dòng *Approved*, người duyệt `TRUONGPMH`.
- **Purchase Orders**: cột **Status** của PO lớn là *Released* sau duyệt; PO nhỏ *Released* không qua duyệt.
- **Change Log Entries**: thấy giá trị cũ và mới của **Unit Cost** `SMP`.
- **Job Queue Entries**: dòng báo cáo tuần ở *Ready*, có **Earliest Start Time**.
- **Effective Permissions** của user mua hàng: không có quyền xóa trên bảng đơn mua.

## Điểm dễ sai

- **Bật workflow trước khi khai Approval User Setup.** Learn yêu cầu thứ tự: khai workflow user và approval user, đặt cách nhận thông báo, rồi mới tạo và bật workflow. Trên **Approval User Setup** cũng phải khai người duyệt trước rồi mới khai người cần người đó duyệt. Đừng bật workflow khi chưa chắc nó sẵn sàng.
- **Người yêu cầu cũng là người duyệt trong nhóm.** Learn ghi: nếu cùng một người vừa là người yêu cầu vừa là người duyệt trong workflow user group, yêu cầu luôn tự được duyệt. Tách vai rõ ràng.
- **Change log mọi trường.** Learn khuyên không dùng kiểu *All Fields*; bảng change log phình nhanh và làm chậm hệ thống. Chọn *Some Fields* và đặt retention policy để xóa bản ghi cũ.
- **Job queue chạy quá dày.** Learn cảnh báo job lặp lại ảnh hưởng hiệu năng; chọn khoảng cách dài nhất chấp nhận được. Job lỗi sẽ dừng, phải bật lại bằng tay.
- **Bật tính năng mới thẳng trên production.** Một số tính năng chạy cập nhật dữ liệu không đảo ngược được; thử trên sandbox có bản sao dữ liệu thật trước.

## Liên hệ khi tự xây ERP

- Phân quyền theo **tập quyền ghép được** (include/exclude) và mức *Indirect* là ý tưởng đáng học: user không sửa trực tiếp bảng sổ cái nhưng service posting vẫn ghi được. Trong NestJS, tách quyền gọi endpoint khỏi quyền ghi bảng mà service nội bộ dùng.
- Workflow phê duyệt nên là **dữ liệu cấu hình** (sự kiện, điều kiện, phản hồi), không hard-code. Trạng thái chứng từ *Open / Pending Approval / Released* là state machine; chặn các hành động như release, post khi còn yêu cầu mở.
- Change log là bảng audit chỉ thêm, ghi `table, record_id, field, old_value, new_value, user, timestamp`. Với PostgreSQL có thể dùng trigger, nhưng nên giới hạn danh sách trường như BC.
- Job queue cần trạng thái rõ (*On Hold, Ready, In Process, Error, Finished*), số lần thử lại, log từng lần chạy; đừng chỉ dùng cron không có lịch sử.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `99.25.010.120` | Review security roles in Business Central ([99-25](../d365-bpc/99-administer-to-operate/99-25-manage-system-access-and-security.md)) |
| `99.25.010.220` | Review and print user access in Business Central ([99-25](../d365-bpc/99-administer-to-operate/99-25-manage-system-access-and-security.md)) |
| `99.25.110.400` | Update security roles for a user in Business Central ([99-25](../d365-bpc/99-administer-to-operate/99-25-manage-system-access-and-security.md)) |
| `99.25.100.400` | Disable a user in Business Central ([99-25](../d365-bpc/99-administer-to-operate/99-25-manage-system-access-and-security.md)) |
| `75.10.010.966` | Define the review and approval process for purchase orders using workflow ([75-10](../d365-bpc/75-source-to-pay/75-10-develop-procurement-and-sourcing-strategy.md)) |
| `90.10.035.801` | Use Workflows to approve journals ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `90.50.040.276` | Post journals automatically via periodic job ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `90.50.040.376` | Publish journal lines from Excel ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `99.01.250.300` | Create a Business Central environment in the Business Central admin center ([99-01](../d365-bpc/99-administer-to-operate/99-01-implement-solutions.md)) |
| `99.20.200.990` | Configure Copilot capabilities for Dynamics 365 Business Central ([99-20](../d365-bpc/99-administer-to-operate/99-20-administer-system-features.md)) |

## Câu hỏi tự kiểm tra

1. User Groups còn nên dùng không? Thay bằng gì?
<details><summary>Đáp án</summary>Không. User groups đã deprecated từ 2023 release wave 1. Dùng permission set (có thể ghép include/exclude) và Security Groups gắn với nhóm Microsoft Entra; có User Groups Migration Guide để chuyển đổi.</details>

2. Profile và permission set khác nhau thế nào?
<details><summary>Đáp án</summary>Profile quyết định Role Center và bố cục trang người dùng thấy. Permission set quyết định người dùng được đọc, thêm, sửa, xóa, chạy đối tượng nào. Đổi profile không cấp thêm quyền.</details>

3. PO 620 triệu sau khi Send Approval Request ở trạng thái gì, và người duyệt xử lý ở đâu?
<details><summary>Đáp án</summary>Pending Approval. Người duyệt mở Requests to Approve (hoặc link trong thông báo), chọn Approve, Reject hoặc Delegate. Duyệt xong PO chuyển Released.</details>

4. Vì sao bật change log xong mà chưa thấy bản ghi?
<details><summary>Đáp án</summary>Thay đổi chỉ hiện trên Change Log Entries sau khi phiên người dùng được làm mới: phiên hết hạn, đổi công ty hoặc Role Center, hoặc đăng xuất rồi đăng nhập.</details>

5. Một job queue entry mới tạo có trạng thái gì, làm sao cho nó chạy?
<details><summary>Đáp án</summary>On Hold. Chọn Set Status to Ready. Nếu lỗi, trạng thái Error, xem Show Error, sửa rồi Set Status to Ready lại.</details>

6. Công ty đang chạy thật muốn nhập thêm 2.000 mặt hàng, dùng Configuration Package có ổn không?
<details><summary>Đáp án</summary>Learn khuyên RapidStart dành cho thiết lập lần đầu; công ty đang vận hành nên dùng XMLport hoặc API. Với sửa ít, Edit in Excel là đủ.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/ui-how-users-permissions
- https://learn.microsoft.com/dynamics365/business-central/ui-define-granular-permissions
- https://learn.microsoft.com/dynamics365/business-central/ui-security-groups
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/upgrade/deprecated-features-user-groups
- https://learn.microsoft.com/dynamics365/business-central/admin-users-profiles-roles
- https://learn.microsoft.com/dynamics365/business-central/across-use-workflows
- https://learn.microsoft.com/dynamics365/business-central/across-set-up-workflows
- https://learn.microsoft.com/dynamics365/business-central/across-how-to-create-workflows
- https://learn.microsoft.com/dynamics365/business-central/across-how-to-set-up-approval-users
- https://learn.microsoft.com/dynamics365/business-central/across-how-use-approval-workflows
- https://learn.microsoft.com/dynamics365/business-central/walkthrough-setting-up-and-using-a-purchase-approval-workflow
- https://learn.microsoft.com/dynamics365/business-central/ui-smart-notifications
- https://learn.microsoft.com/dynamics365/business-central/across-log-changes
- https://learn.microsoft.com/dynamics365/business-central/across-import-data-configuration-packages
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/administration/set-up-standard-company-configuration-packages
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/administration/apply-company-configuration-packages
- https://learn.microsoft.com/dynamics365/business-central/across-work-with-excel
- https://learn.microsoft.com/dynamics365/business-central/admin-job-queues-schedule-tasks
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/administration/tenant-admin-center-environments
- https://learn.microsoft.com/dynamics365/business-central/admin-feature-management
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/administration/feature-management
- https://learn.microsoft.com/dynamics365/business-central/enable-ai
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.purchases.document.purchase-header
