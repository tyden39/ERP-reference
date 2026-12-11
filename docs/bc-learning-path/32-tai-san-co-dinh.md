# Bài 32: Tài sản cố định (Acquire to dispose 10)

[← Lộ trình](README.md) · Trước: [Bài 31](31-dimension-phan-tich.md) · Tiếp: [Bài 33](33-da-cong-ty-ngoai-te.md)

## Mục tiêu

- Sau bài này bạn thiết lập được phân hệ **Fixed Assets** (tài sản cố định) của Business Central: lớp tài sản, vị trí, sổ khấu hao, nhóm hạch toán.
- Sau bài này bạn ghi tăng được một tài sản bằng hai cách: qua **Purchase Invoice** (hóa đơn mua) và qua **Fixed Asset G/L Journal** (nhật ký TSCĐ ghi sổ cái).
- Sau bài này bạn chạy được batch job **Calculate Depreciation** (tính khấu hao) theo tháng và đọc được **FA Ledger Entries** (sổ chi tiết TSCĐ).
- Sau bài này bạn ghi được chi phí bảo dưỡng, hiểu cách thanh lý tài sản và biết báo cáo nào dùng để đối chiếu TSCĐ với sổ cái.
- Sau bài này bạn đối chiếu được bút toán của BC với tài khoản 211, 214, 6274 theo Thông tư 200.

## Cần biết trước

Học xong [Bài 10](10-tai-chinh-co-ban.md) (hệ thống tài khoản, nhật ký chung, VAT) và [Bài 12](12-mua-hang-cong-no-phai-tra.md) (hóa đơn mua, NCC). Bài 31 giúp bạn gắn dimension cho chi phí khấu hao nếu muốn phân tích theo xưởng. Dữ liệu cần có: sandbox CRONUS, quyền tạo tài khoản sổ cái. Bài này thêm một NCC thiết bị mới `V-MAYMOC` (nhà cung cấp máy móc) vì các NCC `V-NLC`, `V-VICHAT`, `V-BAOBI` của lộ trình chỉ bán nguyên liệu và bao bì.

## Khái niệm

**Nghiệp vụ.** Nhà máy sữa bột mua một **máy chiết rót lon** giá 1.200.000.000 đồng (chưa VAT 10%), đưa vào dùng ngày 01/12/2026, khấu hao đường thẳng 10 năm, giá trị thu hồi ước tính bằng 0. Mỗi tháng nhà máy phải ghi chi phí khấu hao 1.200.000.000 / 120 = **10.000.000 đồng** vào chi phí sản xuất chung. Vòng đời tài sản trên Learn gồm: ghi tăng (acquisition), khấu hao (depreciation), đánh giá lại (revaluation), giảm giá trị (impairment), thanh lý (disposal).

**Cách BC mô hình hóa.** Mỗi tài sản là một thẻ **Fixed Asset Card**. Giá trị tài sản không nằm trên thẻ mà nằm trong **sổ khấu hao** (depreciation book). Một tài sản có thể gắn nhiều sổ, mỗi sổ có điều kiện riêng (ví dụ một sổ cho báo cáo tài chính 10 năm, một sổ cho thuế 8 năm). Mọi giao dịch sinh ra **FA Ledger Entry**, có trường **FA Posting Type** (loại ghi sổ: *Acquisition Cost*, *Depreciation*, *Disposal*...). Nếu sổ khấu hao bật tích hợp sổ cái, giao dịch đi qua **Fixed Asset G/L Journal** và sinh thêm G/L Entry; nếu tắt, giao dịch đi qua **Fixed Asset Journal** và chỉ nằm ở sổ TSCĐ (dùng cho quản trị nội bộ). Chi phí bảo dưỡng sinh **Maintenance Ledger Entry**; bảo hiểm sinh bút toán ở sổ bảo hiểm (insurance coverage ledger).

