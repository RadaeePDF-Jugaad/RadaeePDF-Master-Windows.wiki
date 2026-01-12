---
title: RDDLib.docxv.IVCallback

---

# RDDLib::docxv::IVCallback






`#include <RDDOCXVCallback.h>`

Inherited by [RDDLib::reader::DOCXVContent](RDDLib.reader.DOCXVContent)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual void | **[vpDrawSelRect](RDDLib.docxv.IVCallback#function-vpdrawselrect)**(double left, double top, double right, double bottom) =0 |
| virtual void | **[vpDrawMarkRect](RDDLib.docxv.IVCallback#function-vpdrawmarkrect)**(double left, double top, double right, double bottom) =0 |
| virtual void | **[vpOnFound](RDDLib.docxv.IVCallback#function-vponfound)**(bool found) =0 |
| virtual CoreDispatcher ^ | **[vpGetDisp](RDDLib.docxv.IVCallback#function-vpgetdisp)**() =0 |
| virtual void | **[vpShowBlock](RDDLib.docxv.IVCallback#function-vpshowblock)**(Image^ img, double x, double y, double w, double h) =0 |
| virtual void | **[vpRemoveBlock](RDDLib.docxv.IVCallback#function-vpremoveblock)**(Image^ img) =0 |
| virtual void | **[vpShowPNO](RDDLib.docxv.IVCallback#function-vpshowpno)**(TextBlock^ txt, double left, double top, double right, double bottom) =0 |
| virtual void | **[vpRemovePNO](RDDLib.docxv.IVCallback#function-vpremovepno)**(TextBlock^ txt) =0 |
| virtual void | **[vpDetachBmp](RDDLib.docxv.IVCallback#function-vpdetachbmp)**(WriteableBitmap^ bmp) =0 |
| virtual void | **[vpAttachBmp](RDDLib.docxv.IVCallback#function-vpattachbmp)**(WriteableBitmap^ bmp, const Array< byte >^ arr) =0 |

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


**Reimplemented by**: [RDDLib::reader::DOCXVContent::vpDrawSelRect](RDDLib.reader.DOCXVContent#function-vpdrawselrect)


### function vpDrawMarkRect

```cpp
virtual void vpDrawMarkRect(
    double left,
    double top,
    double right,
    double bottom
) =0
```


**Reimplemented by**: [RDDLib::reader::DOCXVContent::vpDrawMarkRect](RDDLib.reader.DOCXVContent#function-vpdrawmarkrect)


### function vpOnFound

```cpp
virtual void vpOnFound(
    bool found
) =0
```


**Reimplemented by**: [RDDLib::reader::DOCXVContent::vpOnFound](RDDLib.reader.DOCXVContent#function-vponfound)


### function vpGetDisp

```cpp
virtual CoreDispatcher ^ vpGetDisp() =0
```


**Reimplemented by**: [RDDLib::reader::DOCXVContent::vpGetDisp](RDDLib.reader.DOCXVContent#function-vpgetdisp)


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


**Reimplemented by**: [RDDLib::reader::DOCXVContent::vpShowBlock](RDDLib.reader.DOCXVContent#function-vpshowblock)


### function vpRemoveBlock

```cpp
virtual void vpRemoveBlock(
    Image^ img
) =0
```


**Reimplemented by**: [RDDLib::reader::DOCXVContent::vpRemoveBlock](RDDLib.reader.DOCXVContent#function-vpremoveblock)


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


**Reimplemented by**: [RDDLib::reader::DOCXVContent::vpShowPNO](RDDLib.reader.DOCXVContent#function-vpshowpno)


### function vpRemovePNO

```cpp
virtual void vpRemovePNO(
    TextBlock^ txt
) =0
```


**Reimplemented by**: [RDDLib::reader::DOCXVContent::vpRemovePNO](RDDLib.reader.DOCXVContent#function-vpremovepno)


### function vpDetachBmp

```cpp
virtual void vpDetachBmp(
    WriteableBitmap^ bmp
) =0
```


**Reimplemented by**: [RDDLib::reader::DOCXVContent::vpDetachBmp](RDDLib.reader.DOCXVContent#function-vpdetachbmp)


### function vpAttachBmp

```cpp
virtual void vpAttachBmp(
    WriteableBitmap^ bmp,
    const Array< byte >^ arr
) =0
```


**Reimplemented by**: [RDDLib::reader::DOCXVContent::vpAttachBmp](RDDLib.reader.DOCXVContent#function-vpattachbmp)


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100