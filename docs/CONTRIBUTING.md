# Contributing to Drawing Review Engine

Thank you for your interest in contributing! This document outlines how to get started.

---

## Code of Conduct

Be respectful and constructive. We welcome contributions from engineers, designers, researchers, and community members worldwide.

---

## How to Contribute

### Reporting Bugs

Found a bug? Please file an issue on GitHub with:

1. **Description:** Clear explanation of the problem
2. **Steps to Reproduce:** What did you do? (with sample files if possible)
3. **Expected vs Actual Behavior:** What should happen vs what does
4. **Environment Details:** Python version, OS, dependencies versions
5. **Console Output/Logs:** Relevant error messages

**Example Issue Template:**
```markdown
**Bug Report: Symbol not detected on high-contrast PDFs**

## Environment
- OS: Windows 11
- Python: 3.10.7
- PyMuPDF: 1.22.3
- Tesseract: 5.3.3

## Description
Camera symbols with white fill are not detected on black-background drawings.

## Steps to Reproduce
1. Upload `test_dark_bg.pdf` (attached)
2. Run `python review_engine.py --target "." --takeoff camera`
3. Engine reports 0 cameras found

## Expected Behavior
Should detect 12 camera symbols with amber/gold color coding

## Actual Behavior
Reports 0 cameras, takeoff summary shows all zero counts

## Additional Context
This seems related to PyMuPDF's background inversion handling...
```

### Suggesting Features

Feature suggestions should include:
- Use case and problem statement
- Proposed solution approach
- Potential alternatives considered
- Impact assessment (performance, compatibility)

---

## Development Setup

### Fork and Clone

```bash
# On GitHub, click "Fork" on the repository
git clone https://github.com/YOUR_USERNAME/drawing-review.git
cd drawing-review
```

### Install in Development Mode

```powershell
python -m venv dev_env
dev_env\Scripts\activate

pip install -e .
pip install -r requirements.txt
```

### Set Up Tesseract

Windows:
```powershell
# Download and install Tesseract from https://github.com/UB-Mannheim/tesseract/wiki
# Extract to default location or custom path
```

---

## Code Style Guidelines

### Python Standards

- Use type hints for function signatures
- Follow PEP 8 (max 79 chars line length)
- Add docstrings to all public functions
- Use `pydocstyle` compatible comment style

**Example:**
```python
"""
Detect camera symbols in a PDF page by matching vector geometry.

Args:
    page: PyMuPDF page object
    drawings: List of drawing path dictionaries from page.get_drawings()

Returns:
    List of dicts with 'rect', 'type', and 'confidence' keys
"""
def find_camera_symbols(page, drawings):
```

### Testing

We use `unittest`. Create test files under `tests/`:

```python
# tests/test_camera_detection.py
import unittest
import pymupdf
from review_engine import DrawingReviewEngine


class TestCameraDetection(unittest.TestCase):
    def setUp(self):
        self.pdf_path = "test_drawings/sample_dome_camera.pdf"
        self.doc = pymupdf.open(self.pdf_path)
        self.page = self.doc[0]

    def test_detects_dome_camera(self):
        engine = DrawingReviewEngine(
            target=".",
            takeoff=["camera"]
        )
        result = engine.process_page(self.page)
        cameras = result.get("camera", [])
        self.assertGreater(len(cameras), 0)


if __name__ == "__main__":
    unittest.main()
```

Run tests:
```powershell
pytest tests/ -v
```

---

## Pull Request Process

1. **Create issue:** Describe your proposed change (bug fix, feature, documentation)
2. **Fork and branch:** `git checkout -b feat/your-feature-name`
3. **Make changes:** Ensure code style matches guidelines
4. **Test locally:** Run all tests and verify with sample drawings
5. **Commit:** Use conventional commits:
   - `fix:` for bug fixes
   - `feat:` for new features
   - `docs:` for documentation
6. **Push and PR:** Push branch and create Pull Request on GitHub
7. **Review process:** Maintainer will review, request changes if needed
8. **Merge:** Once approved, merged to main branch

---

## Documentation Updates

When adding features:

1. Update `README.md` with usage examples
2. Add relevant code to `docs/USAGE_GUIDE.md`
3. Document limitations in `docs/LIMITATIONS_AND_IMPROVEMENTS.md`
4. Add unit tests for new functionality

---

## Code Review Process