| Thành phần | Trang BC | Vai trò |
|---|---|---|
| Thiết lập chung | **Fixed Assets Setup** | Số chứng từ, tùy chọn như **Allow Posting to Main Assets**, **Automatic Insurance Posting** |
| Phân loại | **FA Classes**, **FA Subclasses** | Hai tầng: hữu hình / vô hình, rồi máy móc / nhà xưởng / phương tiện |
| Vị trí | **FA locations** | Tài sản đặt ở đâu (khác với location kho hàng) |
| Sổ khấu hao | **Depreciation Books** / **Depreciation Book Card** | Quy tắc tính, FastTab **Integration** quyết định giao dịch nào ghi sổ cái |
| Nhóm hạch toán | **FA Posting Groups** / **FA Posting Group Card** | Tài khoản nguyên giá, hao mòn, chi phí khấu hao, thanh lý, bảo dưỡng |
| Loại bảo dưỡng | **Maintenance** | Mã công việc bảo dưỡng, ví dụ bảo dưỡng định kỳ, sửa chữa |
| Bảo hiểm | **Insurance**, **Insurance Journals** | Hợp đồng bảo hiểm và giá trị được bảo hiểm |

**Phương pháp khấu hao** (theo Learn): *Straight-Line* (đường thẳng), *Declining-Balance 1*, *Declining-Balance 2* (số dư giảm dần, cần **Declining-Balance %**), *DB1/SL*, *DB2/SL* (lấy số lớn hơn giữa giảm dần và đường thẳng), *Manual* (không tự tính, dùng cho đất), *User-Defined* (bảng tỷ lệ tự định nghĩa). Tùy chọn **Use Half-Year Convention** chỉ áp dụng cho một số phương pháp. Mặc định BC tính theo năm 360 ngày (12 tháng × 30 ngày); muốn theo lịch thật thì bật **Fiscal Year 365 Days** trên sổ khấu hao. Với khấu hao đường thẳng theo tháng ở Việt Nam, năm 360 ngày cho mỗi tháng đúng 30 ngày, tiện cho đối chiếu.

```mermaid
flowchart LR
  A[Fixed Asset Card<br/>TS-CHIET01] --> B[Purchase Invoice<br/>Type = Fixed Asset]
  A --> C[Fixed Asset G/L Journal<br/>FA Posting Type = Acquisition Cost]
  B --> D[(FA Ledger Entry<br/>Acquisition Cost)]
  C --> D
  D --> E[Calculate Depreciation<br/>hằng tháng]
  E --> F[Fixed Asset G/L Journal<br/>Depreciation] --> G[(FA Ledger Entry<br/>Depreciation)]
  A --> H[Purchase Invoice<br/>FA Posting Type = Maintenance] --> I[(Maintenance Ledger Entry)]
  G --> J[Fixed Asset G/L Journal<br/>Disposal] --> K[(FA Ledger Entry<br/>Disposal)]
```

## Thực hành trên Business Central

Tài khoản sổ cái trong CRONUS khác hệ tài khoản Việt Nam. Ở mọi bài tập, hãy chọn tài khoản CRONUS có vai trò tương ứng (tài sản cố định, hao mòn lũy kế, chi phí khấu hao...) hoặc tạo tài khoản mới mang số 211, 2141, 6274 nếu bạn muốn nhìn cho quen. Số tiền nhập nguyên con số, hệ thống hiểu là nội tệ của công ty demo.

### Bài tập 1: Thiết lập phân hệ

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Xem thiết lập chung | *Tìm (Alt+Q) "Fixed Assets Setup"* | Xem sổ khấu hao mặc định và số chứng từ tài sản. Không đổi gì nếu CRONUS đã có | Biết sổ mặc định, ví dụ `COMPANY` (tên cụ thể tùy bản) |
| 2 | Tạo lớp tài sản | *Tìm "FA Classes"* | Code `HUUHINH`, tên "TSCĐ hữu hình" | Một dòng lớp mới |
| 3 | Tạo phân lớp | *Tìm "FA Subclasses"* | Code `MAYMOC`, tên "Máy móc thiết bị", trỏ về lớp `HUUHINH` | Phân lớp thuộc lớp hữu hình |
| 4 | Tạo vị trí tài sản | *Tìm "FA locations"* | Code `NM1-XUONG`, tên "Xưởng đóng lon nhà máy 1" | Vị trí mới, độc lập với location kho `NM1` |
| 5 | Tạo nhóm hạch toán | *Tìm "FA Posting Groups"* > **New** | **Code** `MAYMOC`; **Acquisition Cost Account** ~ 211; **Accum. Depreciation Account** ~ 2141; **Depreciation Expense Acc.** ~ 6274; **Acq. Cost Acc. on Disposal** ~ 211; **Accum. Depr. Acc. on Disposal** ~ 2141; **Gains Acc. on Disposal** ~ 711; **Losses Acc. on Disposal** ~ 811; **Maintenance Expense Account** ~ 6277 | **FA Posting Group Card** đủ tài khoản |
| 6 | Kiểm tra tích hợp sổ cái | *Tìm "Depreciation Books"* > chọn sổ mặc định > **Edit** | FastTab **Integration**: bật cho nghiệp vụ ghi tăng và khấu hao | Giao dịch của sổ này sẽ đi qua **Fixed Asset G/L Journal** |
| 7 | Tạo mã bảo dưỡng | *Tìm "Maintenance"* | `BD-DINHKY` "Bảo dưỡng định kỳ", `SUACHUA` "Sửa chữa" | Hai mã công việc bảo dưỡng |

