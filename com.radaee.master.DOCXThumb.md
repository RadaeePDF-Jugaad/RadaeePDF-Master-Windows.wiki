---
title: com.radaee.master.DOCXThumb

---

# com::radaee::master::DOCXThumb





Inherits from [RDDLib::reader::IContentListener](RDDLib.reader.IContentListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DOCXThumb](com.radaee.master.DOCXThumb#function-docxthumb)**() |
| bool | **[DOCXOpen](com.radaee.master.DOCXThumb#function-docxopen)**(RelativePanel parent, [DOCXDoc](RDDLib.docx.DOCXDoc) doc, [IThumbListener](RDDLib.reader.IThumbListener) listener) |
| void | **[DOCXSetSelPage](com.radaee.master.DOCXThumb#function-docxsetselpage)**(int pageno) |
| void | **[DOCXUpdatePage](com.radaee.master.DOCXThumb#function-docxupdatepage)**(int pageno) |
| void | **[DOCXClose](com.radaee.master.DOCXThumb#function-docxclose)**() |
| void | **[cFillRect](com.radaee.master.DOCXThumb#function-cfillrect)**(ref [RDRect](RDDLib.comm.RDRect) rect, Windows.UI.Color clr) |
| void | **[cSetPos](com.radaee.master.DOCXThumb#function-csetpos)**(double vx, double vy) |
| void | **[cDetachBmp](com.radaee.master.DOCXThumb#function-cdetachbmp)**(WriteableBitmap bmp) |
| void | **[cAttachBmp](com.radaee.master.DOCXThumb#function-cattachbmp)**(WriteableBitmap bmp, byte[] data) |
| void | **[cFound](com.radaee.master.DOCXThumb#function-cfound)**(bool found) |

## Public Functions Documentation

### function DOCXThumb

```csharp
DOCXThumb()
```


### function DOCXOpen

```csharp
bool DOCXOpen(
    RelativePanel parent,
    DOCXDoc doc,
    IThumbListener listener
)
```


### function DOCXSetSelPage

```csharp
void DOCXSetSelPage(
    int pageno
)
```


### function DOCXUpdatePage

```csharp
void DOCXUpdatePage(
    int pageno
)
```


### function DOCXClose

```csharp
void DOCXClose()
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