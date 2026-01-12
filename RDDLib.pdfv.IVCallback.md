---
title: RDDLib.pdfv.IVCallback

---

# RDDLib::pdfv::IVCallback






`#include <RDPDFVCallback.h>`

Inherited by [RDDLib::reader::sealed](RDDLib.reader.sealed)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual void | **[vpDrawSelRect](interfaceRDDLib.pdfv.IVCallback#function-vpdrawselrect)**(double left, double top, double right, double bottom) =0 |
| virtual void | **[vpDrawMarkRect](interfaceRDDLib.pdfv.IVCallback#function-vpdrawmarkrect)**(double left, double top, double right, double bottom) =0 |
| virtual void | **[vpOnFound](interfaceRDDLib.pdfv.IVCallback#function-vponfound)**(bool found) =0 |
| virtual CoreDispatcher | **[vpGetDisp](interfaceRDDLib.pdfv.IVCallback#function-vpgetdisp)**() =0 |
| virtual void | **[vpShowBlock](interfaceRDDLib.pdfv.IVCallback#function-vpshowblock)**(Image^ img, double x, double y, double w, double h) =0 |
| virtual void | **[vpRemoveBlock](interfaceRDDLib.pdfv.IVCallback#function-vpremoveblock)**(Image^ img) =0 |
| virtual void | **[vpShowPNO](interfaceRDDLib.pdfv.IVCallback#function-vpshowpno)**(TextBlock^ txt, double left, double top, double right, double bottom) =0 |
| virtual void | **[vpRemovePNO](interfaceRDDLib.pdfv.IVCallback#function-vpremovepno)**(TextBlock^ txt) =0 |
| virtual void | **[vpDetachBmp](interfaceRDDLib.pdfv.IVCallback#function-vpdetachbmp)**(WriteableBitmap^ bmp) =0 |
| virtual void | **[vpAttachBmp](interfaceRDDLib.pdfv.IVCallback#function-vpattachbmp)**(WriteableBitmap^ bmp, const Array< byte >^ arr) =0 |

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


**Reimplemented by**: [RDDLib::reader::sealed::vpDrawSelRect](classRDDLib.reader.sealed#function-vpdrawselrect), [RDDLib::reader::sealed::vpDrawSelRect](classRDDLib.reader.sealed#function-vpdrawselrect)


### function vpDrawMarkRect

```cpp
virtual void vpDrawMarkRect(
    double left,
    double top,
    double right,
    double bottom
) =0
```


**Reimplemented by**: [RDDLib::reader::sealed::vpDrawMarkRect](classRDDLib.reader.sealed#function-vpdrawmarkrect), [RDDLib::reader::sealed::vpDrawMarkRect](classRDDLib.reader.sealed#function-vpdrawmarkrect)


### function vpOnFound

```cpp
virtual void vpOnFound(
    bool found
) =0
```


**Reimplemented by**: [RDDLib::reader::sealed::vpOnFound](classRDDLib.reader.sealed#function-vponfound), [RDDLib::reader::sealed::vpOnFound](classRDDLib.reader.sealed#function-vponfound)


### function vpGetDisp

```cpp
virtual CoreDispatcher vpGetDisp() =0
```


**Reimplemented by**: [RDDLib::reader::sealed::vpGetDisp](classRDDLib.reader.sealed#function-vpgetdisp), [RDDLib::reader::sealed::vpGetDisp](classRDDLib.reader.sealed#function-vpgetdisp)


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


**Reimplemented by**: [RDDLib::reader::sealed::vpShowBlock](classRDDLib.reader.sealed#function-vpshowblock), [RDDLib::reader::sealed::vpShowBlock](classRDDLib.reader.sealed#function-vpshowblock)


### function vpRemoveBlock

```cpp
virtual void vpRemoveBlock(
    Image^ img
) =0
```


**Reimplemented by**: [RDDLib::reader::sealed::vpRemoveBlock](classRDDLib.reader.sealed#function-vpremoveblock), [RDDLib::reader::sealed::vpRemoveBlock](classRDDLib.reader.sealed#function-vpremoveblock)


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


**Reimplemented by**: [RDDLib::reader::sealed::vpShowPNO](classRDDLib.reader.sealed#function-vpshowpno), [RDDLib::reader::sealed::vpShowPNO](classRDDLib.reader.sealed#function-vpshowpno)


### function vpRemovePNO

```cpp
virtual void vpRemovePNO(
    TextBlock^ txt
) =0
```


**Reimplemented by**: [RDDLib::reader::sealed::vpRemovePNO](classRDDLib.reader.sealed#function-vpremovepno), [RDDLib::reader::sealed::vpRemovePNO](classRDDLib.reader.sealed#function-vpremovepno)


### function vpDetachBmp

```cpp
virtual void vpDetachBmp(
    WriteableBitmap^ bmp
) =0
```


**Reimplemented by**: [RDDLib::reader::sealed::vpDetachBmp](classRDDLib.reader.sealed#function-vpdetachbmp), [RDDLib::reader::sealed::vpDetachBmp](classRDDLib.reader.sealed#function-vpdetachbmp)


### function vpAttachBmp

```cpp
virtual void vpAttachBmp(
    WriteableBitmap^ bmp,
    const Array< byte >^ arr
) =0
```


**Reimplemented by**: [RDDLib::reader::sealed::vpAttachBmp](classRDDLib.reader.sealed#function-vpattachbmp), [RDDLib::reader::sealed::vpAttachBmp](classRDDLib.reader.sealed#function-vpattachbmp)


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100