---
title: RDDLib.reader.PDFVContent

---

# RDDLib::reader::PDFVContent






`#include <PDFViewer.h>`

Inherits from Canvas, [RDDLib::pdfv::IVCallback](RDDLib.pdfv.IVCallback)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFVContent](RDDLib.reader.PDFVContent#function-pdfvcontent)**() |
| virtual | **[~PDFVContent](RDDLib.reader.PDFVContent#function-~pdfvcontent)**() |
| double | **[vGetScale](RDDLib.reader.PDFVContent#function-vgetscale)**()<br>Get scale of the content.  |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[vGetPos](RDDLib.reader.PDFVContent#function-vgetpos)**(double vx, double vy)<br>Get [PDFPos]() base on specified x and y coordinates on view element.  |
| bool | **[vCanSetPos](RDDLib.reader.PDFVContent#function-vcansetpos)**()<br>Check if it is possible to set position of the content.  |
| void | **[vSetPos](RDDLib.reader.PDFVContent#function-vsetpos)**(double vx, double vy, const [PDFPos](RDDLib.pdfv.PDFPos) & pos)<br>Set and jump to specified position.  |
| double | **[vGetX](RDDLib.reader.PDFVContent#function-vgetx)**()<br>Get view x of the content.  |
| double | **[vGetY](RDDLib.reader.PDFVContent#function-vgety)**()<br>Get view y of the content.  |
| void | **[vSetPageSel](RDDLib.reader.PDFVContent#function-vsetpagesel)**(int pageno)<br>Set selected page.  |
| int | **[vGetPageSel](RDDLib.reader.PDFVContent#function-vgetpagesel)**()<br>Get index of selected page.  |
| long long | **[vGetPage](RDDLib.reader.PDFVContent#function-vgetpage)**(int pgno)<br>Get a reference of a PDF view page.  |
| int | **[vGetPage](RDDLib.reader.PDFVContent#function-vgetpage)**(double vx, double vy)<br>Get a reference of a PDF view page with specified coordinate.  |
| bool | **[vOpen](RDDLib.reader.PDFVContent#function-vopen)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc, [RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) lmode, [IContentListener](RDDLib.reader.IContentListener) ^ callback)<br>Open and display a opened [PDFDoc]().  |
| void | **[vSetView](RDDLib.reader.PDFVContent#function-vsetview)**([RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) vmode)<br>Set and update view mode.  |
| void | **[vSetAutoFit](RDDLib.reader.PDFVContent#function-vsetautofit)**(bool autofit)<br>Set if auto resize the PDF pages to fit view size.  |
| bool | **[vGetAutoFit](RDDLib.reader.PDFVContent#function-vgetautofit)**()<br>Check if auto fit view size is set.  |
| void | **[vResize](RDDLib.reader.PDFVContent#function-vresize)**(double vw, double vh, double scale)<br>Resize the view.  |
| void | **[vDraw](RDDLib.reader.PDFVContent#function-vdraw)**(double vx, double vy)<br>Draw on view.  |
| void | **[vDrawFind](RDDLib.reader.PDFVContent#function-vdrawfind)**(double vx, double vy)<br>Draw highlight background mark the text found during search.  |
| void | **[vFindStart](RDDLib.reader.PDFVContent#function-vfindstart)**(String^ pat, bool match_case, bool whole_word)<br>Activate text search mode.  |
| void | **[vFind](RDDLib.reader.PDFVContent#function-vfind)**(int dir)<br>Find next match to texts set in vFindStart.  |
| void | **[vFindEnd](RDDLib.reader.PDFVContent#function-vfindend)**()<br>Deactivate text search mode.  |
| void | **[vClose](RDDLib.reader.PDFVContent#function-vclose)**()<br>Close view and release holding resources.  |
| void | **[vZoomStart](RDDLib.reader.PDFVContent#function-vzoomstart)**()<br>Activate zoom mode.  |
| void | **[vZoomConfirm](RDDLib.reader.PDFVContent#function-vzoomconfirm)**()<br>Deactivate zoom mode.  |
| void | **[vZoomSet](RDDLib.reader.PDFVContent#function-vzoomset)**(double scale)<br>Set scale and zoom in/out current displaying content.  |
| void | **[vRenderPage](RDDLib.reader.PDFVContent#function-vrenderpage)**(long long page)<br>Render a PDF page on view.  |
| virtual void | **[vpDrawSelRect](RDDLib.reader.PDFVContent#function-vpdrawselrect)**(double left, double top, double right, double bottom)<br>Draw text selecting rectangle to mark selected texts.  |
| virtual void | **[vpDrawMarkRect](RDDLib.reader.PDFVContent#function-vpdrawmarkrect)**(double left, double top, double right, double bottom)<br>Draw a mark up rectangle.  |
| virtual void | **[vpShowBlock](RDDLib.reader.PDFVContent#function-vpshowblock)**(Image^ img, double x, double y, double w, double h)<br>Add an image to current PDF view.  |
| virtual void | **[vpRemoveBlock](RDDLib.reader.PDFVContent#function-vpremoveblock)**(Image^ img)<br>Remove specified image from current PDF view.  |
| virtual void | **[vpShowPNO](RDDLib.reader.PDFVContent#function-vpshowpno)**(TextBlock^ txt, double left, double top, double right, double bottom) |
| virtual void | **[vpRemovePNO](RDDLib.reader.PDFVContent#function-vpremovepno)**(TextBlock^ txt) |
| virtual void | **[vpOnFound](RDDLib.reader.PDFVContent#function-vponfound)**(bool found)<br>callback for text search mode.  |
| virtual void | **[vpDetachBmp](RDDLib.reader.PDFVContent#function-vpdetachbmp)**(WriteableBitmap^ bmp)<br>Detach specified image.  |
| virtual void | **[vpAttachBmp](RDDLib.reader.PDFVContent#function-vpattachbmp)**(WriteableBitmap^ bmp, const Array< byte >^ arr)<br>Attach data to an image.  |
| virtual CoreDispatcher ^ | **[vpGetDisp](RDDLib.reader.PDFVContent#function-vpgetdisp)**() |
| int | **[pgGetPageNo](RDDLib.reader.PDFVContent#function-pggetpageno)**(long long vpage) |
| int | **[pgGetLeft](RDDLib.reader.PDFVContent#function-pggetleft)**(long long vpage) |
| int | **[pgGetTop](RDDLib.reader.PDFVContent#function-pggettop)**(long long vpage) |
| int | **[pgGetRight](RDDLib.reader.PDFVContent#function-pggetright)**(long long vpage) |
| int | **[pgGetBottom](RDDLib.reader.PDFVContent#function-pggetbottom)**(long long vpage) |
| int | **[pgGetWidth](RDDLib.reader.PDFVContent#function-pggetwidth)**(long long vpage) |
| int | **[pgGetHeight](RDDLib.reader.PDFVContent#function-pggetheight)**(long long vpage) |
| double | **[pgGetScale](RDDLib.reader.PDFVContent#function-pggetscale)**(long long vpage) |
| double | **[pgGetPDFX](RDDLib.reader.PDFVContent#function-pggetpdfx)**(long long vpage, double vx) |
| double | **[pgGetPDFY](RDDLib.reader.PDFVContent#function-pggetpdfy)**(long long vpage, double vy) |
| double | **[pgGetVX](RDDLib.reader.PDFVContent#function-pggetvx)**(long long vpage, double pdfx) |
| double | **[pgGetVY](RDDLib.reader.PDFVContent#function-pggetvy)**(long long vpage, double pdfy) |
| double | **[pgToDIBX](RDDLib.reader.PDFVContent#function-pgtodibx)**(long long vpage, double x) |
| double | **[pgToDIBY](RDDLib.reader.PDFVContent#function-pgtodiby)**(long long vpage, double y) |
| double | **[pgToPDFX](RDDLib.reader.PDFVContent#function-pgtopdfx)**(long long vpage, double x, double scrollx) |
| double | **[pgToPDFY](RDDLib.reader.PDFVContent#function-pgtopdfy)**(long long vpage, double y, double scrolly) |
| [RDMatrix](RDDLib.comm.RDMatrix) ^ | **[pgCreateInvertMatrix](RDDLib.reader.PDFVContent#function-pgcreateinvertmatrix)**(long long vpage, double scrollx, double scrolly) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| Windows::Foundation::Size | **[MeasureOverride](RDDLib.reader.PDFVContent#function-measureoverride)**(Windows::Foundation::Size size) override |
| Windows::Foundation::Size | **[ArrangeOverride](RDDLib.reader.PDFVContent#function-arrangeoverride)**(Windows::Foundation::Size finalSize) override |

## Public Functions Documentation

### function PDFVContent

```cpp
inline PDFVContent()
```


### function ~PDFVContent

```cpp
inline virtual ~PDFVContent()
```


### function vGetScale

```cpp
inline double vGetScale()
```

Get scale of the content. 

**Return**: The scale

### function vGetPos

```cpp
inline PDFPos vGetPos(
    double vx,
    double vy
)
```

Get [PDFPos]() base on specified x and y coordinates on view element. 

**Parameters**: 

  * **vx** x coordinate on view element
  * **vy** y coordinate on view element


**Return**: 

### function vCanSetPos

```cpp
inline bool vCanSetPos()
```

Check if it is possible to set position of the content. 

**Return**: True or false

### function vSetPos

```cpp
inline void vSetPos(
    double vx,
    double vy,
    const PDFPos & pos
)
```

Set and jump to specified position. 

**Parameters**: 

  * **vx** offset on x coordinate on view component
  * **vy** offset on y coordinate on view component
  * **pos** A [PDFPos](RDDLib.pdfv.PDFPos) object to specify where the content should be placed on the PDF document


### function vGetX

```cpp
inline double vGetX()
```

Get view x of the content. 

**Return**: x coordinate on view content

### function vGetY

```cpp
inline double vGetY()
```

Get view y of the content. 

**Return**: y coordinate on view content

### function vSetPageSel

```cpp
inline void vSetPageSel(
    int pageno
)
```

Set selected page. 

**Parameters**: 

  * **pageno** 0 base page index


### function vGetPageSel

```cpp
inline int vGetPageSel()
```

Get index of selected page. 

**Return**: Index of selected page

### function vGetPage

```cpp
inline long long vGetPage(
    int pgno
)
```

Get a reference of a PDF view page. 

**Parameters**: 

  * **pgno** 


**Return**: Reference of page

### function vGetPage

```cpp
inline int vGetPage(
    double vx,
    double vy
)
```

Get a reference of a PDF view page with specified coordinate. 

**Parameters**: 

  * **vx** x coordinate on view component
  * **vy** y coordinate on view component


**Return**: Reference of page

### function vOpen

```cpp
inline bool vOpen(
    PDFDoc^ doc,
    RDLAYOUT_MODE lmode,
    IContentListener ^ callback
)
```

Open and display a opened [PDFDoc](). 

**Parameters**: 

  * **doc** Opened [PDFDoc](RDDLib.pdf.PDFDoc) to display on the view
  * **lmode** View mode for displaying, please refer to definition of PDF_LAYOUT_MODE
  * **callback** Callcall to deal with graphic tasks. Please refer to definition of IPDFContentListener


**Return**: True if successed, otherwise false

### function vSetView

```cpp
inline void vSetView(
    RDLAYOUT_MODE vmode
)
```

Set and update view mode. 

**Parameters**: 

  * **vmode** New view mode, please refer to definition of PDF_LAYOUT_MODE


### function vSetAutoFit

```cpp
inline void vSetAutoFit(
    bool autofit
)
```

Set if auto resize the PDF pages to fit view size. 

**Parameters**: 

  * **autofit** 


### function vGetAutoFit

```cpp
inline bool vGetAutoFit()
```

Check if auto fit view size is set. 

**Return**: True or false

### function vResize

```cpp
inline void vResize(
    double vw,
    double vh,
    double scale
)
```

Resize the view. 

**Parameters**: 

  * **vw** New view width
  * **vh** New view height
  * **scale** PDF page scale


### function vDraw

```cpp
inline void vDraw(
    double vx,
    double vy
)
```

Draw on view. 

**Parameters**: 

  * **vx** x coordinate to draw on view
  * **vy** y coordinate to draw on view


### function vDrawFind

```cpp
inline void vDrawFind(
    double vx,
    double vy
)
```

Draw highlight background mark the text found during search. 

**Parameters**: 

  * **vx** x coordinate of the top left point of highlight area
  * **vy** y coordinate of the top left point of highlight area


### function vFindStart

```cpp
inline void vFindStart(
    String^ pat,
    bool match_case,
    bool whole_word
)
```

Activate text search mode. 

**Parameters**: 

  * **pat** Texts to search
  * **match_case** True if search with case sensitive, otherwise false
  * **whole_word** True if search with whole word match, otherwise false


### function vFind

```cpp
inline void vFind(
    int dir
)
```

Find next match to texts set in vFindStart. 

**Parameters**: 

  * **dir** Direction to search. if dir < 0, search backward, otherwise search forward


### function vFindEnd

```cpp
inline void vFindEnd()
```

Deactivate text search mode. 

### function vClose

```cpp
inline void vClose()
```

Close view and release holding resources. 

### function vZoomStart

```cpp
inline void vZoomStart()
```

Activate zoom mode. 

### function vZoomConfirm

```cpp
inline void vZoomConfirm()
```

Deactivate zoom mode. 

### function vZoomSet

```cpp
inline void vZoomSet(
    double scale
)
```

Set scale and zoom in/out current displaying content. 

**Parameters**: 

  * **scale** zoom scale


### function vRenderPage

```cpp
inline void vRenderPage(
    long long page
)
```

Render a PDF page on view. 

**Parameters**: 

  * **page** Reference of a PDF page to render


### function vpDrawSelRect

```cpp
inline virtual void vpDrawSelRect(
    double left,
    double top,
    double right,
    double bottom
)
```

Draw text selecting rectangle to mark selected texts. 

**Parameters**: 

  * **left** x coordinate of the top left point of the rectangle
  * **top** y coordinate of the top left point of the rectangle
  * **right** x coordinate of the bottom right point of the rectangle
  * **bottom** y coordinate of the bottom right point of the rectangle


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDrawSelRect](RDDLib.pdfv.IVCallback#function-vpdrawselrect)


### function vpDrawMarkRect

```cpp
inline virtual void vpDrawMarkRect(
    double left,
    double top,
    double right,
    double bottom
)
```

Draw a mark up rectangle. 

**Parameters**: 

  * **left** x coordinate of the top left point of the rectangle
  * **top** y coordinate of the top left point of the rectangle
  * **right** x coordinate of the bottom right point of the rectangle
  * **bottom** y coordinate of the bottom right point of the rectangle


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDrawMarkRect](RDDLib.pdfv.IVCallback#function-vpdrawmarkrect)


### function vpShowBlock

```cpp
virtual void vpShowBlock(
    Image^ img,
    double x,
    double y,
    double w,
    double h
)
```

Add an image to current PDF view. 

**Parameters**: 

  * **img** The image data
  * **x** The x coordinate of top right point of the image
  * **y** The y coordinate of top right point of the image
  * **w** The width of the image
  * **h** The height of the image


**Reimplements**: [RDDLib::pdfv::IVCallback::vpShowBlock](RDDLib.pdfv.IVCallback#function-vpshowblock)


### function vpRemoveBlock

```cpp
virtual void vpRemoveBlock(
    Image^ img
)
```

Remove specified image from current PDF view. 

**Parameters**: 

  * **img** The image to remove


**Reimplements**: [RDDLib::pdfv::IVCallback::vpRemoveBlock](RDDLib.pdfv.IVCallback#function-vpremoveblock)


### function vpShowPNO

```cpp
virtual void vpShowPNO(
    TextBlock^ txt,
    double left,
    double top,
    double right,
    double bottom
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpShowPNO](RDDLib.pdfv.IVCallback#function-vpshowpno)


### function vpRemovePNO

```cpp
virtual void vpRemovePNO(
    TextBlock^ txt
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpRemovePNO](RDDLib.pdfv.IVCallback#function-vpremovepno)


### function vpOnFound

```cpp
inline virtual void vpOnFound(
    bool found
)
```

callback for text search mode. 

**Parameters**: 

  * **found** 


**Reimplements**: [RDDLib::pdfv::IVCallback::vpOnFound](RDDLib.pdfv.IVCallback#function-vponfound)


Invoked on text found or search reaches the end of page


### function vpDetachBmp

```cpp
inline virtual void vpDetachBmp(
    WriteableBitmap^ bmp
)
```

Detach specified image. 

**Parameters**: 

  * **bmp** Image to detach from the view


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDetachBmp](RDDLib.pdfv.IVCallback#function-vpdetachbmp)


### function vpAttachBmp

```cpp
inline virtual void vpAttachBmp(
    WriteableBitmap^ bmp,
    const Array< byte >^ arr
)
```

Attach data to an image. 

**Parameters**: 

  * **bmp** Image to receive the data
  * **arr** Data will be written to image


**Reimplements**: [RDDLib::pdfv::IVCallback::vpAttachBmp](RDDLib.pdfv.IVCallback#function-vpattachbmp)


### function vpGetDisp

```cpp
inline virtual CoreDispatcher ^ vpGetDisp()
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpGetDisp](RDDLib.pdfv.IVCallback#function-vpgetdisp)


### function pgGetPageNo

```cpp
static inline int pgGetPageNo(
    long long vpage
)
```


### function pgGetLeft

```cpp
static inline int pgGetLeft(
    long long vpage
)
```


### function pgGetTop

```cpp
static inline int pgGetTop(
    long long vpage
)
```


### function pgGetRight

```cpp
static inline int pgGetRight(
    long long vpage
)
```


### function pgGetBottom

```cpp
static inline int pgGetBottom(
    long long vpage
)
```


### function pgGetWidth

```cpp
static inline int pgGetWidth(
    long long vpage
)
```


### function pgGetHeight

```cpp
static inline int pgGetHeight(
    long long vpage
)
```


### function pgGetScale

```cpp
static inline double pgGetScale(
    long long vpage
)
```


### function pgGetPDFX

```cpp
static inline double pgGetPDFX(
    long long vpage,
    double vx
)
```


### function pgGetPDFY

```cpp
static inline double pgGetPDFY(
    long long vpage,
    double vy
)
```


### function pgGetVX

```cpp
static inline double pgGetVX(
    long long vpage,
    double pdfx
)
```


### function pgGetVY

```cpp
static inline double pgGetVY(
    long long vpage,
    double pdfy
)
```


### function pgToDIBX

```cpp
static inline double pgToDIBX(
    long long vpage,
    double x
)
```


### function pgToDIBY

```cpp
static inline double pgToDIBY(
    long long vpage,
    double y
)
```


### function pgToPDFX

```cpp
static inline double pgToPDFX(
    long long vpage,
    double x,
    double scrollx
)
```


### function pgToPDFY

```cpp
static inline double pgToPDFY(
    long long vpage,
    double y,
    double scrolly
)
```


### function pgCreateInvertMatrix

```cpp
static inline RDMatrix ^ pgCreateInvertMatrix(
    long long vpage,
    double scrollx,
    double scrolly
)
```


## Protected Functions Documentation

### function MeasureOverride

```cpp
inline Windows::Foundation::Size MeasureOverride(
    Windows::Foundation::Size size
) override
```


### function ArrangeOverride

```cpp
inline Windows::Foundation::Size ArrangeOverride(
    Windows::Foundation::Size finalSize
) override
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100