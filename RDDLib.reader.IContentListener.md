---
title: RDDLib.reader.IContentListener

---

# RDDLib::reader::IContentListener






`#include <RDViewer.h>`

Inherited by [com.radaee.master.DOCXReader](com.radaee.master.DOCXReader), [com.radaee.master.DOCXThumb](com.radaee.master.DOCXThumb), [com.radaee.master.PDFReader](com.radaee.master.PDFReader), [com.radaee.master.PDFThumb](com.radaee.master.PDFThumb)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[cFillRect](RDDLib.reader.IContentListener#function-cfillrect)**(const [RDRect](RDDLib.comm.RDRect) & rect, Windows::UI::Color clr) |
| void | **[cSetPos](RDDLib.reader.IContentListener#function-csetpos)**(double vx, double vy) |
| void | **[cAttachBmp](RDDLib.reader.IContentListener#function-cattachbmp)**(WriteableBitmap^ bmp, const Array< byte >^ arr) |
| void | **[cDetachBmp](RDDLib.reader.IContentListener#function-cdetachbmp)**(WriteableBitmap^ bmp) |
| void | **[cFound](RDDLib.reader.IContentListener#function-cfound)**(bool found) |

## Public Functions Documentation

### function cFillRect

```cpp
void cFillRect(
    const RDRect & rect,
    Windows::UI::Color clr
)
```


### function cSetPos

```cpp
void cSetPos(
    double vx,
    double vy
)
```


**Reimplemented by**: [com::radaee::master::DOCXReader::cSetPos](com.radaee.master.DOCXReader#function-csetpos), [com::radaee::master::DOCXThumb::cSetPos](com.radaee.master.DOCXThumb#function-csetpos), [com::radaee::master::PDFReader::cSetPos](com.radaee.master.PDFReader#function-csetpos), [com::radaee::master::PDFThumb::cSetPos](com.radaee.master.PDFThumb#function-csetpos)


### function cAttachBmp

```cpp
void cAttachBmp(
    WriteableBitmap^ bmp,
    const Array< byte >^ arr
)
```


### function cDetachBmp

```cpp
void cDetachBmp(
    WriteableBitmap^ bmp
)
```


### function cFound

```cpp
void cFound(
    bool found
)
```


**Reimplemented by**: [com::radaee::master::DOCXReader::cFound](com.radaee.master.DOCXReader#function-cfound), [com::radaee::master::DOCXThumb::cFound](com.radaee.master.DOCXThumb#function-cfound), [com::radaee::master::PDFReader::cFound](com.radaee.master.PDFReader#function-cfound), [com::radaee::master::PDFThumb::cFound](com.radaee.master.PDFThumb#function-cfound)


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100