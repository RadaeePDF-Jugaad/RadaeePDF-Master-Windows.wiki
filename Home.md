# RadaeePDF SDK - Windows Documentation

Welcome to the RadaeePDF SDK for Windows documentation.

## Overview

This documentation covers the RadaeePDF SDK for Windows (UWP), including:

- **RDDLib** - Core C++ library for PDF and DOCX rendering
- **RDPDFMaster** - UWP application with PDF reader capabilities

## Namespaces

### Core PDF Library
- [RDDLib::pdf::sealed](RDDLib::pdf::sealed) - Main PDF Document and Page classes
- [RDDLib::comm::RDRect](RDDLib::comm::RDRect) - Rectangle structure
- [RDDLib::comm::RDPoint](RDDLib::comm::RDPoint) - Point structure

### PDF Viewer Components
- [RDDLib::pdfv::CRDVLayout](RDDLib::pdfv::CRDVLayout) - PDF Layout manager
- [RDDLib::pdfv::CRDVPage](RDDLib::pdfv::CRDVPage) - PDF Page viewer
- [RDDLib::pdfv::CRDVFinder](RDDLib::pdfv::CRDVFinder) - Text search

### DOCX Viewer Components
- [RDDLib::docx::sealed](RDDLib::docx::sealed) - DOCX Document class
- [RDDLib::docxv::CRDVLayout](RDDLib::docxv::CRDVLayout) - DOCX Layout manager

### Reader Interfaces
- [RDDLib::reader::sealed](RDDLib::reader::sealed) - Reader implementation
- [RDDLib::reader::IPDFViewListener](RDDLib::reader::IPDFViewListener) - PDF View listener
- [RDDLib::reader::IDOCXViewListener](RDDLib::reader::IDOCXViewListener) - DOCX View listener

### Application Classes
- [com::radaee::master::PDFReader](com::radaee::master::PDFReader) - PDF Reader implementation
- [com::radaee::master::DOCXReader](com::radaee::master::DOCXReader) - DOCX Reader implementation
- [RDPDFReader::PDFReaderPage](RDPDFReader::PDFReaderPage) - Reader page control

### UI Components
- [RDPDFReader::annotui::MenuAnnot](RDPDFReader::annotui::MenuAnnot) - Annotation menu
- [RDPDFReader::annotui::PopSearch](RDPDFReader::annotui::PopSearch) - Search popup
- [RDPDFSetting::ui::SettingsControl](RDPDFSetting::ui::SettingsControl) - Settings panel

## Full API Reference

For a complete API reference in a single file, see [api.md](api).

## Getting Started

1. Add the RDDLib library to your UWP project
2. Initialize the PDF SDK with your license
3. Use `PDFDoc` to open documents
4. Use the viewer components to display pages

## License

This SDK requires a valid RadaeePDF license. Contact RadaeePDF for licensing information.