### Bài tập 2: Tạo thẻ tài sản máy chiết rót

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo thẻ | *Tìm "Fixed Assets"* > **New** | **Description** "Máy chiết rót lon dây chuyền 1"; **Class Code** `HUUHINH`; **Subclass Code** `MAYMOC`; vị trí `NM1-XUONG` | Thẻ mới, số do number series cấp, ghi lại là `TS-CHIET01` cho dễ theo dõi |
| 2 | Gắn sổ khấu hao | FastTab **Depreciation Book** trên thẻ | Sổ mặc định; **FA Posting Group** `MAYMOC`; **Depreciation Method** *Straight-Line*; **Depreciation Starting Date** 01/12/2026; **No. of Depreciation Years** 10 | Ngày kết thúc khấu hao được điền theo số năm (kiểm tra trên màn hình) |
| 3 | Thông tin bảo dưỡng | FastTab **Maintenance** | **Vendor No.** `V-MAYMOC`; **Maintenance Vendor No.** `V-MAYMOC` | Thẻ biết NCC bảo dưỡng |
| 4 | Không bấm **Acquire** | Thông báo *You are ready to acquire the fixed asset.* | Bỏ qua, vì sẽ ghi tăng bằng hóa đơn mua ở bài tập 3 | **Book Value** vẫn bằng 0 |

### Bài tập 3: Ghi tăng qua hóa đơn mua

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo NCC thiết bị | *Tìm "Vendors"* > **New** | `V-MAYMOC`, nhóm posting nội địa có sẵn trong CRONUS (kiểm tra trên công ty demo của bạn) | NCC mới |
| 2 | Lập hóa đơn | *Tìm "Purchase Invoices"* > **New** | **Vendor No.** `V-MAYMOC`; **Posting Date** 01/12/2026 | Hóa đơn nháp |
| 3 | Thêm dòng tài sản | FastTab **Lines** | **Type** *Fixed Asset*; **No.** `TS-CHIET01`; Quantity 1; đơn giá 1.200.000.000; nhóm VAT 10% nếu có; **FA Posting Type** để *Acquisition Cost* | Dòng tài sản, VAT 120.000.000 |
| 4 | Ghi sổ | **Post** | | Hóa đơn mua đã ghi sổ; **Book Value** trên thẻ = 1.200.000.000 |

**Cách thay thế: Fixed Asset G/L Journal.** Dùng khi tài sản không mua qua hóa đơn NCC, ví dụ nhận góp vốn hoặc chuyển số dư đầu kỳ từ hệ thống cũ. Làm với một tài sản khác, đừng ghi tăng `TS-CHIET01` lần hai.

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Tạo tài sản thứ hai | *Tìm "Fixed Assets"* > **New** | "Xe nâng kho thành phẩm", `MAYMOC`, *Straight-Line*, 8 năm, bắt đầu 01/12/2026 | Thẻ `TS-XENANG01` |
| 2 | Lập dòng nhật ký | *Tìm "Fixed Asset G/L Journals"* | **FA Posting Type** *Acquisition Cost*; tài sản `TS-XENANG01`; **Amount** 480.000.000; tài khoản đối ứng là ngân hàng hoặc công nợ, tùy tình huống | Một dòng ghi tăng |
| 3 | Ghi sổ | **Post** | | **Book Value** = 480.000.000 |

