# RadaeePDF SDK - Windows Documentation

Welcome to the **RadaeePDF SDK** documentation for Windows (UWP).

## 📚 Quick Navigation

| Section | Description |
|---------|-------------|
| [Classes](index_classes) | All classes in the SDK |
| [Namespaces](index_namespaces) | Namespace structure |
| [Files](index_files) | Source file documentation |

## 🔧 Main Components

### Core PDF Classes
- [PDFDoc](RDDLib.pdf.sealed) - Main class for PDF Document operations (sealed)
- [PDFPage](RDDLib.pdf.sealed) - PDF Page handling
- [PDFGlobal](com.radaee.master.PDFGlobal) - Global SDK settings

### View Components
- [CRDVLayout](RDDLib.pdfv.CRDVLayout) - Layout manager for PDF viewing
- [CRDVPage](RDDLib.pdfv.CRDVPage) - PDF Page view implementation
- [PDFPagesView](RDPDFReader.PDFPagesView) - UWP PDF view control

### Annotation UI
- [MenuAnnot](RDPDFReader.annotui.MenuAnnot) - Annotation context menu
- [DlgMarkup](RDPDFReader.annotui.DlgMarkup) - Annotation properties dialog

### Utilities
- [CommonUtil](RDPDFMaster.util.CommonUtil) - Common utility functions
- [PDFStreamWrap](RDDLib.util.PDFStreamWrap) - Stream wrapper utilities

## 📦 Namespaces

| Namespace | Description |
|-----------|-------------|
| `RDDLib::pdf` | Core PDF classes and operations |
| `RDDLib::pdfv` | PDF Viewer internal components |
| `RDDLib::reader` | High-level reader interfaces |
| `com::radaee::master` | Application-level reader implementations |
| `RDPDFReader` | UWP Reader UI components |

## 📖 Getting Started

1. Initialize the SDK with your license key.
2. Use `PDFDoc.Open()` to load a PDF file.
3. Attach the document to a `CRDVLayout` for rendering.
4. Implement `IPDFViewListener` to handle user interactions and rendering events.

---

*Generated with Doxygen and doxybook2*
