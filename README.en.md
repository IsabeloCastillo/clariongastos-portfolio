# ClarionGastos

**Financial management, supporting documents and traceability**

Desktop software developed by **ClarionSoft · Isabelo Castillo Sánchez**.

[Versión en español](README.md) · [ClarionSoft](https://clarionsoft.es) · [Sample PDF report](docs/informe_corporativo.pdf)

`Python 3.13` · `PySide6 / Qt 6` · `SQLite` · `PyInstaller` · `GitHub Actions`

![ClarionGastos dashboard with five fictional records, balances and pending disbursements](assets/screenshots/inicio.png)

> Demonstration using entirely fictional data and branding adapted for public presentation. Version 1.1.0, development channel. Screenshots were captured from the application running from source on Windows. The interface and sample report are in Spanish.

## The problem

Managing individual funds requires an accurate record of incoming funds, disbursements, purchases, returns, supporting documents and outstanding amounts. ClarionGastos centralizes these tasks in a local desktop application that does not currently require an external server.

The project originated from a real professional need and combines a desktop interface, business rules, local persistence and data backup and recovery procedures.

## Core capabilities

- Individual records, archiving and restoration.
- Incoming funds, cash disbursements, direct purchases, returns and family reimbursements.
- Balance tracking, transaction history and controlled reversals with reasons.
- Supporting documents and tracking of outstanding disbursements.
- PDF, JPEG and PNG attachments and viewing.
- Financial reports by person and date range, with paginated PDF export.
- Manual and automatic backups, integrity verification, recovery and controlled data migration.

## Demonstration

| Indicator | Sample data |
|---|---:|
| Fictional records | 5 |
| Financial transactions | 25 |
| Supporting expense records | 5 |
| Incoming funds | €1,550.00 |
| Closing balance | €1,025.00 |
| Outstanding amount | €50.00 |

### Transactions and reporting

![Individual transaction history and balance](assets/screenshots/movimientos_historial.png)

![Annual financial report and operation history](assets/screenshots/informes_historial.png)

[View the two-page sample PDF report](docs/informe_corporativo.pdf).

| Individual records | Supporting expense records |
|---|---|
| [![Fictional records](assets/screenshots/pacientes.png)](assets/screenshots/pacientes.png) | [![Expense records](assets/screenshots/justificaciones.png)](assets/screenshots/justificaciones.png) |

| Document viewer | Backup settings |
|---|---|
| [![Fictional receipt](assets/screenshots/adjunto.png)](assets/screenshots/adjunto.png) | [![Backup settings](assets/screenshots/ajustes_copias.png)](assets/screenshots/ajustes_copias.png) |

## Engineering and quality

| Area | Technology or approach |
|---|---|
| Language | Python 3.13 |
| Interface | PySide6 / Qt 6 |
| Local persistence | SQLite |
| Reports and PDF viewer | Qt / QPainter / QtPdf |
| Packaging | PyInstaller and native macOS PKG |
| Development and quality | Git, automated testing, GitHub Actions |

The application separates the interface, business rules, persistence and data protection services. It uses local storage and is not presented as a synchronization service, an end-to-end encryption solution or a certified compliance product.

Version 1.0.0 was delivered for professional use. A macOS Apple Silicon ARM64 candidate for version 1.1.0 has been built and validated with documented limitations. Installation of this update on the actual client computer remains unconfirmed. The PKG is not Developer ID signed or Apple notarized.

This repository is a presentation, not an installer distribution. Sample data demonstrate functionality, not production certification. Further technical documentation is available in Spanish: [architecture](docs/arquitectura.md), [features](docs/funcionalidades.md), [quality](docs/calidad.md) and [case study](docs/caso-de-uso.md).

## About ClarionSoft

Custom software development, desktop applications, process automation and management tools. ClarionGastos demonstrates practical requirements analysis, implementation, testing, packaging and documentation in a real application project.

**Developer:** Isabelo Castillo Sánchez  
**Website and contact:** [clarionsoft.es](https://clarionsoft.es)

For professional enquiries or custom adaptations, please contact ClarionSoft through its website. Licensing, distribution and support terms are to be defined for each project.

## Intellectual property

This informational portfolio does not include the product's source code, databases, installers or internal documentation. The software remains private. See [COPYRIGHT.md](COPYRIGHT.md).