### Bài tập 4: Tính khấu hao tháng 12/2026

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Chạy batch job | *Tìm "Calculate Depreciation"* | Sổ khấu hao mặc định; ngày ghi sổ 31/12/2026; lọc tài sản `TS-CHIET01` (và `TS-XENANG01` nếu đã tạo); để **Use Force No. of Days** tắt; **OK** | Dòng khấu hao được tạo trong nhật ký TSCĐ ghi sổ cái |
| 2 | Kiểm tra dòng | *Tìm "FA G/L Journals"* | Xem **No. of Depreciation Days** = 30 và số tiền | `TS-CHIET01`: 10.000.000; `TS-XENANG01`: 5.000.000 |
| 3 | Ghi sổ | **Post** | | **Book Value** `TS-CHIET01` = 1.190.000.000 |

Batch job bỏ qua tài sản đã bán, bị khóa (blocked), không hoạt động, hoặc dùng phương pháp *Manual*. Lặp lại bài tập này mỗi cuối tháng; có thể đưa vào danh sách việc khóa sổ ở [Bài 30](30-khoa-so-cuoi-ky.md).

### Bài tập 5: Ghi chi phí bảo dưỡng

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Lập hóa đơn dịch vụ | *Tìm "Purchase Invoice"* > **New** | `V-MAYMOC`, ngày 20/12/2026 | Hóa đơn nháp |
| 2 | Dòng bảo dưỡng | FastTab **Lines** | **Type** *Fixed Asset*; **No.** `TS-CHIET01`; số tiền 15.000.000; **FA Posting Type** *Maintenance*; mã bảo dưỡng `BD-DINHKY` | Dòng chi phí bảo dưỡng |
| 3 | Ghi sổ | **Post** | | **Book Value** không đổi; chi phí vào **Maintenance Expense Account** |
| 4 | Hẹn lần bảo dưỡng sau | Thẻ tài sản, FastTab **Maintenance** | **Next Service Date** 20/06/2027 | Báo cáo **Maintenance - Next Service** liệt kê máy này |

**Bảo hiểm (giới thiệu).** Nếu máy chiết rót được mua bảo hiểm cháy nổ, tạo hợp đồng trên **Insurance Card** (*tìm "Insurance"* > **New**), rồi gắn tài sản vào hợp đồng bằng **Insurance Journals** (cùng **Insurance No.**, khác **FA No.** cho từng tài sản). Sau đó trường **Insured** trên thẻ tài sản hiện *Yes*. Bật **Automatic Insurance Posting** trên **Fixed Assets Setup** thì khi ghi tăng có điền **Insurance No.**, BC tự ghi sổ bảo hiểm. Báo cáo **Insurance - Uninsured FAs** liệt kê tài sản chưa có bảo hiểm, **Insurance - Tot. Value Insured** cho biết mỗi tài sản được bảo hiểm bao nhiêu. Sổ bảo hiểm không sinh G/L Entry; phí bảo hiểm vẫn hạch toán qua hóa đơn mua như chi phí thường.

### Bài tập 6 (tùy chọn, chỉ làm trên sandbox): Thanh lý

Giả định ngày 31/12/2031 nhà máy thanh lý xe nâng `TS-XENANG01` (đã khấu hao 61 tháng × 5.000.000 = 305.000.000, giá trị còn lại 175.000.000). Bút toán thanh lý phải là bút toán cuối cùng của tài sản, nên chỉ làm trên sandbox hoặc với một tài sản thử.

| # | Làm gì | Ở đâu (Tell me) | Trường / giá trị cần nhập | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Lập dòng thanh lý | *Tìm "Fixed Asset G/L Journals"* | **FA Posting Type** *Disposal*; tài sản `TS-XENANG01`; **Amount** là số tiền bán, ghi âm (ví dụ -150.000.000) | Một dòng thanh lý |
| 2 | Chèn tài khoản đối ứng | **Insert FA Bal. Account** | Cần nhóm hạch toán đã điền tài khoản thanh lý | Dòng đối ứng thứ hai được tạo |
| 3 | Ghi sổ | **Post** | | Tài sản có FA Ledger Entry loại *Disposal*; lỗ thanh lý 25.000.000 |

