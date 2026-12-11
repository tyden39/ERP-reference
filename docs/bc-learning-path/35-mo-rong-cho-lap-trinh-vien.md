# Bài 35: Mở rộng cho lập trình viên: AL, event, API, tích hợp

[← Lộ trình](README.md) · Trước: [Bài 34](34-quan-tri-he-thong.md) · Tiếp: [Bài 36](36-trien-khai-va-du-an-tong-hop.md)

## Mục tiêu

- Sau bài này bạn hiểu mô hình **extension** của Business Central: không sửa code chuẩn, chỉ thêm đối tượng và gắn vào **event**.
- Sau bài này bạn dựng được dự án AL trong VS Code, publish lên sandbox, thêm một trường mới cho khách hàng và một kiểm tra trước khi giao hàng.
- Sau bài này bạn gọi được **API v2.0** chuẩn bằng OAuth với Microsoft Entra ID từ một service TypeScript/NestJS, và biết khi nào cần custom API page.
- Sau bài này bạn phân biệt được webhook, business event, Power Automate, đồng bộ Dataverse, và biết chọn cái nào cho tích hợp MES/ERP.
- Sau bài này bạn biết cách kiểm thử AL và khác biệt giữa AppSource app và per-tenant extension (PTE).

## Cần biết trước

Học [Bài 01](01-mo-hinh-du-lieu-bc.md) (bảng, chứng từ, entry, posting), [Bài 13](13-ban-hang-cong-no-phai-thu.md) (đơn bán, giao hàng), [Bài 23](23-theo-doi-lo-han-dung.md) (lô và hạn dùng) và [Bài 34](34-quan-tri-he-thong.md) (environment, quyền). Bạn cần một **sandbox** (không làm trên production), VS Code, và quyền đăng ký ứng dụng trong Microsoft Entra ID của tenant thử nghiệm. Nhu cầu nghiệp vụ xuyên suốt: nhà phân phối `NPP-HCM` chỉ nhận lô `SP-800` còn ít nhất 180 ngày hạn dùng khi giao.

## Khái niệm

### Extension thay cho sửa code

Ở BC online bạn **không** sửa được code chuẩn của Microsoft. Mọi tùy biến là một **extension** viết bằng ngôn ngữ **AL**, đóng gói thành file `.app`, publish lên environment. Extension thêm đối tượng mới hoặc mở rộng đối tượng có sẵn, và chen logic vào luồng chuẩn qua **event**. Khi Microsoft cập nhật bản mới hằng tháng, extension vẫn chạy vì nó không chạm vào code gốc.

Công cụ: VS Code + **AL Language extension for Microsoft Dynamics 365 Business Central**. Lệnh **AL: Go!** (Alt+A rồi Alt+L) tạo dự án mới; chọn **Microsoft cloud sandbox** làm server; `Ctrl+F5` để publish và chạy trên sandbox. Dự án có các file:

| File | Vai trò | Thuộc tính đáng chú ý |
|---|---|---|
| `app.json` | Manifest của extension, giống `package.json` | `id` (GUID), `name`, `publisher`, `version`, `platform`, `application`, `idRanges`, `runtime`, `target` (`Cloud` hoặc `OnPrem`), `dependencies` |
| `launch.json` | Cấu hình publish và debug | `type: "al"`, `request: "launch"`, `environmentType: "Sandbox"`, `environmentName`, `tenant`, `startupObjectType`, `startupObjectId`, `breakOnError` |
| `*.al` | Mã nguồn các đối tượng | |

Trong bài này `environmentType` luôn là `"Sandbox"`; không publish thử nghiệm lên production.

### Các loại đối tượng AL

| Đối tượng | Dùng làm gì | Tương tự bên NestJS/PostgreSQL |
|---|---|---|
| `table` / `tableextension` | Bảng mới / thêm trường vào bảng chuẩn | Entity, migration thêm cột |
| `page` / `pageextension` | Màn hình mới / thêm trường, hành động vào màn hình chuẩn | Component React |
| `codeunit` | Gói logic, subscriber, posting routine | Service |
| `report` / `reportextension` | Báo cáo, batch job | Job xuất báo cáo |
| `query`, `xmlport` | Truy vấn đọc nhiều bảng; nhập xuất file XML/CSV | View SQL; importer |
| `enum` / `enumextension` | Danh sách giá trị mở rộng được | Enum TypeScript, nhưng extension khác thêm được giá trị |
| `interface` | Hợp đồng, enum có thể gắn implementation | Interface + provider |
| `permissionset` | Quyền đi kèm extension | Policy RBAC |
| `profile`, `pagecustomization` | Role Center, bố cục theo vai trò | Layout theo role |

