# Changelog

All notable changes to the Drawing Review Engine will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
- None yet

### Changed
- None yet

### Fixed
- None yet

### Security
- None yet

---

## [1.0.1] - 2026-12-09

### Added
- **Multi-Type Camera Highlighting**: Engine now distinguishes between camera types:
  - Type 0.1: Fixed Mini-Dome (Yellow/Gold)
  - Type 0.2: Multi-Sensor Panoramic (Blue/Cyan)
  - Type 0.6: PTZ Camera (Violet/Lavender)
  - WP: Weatherproof [WP] (Green/Mint)
- **Dual Highlighting**: Highlights both physical camera symbol AND reference callout tag on exported PDFs
- **Sequential Badges**: Numbered badges like `[DOME 0.1 #04]` for site walkdown verification
- **QA Defect Alerts**: Bright red highlighting of:
  - Untagged camera symbols (physical symbol without tag = drafting error)
  - Orphan reference tags (tag without symbol = missing element)
- **Takeoff Audit Stamp Table**: Legend in drawing margin showing:
  - Color swatches for each camera type
  - Itemized counts per variation
  - Total verified cameras
  - QA discrepancy warnings

### Changed
- Updated color palettes to be more visually distinct between camera types
- Improved symbol clustering algorithm (threshold adjusted from 30 pt to 24 pt for better accuracy)
- Enhanced arc detection logic to better distinguish multi-sensor domes from directional cameras
- Optimized vector shape extraction to reduce false positives on door frames

### Fixed
- Addressed issue where target circles were highlighting door references instead of camera symbols
- Resolved inconsistency in symbol grouping (now uses >=10 paths for multi-sensor dome classification)
- Improved untagged symbol detection sensitivity (path count threshold lowered from 3 to 4)

### Documentation
- Added comprehensive `README.md` with installation and usage examples
- Created `docs/USAGE_GUIDE.md` with step-by-step instructions
- Added `docs/LIMITATIONS_AND_IMPROVEMENTS.md` documenting known constraints
- Created `docs/CONTRIBUTING.md` for community contributors
- Added `requirements.txt` for easy dependency installation

---

## [1.0.0] - 2026-11-15

### Added
- Initial release of Drawing Review Engine with 5-stage compliance review:
  1. Security Specification Compliance
  2. ICT Specification Compliance (DIV 27)
  3. Drawing Register Verification
  4. Revision Sequence Verification
  5. General Presentation & Title Block Audit
- Basic symbol takeoff for `camera`, `card_reader`, `ava`, `keypad` categories
- CSV/Markdown report generation for each stage
- Highlighted PDF export with basic yellow highlighting

### Changed
- N/A (initial release)

### Fixed
- N/A (initial release)

---

## [0.1.0] - 2026-10-01

### Added
- First prototype of drawing review script
- Basic OCR integration with Tesseract
- Support for local PDF directories only

---

# Version Numbering Convention

Following Semantic Versioning (SemVer):
- **MAJOR** version for incompatible changes
- **MINOR** version for backwards-compatible functionality additions
- **PATCH** version for backwards-compatible bug fixes

---

# Release Notes Format

Each release will document:
- New features added
- Breaking changes or API modifications
- Bug fixes and security patches
- Performance improvements
- Deprecation notices

---

# Upcoming Features (Planned)

### v1.1 - Symbol Recognition Enhancement
- Machine learning model for arbitrary symbol classification
- Custom vendor symbol template upload support
- Confidence scoring per detection

### v2.0 - Cloud & API Integration
- AWS S3, Azure Blob, GCP Storage direct access
- RESTful API endpoint
- Docker containerization for cross-platform deployment

### v2.5 - DWG/RVT Support
- AutoCAD DWG reading via ezdxf or COM automation
- Revit model integration via pyrevit plugin

### v3.0 - Collaborative Review Platform
- Real-time streaming review interface
- Multi-user annotation and comment threads
- Cloud sync with team workflows

---

# Community Contributions

If you contribute to this project, your contributions will be listed here (with attribution) once merged.

**Interested in contributing?** See [CONTRIBUTING.md](./CONTRIBUTING.md).
