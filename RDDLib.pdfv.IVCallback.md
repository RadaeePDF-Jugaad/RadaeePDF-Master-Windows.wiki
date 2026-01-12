---
title: RDDLib.pdfv.IVCallback

---

# RDDLib::pdfv::IVCallback






`#include <RDPDFVCallback.h>`

Inherited by [RDDLib::reader::PDFVContent](RDDLib.reader.PDFVContent)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual void | **[vpDrawSelRect](RDDLib.pdfv.IVCallback#function-vpdrawselrect)**(double left, double top, double right, double bottom) =0 |
| virtual void | **[vpDrawMarkRect](RDDLib.pdfv.IVCallback#function-vpdrawmarkrect)**(double left, double top, double right, double bottom) =0 |
| virtual void | **[vpOnFound](RDDLib.pdfv.IVCallback#function-vponfound)**(bool found) =0 |
| virtual CoreDispatcher ^ | **[vpGetDisp](RDDLib.pdfv.IVCallback#function-vpgetdisp)**() =0 |
| virtual void | **[vpShowBlock](RDDLib.pdfv.IVCallback#function-vpshowblock)**(Image^ img, double x, double y, double w, double h) =0 |
| virtual void | **[vpRemoveBlock](RDDLib.pdfv.IVCallback#function-vpremoveblock)**(Image^ img) =0 |
| virtual void | **[vpShowPNO](RDDLib.pdfv.IVCallback#function-vpshowpno)**(TextBlock^ txt, double left, double top, double right, double bottom) =0 |
| virtual void | **[vpRemovePNO](RDDLib.pdfv.IVCallback#function-vpremovepno)**(TextBlock^ txt) =0 |
| virtual void | **[vpDetachBmp](RDDLib.pdfv.IVCallback#function-vpdetachbmp)**(WriteableBitmap^ bmp) =0 |
| virtual void | **[vpAttachBmp](RDDLib.pdfv.IVCallback#function-vpattachbmp)**(WriteableBitmap^ bmp, const Array< byte >^ arr) =0 |

## Public Functions Documentation

### function vpDrawSelRect

```cpp
virtual void vpDrawSelRect(
    double left,
    double top,
    double right,
    double bottom
) =0
```


**Reimplemented by**: [RDDLib::reader::PDFVContent::vpDrawSelRect](RDDLib.reader.PDFVContent#function-vpdrawselrect)


### function vpDrawMarkRect

```cpp
virtual void vpDrawMarkRect(
    double left,
    double top,
    double right,
    double bottom
) =0
```


**Reimplemented by**: [RDDLib::reader::PDFVContent::vpDrawMarkRect](RDDLib.reader.PDFVContent#function-vpdrawmarkrect)


### function vpOnFound

```cpp
virtual void vpOnFound(
    bool found
) =0
```


**Reimplemented by**: [RDDLib::reader::PDFVContent::vpOnFound](RDDLib.reader.PDFVContent#function-vponfound)


### function vpGetDisp

```cpp
virtual CoreDispatcher ^ vpGetDisp() =0
```


**Reimplemented by**: [RDDLib::reader::PDFVContent::vpGetDisp](RDDLib.reader.PDFVContent#function-vpgetdisp)


### function vpShowBlock

```cpp
virtual void vpShowBlock(
    Image^ img,
    double x,
    double y,
    double w,
    double h
) =0
```


**Reimplemented by**: [RDDLib::reader::PDFVContent::vpShowBlock](RDDLib.reader.PDFVContent#function-vpshowblock)


### function vpRemoveBlock

```cpp
virtual void vpRemoveBlock(
    Image^ img
) =0
```


**Reimplemented by**: [RDDLib::reader::PDFVContent::vpRemoveBlock](RDDLib.reader.PDFVContent#function-vpremoveblock)


### function vpShowPNO

```cpp
virtual void vpShowPNO(
    TextBlock^ txt,
    double left,
    double top,
    double right,
    double bottom
) =0
```


**Reimplemented by**: [RDDLib::reader::PDFVContent::vpShowPNO](RDDLib.reader.PDFVContent#function-vpshowpno)


### function vpRemovePNO

```cpp
virtual void vpRemovePNO(
    TextBlock^ txt
) =0
```


**Reimplemented by**: [RDDLib::reader::PDFVContent::vpRemovePNO](RDDLib.reader.PDFVContent#function-vpremovepno)


### function vpDetachBmp

```cpp
virtual void vpDetachBmp(
    WriteableBitmap^ bmp
) =0
```


**Reimplemented by**: [RDDLib::reader::PDFVContent::vpDetachBmp](RDDLib.reader.PDFVContent#function-vpdetachbmp)


### function vpAttachBmp

```cpp
virtual void vpAttachBmp(
    WriteableBitmap^ bmp,
    const Array< byte >^ arr
) =0
```


**Reimplemented by**: [RDDLib::reader::PDFVContent::vpAttachBmp](RDDLib.reader.PDFVContent#function-vpattachbmp)


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100