Bán tài sản bằng hóa đơn bán (dòng **Type** *Fixed Asset* trên **Sales Invoice**) cũng là cách phổ biến. Dòng bán có các trường riêng cho tài sản: **Depreciation Book Code** (sổ khấu hao), **Depr. until FA Posting Date** (tính khấu hao tới ngày ghi sổ trước khi thanh lý), **Duplicate in Depreciation Book** và **Use Duplication List**; hãy thử trên sandbox và xem tooltip của từng trường.

## Bút toán và sổ phụ

| Nghiệp vụ | Nợ | Có | Số tiền | Entry sinh ra |
|---|---|---|---|---|
| Mua máy (hóa đơn mua) | TK nguyên giá (**Acquisition Cost Account**) ~ 211 | Công nợ NCC (từ Vendor Posting Group) ~ 331 | 1.200.000.000 | FA Ledger Entry *Acquisition Cost*, G/L Entry, Vendor Ledger Entry |
| VAT đầu vào | TK VAT mua (VAT Posting Setup) ~ 1332 | ~ 331 | 120.000.000 | VAT Entry, G/L Entry |
| Khấu hao tháng 12 | **Depreciation Expense Acc.** ~ 6274 | **Accum. Depreciation Account** ~ 2141 | 10.000.000 | FA Ledger Entry *Depreciation*, G/L Entry |
| Bảo dưỡng | **Maintenance Expense Account** ~ 6277 | ~ 331 | 15.000.000 | Maintenance Ledger Entry, G/L Entry |
| Thanh lý xe nâng: xóa nguyên giá | ~ 2141 (305.000.000) và tài khoản lãi/lỗ | **Acq. Cost Acc. on Disposal** ~ 211 | 480.000.000 | FA Ledger Entry *Disposal* |
| Thanh lý: tiền thu | ~ 131 hoặc 112 | Tài khoản thanh lý | 150.000.000 | G/L Entry |

Theo Thông tư 200, VAT đầu vào của TSCĐ thường ghi vào 1332, không phải 1331; CRONUS chỉ có một tài khoản VAT mua theo VAT Posting Setup, nên đây là chỗ cần thiết lập riêng nếu muốn tách. Khi thanh lý, kế toán Việt Nam ghi thu nhập bán vào 711 và giá trị còn lại vào 811 theo số gộp; BC tính ra lãi hoặc lỗ thuần và đưa vào **Gains Acc. on Disposal** hoặc **Losses Acc. on Disposal**. Nếu cần trình bày gộp đúng 711/811, phải dùng gói bản địa hóa hoặc bút toán bổ sung. Bài Learn về thanh lý còn nhắc tới hai trường **Disposal Account** và **Disposal Bal. Account** trên **FA Posting Group Card** cho thao tác **Insert FA Bal. Account**; hãy mở thẻ trên công ty demo của bạn để xem tên trường thực tế.

## Kiểm tra

- Thẻ tài sản: **Book Value** = 1.190.000.000 sau khấu hao tháng 12. Chọn **Depreciation Books** > **Statistics** để mở **Fixed Asset Statistics**, xem nguyên giá, khấu hao, bảo dưỡng.
- **FA Ledger Entries**: từ thẻ tài sản > **Depreciation Books** > **Ledger Entries**. Thấy một dòng *Acquisition Cost* 1.200.000.000 và một dòng *Depreciation* -10.000.000. Dùng **Find Entries** > **Show Related Entries** để thấy G/L Entry tương ứng.
- **Maintenance Ledger Entries**: từ trang **FA Depreciation Books**, thấy 15.000.000.
- Báo cáo: **Fixed Asset Book Value 01** (nguyên giá, khấu hao, giá trị còn lại), **Fixed Asset Register** (mọi giao dịch), **Fixed Asset Projected Value Excel** (khấu hao dự kiến các kỳ tới), **Fixed Asset G/L Analysis** và **FA Posting Group - Net Change Report** (đối chiếu sổ TSCĐ với sổ cái), **Maintenance - Details**.
- Đối chiếu: số dư tài khoản ~ 211 trên **Chart of Accounts** = tổng nguyên giá trên **Fixed Asset Book Value 01**.

