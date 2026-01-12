---
title: com.radaee.master.PDFReader

---

# com::radaee::master::PDFReader





Inherits from [RDDLib::reader::IContentListener](RDDLib.reader.IContentListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[cFillRect](RDDLib.comm.RDRect) rect, Color clr) |
| void | **[cSetPos](classcom.radaee.master.PDFReader#function-csetpos)**(double vx, double vy) |
| void | **[cDetachBmp](classcom.radaee.master.PDFReader#function-cdetachbmp)**(WriteableBitmap bmp) |
| void | **[cAttachBmp](classcom.radaee.master.PDFReader#function-cattachbmp)**(WriteableBitmap bmp, byte[] data) |
| void | **[cFound](classcom.radaee.master.PDFReader#function-cfound)**(bool found) |
| | **[PDFReader](classcom.radaee.master.PDFReader#function-pdfreader)**() |
| bool | **[PDFOpen](RDDLib.reader.IPDFViewListener) listener) |
| void | **[PDFSaveView](classcom.radaee.master.PDFReader#function-pdfsaveview)**() |
| void | **[PDFRestoreView](classcom.radaee.master.PDFReader#function-pdfrestoreview)**() |
| void | **[PDFClose](classcom.radaee.master.PDFReader#function-pdfclose)**() |
| int | **[PDFGetCurPageNo](classcom.radaee.master.PDFReader#function-pdfgetcurpageno)**() |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[PDFGetCurPos](classcom.radaee.master.PDFReader#function-pdfgetcurpos)**() |
| float | **[PDFGetScale](classcom.radaee.master.PDFReader#function-pdfgetscale)**() |
| void | **[PDFGotoPage](classcom.radaee.master.PDFReader#function-pdfgotopage)**(int pageno) |
| void | **[PDFRenderPage](classcom.radaee.master.PDFReader#function-pdfrenderpage)**(int pageno) |
| void | **[PDFUndo](classcom.radaee.master.PDFReader#function-pdfundo)**() |
| void | **[PDFRedo](classcom.radaee.master.PDFReader#function-pdfredo)**() |
| void | **[PDFSelStart](classcom.radaee.master.PDFReader#function-pdfselstart)**() |
| void | **[PDFSelEnd](classcom.radaee.master.PDFReader#function-pdfselend)**() |
| void | **[PDFSelCancel](classcom.radaee.master.PDFReader#function-pdfselcancel)**() |
| String | **[PDFSelGetText](classcom.radaee.master.PDFReader#function-pdfselgettext)**() |
| bool | **[PDFSelSetMarkup](classcom.radaee.master.PDFReader#function-pdfselsetmarkup)**(uint color, int type) |
| bool | **[PDFSelRemove](classcom.radaee.master.PDFReader#function-pdfselremove)**() |
| void | **[PDFAnnotPerform](classcom.radaee.master.PDFReader#function-pdfannotperform)**() |
| void | **[PDFAnnotRemove](classcom.radaee.master.PDFReader#function-pdfannotremove)**() |
| void | **[PDFAnnotEnd](classcom.radaee.master.PDFReader#function-pdfannotend)**() |
| void | **[PDFUpdateAnnotPage](classcom.radaee.master.PDFReader#function-pdfupdateannotpage)**() |
| bool | **[PDFEllipseStart](classcom.radaee.master.PDFReader#function-pdfellipsestart)**() |
| void | **[PDFEllipseCancel](classcom.radaee.master.PDFReader#function-pdfellipsecancel)**() |
| void | **[PDFEllipseEnd](classcom.radaee.master.PDFReader#function-pdfellipseend)**() |
| bool | **[PDFRectStart](classcom.radaee.master.PDFReader#function-pdfrectstart)**() |
| void | **[PDFRectCancel](classcom.radaee.master.PDFReader#function-pdfrectcancel)**() |
| void | **[PDFRectEnd](classcom.radaee.master.PDFReader#function-pdfrectend)**() |
| bool | **[PDFStampStart](classcom.radaee.master.PDFReader#function-pdfstampstart)**() |
| void | **[PDFStampCancel](classcom.radaee.master.PDFReader#function-pdfstampcancel)**() |
| void | **[PDFStampEnd](classcom.radaee.master.PDFReader#function-pdfstampend)**() |
| bool | **[PDFInkStart](classcom.radaee.master.PDFReader#function-pdfinkstart)**() |
| void | **[PDFInkCancel](classcom.radaee.master.PDFReader#function-pdfinkcancel)**() |
| void | **[PDFInkEnd](classcom.radaee.master.PDFReader#function-pdfinkend)**() |
| bool | **[PDFPolygonStart](classcom.radaee.master.PDFReader#function-pdfpolygonstart)**() |
| void | **[PDFPolygonCancel](classcom.radaee.master.PDFReader#function-pdfpolygoncancel)**() |
| void | **[PDFPolygonEnd](classcom.radaee.master.PDFReader#function-pdfpolygonend)**() |
| bool | **[PDFPolylineStart](classcom.radaee.master.PDFReader#function-pdfpolylinestart)**() |
| void | **[PDFPolylineCancel](classcom.radaee.master.PDFReader#function-pdfpolylinecancel)**() |
| void | **[PDFPolylineEnd](classcom.radaee.master.PDFReader#function-pdfpolylineend)**() |
| bool | **[PDFLineStart](classcom.radaee.master.PDFReader#function-pdflinestart)**() |
| void | **[PDFLineCancel](classcom.radaee.master.PDFReader#function-pdflinecancel)**() |
| void | **[PDFLineEnd](classcom.radaee.master.PDFReader#function-pdflineend)**() |
| bool | **[PDFNoteStart](classcom.radaee.master.PDFReader#function-pdfnotestart)**() |
| void | **[PDFNoteRemoveLast](classcom.radaee.master.PDFReader#function-pdfnoteremovelast)**() |
| void | **[PDFNoteCancel](classcom.radaee.master.PDFReader#function-pdfnotecancel)**() |
| void | **[PDFNoteEnd](classcom.radaee.master.PDFReader#function-pdfnoteend)**() |
| bool | **[PDFEditTextStart](classcom.radaee.master.PDFReader#function-pdfedittextstart)**() |
| void | **[PDFEditTextCancel](classcom.radaee.master.PDFReader#function-pdfedittextcancel)**() |
| void | **[PDFEditTextEnd](classcom.radaee.master.PDFReader#function-pdfedittextend)**() |
| bool | **[PDFFieldEditTextStart](classcom.radaee.master.PDFReader#function-pdffieldedittextstart)**() |
| void | **[PDFFieldEditTextCancel](classcom.radaee.master.PDFReader#function-pdffieldedittextcancel)**() |
| void | **[PDFFieldEditTextEnd](classcom.radaee.master.PDFReader#function-pdffieldedittextend)**() |
| bool | **[PDFFieldCheckStart](classcom.radaee.master.PDFReader#function-pdffieldcheckstart)**() |
| void | **[PDFFieldCheckCancel](classcom.radaee.master.PDFReader#function-pdffieldcheckcancel)**() |
| void | **[PDFFieldCheckEnd](classcom.radaee.master.PDFReader#function-pdffieldcheckend)**() |
| bool | **[PDFFieldSignStart](classcom.radaee.master.PDFReader#function-pdffieldsignstart)**() |
| void | **[PDFFieldSignCancel](classcom.radaee.master.PDFReader#function-pdffieldsigncancel)**() |
| void | **[PDFFieldSignEnd](classcom.radaee.master.PDFReader#function-pdffieldsignend)**() |
| bool | **[PDFFieldRadioStart](classcom.radaee.master.PDFReader#function-pdffieldradiostart)**() |
| void | **[PDFFieldRadioCancel](classcom.radaee.master.PDFReader#function-pdffieldradiocancel)**() |
| void | **[PDFFieldRadioEnd](classcom.radaee.master.PDFReader#function-pdffieldradioend)**() |
| bool | **[PDFPageEditStart](classcom.radaee.master.PDFReader#function-pdfpageeditstart)**() |
| void | **[PDFPageEditCancel](classcom.radaee.master.PDFReader#function-pdfpageeditcancel)**() |
| void | **[PDFPageEditEnd](classcom.radaee.master.PDFReader#function-pdfpageeditend)**() |
| void | **[PDFFindStart](classcom.radaee.master.PDFReader#function-pdffindstart)**(String pat, bool match_case, bool whole_word) |
| void | **[PDFFind](classcom.radaee.master.PDFReader#function-pdffind)**(int dir) |
| void | **[PDFFindEnd](classcom.radaee.master.PDFReader#function-pdffindend)**() |
| void | **[PDFSetFTSRect](classcom.radaee.master.PDFReader#function-pdfsetftsrect)**(Object rect, int pageno) |
| double | **[GetScale](classcom.radaee.master.PDFReader#function-getscale)**() |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| float | **[inkWidth](classcom.radaee.master.PDFReader#property-inkwidth)**  |
| uint | **[inkColor](classcom.radaee.master.PDFReader#property-inkcolor)**  |
| float | **[rectWidth](classcom.radaee.master.PDFReader#property-rectwidth)**  |
| uint | **[rectColor](classcom.radaee.master.PDFReader#property-rectcolor)**  |
| float | **[ovalWidth](classcom.radaee.master.PDFReader#property-ovalwidth)**  |
| uint | **[ovalColor](classcom.radaee.master.PDFReader#property-ovalcolor)**  |
| float | **[lineWidth](classcom.radaee.master.PDFReader#property-linewidth)**  |
| uint | **[lineColor](classcom.radaee.master.PDFReader#property-linecolor)**  |
| uint | **[textColor](classcom.radaee.master.PDFReader#property-textcolor)**  |
| [RDLAYOUT_MODE](namespaceRDDLib.reader#enum-rdlayout-mode) | **[viewMode](classcom.radaee.master.PDFReader#property-viewmode)**  |
| Boolean | **[PDFModified](classcom.radaee.master.PDFReader#property-pdfmodified)**  |
| Boolean | **[PDFAutoFit](classcom.radaee.master.PDFReader#property-pdfautofit)**  |
| [RDLAYOUT_MODE](namespaceRDDLib.reader#enum-rdlayout-mode) | **[PDFViewMode](classcom.radaee.master.PDFReader#property-pdfviewmode)**  |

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

Updated on 2026-01-12 at 11:46:16 +0100