---
title: com.radaee.master.PDFThumb

---

# com::radaee::master::PDFThumb





Inherits from [RDDLib::reader::IContentListener](RDDLib.reader.IContentListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFThumb](com.radaee.master.PDFThumb#function-pdfthumb)**() |
| void | **[PDFSaveView](com.radaee.master.PDFThumb#function-pdfsaveview)**() |
| void | **[PDFRestoreView](com.radaee.master.PDFThumb#function-pdfrestoreview)**() |
| bool | **[PDFOpen](com.radaee.master.PDFThumb#function-pdfopen)**(RelativePanel parent, [PDFDoc](RDDLib.pdf.PDFDoc) doc, [IThumbListener](RDDLib.reader.IThumbListener) listener) |
| void | **[PDFSetSelPage](com.radaee.master.PDFThumb#function-pdfsetselpage)**(int pageno) |
| void | **[PDFUpdatePage](com.radaee.master.PDFThumb#function-pdfupdatepage)**(int pageno) |
| void | **[PDFClose](com.radaee.master.PDFThumb#function-pdfclose)**() |
| void | **[cFillRect](com.radaee.master.PDFThumb#function-cfillrect)**(ref [RDRect](RDDLib.comm.RDRect) rect, Windows.UI.Color clr) |
| void | **[cSetPos](com.radaee.master.PDFThumb#function-csetpos)**(double vx, double vy) |
| void | **[cDetachBmp](com.radaee.master.PDFThumb#function-cdetachbmp)**(WriteableBitmap bmp) |
| void | **[cAttachBmp](com.radaee.master.PDFThumb#function-cattachbmp)**(WriteableBitmap bmp, byte[] data) |
| void | **[cFound](com.radaee.master.PDFThumb#function-cfound)**(bool found) |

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


**Reimplements**: [RDDLib::reader::IContentListener::cSetPos](RDDLib.reader.IContentListener#function-csetpos)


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


**Reimplements**: [RDDLib::reader::IContentListener::cFound](RDDLib.reader.IContentListener#function-cfound)


-------------------------------

Updated on 2026-01-12 at 15:52:21 +0100