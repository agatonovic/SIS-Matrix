# SIS Matrix Generator (web)

Single-file web tool: upload a GL ILE part list, get the SIS Material Classification Matrix (Gliwice X250).

- Runs fully in the browser – the part list is never uploaded to a server.
- Shows every processing step, the filled matrix, compliance with the green boxes, classification quality, and a searchable part list with a review column.
- Downloads the matrix as .xlsx on the original template, with sheets **Compliance**, **Part Detail**, **Review**, **Overrides** and **Process Log**.
- **Export slim part list for Copilot** saves a PARTLIST-only .xlsx that fits Copilot Studio's 16 MB limit.

## Publish on GitHub Pages

Repository **Settings** → **Pages** → Source: **Deploy from a branch** → `main`, `/ (root)` → Save. The tool is then at `https://<user>.github.io/<repo>/`.

## What the colours mean

The matrix uses the **official SIS matrix** from the presentation *SIS Logistics – Material Classification* (slide 21). The Excel template only provides the layout.

- Green boxes = recommended flows for each sub-class; darker green = preferred. They are the SIS rule, so they are the same every week.
- Grey (JIS5, IND3) = flows with no current examples.
- Numbers: **black** = parts in a green box (compliant), **red** = parts outside the green boxes – move them if possible, otherwise a business reason is needed (as in the presentation's example, slide 23).

## How a part gets its sub-class (v2)

First rule that applies:

1. **Override** – an engineer reviewed the part (review column in the tool, or an imported reviews file).
2. **Keyword** – dictionary keywords found in column H `Designation [EN]`. A keyword matches only at the start of a word (`BOX` does not match `GEARBOX`); keywords of 3 letters or fewer must be a whole word (`VIS` does not match `VISUAL`). If several match, the lowest **tier** wins (1 hardware › 2 component › 3 system), then the longest keyword. So `FRT BUMPER LH SUPPORT` is a support (B), not a bumper (AA.1).
3. **Data** – no keyword: official SIS criteria from the part list. Volume per part = container L×W×H ÷ parts per container (BE·BF·BG ÷ BD): above 60 L = large, below 0.92 in³ = small (→ C; no volume known: small-part flag DW or `Fastners` M). Function Code Qty (DT) of 3 or more = many variations. Expensive only with a price file (top 50 % of BOM value of the most common model).
4. **Default** – nothing known → C.

**Classic** mode reproduces the original plant formula (first keyword contained anywhere, else C) for comparison.

Counts: **J** (JIS1) = AJ `SILS` · **L** (JIS3) = AJ `VAA` · **M** (JIS4) = AK `KIT` / `SEQ` / `SUB`.

## Measuring and improving quality

| Measure | Where | Target |
|---|---|---|
| Coverage – parts not defaulted to C | KPI "Classified" | > 95 % |
| Accuracy – automatic class = reviewer's class | "Classification quality" card (v2 vs classic) | rising every month |
| Parts flagged for review | same card | falling |
| Parts in green boxes | KPI + Compliance card | the SIS goal – rising |

Routine (about 30 minutes a month):

1. Click **Draw review sample** (20 random parts per sub-class) and review them: pick the correct class, press ✓. This gives an unbiased accuracy figure for v2 *and* for the classic formula.
2. Work through **Needs review** (flagged, data-based and defaulted parts).
3. **Export reviews** and keep the file; import it next week (reviews also stay in the browser).
4. Where reviewers keep correcting the same kind of part, add or change a keyword in `Subclasses_v2.xlsx` and load it with **Replace…**. Check that accuracy went up.

## Optional files

| File | Columns | Effect |
|---|---|---|
| Dictionary | sheet `Dictionary Subclass`: Keyword, SubClass, Tier | replaces the built-in dictionary |
| Reviews / overrides | Part number, Sub-Class (or Correct Sub-Class) | these parts get exactly this class |
| Prices | Part number, Price | parts in the top 50 % of value count as expensive (AA) in the data rule |

## Libraries

Loaded from cdn.jsdelivr.net: SheetJS `xlsx@0.18.5` (reading) and `exceljs@4.4.0` (writing with styles). If a network blocks the CDN, put `xlsx.full.min.js` and `exceljs.min.js` next to `index.html` and change the two `<script src>` lines.
