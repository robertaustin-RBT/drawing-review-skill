# Quick Start Guide - New Users

Welcome! This guide will get you up and running with the Drawing Review & Symbol Takeoff Engine in 5 minutes.

---

## What Does This Tool Do?

The **Drawing Review Engine** is an automated quality assurance tool for engineering and security drawings (PDF format). It performs:

1. **5-Stage Compliance Review**:
   - Stage 1: Security specification checks (cameras, access control, perimeter)
   - Stage 2: ICT infrastructure validation (cabling, conduits, racks)
   - Stage 3: Drawing register cross-reference
   - Stage 4: Revision numbering verification
   - Stage 5: Title block audit and OCR validation

2. **Automated Symbol Takeoff**:
   - Counts cameras, card readers, alarms, keypads automatically
   - Distinguishes between camera types (dome vs bullet vs PTZ)
   - Highlights each symbol on the PDF with color-coded badges
   - Exports detailed CSV/Markdown reports

3. **Visual Output**:
   - Annotated PDFs showing every detected symbol
   - Color-coded legend in drawing margins
   - QA alerts for missing tags or symbols

---

## Installation (5 Minutes)

### Step 1: Python Setup

```powershell
# Check if Python is installed
python --version

# If not installed, download from python.org
# Install "Add Python to PATH" option

# Verify Python version (3.8+ required)
python --version
```

### Step 2: Install Dependencies

```powershell
# Create virtual environment (recommended)
python -m venv env
.\env\Scripts\activate

# Install all dependencies
pip install -r requirements.txt

# Verify installations
python -c "import pymupdf, pytesseract; print('✓ Ready!')"
```

### Step 3: Download Tesseract OCR (Windows Only)

```powershell
# Visit https://github.com/UB-Mannheim/tesseract/wiki
# Download tesseract-5.x.x-setup.exe
# Install to default location or note your custom path

# If installed to default Windows location, verify:
python -c "import pytesseract; print(pytesseract.get_tesseract_version())"
```

---

## Your First Review (2 Minutes)

### Scenario: Count Cameras in a Drawing Set

1. **Prepare your drawings**:
   ```powershell
   # Place PDFs in any folder
   mkdir "C:/my_project/drawings"
   copy "security_plan.pdf" "C:/my_project/drawings/"
   ```

2. **Run the review**:
   ```powershell
   cd "C:/my_project/drawings"
   
   python ..\.opencode\skills\drawing-review\scripts\review_engine.py \
       --target "." \
       --takeoff "camera,card_reader" \
       --output "results"
   ```

3. **View results**:
   ```powershell
   # Open the summary report
   start reports\Takeoff_Summary.md
   
   # Check highlighted drawings
   dir reports\takeoffs
   ```

### What You'll See:

The `reports/` directory will contain:

```
reports/
├── Takeoff_Summary.md          # Executive summary with counts and types
├── Takeoff_Summary.csv         # Machine-readable data (Excel-friendly)
└── takeoffs/                   # Highlighted PDFs per drawing
    ├── takeoff_highlighted_security_plan.pdf
    └── [other highlighted drawings...]
```

---

## Understanding the Reports

### Takeoff_Summary.md - What to Look For:

```markdown
# Automated Engineering Symbol Takeoff & Cross-Reference Report

## 1. Project-Wide Quantity Totals

| Symbol Category | Total Quantity | Status |
|-----------------|----------------|--------|
| **Camera**      | 86             | ✓ Verified |
| Card Reader     | 57             | ✓ Verified |

### Camera Variations Breakdown:
- Type 0.1: Fixed Mini-Dome     → 21 units
- Type 0.2: Multi-Sensor Panoramic → 63 units
- Total Verified                  → 86 units

### ⚠️ QA Alerts:
- 17 Untagged Camera Symbols (Potential Drafting Defects)
- 38 Orphan Reference Tags (Missing Physical Cameras?)
```

**Key Insights:**
- **Verified cameras**: Properly matched symbols with reference tags
- **Untagged symbols**: Physical camera drawings without tags (check if intentional)
- **Orphan tags**: Callouts pointing to empty space or different objects

