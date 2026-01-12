---
title: RDDLib.reader.IContentListener

---

# RDDLib::reader::IContentListener






`#include <RDViewer.h>`

Inherited by [com.radaee.master.DOCXReader](com.radaee.master.PDFThumb)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[cFillRect](RDDLib.comm.RDRect) & rect, Windows::UI::Color clr) |
| void | **[cSetPos](interfaceRDDLib.reader.IContentListener#function-csetpos)**(double vx, double vy) |
| void | **[cAttachBmp](interfaceRDDLib.reader.IContentListener#function-cattachbmp)**(WriteableBitmap^ bmp, const Array< byte >^ arr) |
| void | **[cDetachBmp](interfaceRDDLib.reader.IContentListener#function-cdetachbmp)**(WriteableBitmap^ bmp) |
| void | **[cFound](interfaceRDDLib.reader.IContentListener#function-cfound)**(bool found) |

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


**Reimplemented by**: [com::radaee::master::DOCXReader::cSetPos](classcom.radaee.master.DOCXReader#function-csetpos), [com::radaee::master::DOCXThumb::cSetPos](classcom.radaee.master.DOCXThumb#function-csetpos), [com::radaee::master::PDFReader::cSetPos](classcom.radaee.master.PDFReader#function-csetpos), [com::radaee::master::PDFThumb::cSetPos](classcom.radaee.master.PDFThumb#function-csetpos)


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


**Reimplemented by**: [com::radaee::master::DOCXReader::cFound](classcom.radaee.master.DOCXReader#function-cfound), [com::radaee::master::DOCXThumb::cFound](classcom.radaee.master.DOCXThumb#function-cfound), [com::radaee::master::PDFReader::cFound](classcom.radaee.master.PDFReader#function-cfound), [com::radaee::master::PDFThumb::cFound](classcom.radaee.master.PDFThumb#function-cfound)


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100