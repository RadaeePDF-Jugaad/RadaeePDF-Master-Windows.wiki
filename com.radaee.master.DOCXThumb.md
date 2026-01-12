---
title: com.radaee.master.DOCXThumb

---

# com::radaee::master::DOCXThumb





Inherits from [RDDLib::reader::IContentListener](RDDLib.reader.IContentListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DOCXThumb](Classes/classcom.radaee.master.DOCXThumb.md#function-docxthumb)**() |
| bool | **[DOCXOpen](RDDLib.reader.IThumbListener) listener) |
| void | **[DOCXSetSelPage](Classes/classcom.radaee.master.DOCXThumb.md#function-docxsetselpage)**(int pageno) |
| void | **[DOCXUpdatePage](Classes/classcom.radaee.master.DOCXThumb.md#function-docxupdatepage)**(int pageno) |
| void | **[DOCXClose](Classes/classcom.radaee.master.DOCXThumb.md#function-docxclose)**() |
| void | **[cFillRect](RDDLib.comm.RDRect) rect, Windows.UI.Color clr) |
| void | **[cSetPos](Classes/classcom.radaee.master.DOCXThumb.md#function-csetpos)**(double vx, double vy) |
| void | **[cDetachBmp](Classes/classcom.radaee.master.DOCXThumb.md#function-cdetachbmp)**(WriteableBitmap bmp) |
| void | **[cAttachBmp](Classes/classcom.radaee.master.DOCXThumb.md#function-cattachbmp)**(WriteableBitmap bmp, byte[] data) |
| void | **[cFound](Classes/classcom.radaee.master.DOCXThumb.md#function-cfound)**(bool found) |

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