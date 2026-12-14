# USGS 1993 GeoData (GNIS): Genealogy & Citizen Science Edition (Version 2.0)

**Simple Download Webpage**: **[https://sjcoker.github.io/GNIS-1993/](https://sjcoker.github.io/GNIS-1993/)** (clean, ad-free download page for genealogists; OR use the direct download links just below).

---

**Original Dataset**: U.S. Geological Survey (USGS), September 1993 GNIS CD-ROM  
**Extracted and Repackaged by**: Steven James Coker  
**Non-Affiliation Notice**: Independent citizen-science preservation project; not affiliated with or endorsed by the U.S. Geological Survey (USGS) or the U.S. Board on Geographic Names (BGN).  
**Verified Archival Corpus**: 1,415,265 Geographic Features (GEON), 76,920 Topographic Maps (TOPO), 2,569 Bibliographic Citations (BIBL)  
**Temporal Cross-Reference**: Compared against the November 2, 2026 USGS Domestic Names National File (981,708 records), preserving 606,692 features (42.87%) purged or removed since 1993  
**Platform Support**: 100% offline-capable on macOS, Windows, and Linux

## How to Download (Important: Use the Links Below)

Use the direct download links below (do **not** use the green `<> Code` button at the top of GitHub, which only downloads this text page).

### Complete Ready-to-Use Editions
- **[Download Full Collection Plus (v2.0, 384.9 MB ZIP)](https://github.com/sjcoker/GNIS-1993/releases/download/v2.0/USGS_1993_GNIS_Full_Collection_Plus_v2.0.zip)**: Recommended for most users (unpacks to 1.27 GB). Includes the Browser Guide, all 61 Google Earth `.kmz` state layers, all 61 uncompressed State Excel/Numbers `.csv` spreadsheets, the 1993 USGS manuals, the Desktop Explorer app (with fast SQLite FTS5 full-text search), and the GIS GeoJSON package.
- **[Download 700 MB CD-R Edition (v2.0, 341.2 MB ZIP)](https://github.com/sjcoker/GNIS-1993/releases/download/v2.0/USGS_1993_GNIS_CD-R_700MB_Edition_v2.0.zip)**: Unpacks to 665.9 MB, engineered to burn onto a single standard 700 MB CD-R disc (uses zipped state CSVs and compact SQLite database; retains 100% of all 1,494,754 records).

### Topic-Only Quick Downloads (Smaller Bundles)
- **[Download Google Earth Maps Only: All 61 States (v2.0, 102.9 MB ZIP)](https://github.com/sjcoker/GNIS-1993/releases/download/v2.0/USGS_1993_GNIS_Google_Earth_KMZ_All_States_v2.0.zip)**: All 61 hierarchical `.kmz` state map files (`1,390,910` geocoded pins organized by 12 genealogy categories and county).
- **[Download Spreadsheets Only: All 61 States + TOPO + BIBL (v2.0, 88.0 MB ZIP)](https://github.com/sjcoker/GNIS-1993/releases/download/v2.0/USGS_1993_GNIS_Excel_CSV_All_States_v2.0.zip)**: Unzips directly to ready-to-open `.csv` spreadsheets for Microsoft Excel, Apple Numbers, or LibreOffice Calc.
- **[Download GIS Topographic Quadrangles GeoJSON (v2.0, 1.9 MB ZIP)](https://github.com/sjcoker/GNIS-1993/releases/download/v2.0/USGS_1993_GNIS_GIS_TOPO_GeoJSON_v2.0.zip)**: 76,884 geocoded 1993 USGS topographic quadrangle reference corners in WGS84 GeoJSON for QGIS and ArcGIS Pro.
- **[Download Release SHA-256 Checksums (v2.0)](https://github.com/sjcoker/GNIS-1993/releases/download/v2.0/SHA256_CHECKSUMS_Release_v2.0.txt)**: Cryptographic fingerprints for verifying every download above.

## Why This 1993 Archive Matters for Genealogists and Historians

Modern USGS GNIS releases archived or removed hundreds of thousands of cultural and historical features, including small family cemeteries, rural churches, historic one-room schools, vanished post offices, mines, locales, and historic buildings. This collection rescues every record from the original September 1993 USGS CD-ROM (which relied on 16-bit DOS Dataware CD-Answer v3.2 software) and makes it effortless to browse offline on modern Macs and PCs.

## Quick Start for Mac, Windows, and Linux Users

1. Download your preferred `.zip` bundle above and extract it to a folder on your computer.
2. Double-click **`Start_Here_Browser_Guide.html`** to open the offline dashboard in Safari, Chrome, Edge, or Firefox (zero installation required on Mac, Windows, or Linux).
3. Open any state file inside **`Google_Earth_KMZ_By_State/`** in Google Earth Pro. All Category and County folders start unchecked on purpose so Google Earth loads instantly without clutter; expand your State, pick a Category (such as `[Genealogy] Cemeteries` or `[Genealogy] Churches`), and check your County.
4. Open any state file inside **`Excel_CSV_By_State/`** in Microsoft Excel, Apple Numbers, or LibreOffice Calc. Every state is split into its own spreadsheet so you never hit Excel's 1,048,576-row limit.

### Mac vs. Windows Differences at a Glance
- **Identical on Mac, Windows, and Linux (Zero Setup)**: `Start_Here_Browser_Guide.html`, `Full_User_Guide.html`, all 61 Google Earth `.kmz` files, all 61 State `.csv` spreadsheets, all 8 cleaned 1993 USGS manuals in `Docs_1993/`, `App/gnis_1993.sqlite`, and `GIS_Package/TOPO_Quadrangles_1993.geojson` work natively everywhere.
- **One-Click Desktop Explorer (Windows) vs. Python 3 Option (Mac and Linux)**: The compiled `App/GNIS_1993_Explorer.exe` and the `.bat` helper scripts (`Launch_Explorer_Windows.bat`, `Copy_All_KMZ_Files.bat`, `Copy_All_CSV_Files.bat`, `Verify_File_Safety.bat`) are Windows-only. Mac and Linux users can drag folders directly in Finder instead of using the `.bat` copy helpers, and can run the exact same Desktop Explorer via `python3 App/gnis_1993_explorer.py` (requires Python 3 from `python.org`, no `pip` installs needed).

## Data Provenance and Coordinate Accuracy

Every spreadsheet, Google Earth pop-up balloon, SQLite table, and Explorer view preserves strict side-by-side separation:

- **Part 1 (Verbatim September 1993 USGS Record)**: Columns `ID` through `ED` preserve the exact, unaltered strings from the September 1993 USGS CD-ROM.
- **Part 2 (Enhanced and Cross-Referenced Fields)**: Columns prefixed `ENH_` and `XREF_` add modern WGS84 coordinates (transformed from NAD27 via NGA TR8350.2 Molodensky parameters), Sept. 1993 vs. Nov. 2, 2026 USGS status tags, genealogy categories, and joined bibliographic (`BIBL`) and topographic map (`TOPO`) details.
- **Coordinate Resolution Notice**: Original 1993 USGS GNIS coordinates were digitized to the nearest **1 arc-second** (approximately `+/- 100 feet` or `+/- 30 meters`) from 1:24,000-scale paper maps. Every pin represents a roughly `+/- 100 ft` (`+/- 30 m`) neighborhood rather than a sub-meter GPS monument.

## Security, SmartScreen, and Integrity Verification

Because `App/GNIS_1993_Explorer.exe` is an unsigned open-source citizen-science utility compiled from `App/gnis_1993_explorer.py`, Windows Defender SmartScreen may display "Windows protected your PC" on Windows:

- **Verify Release ZIP Checksums**: Compare your downloaded `.zip` file against `SHA256_CHECKSUMS_Release_v2.0.txt` using `certutil -hashfile <file.zip> SHA256` (Windows) or `shasum -a 256 <file.zip>` (macOS).
- **Verify Extracted Files**: Run `Verify_File_Safety.bat` (Windows) or `shasum -a 256` against `SHA256_CHECKSUMS.txt` (macOS), and inspect `App/gnis_1993_explorer.py` in Notepad or TextEdit anytime.

## Software Development Disclosure

The Python extraction, datum-transformation, packaging, Quality Control audit, and Desktop Explorer scripts used to produce this collection were developed by Steven James Coker with coding assistance from Google Gemini (via Antigravity). No AI system was used to generate, edit, or infer any geographic names, coordinates, or historical text; 100% of archival records were decoded programmatically from the September 1993 USGS CD-ROM and verified by automated integrity checks.
