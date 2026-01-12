---
title: com.radaee.master.PDFThumb

---

# com::radaee::master::PDFThumb





Inherits from [RDDLib::reader::IContentListener](RDDLib.reader.IContentListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFThumb](Classes/classcom.radaee.master.PDFThumb.md#function-pdfthumb)**() |
| void | **[PDFSaveView](Classes/classcom.radaee.master.PDFThumb.md#function-pdfsaveview)**() |
| void | **[PDFRestoreView](Classes/classcom.radaee.master.PDFThumb.md#function-pdfrestoreview)**() |
| bool | **[PDFOpen](RDDLib.reader.IThumbListener) listener) |
| void | **[PDFSetSelPage](Classes/classcom.radaee.master.PDFThumb.md#function-pdfsetselpage)**(int pageno) |
| void | **[PDFUpdatePage](Classes/classcom.radaee.master.PDFThumb.md#function-pdfupdatepage)**(int pageno) |
| void | **[PDFClose](Classes/classcom.radaee.master.PDFThumb.md#function-pdfclose)**() |
| void | **[cFillRect](RDDLib.comm.RDRect) rect, Windows.UI.Color clr) |
| void | **[cSetPos](Classes/classcom.radaee.master.PDFThumb.md#function-csetpos)**(double vx, double vy) |
| void | **[cDetachBmp](Classes/classcom.radaee.master.PDFThumb.md#function-cdetachbmp)**(WriteableBitmap bmp) |
| void | **[cAttachBmp](Classes/classcom.radaee.master.PDFThumb.md#function-cattachbmp)**(WriteableBitmap bmp, byte[] data) |
| void | **[cFound](Classes/classcom.radaee.master.PDFThumb.md#function-cfound)**(bool found) |

## Public Functions Documentation

### function PDFThumb

```csharp
PDFThumb()
```


### function PDFSaveView

```csharp
void PDFSaveView()
```


### function PDFRestoreView

```csharp
void PDFRestoreView()
```


### function PDFOpen

```csharp
bool PDFOpen(
    RelativePanel parent,
    PDFDoc doc,
    IThumbListener listener
)
```


### function PDFSetSelPage

```csharp
void PDFSetSelPage(
    int pageno
)
```


### function PDFUpdatePage

```csharp
void PDFUpdatePage(
    int pageno
)
```


### function PDFClose

```csharp
void PDFClose()
```


### function cFillRect

```csharp
void cFillRect(
    ref RDRect rect,
    Windows.UI.Color clr
)
```


### function cSetPos

```csharp
void cSetPos(
    double vx,
    double vy
)
```


**Reimplements**: [RDDLib::reader::IContentListener::cSetPos](Classes/interfaceRDDLib.reader.IContentListener.md#function-csetpos)


### function cDetachBmp

```csharp
void cDetachBmp(
    WriteableBitmap bmp
)
```


### function cAttachBmp

```csharp
void cAttachBmp(
    WriteableBitmap bmp,
    byte[] data
)
```


### function cFound

```csharp
void cFound(
    bool found
)
```


**Reimplements**: [RDDLib::reader::IContentListener::cFound](Classes/interfaceRDDLib.reader.IContentListener.md#function-cfound)


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100