### Event: publisher, subscriber

Một **event publisher** là thủ tục rỗng chỉ có chữ ký; code chuẩn **raise** (gọi) nó tại các điểm quan trọng. **Subscriber** là thủ tục trong codeunit của bạn, khai bằng thuộc tính `[EventSubscriber(...)]`, chạy khi event được raise. Nhiều subscriber có thể gắn vào cùng một event, chạy theo thứ tự không xác định. Các loại event theo Learn:

| Loại | Thuộc tính | Ghi chú |
|---|---|---|
| Business event, integration event, internal event | `[BusinessEvent]`, `[IntegrationEvent]`, `[InternalEvent]` | Do lập trình viên khai; code chuẩn dùng nhiều integration event dạng `OnBefore...`, `OnAfter...` |
| Trigger event, global event | Không cần khai | Runtime tự phát, ví dụ `OnBeforeValidateEvent` trên page, table |
| External business event | `[ExternalBusinessEvent]` | Báo cho hệ thống bên ngoài (preview), xem phần tích hợp |

Cú pháp theo Learn: `[EventSubscriber(ObjectType::<loại>, <đối tượng>, '<tên event>', '<phần tử>', <SkipOnMissingLicense>, <SkipOnMissingPermission>)]`. Trong VS Code, snippet `teventsub` tạo khung subscriber, và `Shift+Alt+E` tra cứu event rồi chèn đúng chữ ký. Luôn dùng cách này thay vì gõ tay chữ ký event chuẩn.

### Posting routine ở mức khái niệm

Bấm **Post** trên đơn bán sẽ chạy codeunit `"Sales-Post"` (ID 80). Nó kiểm tra chứng từ, rồi gọi các routine ghi sổ chuyên biệt để sinh Item Ledger Entry, Value Entry, Cust. Ledger Entry, G/L Entry, tạo chứng từ đã post (shipment, invoice), tất cả trong **một transaction**. Lỗi ở bất kỳ đâu (kể cả trong subscriber của bạn gọi `Error`) thì toàn bộ bị rollback, không có entry nào nửa vời. Microsoft đã tách phần hạch toán hóa đơn ra interface `"Invoice Posting"` và codeunit `"Sales Post Invoice"` để extension thay thế được cách gom G/L Entry. Bạn không sửa các codeunit này; bạn đặt kiểm tra hoặc bổ sung dữ liệu qua event của chúng.

```mermaid
sequenceDiagram
  participant U as Người dùng
  participant SP as Sales-Post (ID 80)
  participant EXT as Subscriber của bạn
  participant DB as Bảng entry
  U->>SP: Post (Ship)
  SP->>EXT: raise OnBefore... (kiểm tra hạn dùng)
  EXT-->>SP: Error nếu vi phạm (rollback)
  SP->>DB: Item Ledger, Value, Cust. Ledger, G/L Entry
  SP->>EXT: raise OnAfter... (ví dụ báo MES)
  SP-->>U: Posted Sales Shipment
```

### Tích hợp

| Cách | Bản chất | Khi nào dùng |
|---|---|---|
| **API v2.0** chuẩn | REST, OData v4, endpoint như `customers`, `items`, `salesOrders`, `salesOrderLines` | Đọc ghi dữ liệu nghiệp vụ từ hệ thống ngoài |
| Custom API page | `page` có `PageType = API`, tự đặt `APIPublisher`, `APIGroup`, `APIVersion` | Cần trường riêng (ví dụ trường hạn dùng mới) hoặc bảng riêng |
| Web services (OData/SOAP từ page, codeunit) | Công bố đối tượng có sẵn | Công bố nhanh page, codeunit có sẵn |
| Webhooks (`subscriptions`) | BC gọi `notificationUrl` của bạn khi bản ghi đổi | Đồng bộ gần thời gian thực mà không polling |
| Business events | `ExternalBusinessEvent`, đăng ký qua `externaleventsubscriptions` hoặc Power Automate | Báo sự kiện nghiệp vụ (đơn đã post); chỉ gửi sau khi transaction commit, rollback thì không gửi (preview) |
| Power Automate, connector **Dynamics 365 Business Central** | Flow tự động hoặc chạy tay | Quy trình nhẹ, người dùng nghiệp vụ tự dựng. Learn ghi connector chưa hỗ trợ xác thực S2S |
| Dataverse | Đồng bộ bảng qua **Integration Table Mappings**, hoặc virtual table | Kết nối Dynamics 365 Sales, Power Apps |