---

## Common Use Cases

### Use Case 1: Quantity Verification for Bill of Materials

Your client needs an accurate camera count for procurement.

**Action:**
```powershell
python review_engine.py \
    --target "C:/client_project/drawings/" \
    --takeoff "camera" \
    --output "bom_verification"

# Generate CSV export:
python scripts/export_takeoff_csv.py \
    --input reports/Takeoff_Summary.csv \
    --format "excel" \
    --output "CAMERA_BOm.xlsx"
```

### Use Case 2: Quality Audit Against Standards

Your QA team needs to verify drawings meet security standards.

**Action:**
```powershell
python review_engine.py \
    --target "C:/audit_target/" \
    --takeoff "all" \
    --register-url "https://your_org.drawings_register_sheet.com" \
    --output "qa_audit_results"
```

The report will highlight:
- Missing security devices per spec
- Non-compliant drawing numbers
- Revision mismatches
- Title block errors

### Use Case 3: Client Walkthrough Preparation

Prepare highlighted drawings for site walkthrough with your client.

**Action:**
```powershell
# Highlight all cameras with type-specific colors
python review_engine.py \
    --target "C:/site_walkdown_drawings/" \
    --takeoff "camera" \
    --output "walkdown_presentation"
```

Clients can easily:
- Verify camera locations on-site
- Count actual vs designed quantities
- Identify any discrepancies

---

## Best Practices for Production Use

### 1. Cache the Drawing Register

After first run, the engine caches Google Sheets locally. Subsequent runs are faster and work offline:

```powershell
# First run (may take ~30s to fetch)
python review_engine.py --target "." --takeoff camera

# Later runs will use cached version (instant)
```

### 2. Review Untagged Symbols Manually

The engine flags untagged symbols in red. These require human review:

```python
# In reports/Takeoff_Summary.csv, check "Untagged_Count" column
# Values > 0 warrant investigation
```

**Questions to ask for each untagged symbol:**
- Is this a wall texture or actual camera?
- Was the tag obscured during PDF export?
- Should this be added to the equipment list?

### 3. Export Both Formats

Keep both CSV and Markdown:
- **CSV**: For Excel analysis, reporting tools, BI dashboards
- **Markdown**: For documentation, client presentations, issue trackers

---

## Troubleshooting Quick Reference

| Issue | Solution |
|-------|----------|
| `ModuleNotFoundError: pymupdf` | Run `pip install -r requirements.txt` in activated venv |
| Tesseract not found | Install from https://github.com/UB-Mannheim/tesseract/wiki |
| Drawing register error | Download CSV manually and provide path |
| Memory crash on large files | Process drawings individually, not all at once |
| Low detection accuracy | Check PDF quality (>150 DPI recommended) |

---

## Getting Help

### Documentation Files

- [`README.md`](../README.md) - Comprehensive documentation
- [`USAGE_GUIDE.md`](./USAGE_GUIDE.md) - Step-by-step instructions  
- [`LIMITATIONS_AND_IMPROVEMENTS.md`](./LIMITATIONS_AND_IMPROVEMENTS.md) - Known issues
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) - For developers

### Support Channels

1. **Check docs first** - Most answers are in the documentation
2. **GitHub Issues** - Report bugs or request features
3. **Community Forum** - Discuss best practices with other users

---

## Next Steps After Installation

1. ✅ **Run on sample drawing** - Test with a small PDF you have available
2. ✅ **Review generated reports** - Understand the output format
3. ✅ **Configure colors** (optional) - Customize highlight colors if needed
4. ✅ **Process your project** - Run on your actual drawings
5. ✅ **Share highlighted PDFs** - Send to clients for verification

---

## Need More Information?

- **[Full README](../README.md)**: Installation, features, examples
- **[Usage Guide](./USAGE_GUIDE.md)**: Detailed walkthrough with examples
- **[Limitations Document](./LIMITATIONS_AND_IMPROVEMENTS.md)**: What to expect
- **[Changelog](./CHANGELOG.md)**: Version history and upcoming features

---

**Happy reviewing!** 🎯
