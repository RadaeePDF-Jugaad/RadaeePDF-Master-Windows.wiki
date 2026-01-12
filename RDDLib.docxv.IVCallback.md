---
title: RDDLib.docxv.IVCallback

---

# RDDLib::docxv::IVCallback






`#include <RDDOCXVCallback.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual void | **[vpDrawSelRect](interfaceRDDLib.docxv.IVCallback#function-vpdrawselrect)**(double left, double top, double right, double bottom) =0 |
| virtual void | **[vpDrawMarkRect](interfaceRDDLib.docxv.IVCallback#function-vpdrawmarkrect)**(double left, double top, double right, double bottom) =0 |
| virtual void | **[vpOnFound](interfaceRDDLib.docxv.IVCallback#function-vponfound)**(bool found) =0 |
| virtual CoreDispatcher | **[vpGetDisp](interfaceRDDLib.docxv.IVCallback#function-vpgetdisp)**() =0 |
| virtual void | **[vpShowBlock](interfaceRDDLib.docxv.IVCallback#function-vpshowblock)**(Image^ img, double x, double y, double w, double h) =0 |
| virtual void | **[vpRemoveBlock](interfaceRDDLib.docxv.IVCallback#function-vpremoveblock)**(Image^ img) =0 |
| virtual void | **[vpShowPNO](interfaceRDDLib.docxv.IVCallback#function-vpshowpno)**(TextBlock^ txt, double left, double top, double right, double bottom) =0 |
| virtual void | **[vpRemovePNO](interfaceRDDLib.docxv.IVCallback#function-vpremovepno)**(TextBlock^ txt) =0 |
| virtual void | **[vpDetachBmp](interfaceRDDLib.docxv.IVCallback#function-vpdetachbmp)**(WriteableBitmap^ bmp) =0 |
| virtual void | **[vpAttachBmp](interfaceRDDLib.docxv.IVCallback#function-vpattachbmp)**(WriteableBitmap^ bmp, const Array< byte >^ arr) =0 |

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


### function vpDrawMarkRect

```cpp
virtual void vpDrawMarkRect(
    double left,
    double top,
    double right,
    double bottom
) =0
```


### function vpOnFound

```cpp
virtual void vpOnFound(
    bool found
) =0
```


### function vpGetDisp

```cpp
virtual CoreDispatcher vpGetDisp() =0
```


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


### function vpRemoveBlock

```cpp
virtual void vpRemoveBlock(
    Image^ img
) =0
```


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


### function vpRemovePNO

```cpp
virtual void vpRemovePNO(
    TextBlock^ txt
) =0
```


### function vpDetachBmp

```cpp
virtual void vpDetachBmp(
    WriteableBitmap^ bmp
) =0
```


### function vpAttachBmp

```cpp
virtual void vpAttachBmp(
    WriteableBitmap^ bmp,
    const Array< byte >^ arr
) =0
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100