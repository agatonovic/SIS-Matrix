# SIS Matrix Generator (web)

Single-file web tool: upload a GL ILE part list, get the SIS Material Classification Matrix (Gliwice X250).

- Runs fully in the browser — the part list is never uploaded to a server.
- Shows every processing step and what it found, the filled matrix (click a number to see its parts), and a searchable part-detail table.
- Downloads the matrix as .xlsx built on the original template (formatting and green boxes kept), with two extra sheets: **Part Detail** and **Process Log**.
- **Export slim part list for Copilot** saves a PARTLIST-only .xlsx that fits Copilot Studio's 16 MB file limit.

## Publish on GitHub Pages

1. Create a repository and add `index.html` (and this README) to its root.
2. Repository **Settings** → **Pages** → Source: **Deploy from a branch** → branch `main`, folder `/ (root)` → Save.
3. After a minute the tool is live at `https://<user>.github.io/<repo>/`.

## Rules

| Matrix column | Source in the part list |
|---|---|
| B–G (Class, Type, Sub-Class, Sub-Group, Examples) | Standard SIS matrix layout |
| Sub-class of a part | Column **H** `Designation [EN]` matched against the dictionary from `Subclasses.xlsx` (first keyword contained in the description wins, no match → **C**) |
| **J** – JIS1 Supplier Sequenced Build | Column **AJ** = `SILS` |
| **L** – JIS3 3PL Sequenced Shipped | Column **AJ** = `VAA` |
| **M** – JIS4 Internal Sequencing / Kitting | Column **AK** = `KIT`, `SEQ` or `SUB` (optionally also mixed values like `LINESIDE + SUB`) |

Part rows = rows below the `Designation [EN]` header whose part number (column E) starts with a digit.

## Updating the dictionary

The 130-keyword dictionary is embedded. To use a newer one without editing code, click **Replace…** and choose an updated `Subclasses.xlsx` (sheet `Dictionary Subclass`, columns Keyword / SubClass / Category).

## Libraries

Loaded from cdn.jsdelivr.net: SheetJS `xlsx@0.18.5` (reading) and `exceljs@4.4.0` (writing with styles). If a corporate network blocks the CDN, download `xlsx.full.min.js` and `exceljs.min.js`, put them next to `index.html`, and change the two `<script src>` lines to the local file names.
