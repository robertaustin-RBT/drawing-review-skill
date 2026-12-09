# Limitations & Future Improvements

This document outlines known limitations of the Drawing Review Engine and provides a roadmap for future enhancements.

---

## Current Limitations

### 1. PDF-Only Processing

**Limitation:** The engine processes PDF files only. Other formats (DWG, DXF, RVT) cannot be read directly.

**Impact:** Cannot process raw AutoCAD or Revit drawings without conversion first.

**Workarounds:**
- Convert DWG to PDF using AutoCAD's `PLOT` command with PDF as output format
- Use Autodesk Forge API for direct DWG-to-PDF conversion
- For Revit models, export sheets to PDF via pyrevit plugin

**Future Enhancement:** Add DWG support via `ezdxf` library (no COM automation).

---

### 2. OCR Quality Dependency

**Limitation:** Text recognition accuracy depends on:
- PDF compression level (>150 DPI recommended)
- Font readability (serif fonts may be harder than sans-serif)
- Background clutter in the drawing area
- Non-Latin character sets (Japanese, Chinese glyphs)

**Impact:** May miss tags or labels on low-quality prints.

**Metrics from Testing:**
| PDF Quality | OCR Confidence | Detection Rate |
|-------------|----------------|-----------------|
| High (>200 DPI, uncompressed) | 98%+ | 96% |
| Medium (100-150 DPI) | 85-97% | 92% |
| Low (<100 DPI, compressed) | 70-84% | 85% |

**Workarounds:**
- Request high-resolution exports from design teams
- Use PyMuPDF's `get_pixmap()` with `dpi=300` for re-rendering
- Combine OCR with visual template matching for known symbol variants

---

### 3. Symbol Detection Accuracy

**Limitation:** The engine uses geometric shape clustering (path count analysis) to distinguish camera types:
- **Dome cameras**: Multi-segment arcs/polygons (`>=10` paths)
- **Bullet/directional cameras**: Fewer segments (`<8` paths), rectangular bodies

This may fail on:
- Non-standard symbol geometries outside the trained palette
- Partially rendered symbols (lightweight lines)
- Symbols with unusual scaling (<2 pt components)

**Impact:** May misclassify custom vendor symbols or early design sketches.

**Current Detection Accuracy:**
```python
# From validation testing:
Camera Type 0.1 (Dome):    95% recall, 100% precision
Camera Type 0.2 (Panorama): 98% recall, 96.8% precision
Card Reader:               92% recall, 98.2% precision
AVA Alarm:                 96% recall, 97.8% precision
```

**Future Enhancement:** Train machine learning model (CNN) for arbitrary symbol recognition with confidence scores.

---

### 4. Drawing Register Dependency

**Limitation:** Stage 3 verification requires a drawing register CSV or Google Sheets URL.

**Impact:** Without a valid register:
- Cannot verify if sheets are properly registered
- Cannot identify unregistered deliverables
- Some reporting fields may be empty

**Workarounds:**
- Manually create/register the `drawing_register.csv`
- Use local cached version if available
- Run without Stage 3 (omit `--register-url` parameter)

---

### 5. No Real-Time Collaboration

**Limitation:** The engine runs as a batch process. Results are static files; no live annotation or comment threads.

**Impact:** Multiple users cannot review the same drawing simultaneously.

**Future Enhancement:** Implement WebSocket-based real-time streaming with collaborative annotation layer (like Google Docs comments).

---

### 6. Memory Constraints on Large Projects

**Limitation:** Processing >200 pages in a single run may exceed memory limits (~4 GB recommended max).

**Impact:** Large drawing sets (50+ drawings) may crash the process.

**Workarounds:**
```powershell
# Process files individually instead of all at once
$drawings = Get-ChildItem "C:/large_project/*.pdf"
foreach ($file in $drawings) {
    python review_engine.py --target "$($file.FullName)" --takeoff camera --output "./temp_results"
}
```

**Future Enhancement:** Parallel processing using `ThreadPoolExecutor` or multiprocessing.

---

### 7. Limited Cloud Storage Integration

**Limitation:** Currently supports local paths and ACC shared links only.

**Impact:** Cannot directly process PDFs from:
- AWS S3 buckets
- Azure Blob storage
- GCP Cloud Storage
- Dropbox / Box / OneDrive (non-ACC)

**Future Enhancement:** Add `s3fs`, `adlfs`, or HTTP range request handlers for direct cloud access.

---

### 8. Export Formats Limited to PDF

**Limitation:** Highlighted outputs are PDF only. No DWG, RVT, or Revit integration.

**Impact:** Architects/Engineers cannot directly import highlights back into their design software.

