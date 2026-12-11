# ERP learning — process reference data

AI-ready conversions of the two source files in the repository root. Each folder has a `README.md` that explains its structure, a `.jsonl` file with one record per line for programmatic lookup or RAG, and Markdown files split into chunks small enough to read one at a time.

| Folder | Source file | Contents |
|---|---|---|
| [apqc-pcf/](apqc-pcf/README.md) | `K014750_APQC Process Classification Framework (PCF) - Cross Industry - PDF Version 7.4.pdf` | 1,928 process elements in 13 categories, 5 levels |
| [d365-bpc/](d365-bpc/README.md) | `Business Process Catalog NOV 2026.xlsx` | 18,015 Dynamics 365 work items: 18 end-to-end processes, 113 process areas, 796 processes, 4,458 scenarios, 3,718 system processes, 8,912 test cases |

## How the two connect

Catalog items with an `apqc_id` (561 of them) point to the PCF element whose `code` has the same value. 556 of those match the PCF name exactly; the other 5 are typos or stale mappings in the Excel source.

## Suggested reading path for an AI agent

1. Read this file, then the README of the folder you need.
2. For a question about one area, open the end-to-end `README.md`, then the one process-area Markdown file.
3. For filtering, counting or joining, query the `.jsonl` files (for example with `jq` or Python) instead of reading Markdown.

## Worked flows

- [flows/milk-powder-order-to-delivery.md](flows/milk-powder-order-to-delivery.md): sữa bột, từ đơn hàng → mua NVL → sản xuất → giao hàng, ánh xạ sang mã D365 BPC và APQC. Sơ đồ tương tác: [flows/milk-powder-order-to-delivery.html](flows/milk-powder-order-to-delivery.html).
- [flows/milk-powder-detail/](flows/milk-powder-detail/README.md): bản chi tiết của luồng trên, mỗi bước một file: vai trò, menu path D365, trường cần nhập, trạng thái chứng từ, swimlane, và một đơn 10.000 lon chạy xuyên suốt từ thiết lập tới khóa sổ.
- [flows/milk-powder-exceptions.md](flows/milk-powder-exceptions.md): các nhánh ngoại lệ của luồng trên: nhận thiếu hoặc hỏng, QC BTP không đạt, khách trả hàng, thu hồi do NCC.

## Learning path on Business Central

- [bc-learning-path/](bc-learning-path/README.md): lộ trình học nghiệp vụ ERP trên Dynamics 365 Business Central bản web (công ty demo CRONUS), 20 bài từ cơ bản tới nâng cao chia 4 cấp, bám theo các end-to-end của BPC và dùng lại ví dụ sữa bột ở trên, kèm phụ lục đối chiếu Business Central với Finance & Operations.