**URL API chuẩn (online):** `https://api.businesscentral.dynamics.com/v2.0/{environment name}/api/v2.0/companies({id})/{endpoint}`. Custom API: `.../api/{API publisher}/{API group}/{API version}/companies({id})/{endpoint}`.

**Xác thực.** BC online dùng OAuth với Microsoft Entra ID. Với service chạy nền (MES gọi BC), dùng luồng **client credentials** (service-to-service): đăng ký ứng dụng trong Microsoft Entra, cấp quyền ứng dụng **API.ReadWrite.All** của **Dynamics 365 Business Central**, tạo client secret; trong BC mở **Microsoft Entra applications**, tạo **Microsoft Entra application Card** với **Client ID**, đặt **State** *Enabled*, gán permission set tối thiểu (không được gán **SUPER**). Token lấy ở `https://login.microsoftonline.com/<tenantId>/oauth2/v2.0/token` với scope `https://api.businesscentral.dynamics.com/.default`. Quyền của ứng dụng là permission set gán cho nó; về license cho truy cập không tương tác, Learn dẫn tới license guide của Microsoft.

**Kiểm thử.** Test viết trong codeunit có `Subtype = Test`, mỗi test là thủ tục gắn `[Test]`. Microsoft cung cấp **Test Toolkit** (Test Runner, thư viện Any, test framework), kết quả xem trên trang **Test Tool**. Learn khuyên chạy bộ test lớn trong container Docker (`-includeTestToolkit`), sandbox chỉ hợp cho chạy tay ít test.

**AppSource hay PTE.** App trên Marketplace (AppSource) là *global app*, phát hành cho nhiều khách. **Per-tenant extension (PTE)** gắn với một environment của một khách, bạn tự quyết publish, nâng cấp; upload qua **Manage Apps** trong admin center (cách được khuyên) hoặc **Extension Management**. Extension publish từ VS Code lên sandbox là *DEV extension*, chỉ tồn tại ở sandbox; khi sandbox được nâng cấp hoặc chuyển vị trí, DEV extension bị gỡ cài đặt (dữ liệu vẫn còn), phải publish lại. Dự án nội bộ cho nhà máy sữa bột là PTE.

## Thực hành trên Business Central

### Bài tập 1: Dựng dự án và publish lên sandbox

| # | Làm gì | Ở đâu | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Cài công cụ | VS Code > Extensions | **AL Language extension for Microsoft Dynamics 365 Business Central** | Có lệnh AL |
| 2 | Tạo dự án | `Alt+A`, `Alt+L` (**AL: Go!**) | Thư mục trống `sua-shelf-life`; server **Microsoft cloud sandbox**; đăng nhập tài khoản sandbox | Có `app.json`, `launch.json`, file mẫu |
| 3 | Sửa manifest | `app.json` | `name` "Sua Shelf Life", `publisher` tên nhóm bạn, `idRanges` 50100 đến 50149 | Dải ID riêng |
| 4 | Trỏ đúng sandbox | `launch.json` | `environmentType` `"Sandbox"`, `environmentName` tên sandbox của bạn, `startupObjectId` 22 (như ví dụ trên Learn) | |
| 5 | Publish | `Ctrl+F5` | | Trình duyệt mở sandbox; trên **Extension Management** thấy extension |

### Bài tập 2: Thêm trường "Hạn dùng tối thiểu khi giao (ngày)" cho khách

Tạo file `CustomerShelfLife.al`:

```al
tableextension 50100 "Customer Shelf Life" extends Customer
{
    fields
    {
        field(50100; "Min. Shelf Life Days"; Integer)
        {
            Caption = 'Hạn dùng tối thiểu khi giao (ngày)';
            DataClassification = CustomerContent;
            MinValue = 0;
        }
    }
}

pageextension 50100 "Customer Card Shelf Life" extends "Customer Card"
{
    layout
    {
        addafter(Name)
        {
            field("Min. Shelf Life Days"; Rec."Min. Shelf Life Days")
            {
                ApplicationArea = All;
                ToolTip = 'Số ngày hạn dùng còn lại tối thiểu của lô khi giao cho khách này.';
            }
        }
    }
}
```

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Publish lại | `Ctrl+F5` | | Không lỗi biên dịch |
| 2 | Nhập giá trị | *Tìm (Alt+Q) "Customers"* > `NPP-HCM` | **Hạn dùng tối thiểu khi giao (ngày)** = 180 | Trường mới hiện sau **Name** |
| 3 | Thử ràng buộc | Cùng thẻ | Nhập -5 | Bị từ chối vì `MinValue = 0` (chỉ kiểm khi nhập trên giao diện) |

### Bài tập 3: Kiểm tra hạn dùng trước khi post giao hàng

Tạo file `ShelfLifeCheck.al`. Event `OnBeforePostSalesDoc` của `"Sales-Post"` và chữ ký của nó *chưa kiểm trên Learn* (trang tham chiếu codeunit quá dài, không đọc tới phần event). Trong VS Code, đặt con trỏ trong codeunit, bấm `Shift+Alt+E`, tìm `Sales-Post` và chọn event tương ứng để chèn chữ ký chính xác của phiên bản bạn đang dùng. Mã dưới đây chỉ khai tham số đầu tiên.

```al
codeunit 50101 "Shelf Life Check"
{
    // Tên event và chữ ký: chèn bằng Shift+Alt+E cho đúng phiên bản.
    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Sales-Post", 'OnBeforePostSalesDoc', '', false, false)]
    local procedure CheckShelfLifeOnBeforePostSalesDoc(var SalesHeader: Record "Sales Header")
    var
        Customer: Record Customer;
        SalesLine: Record "Sales Line";
        EarliestExpiry: Date;
    begin
        if not SalesHeader.Ship then exit;
        if not Customer.Get(SalesHeader."Sell-to Customer No.") then exit;
        if Customer."Min. Shelf Life Days" = 0 then exit;
        SalesLine.SetRange("Document Type", SalesHeader."Document Type");
        SalesLine.SetRange("Document No.", SalesHeader."No.");
        SalesLine.SetRange(Type, SalesLine.Type::Item);
        SalesLine.SetFilter("Qty. to Ship", '<>0');
        if SalesLine.FindSet() then
            repeat
                EarliestExpiry := GetEarliestExpirationDate(SalesLine);
                if (EarliestExpiry <> 0D) and
                   (EarliestExpiry - SalesHeader."Posting Date" < Customer."Min. Shelf Life Days")
                then
                    Error(ShelfLifeErr, SalesLine."No.", EarliestExpiry, Customer."No.", Customer."Min. Shelf Life Days");
            until SalesLine.Next() = 0;
    end;

    local procedure GetEarliestExpirationDate(SalesLine: Record "Sales Line"): Date
    begin
        // Đọc hạn dùng sớm nhất của các lô đã gán cho dòng qua item tracking (Bài 23).
        // Để trống trong ví dụ: trả về 0D nghĩa là chưa biết, không chặn.
        exit(0D);
    end;

    var
        ShelfLifeErr: Label 'Mặt hàng %1 có lô hết hạn ngày %2. Khách %3 yêu cầu còn ít nhất %4 ngày.';
}
```

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Hoàn thiện hàm đọc hạn dùng | `GetEarliestExpirationDate` | Lấy hạn dùng từ thông tin lô đã gán (xem Bài 23) | Hàm trả về ngày thật |
| 2 | Publish | `Ctrl+F5` | | Không lỗi |
| 3 | Thử vi phạm | *Tìm "Sales Orders"*, đơn `NPP-HCM` 10.000 lon `SP-800`, gán lô hết hạn sau 90 ngày > **Post** > *Ship* | | Thông báo lỗi tiếng Việt; không có Posted Sales Shipment, không có Item Ledger Entry |
| 4 | Thử hợp lệ | Gán lô còn 300 ngày > **Post** > *Ship* | | Giao hàng được post bình thường |

### Bài tập 4: Gọi API v2.0 từ TypeScript