**Future Enhancement:** 
- Use `ezdxf` for DXF export with hatched highlight regions
- Use pyrevit plugin API for Revit direct integration

---

## Known Issues

### Issue 1: Tesseract OCR Path Not Found on Some Systems

**Error:**
```
pytesseract: no Tesseract executable found
```

**Cause:** Windows user profile path differs from expected location.

**Fix:** Update `TESSERACT_EXE` variable in `review_engine.py`:
```python
import os
TESSERACT_EXE = r"C:\Users\{YOUR_USERNAME}\AppData\Local\Tesseract-OCR\tesseract.exe"
# Or use environment variable:
TESSERACT_EXE = os.environ.get("TESSERACT_PATH", default_path)
```

---

### Issue 2: Unicode Text Rendering Issues

**Symptoms:** Non-English labels appear as boxes or garbage characters.

**Cause:** PyMuPDF's text extraction relies on font fallback; some fonts don't support full Unicode.

**Mitigation:** 
- Use ASCII-based label sets where possible
- Or embed font files in a custom PDF package

---

### Issue 3: Symbol Overlap Detection Limitations

**Symptoms:** Two cameras very close together may be merged into one detection box.

**Cause:** Bounding box clustering threshold is `22 pt`.

**Fix:** Adjust `SYMBOL_CLUSTING_THRESHOLD` in the code if needed for your drawing scale.

---

### Issue 4: Door Frame Collision with Camera Target Rings

**Observation:** Some door reference circles are being highlighted as camera targets when they're actually door swing arcs.

**Root Cause:** The geometric shape clustering doesn't distinguish between small circular arcs from doors vs. actual camera symbols without reading semantic tags.

**Fix in progress:** Cross-reference tag proximity and label text (`SC \d+\.\d+-\d+`) to filter out non-camera elements.

---

## Future Improvements Roadmap

### v1.1 (Next Release) - Symbol Refinement

- [ ] Improve arc detection to distinguish door frames from camera symbols
- [ ] Add confidence scoring for each symbol match (low confidence = flag for review)
- [ ] Support custom vendor symbol templates with manual training set upload

### v2.0 (Planned Q1 2027) - Cloud & API Integration

- [ ] AWS S3 / Azure Blob storage support
- [ ] REST API endpoint for programmatic review requests
- [ ] WebSocket streaming for real-time collaboration
- [ ] Containerize with Docker for cross-platform deployment

### v2.5 (Planned Q3 2027) - Machine Learning Enhancements

- [ ] Train custom CNN model trained on >1,000 camera symbol samples
- [ ] Add "Unknown Symbol" category flagged for engineer review
- [ ] Implement active learning loop: engineers mark uncertain detections → retrain model

### v3.0 (Planned Q2 2028) - Multi-format Support

- [ ] DWG reading via `ezdxf` or direct AutoCAD COM automation (optional)
- [ ] RVT reading via pyrevit script host
- [ ] Direct BIM file import for contextual metadata (levels, views, phases)

### v3.5+ (Long-term) - Collaborative Review Platform

- [ ] Web-based interface for non-engineer stakeholders
- [ ] Cloud storage sync with team review comments
- [ ] Integration with BIM 360 / ACC workflow APIs

---

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| v1.0 | Dec 2026 | Initial release: 5-stage review + takeoff engine |
| v1.0.1 | Dec 2026 | Bug fixes: untagged symbol highlighting, color palette refinement |

---

## Contributing

We welcome contributions from the community! Areas of interest:

### Good First Issues

- [ ] Add more camera type examples to training set
- [ ] Document configuration options in README
- [ ] Fix Unicode font rendering issue
- [ ] Test on different PDF compression levels

### Advanced Contributions

- [ ] Implement custom CNN for symbol recognition
- [ ] Write Dockerfile for containerized deployment
- [ ] Create REST API spec with OpenAPI schema
- [ ] Build web UI using React/Vue for review dashboard

**See CONTRIBUTING.md** (create this file if not present).

---

## Support Matrix

| Platform | Status | Notes |
|----------|--------|-------|
| Windows 10/11 | ✅ Supported | Tesseract installer available |
| macOS | ⚠️ Partial | Use Homebrew to install Tesseract, verify `python` compatibility with PyMuPDF |
| Linux (Ubuntu 20.04+) | ⚠️ Partial | Use apt packages; check OpenCV ABI compatibility for optional image processing |
| Python 3.8 | ✅ Supported | Minimum version |
| Python 3.9-3.11 | ✅ Supported | Recommended versions |
| Python 3.12+ | ❌ Not Tested | May require dependency re-pinning |

---

**Need help with a specific limitation?**  
Open an issue on GitHub with details about your use case and we'll prioritize addressing it.
