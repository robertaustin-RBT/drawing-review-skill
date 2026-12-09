# Usage Guide - Drawing Review & Symbol Takeoff Engine

This guide walks new users through installing, configuring, and using the Drawing Review skill.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Basic Usage Examples](#basic-usage-examples)
5. [Advanced Features](#advanced-features)
6. [Understanding the Output](#understanding-the-output)
7. [Troubleshooting](#troubleshooting)
8. [Best Practices](#best-practices)

---

## Prerequisites

### Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| CPU | Dual-core 2.0 GHz | Quad-core 3.0+ GHz |
| RAM | 4 GB | 16 GB+ |
| Storage | 2 GB free space | 50 GB for large projects |
| Display | Any (for PDF export) | High-DPI recommended |

### Software Requirements

- **Python 3.8 or higher** ([Download](https://python.org))
- **Tesseract OCR** ([Windows](https://github.com/UB-Mannheim/tesseract/wiki) / [Linux](https://github.com/tesseract-ocr/tesseract#installation))
- **Pillow** (included with pip install)

### System Configuration (Windows)

```powershell
# Verify Python installation
python --version
# Output: Python 3.8.x or higher

# Download Tesseract OCR (one-time setup)
# 1. Visit https://github.com/UB-Mannheim/tesseract/wiki
# 2. Download tesseract-5.x.x-setup.exe (Windows installer)
# 3. Run installer, default install path:
#    C:\Users\<YourUser>\AppData\Local\Tesseract-OCR
# 4. Verify installation:
python -c "import pytesseract; print(pytesseract.get_tesseract_version())"
```

---

## Installation

### Step 1: Create Virtual Environment (Recommended)

```powershell
# Create a dedicated Python environment
python -m venv drawing_review_env

# Activate it
drawing_review_env\Scripts\activate

# Upgrade pip
python -m pip install --upgrade pip
```

### Step 2: Install Dependencies

```powershell
# Using the provided requirements.txt
pip install -r requirements.txt

# Verify installations
python -c "import pymupdf; print('PyMuPDF:', pymupdf.__version__)"
python -c "import pytesseract; print('Tesseract available')"
python -c "from PIL import Image; print('Pillow installed')"
```

### Step 3: Download Tesseract Executable (Windows Only)

```powershell
# If Tesseract is not already installed:
# 1. Download from https://github.com/UB-Mannheim/tesseract/wiki
# 2. Extract to a known location, e.g.:
#    C:\Program Files\Tesseract-OCR

# Verify Tesseract path
$teessetPath = "C:\Users\rober\AppData\Local\Tesseract-OCR\tesseract.exe"
if (Test-Path $teessetPath) {
    Write-Host "✓ Tesseract found at: $teessetPath"
} else {
    Write-Host "✗ Tesseract not found. Please install."
}
```

### Step 4: Download Drawing Register (Optional but Recommended)

The engine uses a drawing register for Stage 3 verification. You can:

1. **Use the default cached version** (auto-downloaded on first run)
2. **Provide your own Google Sheets URL**:
   ```powershell
   # Example: Point to your organization's drawing register
   python review_engine.py --target "your_path" --takeoff camera \
       --register-url "https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/export?format=csv"
   ```

---

## Configuration

### Default Configuration File

The engine uses environment variables and default paths:

```python
# Located in review_engine.py:
TESSERACT_EXE = r"C:\Users\rober\AppData\Local\Tesseract-OCR\tesseract.exe"
DEFAULT_REGISTER_CACHE = "drawing_register.csv"
```

### Customizing Configuration

Create a `config.json` file in your project directory:

```json
{
  "tesseract_path": "C:/Program Files/Tesseract-OCR/tesseract.exe",
  "register_cache": "drawing_register.csv",
  "output_directory": "./reports",
  "color_thresholds": {
    "arc_detection_min_paths": 10,
    "symbol_match_similarity": 0.70
  }
}
```

---

## Basic Usage Examples

### Example 1: Review Local PDF Directory

```powershell
# Navigate to project folder
cd "C:/Users/rober/OneDrive - Red Bear Tech/Desktop/Buddy Review"

# Run review on local PDFs with takeoff for cameras and card readers
python .opencode/skills/drawing-review/scripts/review_engine.py \
    --target "." \
    --takeoff "camera,card_reader,ava,keypad" \
    --output "my_review_results"
```

**What happens:**
1. Scans current directory for PDFs
2. Loads drawing register (from cache or URL)
3. Runs 5-stage compliance review
4. Generates highlighted PDFs with takeoff annotations
5. Creates CSV/Markdown reports

### Example 2: Simple Review (Takeoff Only)

```powershell
# Quick review of current directory, output to 'reports'
python .opencode/skills/drawing-review/scripts/review_engine.py . reports
```

### Example 3: ACC Shared Link Review

```powershell
# Review drawings from Autodesk Construction Cloud share
python .opencode/skills/drawing-review/scripts/review_engine.py \
    --target "https://acc.autodesk.eu/build/share/projects/PROJECT_ID/files?shareId=SHARE_ID" \
    --takeoff "all"
```

The engine will:
1. Query ACC API for share metadata
2. Download ZIP package
3. Extract and stage PDFs
4. Run review pipeline

### Example 4: Command-Line Arguments Reference

```powershell
python review_engine.py [OPTIONS]

Options:
  --target TEXT          Path to PDF directory or ACC share URL (required)
  --takeoff TEXT        Comma-separated symbol types: camera,card_reader,ava,keypad,all
  --output TEXT         Output directory for reports and highlighted PDFs
  --register-url TEXT   Override drawing register URL
  --cache-only          Use cached register only, skip network fetch
  
Examples:
  # Basic review
  python review_engine.py --target "./drawings" --takeoff camera

  # Multi-type takeoff
  python review_engine.py --target "./par10_security" --takeoff "camera,card_reader,ava" \
      --output "par10_takeoff_results"

  # ACC with custom output
  python review_engine.py --target "https://acc.autodesk.eu/..." \
      --takeoff all --output "acc_project_review"
```

---

## Advanced Features

### Feature 1: Type-Specific Camera Highlighting

The engine distinguishes between camera types with color coding:

```python
# In review_engine.py, you can customize type palettes:
type_palettes = {
    "0.1": {"stroke": (0.85, 0.65, 0.0), "fill": (1.0, 0.90, 0.20), "label": "DOME 0.1"},
    "0.2": {"stroke": (0.0, 0.45, 0.85), "fill": (0.25, 0.70, 1.0), "label": "PANO 0.2"},
    "0.6": {"stroke": (0.65, 0.0, 0.75), "fill": (0.85, 0.45, 0.95), "label": "PTZ 0.6"},
    "wp":  {"stroke": (0.0, 0.60, 0.25), "fill": (0.35, 0.90, 0.45), "label": "WP CAM"}
}
```

### Feature 2: Custom Symbol Matching Thresholds

Adjust detection sensitivity:

```python
# In review_engine.py, modify these variables:
SYMBOL_PATH_THRESHOLD = 24  # Maximum path width/height to consider as symbol component
ARC_DETECTION_MIN_PATHS = 10  # Minimum paths to classify as multi-sensor dome
SIMILARITY_THRESHOLD = 0.70  # Image similarity for template matching (0.0 - 1.0)
```

### Feature 3: Template-Based Symbol Matching

Create templates of known symbols and match by image similarity:

```python
from PIL import Image
import pymupdf

# Create a template crop from a reference drawing
doc = pymupdf.open("reference.drawing.pdf")
page = doc[0]
crop_rect = pymupdf.Rect(430, 1920, 500, 2000)  # Adjust coordinates
pix = page.get_pixmap(clip=crop_rect, dpi=300)
pix.save("camera_template.png")

# Later, use template for matching:
template = Image.open("camera_template.png")
doc = pymupdf.open("target.drawing.pdf")
page = doc[0]
user_matches = find_symbols_by_template(page, template.path, confidence=0.65)
```

### Feature 4: Batch Processing with Progress

The engine logs progress to console. For large batches (>50 drawings), consider:

```powershell
# Use a simple PowerShell loop for progress display
$drawings = Get-ChildItem "C:/large_project/drawings/*.pdf"
foreach ($file in $drawings) {
    python review_engine.py --target "$($file.FullName)" \
        --takeoff camera --output "./temp_results"
}
```

---

## Understanding the Output

### Output Directory Structure

After running the engine, `reports/` contains:

```
reports/
├── Takeoff_Summary.md          # Executive summary (Markdown)
├── Takeoff_Summary.csv         # Machine-readable takeoff data
├── stage_1_security_specification_review.md + .csv
├── stage_2_ict_specification_review.md + .csv
├── stage_3_drawing_number_verification.md + .csv
├── stage_4_revision_sequence_review.md + .csv
├── stage_5_general_presentation_review.md + .csv
└── takeoffs/                   # Highlighted PDFs
    ├── takeoff_highlighted_FILE0A.pdf
    └── takeoff_highlighted_FILE0B.pdf
```

### Example: Interpreting Takeoff_Summary.csv

```csv
Drawing_Number,Drawing_Title,Filename,Symbol_Category,Variation,Count,Untagged_Count,Orphan_Count,Highlighted_PDF_Path
base_SAM3A-3.1-SC-2000A...,Sheet SAM3A...,base_...FSA0A.pdf,camera,"Type 0.1: Fixed Mini-Dome",20,11,17,...
```

**Columns explained:**
- `Drawing_Number`: Sheet identifier from title block
- `Symbol_Category`: Camera type (e.g., "Type 0.1: Fixed Internal Mini-Dome")
- `Count`: Number of verified symbols matched
- `Untagged_Count`: Physical symbols without reference tags (drafting error)
- `Orphan_Count`: Reference tags without physical symbols (drafting error)
- `Highlighted_PDF_Path`: Exported annotated PDF

### Example: Reading Stage 5 Report

```markdown
## Stage 5: General Presentation Review

### OCR Validation Results
- Page 01: Match Rate = 98.2%
- Confident Text Blocks: 1,243 / 1,267 words

### Title Block Audit (ISO 19650)
| Field | Expected | Found | Status |
|-------|----------|-------|--------|
| Sheet Number | SAM3A-3.1-SC-2000A-FSA | SAM3A-3.1-SC-2000A-FSA | ✓ PASS |
| Drawing Title | SECURITY LAYOUT | SECURITY LAYOUT | ✓ PASS |
```

---

## Troubleshooting

### Issue 1: "ModuleNotFoundError: No module named 'pymupdf'"

**Solution:**
```powershell
# Verify you're in the activated venv
where.exe python
# Should show path with "/envs/drawing_review_env/python"

# Reinstall dependencies
pip install -r requirements.txt --force-reinstall
```

### Issue 2: Tesseract OCR Not Found

**Symptoms:** Error at startup: `pytesseract: no Tesseract executable found`

**Solution:**
```powershell
# Check current configuration
python -c "import pytesseract; print(pytesseract.tesseract_cmd)"

# Update to correct path (adjust as needed)
$tp = "C:\Users\rober\AppData\Local\Tesseract-OCR\tesseract.exe"
pytesseract.pytesseract.tesseract_cmd = $tp

# Verify
python -c "import pytesseract; print(pytesseract.get_tesseract_version())"
```

### Issue 3: Drawing Register Cache Error

**Symptoms:** `RuntimeError: Drawing register could not be loaded`

**Solutions:**
1. **Check internet connectivity** for auto-fetch
2. **Download manually:**
   ```powershell
   # Export CSV from Google Sheets directly
   (Invoke-WebRequest -Uri "https://docs.google.com/spreadsheets/d/SHEET_ID/export?format=csv").Content |
       Out-File "drawing_register.csv" -Encoding UTF8
   
   # Run engine again
   python review_engine.py --target "." --takeoff camera --cache-only
   ```

### Issue 4: Low Symbol Detection Accuracy

**Symptoms:** Engine reports many untagged symbols or missed detections

**Diagnosis:**
```python
# Check the highlighted PDF
# Look for:
# - Red boxes (untagged symbols): Are there physical cameras at those locations?
# - Missing badges: Verify the tag text is readable in the PDF
# - Wrong color: Confirm you're using the correct type code from drawing

# Possible causes:
# 1. Poor PDF quality (compression artifacts)
# 2. Tag text obscured by other graphics
# 3. Non-standard symbol geometry not in database
```

### Issue 5: Memory Error on Large Projects

**Symptoms:** Process crashes with "MemoryError" on large drawing sets

**Solutions:**
1. Process drawings individually instead of all at once
2. Increase Python memory limit:
   ```powershell
   python -m pip install psutil
   # Modify review_engine.py to use chunked processing
   ```

---

## Best Practices

### 1. Always Use a Virtual Environment

```powershell
python -m venv review_env
.\review_env\Scripts\activate
pip install -r requirements.txt
```

### 2. Cache the Drawing Register

After first run, the engine caches Google Sheets to `drawing_register.csv`. This speeds up subsequent runs and works offline.

### 3. Review Untagged Symbols Manually

The engine flags **untagged symbols** (red boxes) as potential drafting defects. Always verify:
- Is this a camera symbol or wall texture?
- Did the tag get obscured during PDF export?
- Should this be added to the BOM?

### 4. Export Highlights for Client Review

Send highlighted PDFs (`takeoffs/*.pdf`) to clients for verification. They can visually confirm counts and locations.

### 5. Version Control Your Results

Commit `reports/Takeoff_Summary.csv` and relevant `.md` reports to your project repository for audit trails.

---

## Next Steps

1. ✅ **Install dependencies** (see Installation section)
2. ✅ **Download drawing register** from Google Sheets or use cached version
3. ✅ **Run first review** on a small sample set
4. ✅ **Review outputs** and verify accuracy
5. ✅ **Configure color palettes** if needed
6. ✅ **Process full project** with `--takeoff all`

---

## Additional Resources

- [README.md](../README.md) - Full documentation
- [SKILL.md](../SKILL.md) - Technical implementation details
- PyMuPDF docs: https://pymupdf.readthedocs.io/
- Tesseract docs: https://tesseract-ocr.github.io/

---

**Need more help?** Check the troubleshooting section or open an issue on GitHub.