| # | Làm gì | Ở đâu | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Đăng ký ứng dụng | Microsoft Entra admin center > App registrations | Single tenant; **API permissions** > **Dynamics 365 Business Central** > **Application permissions** > **API.ReadWrite.All**; tạo client secret | Có client ID, secret |
| 2 | Khai trong BC | *Tìm (Alt+Q) "Microsoft Entra applications"* > **New** | **Client ID**; **State** *Enabled*; permission set đủ đọc khách, tạo đơn bán (tên tùy bản) | Ứng dụng có quyền |
| 3 | Chạy script | Node 18+ (có `fetch` sẵn) | Biến môi trường `BC_TENANT_ID`, `BC_CLIENT_ID`, `BC_CLIENT_SECRET`, `BC_ENV` | In ra khách `NPP-HCM` và số đơn bán mới |

```ts
const { BC_TENANT_ID, BC_CLIENT_ID, BC_CLIENT_SECRET, BC_ENV = 'sandbox' } = process.env;
const BASE = `https://api.businesscentral.dynamics.com/v2.0/${BC_ENV}/api/v2.0`;

async function getToken(): Promise<string> {
  const res = await fetch(`https://login.microsoftonline.com/${BC_TENANT_ID}/oauth2/v2.0/token`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({ grant_type: 'client_credentials', client_id: BC_CLIENT_ID!,
      client_secret: BC_CLIENT_SECRET!, scope: 'https://api.businesscentral.dynamics.com/.default' }),
  });
  if (!res.ok) throw new Error(`Token ${res.status}`);
  return (await res.json()).access_token;
}

async function main() {
  const auth = { Authorization: `Bearer ${await getToken()}` };
  const companies = await (await fetch(`${BASE}/companies`, { headers: auth })).json();
  const company = companies.value[0]; // chọn công ty theo tên trong thực tế
  const c = `${BASE}/companies(${company.id})`;
  const q = encodeURIComponent("number eq 'NPP-HCM'");
  const customers = await (await fetch(`${c}/customers?$filter=${q}`, { headers: auth })).json();
  console.log(customers.value[0]?.displayName, customers.value[0]?.balanceDue);
  const res = await fetch(`${c}/salesOrders`, {
    method: 'POST', headers: { ...auth, 'Content-Type': 'application/json' },
    body: JSON.stringify({ customerNumber: 'NPP-HCM', orderDate: '2026-12-15' }),
  });
  const order = await res.json();
  console.log(res.status, order.number, order.status);
  // Dòng đơn: POST tới `${c}/salesOrders(${order.id})/salesOrderLines`
}