## Điểm dễ sai

- **Ghi sai ngày và sửa bằng Reverse.** Learn nói không dùng **Reverse Transactions** cho FA Ledger Entry. Phải dùng **Cancel Entries** từ **FA Ledger Entries**, các bút toán bị hủy chuyển sang **FA Error Ledger Entries**, rồi ghi lại cho đúng. Ngày ghi sổ quyết định số ngày khấu hao, nên sửa sớm.
- **Đổi thiết lập sổ khấu hao sau khi đã ghi sổ.** Thay đổi không áp vào bút toán cũ, khiến thống kê tài sản sai lệch. Chốt phương pháp, số năm, tích hợp sổ cái trước khi nhập tài sản thật.
- **Chuyển số dư đầu kỳ khi đang bật tích hợp sổ cái.** Số dư đầu kỳ đã có trên sổ cái từ hệ thống cũ; nếu nhập lại qua **Fixed Asset G/L Journal** thì nguyên giá bị ghi hai lần. Learn hướng dẫn tắt các toggle trên FastTab **Integration**, nhập nguyên giá và khấu hao lũy kế qua **Fixed Asset Journal**, rồi bật lại.
- **Quên làm tròn.** Nếu **General Ledger Setup** làm tròn hóa đơn tới đơn vị đồng mà sổ khấu hao không bật **Use Rounding in Periodic Depr.**, khi thanh lý có thể gặp lỗi số tiền phải được làm tròn.
- **Nhầm FA location với location kho.** `NM1-XUONG` chỉ để biết tài sản nằm đâu; nó không liên quan tồn kho, không sinh Item Ledger Entry.

## Liên hệ khi tự xây ERP

- Tách **thẻ tài sản** (dữ liệu gốc) khỏi **sổ khấu hao** (bảng con theo tài sản × sổ). Một bảng `fa_depreciation_book(asset_id, book_code, method, start_date, years, ...)` cho phép cùng lúc sổ kế toán và sổ thuế mà không nhân bản tài sản.
- Sổ chi tiết TSCĐ là bảng chỉ thêm (append-only) với cột `posting_type` kiểu enum. Giá trị còn lại là tổng có điều kiện, không lưu thành cột cập nhật. Sửa sai bằng bút toán hủy ghi vào bảng lỗi riêng, giống **FA Error Ledger Entries**.
- Batch tính khấu hao chỉ **sinh dòng nhật ký**, người dùng xem rồi mới ghi sổ. Mẫu "đề xuất rồi duyệt" này an toàn hơn job tự ghi sổ thẳng.
- Với MES: số giờ máy chạy từ MES có thể là đầu vào cho phương pháp khấu hao theo sản lượng (user-defined), và lịch bảo dưỡng (**Next Service Date**) là dữ liệu chung giữa MES và ERP.

## Mã quy trình BPC

| Mã | Scenario |
|---|---|
| `10.05.010.101` | Classify fixed assets ([10-05](../d365-bpc/10-acquire-to-dispose/10-05-define-asset-strategy.md)) |
| `10.05.060.101` | Create fixed asset books and posting policies ([10-05](../d365-bpc/10-acquire-to-dispose/10-05-define-asset-strategy.md)) |
| `10.05.080.101` | Define depreciation methods and parameters ([10-05](../d365-bpc/10-acquire-to-dispose/10-05-define-asset-strategy.md)) |
| `10.05.080.401` | Calculate depreciation for an asset that loses value over time at a constant rate ([10-05](../d365-bpc/10-acquire-to-dispose/10-05-define-asset-strategy.md)) |
| `10.20.300.201` | Source the asset using a Purchase Invoice ([10-20](../d365-bpc/10-acquire-to-dispose/10-20-acquire-assets.md)) |
| `10.20.300.301` | Source the asset using FA-G/L Journal ([10-20](../d365-bpc/10-acquire-to-dispose/10-20-acquire-assets.md)) |
| `10.20.700.101` | Capitalize assets in the asset management module ([10-20](../d365-bpc/10-acquire-to-dispose/10-20-acquire-assets.md)) |
| `10.20.800.601` | Manually create an asset for maintenance operations ([10-20](../d365-bpc/10-acquire-to-dispose/10-20-acquire-assets.md)) |
| `10.40.100.301` | Generate depreciation of assets ([10-40](../d365-bpc/10-acquire-to-dispose/10-40-manage-active-assets.md)) |
| `10.60.020.101` | Dispose of a fixed asset using a fixed asset G/L journal ([10-60](../d365-bpc/10-acquire-to-dispose/10-60-dispose-of-assets.md)) |
| `10.60.030.101` | Dispose of a fixed asset using a fixed asset journal sale ([10-60](../d365-bpc/10-acquire-to-dispose/10-60-dispose-of-assets.md)) |

