---
name: drawing-review
description: Use when reviewing engineering or security drawing PDFs against project specifications, ICT standards, drawing registers, revision sequences, visual presentation standards, and performing symbol takeoff quantity counting across multiple uploaded drawings with highlighted PDF exports.
---

# Drawing Review & Symbol Takeoff Skill

This skill provides an automated, rigorous 5-stage engineering drawing review workflow combined with an **Automated Symbol Takeoff & Quantity Counting Engine** designed for CAD/BIM drawing sets (specifically electrical, telecommunications, and electronic security drawings).

## The Core Capabilities

### 1. The 5 Quality & Compliance Review Stages
1. **Stage 1: Security Specification Compliance**
   - Evaluates drawing contents against project Security Specifications (e.g., Google Security Specs, NTT GDC Baseline Standards).
   - Validates perimeter fencing, camera placements, access control door hardware, sequence of operations, and equipment bill of materials.
2. **Stage 2: ICT Specification Compliance (Division 27)**
   - Evaluates cable pathways, conduit sizing (20mm/25mm/32mm), basket trays, structured cabling (Cat6A / OS2 fiber), rack elevations, and power separation (>300mm).
3. **Stage 3: Drawing Number Verification against Drawing Register**
   - Connects to live Google Sheets drawing registers. Cross-references document numbers, titles, and discipline packages. Identifies unregistered sheets or missing deliverables.
4. **Stage 4: Revision Sequence Verification**
   - Verifies revision sequencing (e.g. `P01` / Suitability `S3` for Preliminary design, or +1 rule upon resubmission).
5. **Stage 5: General Presentation, Legibility & Title Block Field Audit**
   - Deconstructs ISO 19650 title block cells (`Country`, `Campus`, `Building`, `Phase`, `Originator`, `Level`, `Category`, `Type`, `Number`).
   - Detects copy-paste artifacts (`DTC` vs `RBT`, sheet number contradictions, level mismatches).
   - Combines vector text analysis with high-resolution visual Tesseract OCR (180+ DPI).
   - Runs full-canvas spatial collision analysis to catch overlapping text, labels, and equipment tags.

---

### 2. Automated Symbol Takeoff & Quantity Engine (Takeoff Module)
The takeoff engine performs quantity takeoffs across multiple uploaded PDF drawings with visual annotations:
- **Symbol Selection**: Supports selecting target symbols by category (e.g. `camera`, `card_reader`, `ava`, `keypad`, `door_contact`, `all`), by callout pattern (e.g. `SC \d+\.\d+-\d+`), or via visual template crop.
- **Accurate Counting Across Multiple Sheets**: Counts every instance on every uploaded sheet with spatial deduplication.
- **Exported Highlighted PDFs**: Exports an annotated PDF for each drawing with:
  - Transparent color-coded highlight bounding boxes over every detected symbol.
  - Sequentially numbered badges: `CAM #01`, `CAM #02`..., `CR #01`, `CR #02`...
  - A stamped **Takeoff Summary Legend** in the drawing margin showing itemized counts, sheet metadata, and verification timestamp.
- **Takeoff CSV Export (`reports/Takeoff_Summary.csv`)**:
  - `Drawing_Number`, `Drawing_Title`, `Filename`, `Symbol_Category`, `Count`, `Itemized_Callouts`, `Highlighted_PDF_Path`.
- **Takeoff Markdown Report (`reports/Takeoff_Summary.md`)**:
  - Project-wide quantity totals, per-sheet breakdown schedule, and visual marker styling guide.

---

## Default Project URLs & Paths

- **Drawing Register URL:** `https://docs.google.com/spreadsheets/d/1vQpmevtb0wtQvRKZvRja3Pyv2KBwk44OCKw4870LDno/edit?usp=sharing` (PAR10 Register, gid: `194291722`)

---

## Running the Review & Takeoff

The review engine is located in:
`.opencode/skills/drawing-review/scripts/review_engine.py`

### Execution Command:
```powershell
# Review local directory with automated takeoff:
python .opencode/skills/drawing-review/scripts/review_engine.py --target "<target_pdf_directory>" --takeoff "camera,card_reader,ava,keypad"

# Review Autodesk Construction Cloud (ACC) shared link directly:
python .opencode/skills/drawing-review/scripts/review_engine.py --target "https://acc.autodesk.eu/build/share/projects/<projectId>/files?shareId=<shareId>" --takeoff all
```

By default, running:
```powershell
python .opencode/skills/drawing-review/scripts/review_engine.py . reports
```
will review all PDFs in the current directory and generate reports into `reports/`.

When an Autodesk Construction Cloud (ACC) share URL is provided, the engine automatically:
1. Queries Autodesk Platform Services for share metadata and scoped token.
2. Streams the full drawing zip package from Autodesk Construction Cloud.
3. Extracts and stages the PDFs into `acc_staging/`.
4. Executes the 5-stage review against the specifications and drawing register.
5. Embeds ACC provenance and metadata into the independent MD and CSV reports.

---

## Independent Report Deliverables

The review engine produces independent reports in both **Markdown (`.md`)** and **CSV (`.csv`)** formats for each stage:

| Report File | Format | Description |
|:---|:---:|:---|
| `reports/stage_1_security_specification_review.md` & `.csv` | MD / CSV | Independent Stage 1 Security Specification audit matrix & findings. |
| `reports/stage_2_ict_specification_review.md` & `.csv` | MD / CSV | Independent Stage 2 ICT (DIV 27) compliance report. |
| `reports/stage_3_drawing_number_verification.md` & `.csv` | MD / CSV | Independent Stage 3 Drawing Register matching & verification. |
| `reports/stage_4_revision_sequence_review.md` & `.csv` | MD / CSV | Independent Stage 4 Revision sequence (+1 digit) verification. |
| `reports/stage_5_general_presentation_review.md` & `.csv` | MD / CSV | Independent Stage 5 Presentation, Legibility, OCR & Symbol review. |
| `reports/drawing_review_executive_summary.md` & `.csv` | MD / CSV | Consolidated executive dashboard covering all 5 stages. |
