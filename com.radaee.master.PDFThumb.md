---
title: com.radaee.master.PDFThumb

---

# com::radaee::master::PDFThumb





Inherits from [RDDLib::reader::IContentListener](RDDLib.reader.IContentListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFThumb](classcom.radaee.master.PDFThumb#function-pdfthumb)**() |
| void | **[PDFSaveView](classcom.radaee.master.PDFThumb#function-pdfsaveview)**() |
| void | **[PDFRestoreView](classcom.radaee.master.PDFThumb#function-pdfrestoreview)**() |
| bool | **[PDFOpen](RDDLib.reader.IThumbListener) listener) |
| void | **[PDFSetSelPage](classcom.radaee.master.PDFThumb#function-pdfsetselpage)**(int pageno) |
| void | **[PDFUpdatePage](classcom.radaee.master.PDFThumb#function-pdfupdatepage)**(int pageno) |
| void | **[PDFClose](classcom.radaee.master.PDFThumb#function-pdfclose)**() |
| void | **[cFillRect](RDDLib.comm.RDRect) rect, Windows.UI.Color clr) |
| void | **[cSetPos](classcom.radaee.master.PDFThumb#function-csetpos)**(double vx, double vy) |
| void | **[cDetachBmp](classcom.radaee.master.PDFThumb#function-cdetachbmp)**(WriteableBitmap bmp) |
| void | **[cAttachBmp](classcom.radaee.master.PDFThumb#function-cattachbmp)**(WriteableBitmap bmp, byte[] data) |
| void | **[cFound](classcom.radaee.master.PDFThumb#function-cfound)**(bool found) |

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


**Reimplements**: [RDDLib::reader::IContentListener::cSetPos](interfaceRDDLib.reader.IContentListener#function-csetpos)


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


**Reimplements**: [RDDLib::reader::IContentListener::cFound](interfaceRDDLib.reader.IContentListener#function-cfound)


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100