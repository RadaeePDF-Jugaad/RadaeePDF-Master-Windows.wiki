---
title: com.radaee.master.PDFReader

---

# com::radaee::master::PDFReader





Inherits from [RDDLib::reader::IContentListener](RDDLib.reader.IContentListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[cFillRect](com.radaee.master.PDFReader#function-cfillrect)**(ref [RDRect](RDDLib.comm.RDRect) rect, Color clr) |
| void | **[cSetPos](com.radaee.master.PDFReader#function-csetpos)**(double vx, double vy) |
| void | **[cDetachBmp](com.radaee.master.PDFReader#function-cdetachbmp)**(WriteableBitmap bmp) |
| void | **[cAttachBmp](com.radaee.master.PDFReader#function-cattachbmp)**(WriteableBitmap bmp, byte[] data) |
| void | **[cFound](com.radaee.master.PDFReader#function-cfound)**(bool found) |
| | **[PDFReader](com.radaee.master.PDFReader#function-pdfreader)**() |
| bool | **[PDFOpen](com.radaee.master.PDFReader#function-pdfopen)**(RelativePanel parent, [PDFDoc](RDDLib.pdf.PDFDoc) doc, [RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) lmode, [IPDFViewListener](RDDLib.reader.IPDFViewListener) listener) |
| void | **[PDFSaveView](com.radaee.master.PDFReader#function-pdfsaveview)**() |
| void | **[PDFRestoreView](com.radaee.master.PDFReader#function-pdfrestoreview)**() |
| void | **[PDFClose](com.radaee.master.PDFReader#function-pdfclose)**() |
| int | **[PDFGetCurPageNo](com.radaee.master.PDFReader#function-pdfgetcurpageno)**() |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[PDFGetCurPos](com.radaee.master.PDFReader#function-pdfgetcurpos)**() |
| float | **[PDFGetScale](com.radaee.master.PDFReader#function-pdfgetscale)**() |
| void | **[PDFGotoPage](com.radaee.master.PDFReader#function-pdfgotopage)**(int pageno) |
| void | **[PDFRenderPage](com.radaee.master.PDFReader#function-pdfrenderpage)**(int pageno) |
| void | **[PDFUndo](com.radaee.master.PDFReader#function-pdfundo)**() |
| void | **[PDFRedo](com.radaee.master.PDFReader#function-pdfredo)**() |
| void | **[PDFSelStart](com.radaee.master.PDFReader#function-pdfselstart)**() |
| void | **[PDFSelEnd](com.radaee.master.PDFReader#function-pdfselend)**() |
| void | **[PDFSelCancel](com.radaee.master.PDFReader#function-pdfselcancel)**() |
| String | **[PDFSelGetText](com.radaee.master.PDFReader#function-pdfselgettext)**() |
| bool | **[PDFSelSetMarkup](com.radaee.master.PDFReader#function-pdfselsetmarkup)**(uint color, int type) |
| bool | **[PDFSelRemove](com.radaee.master.PDFReader#function-pdfselremove)**() |
| void | **[PDFAnnotPerform](com.radaee.master.PDFReader#function-pdfannotperform)**() |
| void | **[PDFAnnotRemove](com.radaee.master.PDFReader#function-pdfannotremove)**() |
| void | **[PDFAnnotEnd](com.radaee.master.PDFReader#function-pdfannotend)**() |
| void | **[PDFUpdateAnnotPage](com.radaee.master.PDFReader#function-pdfupdateannotpage)**() |
| bool | **[PDFEllipseStart](com.radaee.master.PDFReader#function-pdfellipsestart)**() |
| void | **[PDFEllipseCancel](com.radaee.master.PDFReader#function-pdfellipsecancel)**() |
| void | **[PDFEllipseEnd](com.radaee.master.PDFReader#function-pdfellipseend)**() |
| bool | **[PDFRectStart](com.radaee.master.PDFReader#function-pdfrectstart)**() |
| void | **[PDFRectCancel](com.radaee.master.PDFReader#function-pdfrectcancel)**() |
| void | **[PDFRectEnd](com.radaee.master.PDFReader#function-pdfrectend)**() |
| bool | **[PDFStampStart](com.radaee.master.PDFReader#function-pdfstampstart)**() |
| void | **[PDFStampCancel](com.radaee.master.PDFReader#function-pdfstampcancel)**() |
| void | **[PDFStampEnd](com.radaee.master.PDFReader#function-pdfstampend)**() |
| bool | **[PDFInkStart](com.radaee.master.PDFReader#function-pdfinkstart)**() |
| void | **[PDFInkCancel](com.radaee.master.PDFReader#function-pdfinkcancel)**() |
| void | **[PDFInkEnd](com.radaee.master.PDFReader#function-pdfinkend)**() |
| bool | **[PDFPolygonStart](com.radaee.master.PDFReader#function-pdfpolygonstart)**() |
| void | **[PDFPolygonCancel](com.radaee.master.PDFReader#function-pdfpolygoncancel)**() |
| void | **[PDFPolygonEnd](com.radaee.master.PDFReader#function-pdfpolygonend)**() |
| bool | **[PDFPolylineStart](com.radaee.master.PDFReader#function-pdfpolylinestart)**() |
| void | **[PDFPolylineCancel](com.radaee.master.PDFReader#function-pdfpolylinecancel)**() |
| void | **[PDFPolylineEnd](com.radaee.master.PDFReader#function-pdfpolylineend)**() |
| bool | **[PDFLineStart](com.radaee.master.PDFReader#function-pdflinestart)**() |
| void | **[PDFLineCancel](com.radaee.master.PDFReader#function-pdflinecancel)**() |
| void | **[PDFLineEnd](com.radaee.master.PDFReader#function-pdflineend)**() |
| bool | **[PDFNoteStart](com.radaee.master.PDFReader#function-pdfnotestart)**() |
| void | **[PDFNoteRemoveLast](com.radaee.master.PDFReader#function-pdfnoteremovelast)**() |
| void | **[PDFNoteCancel](com.radaee.master.PDFReader#function-pdfnotecancel)**() |
| void | **[PDFNoteEnd](com.radaee.master.PDFReader#function-pdfnoteend)**() |
| bool | **[PDFEditTextStart](com.radaee.master.PDFReader#function-pdfedittextstart)**() |
| void | **[PDFEditTextCancel](com.radaee.master.PDFReader#function-pdfedittextcancel)**() |
| void | **[PDFEditTextEnd](com.radaee.master.PDFReader#function-pdfedittextend)**() |
| bool | **[PDFFieldEditTextStart](com.radaee.master.PDFReader#function-pdffieldedittextstart)**() |
| void | **[PDFFieldEditTextCancel](com.radaee.master.PDFReader#function-pdffieldedittextcancel)**() |
| void | **[PDFFieldEditTextEnd](com.radaee.master.PDFReader#function-pdffieldedittextend)**() |
| bool | **[PDFFieldCheckStart](com.radaee.master.PDFReader#function-pdffieldcheckstart)**() |
| void | **[PDFFieldCheckCancel](com.radaee.master.PDFReader#function-pdffieldcheckcancel)**() |
| void | **[PDFFieldCheckEnd](com.radaee.master.PDFReader#function-pdffieldcheckend)**() |
| bool | **[PDFFieldSignStart](com.radaee.master.PDFReader#function-pdffieldsignstart)**() |
| void | **[PDFFieldSignCancel](com.radaee.master.PDFReader#function-pdffieldsigncancel)**() |
| void | **[PDFFieldSignEnd](com.radaee.master.PDFReader#function-pdffieldsignend)**() |
| bool | **[PDFFieldRadioStart](com.radaee.master.PDFReader#function-pdffieldradiostart)**() |
| void | **[PDFFieldRadioCancel](com.radaee.master.PDFReader#function-pdffieldradiocancel)**() |
| void | **[PDFFieldRadioEnd](com.radaee.master.PDFReader#function-pdffieldradioend)**() |
| bool | **[PDFPageEditStart](com.radaee.master.PDFReader#function-pdfpageeditstart)**() |
| void | **[PDFPageEditCancel](com.radaee.master.PDFReader#function-pdfpageeditcancel)**() |
| void | **[PDFPageEditEnd](com.radaee.master.PDFReader#function-pdfpageeditend)**() |
| void | **[PDFFindStart](com.radaee.master.PDFReader#function-pdffindstart)**(String pat, bool match_case, bool whole_word) |
| void | **[PDFFind](com.radaee.master.PDFReader#function-pdffind)**(int dir) |
| void | **[PDFFindEnd](com.radaee.master.PDFReader#function-pdffindend)**() |
| void | **[PDFSetFTSRect](com.radaee.master.PDFReader#function-pdfsetftsrect)**(Object rect, int pageno) |
| double | **[GetScale](com.radaee.master.PDFReader#function-getscale)**() |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| float | **[inkWidth](com.radaee.master.PDFReader#property-inkwidth)**  |
| uint | **[inkColor](com.radaee.master.PDFReader#property-inkcolor)**  |
| float | **[rectWidth](com.radaee.master.PDFReader#property-rectwidth)**  |
| uint | **[rectColor](com.radaee.master.PDFReader#property-rectcolor)**  |
| float | **[ovalWidth](com.radaee.master.PDFReader#property-ovalwidth)**  |
| uint | **[ovalColor](com.radaee.master.PDFReader#property-ovalcolor)**  |
| float | **[lineWidth](com.radaee.master.PDFReader#property-linewidth)**  |
| uint | **[lineColor](com.radaee.master.PDFReader#property-linecolor)**  |
| uint | **[textColor](com.radaee.master.PDFReader#property-textcolor)**  |
| [RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) | **[viewMode](com.radaee.master.PDFReader#property-viewmode)**  |
| Boolean | **[PDFModified](com.radaee.master.PDFReader#property-pdfmodified)**  |
| Boolean | **[PDFAutoFit](com.radaee.master.PDFReader#property-pdfautofit)**  |
| [RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) | **[PDFViewMode](com.radaee.master.PDFReader#property-pdfviewmode)**  |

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


### function PDFReader

```csharp
PDFReader()
```


### function PDFOpen

```csharp
bool PDFOpen(
    RelativePanel parent,
    PDFDoc doc,
    RDLAYOUT_MODE lmode,
    IPDFViewListener listener
)
```


### function PDFSaveView

```csharp
void PDFSaveView()
```


### function PDFRestoreView

```csharp
void PDFRestoreView()
```


### function PDFClose

```csharp
void PDFClose()
```


### function PDFGetCurPageNo

```csharp
int PDFGetCurPageNo()
```


### function PDFGetCurPos

```csharp
PDFPos PDFGetCurPos()
```


### function PDFGetScale

```csharp
float PDFGetScale()
```


### function PDFGotoPage

```csharp
void PDFGotoPage(
    int pageno
)
```


### function PDFRenderPage

```csharp
void PDFRenderPage(
    int pageno
)
```


### function PDFUndo

```csharp
void PDFUndo()
```


### function PDFRedo

```csharp
void PDFRedo()
```


### function PDFSelStart

```csharp
void PDFSelStart()
```


### function PDFSelEnd

```csharp
void PDFSelEnd()
```


### function PDFSelCancel

```csharp
void PDFSelCancel()
```


### function PDFSelGetText

```csharp
String PDFSelGetText()
```


### function PDFSelSetMarkup

```csharp
bool PDFSelSetMarkup(
    uint color,
    int type
)
```


### function PDFSelRemove

```csharp
bool PDFSelRemove()
```


### function PDFAnnotPerform

```csharp
void PDFAnnotPerform()
```


### function PDFAnnotRemove

```csharp
void PDFAnnotRemove()
```


### function PDFAnnotEnd

```csharp
void PDFAnnotEnd()
```


### function PDFUpdateAnnotPage

```csharp
void PDFUpdateAnnotPage()
```


### function PDFEllipseStart

```csharp
bool PDFEllipseStart()
```


### function PDFEllipseCancel

```csharp
void PDFEllipseCancel()
```


### function PDFEllipseEnd

```csharp
void PDFEllipseEnd()
```


### function PDFRectStart

```csharp
bool PDFRectStart()
```


### function PDFRectCancel

```csharp
void PDFRectCancel()
```


### function PDFRectEnd

```csharp
void PDFRectEnd()
```


### function PDFStampStart

```csharp
bool PDFStampStart()
```


### function PDFStampCancel

```csharp
void PDFStampCancel()
```


### function PDFStampEnd

```csharp
void PDFStampEnd()
```


### function PDFInkStart

```csharp
bool PDFInkStart()
```


### function PDFInkCancel

```csharp
void PDFInkCancel()
```


### function PDFInkEnd

```csharp
void PDFInkEnd()
```


### function PDFPolygonStart

```csharp
bool PDFPolygonStart()
```


### function PDFPolygonCancel

```csharp
void PDFPolygonCancel()
```


### function PDFPolygonEnd

```csharp
void PDFPolygonEnd()
```


### function PDFPolylineStart

```csharp
bool PDFPolylineStart()
```


### function PDFPolylineCancel

```csharp
void PDFPolylineCancel()
```


### function PDFPolylineEnd

```csharp
void PDFPolylineEnd()
```


### function PDFLineStart

```csharp
bool PDFLineStart()
```


### function PDFLineCancel

```csharp
void PDFLineCancel()
```


### function PDFLineEnd

```csharp
void PDFLineEnd()
```


### function PDFNoteStart

```csharp
bool PDFNoteStart()
```


### function PDFNoteRemoveLast

```csharp
void PDFNoteRemoveLast()
```


### function PDFNoteCancel

```csharp
void PDFNoteCancel()
```


### function PDFNoteEnd

```csharp
void PDFNoteEnd()
```


### function PDFEditTextStart

```csharp
bool PDFEditTextStart()
```


### function PDFEditTextCancel

```csharp
void PDFEditTextCancel()
```


### function PDFEditTextEnd

```csharp
void PDFEditTextEnd()
```


### function PDFFieldEditTextStart

```csharp
bool PDFFieldEditTextStart()
```


### function PDFFieldEditTextCancel

```csharp
void PDFFieldEditTextCancel()
```


### function PDFFieldEditTextEnd

```csharp
void PDFFieldEditTextEnd()
```


### function PDFFieldCheckStart

```csharp
bool PDFFieldCheckStart()
```


### function PDFFieldCheckCancel

```csharp
void PDFFieldCheckCancel()
```


### function PDFFieldCheckEnd

```csharp
void PDFFieldCheckEnd()
```


### function PDFFieldSignStart

```csharp
bool PDFFieldSignStart()
```


### function PDFFieldSignCancel

```csharp
void PDFFieldSignCancel()
```


### function PDFFieldSignEnd

```csharp
void PDFFieldSignEnd()
```


### function PDFFieldRadioStart

```csharp
bool PDFFieldRadioStart()
```


### function PDFFieldRadioCancel

```csharp
void PDFFieldRadioCancel()
```


### function PDFFieldRadioEnd

```csharp
void PDFFieldRadioEnd()
```


### function PDFPageEditStart

```csharp
bool PDFPageEditStart()
```


### function PDFPageEditCancel

```csharp
void PDFPageEditCancel()
```


### function PDFPageEditEnd

```csharp
void PDFPageEditEnd()
```


### function PDFFindStart

```csharp
void PDFFindStart(
    String pat,
    bool match_case,
    bool whole_word
)
```


### function PDFFind

```csharp
void PDFFind(
    int dir
)
```


### function PDFFindEnd

```csharp
void PDFFindEnd()
```


### function PDFSetFTSRect

```csharp
void PDFSetFTSRect(
    Object rect,
    int pageno
)
```


### function GetScale

```csharp
double GetScale()
```


## Public Property Documentation

### property inkWidth

```csharp
static float inkWidth;
```


### property inkColor

```csharp
static uint inkColor;
```


### property rectWidth

```csharp
static float rectWidth;
```


### property rectColor

```csharp
static uint rectColor;
```


### property ovalWidth

```csharp
static float ovalWidth;
```


### property ovalColor

```csharp
static uint ovalColor;
```


### property lineWidth

```csharp
static float lineWidth;
```


### property lineColor

```csharp
static uint lineColor;
```


### property textColor

```csharp
static uint textColor;
```


### property viewMode

```csharp
static RDLAYOUT_MODE viewMode;
```


### property PDFModified

```csharp
Boolean PDFModified;
```


### property PDFAutoFit

```csharp
Boolean PDFAutoFit;
```


### property PDFViewMode

```csharp
RDLAYOUT_MODE PDFViewMode;
```


-------------------------------

Updated on 2026-01-12 at 15:52:21 +0100