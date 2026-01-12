---
title: com.radaee.master.DOCXReader

---

# com::radaee::master::DOCXReader





Inherits from [RDDLib::reader::IContentListener](RDDLib.reader.IContentListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[cFillRect](com.radaee.master.DOCXReader#function-cfillrect)**(ref [RDRect](RDDLib.comm.RDRect) rect, Color clr) |
| void | **[cSetPos](com.radaee.master.DOCXReader#function-csetpos)**(double vx, double vy) |
| void | **[cDetachBmp](com.radaee.master.DOCXReader#function-cdetachbmp)**(WriteableBitmap bmp) |
| void | **[cAttachBmp](com.radaee.master.DOCXReader#function-cattachbmp)**(WriteableBitmap bmp, byte[] data) |
| void | **[cFound](com.radaee.master.DOCXReader#function-cfound)**(bool found) |
| | **[DOCXReader](com.radaee.master.DOCXReader#function-docxreader)**() |
| bool | **[DOCXOpen](com.radaee.master.DOCXReader#function-docxopen)**(RelativePanel parent, [DOCXDoc](RDDLib.docx.DOCXDoc) doc, [RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) lmode, [IDOCXViewListener](RDDLib.reader.IDOCXViewListener) listener) |
| void | **[DOCXClose](com.radaee.master.DOCXReader#function-docxclose)**() |
| int | **[DOCXGetCurPageNo](com.radaee.master.DOCXReader#function-docxgetcurpageno)**() |
| [DOCXPos](RDDLib.docxv.DOCXPos) | **[DOCXGetCurPos](com.radaee.master.DOCXReader#function-docxgetcurpos)**() |
| float | **[DOCXGetScale](com.radaee.master.DOCXReader#function-docxgetscale)**() |
| void | **[DOCXGotoPage](com.radaee.master.DOCXReader#function-docxgotopage)**(int pageno) |
| void | **[DOCXRenderPage](com.radaee.master.DOCXReader#function-docxrenderpage)**(int pageno) |
| void | **[DOCXSelStart](com.radaee.master.DOCXReader#function-docxselstart)**() |
| void | **[DOCXSelEnd](com.radaee.master.DOCXReader#function-docxselend)**() |
| void | **[DOCXSelCancel](com.radaee.master.DOCXReader#function-docxselcancel)**() |
| String | **[DOCXSelGetText](com.radaee.master.DOCXReader#function-docxselgettext)**() |
| void | **[DOCXFindStart](com.radaee.master.DOCXReader#function-docxfindstart)**(String pat, bool match_case, bool whole_word) |
| void | **[DOCXFind](com.radaee.master.DOCXReader#function-docxfind)**(int dir) |
| void | **[DOCXFindEnd](com.radaee.master.DOCXReader#function-docxfindend)**() |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| [RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) | **[viewMode](com.radaee.master.DOCXReader#property-viewmode)**  |
| Boolean | **[DOCXAutoFit](com.radaee.master.DOCXReader#property-docxautofit)**  |
| [RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) | **[DOCXViewMode](com.radaee.master.DOCXReader#property-docxviewmode)**  |

## Public Functions Documentation

### function cFillRect

```csharp
void cFillRect(
    ref RDRect rect,
    Color clr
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


### function DOCXReader

```csharp
DOCXReader()
```


### function DOCXOpen

```csharp
bool DOCXOpen(
    RelativePanel parent,
    DOCXDoc doc,
    RDLAYOUT_MODE lmode,
    IDOCXViewListener listener
)
```


### function DOCXClose

```csharp
void DOCXClose()
```


### function DOCXGetCurPageNo

```csharp
int DOCXGetCurPageNo()
```


### function DOCXGetCurPos

```csharp
DOCXPos DOCXGetCurPos()
```


### function DOCXGetScale

```csharp
float DOCXGetScale()
```


### function DOCXGotoPage

```csharp
void DOCXGotoPage(
    int pageno
)
```


### function DOCXRenderPage

```csharp
void DOCXRenderPage(
    int pageno
)
```


### function DOCXSelStart

```csharp
void DOCXSelStart()
```


### function DOCXSelEnd

```csharp
void DOCXSelEnd()
```


### function DOCXSelCancel

```csharp
void DOCXSelCancel()
```


### function DOCXSelGetText

```csharp
String DOCXSelGetText()
```


### function DOCXFindStart

```csharp
void DOCXFindStart(
    String pat,
    bool match_case,
    bool whole_word
)
```


### function DOCXFind

```csharp
void DOCXFind(
    int dir
)
```


### function DOCXFindEnd

```csharp
void DOCXFindEnd()
```


## Public Property Documentation

### property viewMode

```csharp
static RDLAYOUT_MODE viewMode;
```


### property DOCXAutoFit

```csharp
Boolean DOCXAutoFit;
```


### property DOCXViewMode

```csharp
RDLAYOUT_MODE DOCXViewMode;
```


-------------------------------

Updated on 2026-01-12 at 15:52:21 +0100