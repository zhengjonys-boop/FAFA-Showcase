# FAFA — Retail & Restaurant Technology

Building practical, locally adapted business software for the Dominican Republic.

FAFA is a commercial software initiative focused on retail and restaurant point-of-sale (POS), ERP workflows, electronic invoicing and responsible AI-assisted automation. This public showcase describes selected work without publishing proprietary source code.

## Project portfolio

| Project | Focus | Development status |
| --- | --- | --- |
| FAFA Platform | Shared cloud services and independent restaurant and retail deployments | Integration and staged validation |
| Restaurant POS | Odoo-based POS, offline cash sales, order synchronization and mobile management | MVP checks documented; further deployment validation |
| Windows POS | Native C# / WPF checkout, Windows printing, installation and updates | Component and field-stage checks documented; full pilot validation pending |
| Android POS | Mobile checkout, receipt printing, PDF receipts and offline buyer-directory lookup | Store trial build |
| Label Workbench | Product lookup, bilingual catalog search, barcode and shelf-label printing | Documented desktop workflows and automated checks |
| Supplier Catalog Platform | Spreadsheet/image imports, product catalogs, mobile sharing, exports and authorized ERP integration | Development workflows implemented; production readiness pending |

## Engineering approach

- Odoo 19 custom modules for restaurant workflows, with separate business databases for restaurant and retail deployments.
- Native Windows checkout built with C# and WPF; Android checkout and ESC/POS receipt printing.
- Python-based Windows label tools supporting ZPL and TSPL workflows.
- TypeScript, Next.js, React, NestJS and PostgreSQL for the supplier catalog platform.
- Offline-capable workflows, synchronization checks, access boundaries and test-driven validation.
- Dominican DGII electronic invoicing integration under staged development and validation. This showcase does not claim official certification or production acceptance.

## Responsible AI and Grok

I am exploring AI-assisted software development and business workflows, including product-data quality, OCR verification, catalog preparation and operational analysis. An existing supplier-platform development workflow supports local-first OCR verification and explicit authorization for cloud processing. Live cloud model integration remains future work.

Grok could help accelerate engineering, debugging, test design, multilingual documentation and structured business-data assistance. Planned AI features would keep sensitive fiscal operations under human control, avoid sending private merchant data without authorization, and require review of consequential outputs.

## Public artifact

- [Android receipt trial downloads](https://github.com/zhengjonys-boop/receipt-android-downloads/releases)

## Roadmap

- Complete device, printing and deployment validation across Windows and Android.
- Continue fiscal integration testing and required acceptance steps.
- Improve supplier catalog workflows and evaluate AI model integrations with synthetic or authorized data.
- Expand bilingual product documentation and demonstrations.

## Source availability

This is a portfolio and project showcase, not an open-source release of FAFA. Commercial implementation repositories remain private. No customer records, fiscal certificates, credentials or production configuration are included here.

Built for real-world merchant workflows in the Dominican Republic.