## Câu hỏi tự kiểm tra

1. Vì sao giá trị tài sản nằm ở sổ khấu hao chứ không nằm trên thẻ tài sản?
<details><summary>Đáp án</summary>Vì một tài sản có thể có nhiều sổ với quy tắc khác nhau (kế toán, thuế). Mỗi sổ giữ nguyên giá, khấu hao, giá trị còn lại riêng; FA Ledger Entry luôn gắn với một sổ cụ thể.</details>

2. Khác nhau giữa **Fixed Asset G/L Journal** và **Fixed Asset Journal**?
<details><summary>Đáp án</summary>Fixed Asset G/L Journal dùng cho các nghiệp vụ mà sổ khấu hao bật tích hợp sổ cái, nên sinh cả G/L Entry. Fixed Asset Journal dùng cho nghiệp vụ chỉ ghi sổ TSCĐ (quản trị nội bộ, sổ thuế, chuyển số dư đầu kỳ).</details>

3. Chạy **Calculate Depreciation** ngày 31/12/2026 cho máy chiết rót bắt đầu khấu hao 01/12/2026, số tiền là bao nhiêu và vì sao?
<details><summary>Đáp án</summary>10.000.000 đồng. Năm tính theo 360 ngày, tháng 12 được 30 ngày: 1.200.000.000 / 10 năm × 30/360.</details>

4. Ghi nhầm ngày ghi tăng, sửa thế nào?
<details><summary>Đáp án</summary>Không dùng Reverse Transactions. Dùng Cancel Entries trên FA Ledger Entries (bút toán hủy chuyển sang FA Error Ledger Entries), rồi ghi tăng lại với ngày đúng.</details>

5. Chi phí bảo dưỡng 15.000.000 có làm tăng giá trị còn lại của máy không?
<details><summary>Đáp án</summary>Không. FA Posting Type Maintenance ghi vào Maintenance Ledger Entry và tài khoản chi phí bảo dưỡng (~ 6277); Book Value không đổi.</details>

6. Báo cáo nào dùng để đối chiếu sổ TSCĐ với sổ cái?
<details><summary>Đáp án</summary>Fixed Asset G/L Analysis và FA Posting Group - Net Change Report; ngoài ra so số dư tài khoản nguyên giá, hao mòn với Fixed Asset Book Value 01.</details>

## Tài liệu tham khảo

- https://learn.microsoft.com/dynamics365/business-central/fa-manage
- https://learn.microsoft.com/dynamics365/business-central/fa-setup
- https://learn.microsoft.com/dynamics365/business-central/fa-how-setup-general
- https://learn.microsoft.com/dynamics365/business-central/fa-how-setup-depreciation
- https://learn.microsoft.com/dynamics365/business-central/fa-depreciation-methods
- https://learn.microsoft.com/dynamics365/business-central/fa-how-acquire
- https://learn.microsoft.com/dynamics365/business-central/fa-how-depreciate-amortize
- https://learn.microsoft.com/dynamics365/business-central/fa-how-setup-maintenance
- https://learn.microsoft.com/dynamics365/business-central/fa-how-maintain
- https://learn.microsoft.com/dynamics365/business-central/fa-how-insure
- https://learn.microsoft.com/dynamics365/business-central/fa-how-dispose-retire
- https://learn.microsoft.com/dynamics365/business-central/fa-reports
- https://learn.microsoft.com/training/modules/posting-groups-setup/3-exercise
- https://learn.microsoft.com/training/modules/fixed-asset-related-records/5-exercise
- https://learn.microsoft.com/dynamics365/business-central/application/base-application/table/microsoft.sales.document.sales-line