main().catch(console.error);
```

Learn mô tả API là OData v4, nên dùng được các tham số truy vấn OData như `$filter`; Learn có ví dụ lọc hóa đơn bán còn mở trên 1000: `salesInvoices?$filter=status eq 'Open' and totalAmountExcludingTax gt 1000.00` (so sánh bằng `eq`, `gt`, nối điều kiện bằng `and`). Thuộc tính `number`, `displayName`, `balanceDue` (customer) và `customerNumber`, `orderDate`, `status` (salesOrder) lấy từ trang tham chiếu API v2.0. Đơn bán có hành động gắn `Microsoft.NAV.shipAndInvoice` để giao và xuất hóa đơn qua API.

### Bài tập 5: Đưa trường mới ra API và nhận webhook

| # | Làm gì | Ở đâu | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo custom API page | File `CustomerShelfLifeApi.al` | `PageType = API`; `APIPublisher = 'suabot'`; `APIGroup = 'quality'`; `APIVersion = 'v1.0'`; `EntityName = 'customerShelfLife'`; `EntitySetName = 'customerShelfLifes'`; `SourceTable = Customer`; `DelayedInsert = true`; trường `id` lấy `Rec.SystemId`, `number`, `minShelfLifeDays` | Endpoint `.../api/suabot/quality/v1.0/companies({id})/customerShelfLifes` |
| 2 | Đăng ký webhook | `POST .../api/v2.0/subscriptions` | `notificationUrl` của service NestJS; `resource` `/api/v2.0/companies({id})/customers`; `clientState` tùy chọn | BC gọi `notificationUrl` kèm `validationToken`; service trả lại đúng token với mã 200 |
| 3 | Gia hạn | `PATCH .../subscriptions({id})` trước 3 ngày | | Subscription không hết hạn |

APIPublisher, APIGroup, EntityName, EntitySetName và thuộc tính dùng camelCase, chỉ chữ và số; APIVersion theo mẫu vX.Y hoặc beta. Webhook gửi sau khoảng 30 giây kể từ thay đổi đầu tiên; nếu hơn 1.000 bản ghi đổi trong khoảng đó, BC gửi một thông báo `collection`.

### Bài tập 6: Một test codeunit

| # | Làm gì | Ở đâu | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo codeunit test | File `ShelfLifeTests.al` | `codeunit 50150 "Shelf Life Tests"` có `Subtype = Test;`, một thủ tục `[Test]` tạo khách thử, gán `"Min. Shelf Life Days" := 180`, đọc lại và `Error` nếu giá trị khác 180 | Biên dịch được |
| 2 | Chạy test | *Tìm (Alt+Q) "Test Tool"* hoặc từ VS Code | | Test báo thành công |

Test thật nên tự tạo dữ liệu thay vì dựa vào khách có sẵn.

## Kiểm tra

- **Extension Management** trên sandbox: extension "Sua Shelf Life" đã cài, publisher và version đúng `app.json`.
- Thẻ `NPP-HCM` hiện trường mới; đổi giá trị rồi xem trên **Change Log Entries** nếu đã bật cho bảng Customer (Bài 34).
- Post giao hàng với lô vi phạm: không sinh Posted Sales Shipment, không có Item Ledger Entry mới (rollback toàn bộ).
- Script TypeScript tạo đơn không lỗi; trên **Sales Orders** thấy đơn mới của `NPP-HCM`.
- `GET .../customerShelfLifes` trả về `minShelfLifeDays` = 180 cho `NPP-HCM`.

## Điểm dễ sai

- **Gõ tay chữ ký event chuẩn.** Event của Microsoft thêm tham số qua các bản; chữ ký sai làm lỗi biên dịch hoặc subscriber không chạy. Dùng `Shift+Alt+E` và đọc lại sau mỗi lần nâng cấp.
- **Gọi `Commit` hoặc thao tác ngoài transaction trong subscriber posting.** Posting cần chạy trọn hoặc rollback trọn. Gọi API bên ngoài (báo MES) trong `OnBefore...` sẽ gửi đi dù post bị lỗi sau đó; hãy dùng business event (gửi sau commit) hoặc job queue.
- **Dùng `IsHandled` để bỏ qua logic chuẩn.** Nhiều event `OnBefore...` có tham số cho phép bỏ qua code chuẩn. Bật nó là tự gánh toàn bộ logic thay Microsoft; hai extension cùng làm vậy sẽ xung đột. Chỉ dùng khi thật cần. Theo Learn, subscriber đặt `IsHandled` = true thì code gọi bỏ qua phần code chuẩn phía sau event; pattern này chỉ cho một subscriber thực sự chạy, và Microsoft khuyên dùng ở mức tối thiểu.
- **Trùng ID và tên đối tượng.** Hai extension có đối tượng trùng ID hoặc trùng tên trên cùng environment sẽ xung đột: Learn ghi object ID phải duy nhất trong mỗi environment, và extension thứ hai có đối tượng trùng tên sẽ cài thất bại. Chia dải `idRanges` cho từng extension của nhóm ngay từ đầu.
- **Dùng tài khoản người thật cho tích hợp.** Token người dùng hết hạn khoảng một giờ và cần đăng nhập tương tác. Service nền dùng client credentials với permission set tối thiểu.

## Liên hệ khi tự xây ERP

- **Posting routine = một use case trong một transaction.** Trong NestJS, `PostSalesShipmentService.execute()` mở `queryRunner`/transaction PostgreSQL, kiểm tra, ghi các bảng entry chỉ thêm, tạo chứng từ đã post, rồi commit. Lỗi ở đâu thì rollback hết, giống BC.
- **Event `OnBefore/OnAfter` = hook đồng bộ trong transaction.** Có thể mô phỏng bằng một registry các handler được gọi tuần tự trong cùng transaction (khác `EventEmitter2` mặc định chạy bất đồng bộ, không nằm trong transaction). Handler `OnBefore` dùng để chặn, `OnAfter` để bổ sung dữ liệu cùng transaction.
- **Thông báo ra ngoài phải sau commit.** BC chỉ gửi business event sau khi transaction commit; rollback thì không gửi. Bên bạn dùng bảng outbox ghi trong cùng transaction, worker đọc outbox gửi sang MES hoặc gọi webhook; không gọi HTTP bên trong transaction.
- **Mở rộng không sửa lõi.** Thiết kế module lõi với điểm mở rộng rõ (event, interface + provider, cột mở rộng theo bảng phụ) để module của khách không phải fork lõi. Đó là bài học lớn nhất của mô hình extension AL.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `99.01.250.300` | Create a Business Central environment in the Business Central admin center ([99-01](../d365-bpc/99-administer-to-operate/99-01-implement-solutions.md)) |
| `99.01.260.300` | Install Business Central apps and extensions in the Business Central admin center ([99-01](../d365-bpc/99-administer-to-operate/99-01-implement-solutions.md)) |
| `99.01.260.520` | Install a third-party extension from AppSource into a Business Central environment ([99-01](../d365-bpc/99-administer-to-operate/99-01-implement-solutions.md)) |
| `90.10.035.701` | Use Power Automate flows with Business events to approve journals ([90-10](../d365-bpc/90-record-to-report/90-10-define-accounting-policies.md)) |
| `90.50.040.326` | Use Power Automate to review and approve journal entries ([90-50](../d365-bpc/90-record-to-report/90-50-record-financial-transactions.md)) |
| `65.20.025.376` | Sync orders between Dynamics 365 Sales and Dynamics 365 Business Central ([65-20](../d365-bpc/65-order-to-cash/65-20-manage-sales-orders.md)) |

## Câu hỏi tự kiểm tra

1. Vì sao trên BC online không sửa trực tiếp codeunit `"Sales-Post"`?
<details><summary>Đáp án</summary>Code chuẩn của Microsoft không sửa được ở online; tùy biến phải là extension. Logic thêm vào luồng posting qua event subscriber, nhờ vậy bản cập nhật hằng tháng không phá tùy biến.</details>

2. Subscriber của bạn gọi `Error` trong lúc post giao hàng. Điều gì xảy ra với Item Ledger Entry và G/L Entry?
<details><summary>Đáp án</summary>Không có entry nào được ghi. Posting chạy trong một transaction; lỗi làm rollback toàn bộ.</details>

3. MES cần biết ngay khi đơn bán được post. Dùng webhook, business event hay polling API?
<details><summary>Đáp án</summary>Business event phù hợp nhất cho sự kiện nghiệp vụ (đơn đã post), gửi sau commit. Webhook (subscriptions) phù hợp khi cần biết bản ghi thay đổi, có độ trễ khoảng 30 giây. Polling là phương án cuối.</details>

4. Service chạy nền gọi API nên xác thực thế nào?
<details><summary>Đáp án</summary>OAuth client credentials (S2S): ứng dụng Microsoft Entra có quyền API.ReadWrite.All, khai trên Microsoft Entra application Card trong BC với State Enabled và permission set tối thiểu, scope https://api.businesscentral.dynamics.com/.default.</details>

5. Muốn đưa trường `Min. Shelf Life Days` ra API, mở rộng API `customers` chuẩn được không?
<details><summary>Đáp án</summary>Không. Page loại API không mở rộng bằng pageextension được; phải tạo API page mới với APIPublisher, APIGroup, APIVersion riêng.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-get-started
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-json-files
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-json-launch-file
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-reference-overview
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-table-ext-object
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-events-in-al
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-subscribing-to-events
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-invoice-posting-example
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/codeunit/microsoft.sales.posting.sales-post
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.sales.document.sales-header
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/api-reference/v2.0/endpoints-apis-for-dynamics
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/api-reference/v2.0/resources/dynamics_customer
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/api-reference/v2.0/resources/dynamics_salesorder
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-api-pagetype
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/administration/automation-apis-using-s2s-authentication
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/api-reference/v2.0/dynamics-subscriptions
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/business-events-overview
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/powerplatform/power-automate-overview
- https://learn.microsoft.com/dynamics365/business-central/admin-synchronizing-business-central-and-sales
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-testing-application
- https://learn.microsoft.com/training/modules/extend-tables-page-objects/2-customer-table
- https://learn.microsoft.com/training/modules/introduction-test-automation/3-install-run-test-toolkit
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-extension-types-and-scope
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-connect-apps-filtering
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-use-ishandled-pattern
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/avs-diagnostics/diagnostic-avs0110
- https://learn.microsoft.com/dynamics365/business-central/dev-itpro/upgrade/upgrade-pte-merge-conflict
