# Puerto Rico Telecom Tower (FCC ASR/FAA), Solar Installer & Utility Directory Dataset

Verified 3-table B2B infrastructure dataset covering Western Puerto Rico (Cabo Rojo, Mayaguez, Rincon, Aguada, and Aguadilla) alongside island-wide solar PV, battery storage, and water cistern contractors.

Relocation advisors, telecom site scouts, and solar developers usually spend days cross-checking disconnected PDFs across FCC ULS/ASR, FAA obstruction studies, OGPe registries, and local utility portals. This dataset consolidates 20 verified field records into one formula-driven Excel workbook, three UTF-8 BOM CSV files, and a structured JSON feed.

![Puerto Rico Infrastructure Directory Cover](assets/PR_Infrastructure_Utility_Cover.png)

## Dataset Scope (3 Tables, 20 Verified Records)

| Table | File Slug | Rows | Key Verified Fields |
| --- | --- | --- | --- |
| Table 1 - Installers Directory | `pr_installers_directory` | 6 | OGPe, CIAPR, Perito Electricista, Plomero Licenciado, hardware specs, DACO/NEPR audit notes, turnkey base price ($2,450.00 - $18,200.00) |
| Table 2 - Telecom Mapping | `pr_fcc_asr_telecom_towers` | 8 | FCC ASR ID, Callsign, FAA Study ID, TIA-222-G rating, carrier host, height in meters (24.4m - 92.6m, 62.8m avg), NAD83/WGS84 GPS |
| Table 3 - Utility Playbooks | `pr_utility_playbooks` | 6 | LUMA Energy (residential + Act 17-2019 Net Metering), AAA Water, Liberty FTTH, Claro GPON, AeroNet/Starlink, deposit ($45.00 - $150.00, $96.50 avg), activation days |

### Sample Highlights Verified Directly From Public Registries

- Telecom Towers (FCC ASR & FAA): Includes three macro towers in Cabo Rojo (`ASR-1205944` at 60.9m, `ASR-1218405` at 57.9m, and `ASR-1011207` at 92.4m), two in Mayaguez (`ASR-1208342` at 24.4m, `ASR-1220141` at 54.9m), plus Rincon (`ASR-1218196` at 54.3m), Aguada (`ASR-1208527` at 92.6m), and Aguadilla (`ASR-1010661` at 64.7m). Carrier hosts cover Crown Castle PR LLC, SBA Puerto Rico, Liberty Mobile Puerto Rico, and Claro PR.
- Solar & Water Cistern Contractors: Covers Maximo Solar Industries, Universal Solar Products (316/304 stainless steel cisterns), Pura Energia, WindMar Home, Kilowatt PR, and Solar Trade Puerto Rico. Each row notes actual field caveats like roof slab load limits for 600G+ gravity tanks, coastal salt-air maintenance SLAs, and DACO complaint context.
- Utility Onboarding Playbooks: Four-step workflows and statutory document checklists for Mi LUMA, LUMA Conexiones NEM, Mi Acueductos (including cistern check-valve rules), Liberty, Claro, and AeroNet/Starlink failover.

![Three-Table Dataset Preview](assets/PR_Infrastructure_Utility_Preview.png)

## Included in This Public Preview Repo

- `schemas/pr_infrastructure_schema_v1.json`: Full table and column contract for all 3 sheets (32 columns total).
- `samples/pr_installers_directory_sample.csv`: First 2 verified installer records.
- `samples/pr_fcc_asr_telecom_towers_sample.csv`: First 2 verified Cabo Rojo FCC ASR tower records.
- `samples/pr_utility_playbooks_sample.csv`: First 2 verified LUMA Energy utility playbooks.
- `samples/pr_infrastructure_sample_preview.json`: Combined 6-record JSON preview matching the commercial export structure.
- `assets/`: High-resolution cover and 3-table preview PNGs.

## Full Commercial Data Pack ($89.00 USD)

The full commercial release (`puerto-rico-infrastructure-telecom-solar-pack-v1.zip`, USD 89.00) includes:

- Full 3-sheet formula-driven Excel workbook (`PR_Infrastructure_Utility_Directory_v1.xlsx`) with live `COUNTA`, `MIN`, `MAX`, and `AVERAGE` summary rows.
- All 3 full UTF-8 BOM CSV tables (20 verified rows total, clean import into Excel, PostgreSQL, or QGIS).
- Combined JSON export (`pr_infrastructure_full_v1.json`) plus `pr_infrastructure_schema_v1.json`.
- Standalone HTML executive report (`PR_Infrastructure_Utility_Report.html`) and high-res PNG visuals.

Checkout: https://nazim-data-ops.lemonsqueezy.com/checkout/buy/4c1dd777-a90f-4d75-ab92-b00a68da8f6d