All PRs undergo review for:
- Code correctness and performance
- Adherence to style guidelines
- Test coverage (>80% target)
- Documentation completeness
- Security considerations (e.g., API key handling)

**Review checklist:**
- [ ] Changes build without errors
- [ ] All tests pass
- [ ] Code follows existing patterns
- [ ] Type hints added where appropriate
- [ ] Docstrings present on new functions
- [ ] No hardcoded secrets or credentials

---

## Performance Optimization Tips

### Vector Processing

Use list comprehensions instead of loops:
```python
# Instead of:
symbols = []
for d in drawings:
    if condition(d):
        symbols.append(d)

# Use:
symbols = [d for d in drawings if condition(d)]
```

### Memory Management

For large PDFs, use generator expressions:
```python
def process_large_pdf(pdf_path):
    doc = pymupdf.open(pdf_path)
    for page_num in range(len(doc)):
        page = doc[page_num]
        # Process page...
        yield page
    doc.close()
```

### Parallel Processing (Future Enhancement)

```python
from concurrent.futures import ThreadPoolExecutor

def process_batch(pdf_paths):
    with ThreadPoolExecutor(max_workers=4) as executor:
        results = list(executor.map(process_single_pdf, pdf_paths))
    return results
```

---

## Architecture Overview

```
.opencode/skills/drawing-review/
├── scripts/
│   └── review_engine.py      # Core engine logic
├── docs/
│   ├── USAGE_GUIDE.md        # User documentation
│   ├── LIMITATIONS_...md     # Known issues & roadmap
│   └── CONTRIBUTING.md       # This file
├── README.md                 # Main documentation
└── requirements.txt          # Dependencies
```

### Key Components

1. **`fetch_drawing_register()`**: Loads/caches Google Sheets register
2. **`find_camera_symbols()`**: Geometric clustering for camera detection
3. **`process_page()`**: Runs 5-stage review on a single PDF page
4. **`render_highlights()`**: Draws bounding boxes and badges onto PDF
5. **`export_results()`**: Generates CSV/Markdown reports

---

## Dependency Management

### Adding New Dependencies

**Policy:** Prefer built-in Python stdlib or lightweight external packages.

**Example adding a dependency:**
```bash
pip install new-package==1.2.3
```

Update `requirements.txt`:
```diff
# Add at end of file with space before:
new-package>=1.2.3
```

Pin versions in CI/CD to ensure reproducibility.

---

## Security Considerations

### API Keys & Secrets

- Never commit `.env` files or hardcoded secrets
- Use environment variables for sensitive data
- Rotate keys regularly if storing externally

### Input Validation

All user inputs (file paths, URLs) should be sanitized:
```python
import os.path

def validate_path(path):
    # Normalize and check
    return os.path.isabs(path) or path.startswith('./')
```

---

## Testing Best Practices

### Unit Tests

Test individual functions in isolation.

### Integration Tests

Test full workflows end-to-end with sample files.

**Create test data:**
```python
# Create minimal PDF for testing
import pymupdf

doc = pymupdf.PyPDF()
page = doc.new_page()
page.insert_text((50, 100), "Test text", fontsize=24)
pix = page.get_pixmap(dpi=150)
pixels = pix.samples.tobytes()
with open("test_document.pdf", "wb") as f:
    f.write(pixels)
```

---

## Performance Benchmarks

Current targets:
- **Processing speed:** ≥ 50 pages/minute (single-threaded)
- **Memory usage:** < 1 GB for typical drawings
- **Accuracy:** > 95% detection rate on validated symbol set

Track performance with `time` decorator:
```python
import time

def benchmark(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end-start:.2f}s")
        return result
    return wrapper
```

---

## Release Process

### Pre-release Checklist

- [ ] Update version number in code or `setup.cfg`
- [ ] Bump docs: README.md changelog section
- [ ] Run full test suite
- [ ] Generate sample reports from fresh drawings
- [ ] Tag release: `git tag v1.0.1 && git push --tags`

### Post-release Tasks

- Create GitHub Release with artifacts (README, samples)
- Update PyPI or other package registry if applicable
- Notify users via announcement or blog post

---

## Getting Help

- **Issues:** [GitHub Issues](https://github.com/YOUR_REPO/issues)
- **Discussions:** [GitHub Discussions](https://github.com/YOUR_REPO/discussions)
- **Mentorship:** Contact core maintainers for guidance

---

**Thank you for contributing to open engineering automation!**
