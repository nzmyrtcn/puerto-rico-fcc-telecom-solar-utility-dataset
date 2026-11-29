# Puerto Rico Telecom Tower (FCC ASR/FAA), Solar & Utility Directory Pack (v1.0)

Price: $89.00 USD (Commercial Data Pack via LemonSqueezy MoR)
Vertical: Infrastructure GIS, Telecom & Utility Directories

## What This Pack Solves

Gathering reliable field data in Puerto Rico means jumping between FCC ASR filings, FAA aeronautical study PDFs, OGPe contractor registries, DACO complaint records, and utility portals that break on rural street names. This pack gives your team a clean, pre-verified baseline covering Western Puerto Rico (Cabo Rojo, Mayaguez, Rincon, Aguada, and Aguadilla) and island-wide solar/cistern providers.

Every record is structured for direct drop-in use inside Excel, QGIS, Google Earth, or internal CRM sheets. Zero unverified filler rows.

## What Is Inside the ZIP Archive

- `PR_Infrastructure_Utility_Directory_v1.xlsx`: 3-sheet Excel workbook with live summary formulas (`COUNTA`, `MIN`, `MAX`, `AVERAGE`), accounting currency formatting, and frozen headers.
  - `Table 1 - Installers Directory` (6 verified profiles): Maximo Solar Industries, Universal Solar Products, Pura Energia, WindMar Home, Kilowatt PR, and Solar Trade Puerto Rico. Includes OGPe/CIAPR/Perito/Plomero credentials, Tesla Powerwall/Enphase/316 stainless cistern specs, financing options, DACO/NEPR notes, and turnkey base prices ($2,450.00 - $18,200.00).
  - `Table 2 - Telecom Mapping` (8 verified towers): FCC ASR IDs (`ASR-1205944`, `ASR-1218405`, `ASR-1011207`, `ASR-1208342`, `ASR-1220141`, `ASR-1218196`, `ASR-1208527`, `ASR-1010661`), Callsigns, FAA Study IDs, TIA-222-G ratings, tower heights (24.4m - 92.6m, 62.8m average), carrier hosts (Crown Castle, SBA, Liberty Mobile, Claro PR), and WGS84 latitude/longitude coordinates.
  - `Table 3 - Utility Playbooks` (6 workflows): Step-by-step onboarding and statutory checklists for LUMA Energy (residential and Act 17-2019 Solar Net Metering), AAA Water, Liberty FTTH, Claro GPON, and AeroNet/Starlink backup. Lists deposits ($45.00 - $150.00, $96.50 average), activation days, and real field bottlenecks.
- `csv/` (3 UTF-8 BOM CSV files): `pr_installers_directory.csv`, `pr_fcc_asr_telecom_towers.csv`, and `pr_utility_playbooks.csv`.
- `json/pr_infrastructure_full_v1.json` and `schemas/pr_infrastructure_schema_v1.json`: Machine-readable JSON feed and schema definition.
- `PR_Infrastructure_Utility_Report.html` and `media/`: Standalone visual report and high-resolution preview PNGs.

## Scope Notes

This is a structured B2B reference dataset built from public regulatory filings (FCC ULS/ASR, FAA, OGPe, DACO/NEPR, and official utility portals). It does not include private API keys or live scraper credentials. Need additional Puerto Rico municipalities or monthly FCC/OGPe diff updates? Send your target municipality list and required columns.