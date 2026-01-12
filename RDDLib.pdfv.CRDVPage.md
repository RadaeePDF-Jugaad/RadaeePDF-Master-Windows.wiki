---
title: RDDLib.pdfv.CRDVPage
summary: inner class 

---

# RDDLib::pdfv::CRDVPage



inner class 


`#include <RDPDFVPage.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[free_blks](RDDLib.pdfv.CRDVPage#function-free-blks)**() |
| void | **[free_blks_zoom](RDDLib.pdfv.CRDVPage#function-free-blks-zoom)**() |
| | **[CRDVPage](RDDLib.pdfv.CRDVPage#function-crdvpage)**() |
| void | **[init](RDDLib.pdfv.CRDVPage#function-init)**([PDFDoc](RDDLib.pdf.PDFDoc) ^ doc, int pageno) |
| void | **[ui_layout](RDDLib.pdfv.CRDVPage#function-ui-layout)**(double x, double y, double scale) |
| void | **[ui_alloc](RDDLib.pdfv.CRDVPage#function-ui-alloc)**() |
| void | **[ui_set_dirty](RDDLib.pdfv.CRDVPage#function-ui-set-dirty)**() |
| void | **[ui_draw_pno](RDDLib.pdfv.CRDVPage#function-ui-draw-pno)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas) |
| void | **[ui_end_pno](RDDLib.pdfv.CRDVPage#function-ui-end-pno)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas) |
| void | **[ui_draw](RDDLib.pdfv.CRDVPage#function-ui-draw)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, [CRDVThread](RDDLib.pdfv.CRDVThread) & thread, int orgx, int orgy, int w, int h) |
| void | **[ui_reset](RDDLib.pdfv.CRDVPage#function-ui-reset)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, [CRDVThread](RDDLib.pdfv.CRDVThread) & thread) |
| void | **[ui_end](RDDLib.pdfv.CRDVPage#function-ui-end)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, [CRDVThread](RDDLib.pdfv.CRDVThread) & thread) |
| void | **[ui_end_zoom](RDDLib.pdfv.CRDVPage#function-ui-end-zoom)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, [CRDVThread](RDDLib.pdfv.CRDVThread) & thread) |
| void | **[ui_zoom_start](RDDLib.pdfv.CRDVPage#function-ui-zoom-start)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, [CRDVThread](RDDLib.pdfv.CRDVThread) & thread) |
| int | **[GetPageNo](RDDLib.pdfv.CRDVPage#function-getpageno)**() |
| int | **[GetLeft](RDDLib.pdfv.CRDVPage#function-getleft)**() |
| int | **[GetTop](RDDLib.pdfv.CRDVPage#function-gettop)**() |
| int | **[GetRight](RDDLib.pdfv.CRDVPage#function-getright)**() |
| int | **[GetBottom](RDDLib.pdfv.CRDVPage#function-getbottom)**() |
| int | **[GetWidth](RDDLib.pdfv.CRDVPage#function-getwidth)**() |
| int | **[GetHeight](RDDLib.pdfv.CRDVPage#function-getheight)**() |
| double | **[GetPDFX](RDDLib.pdfv.CRDVPage#function-getpdfx)**(double vx) |
| double | **[GetPDFY](RDDLib.pdfv.CRDVPage#function-getpdfy)**(double vy) |
| double | **[ToPDFX](RDDLib.pdfv.CRDVPage#function-topdfx)**(double x, double scrollx)<br>map x position in view to PDF coordinate  |
| double | **[ToPDFY](RDDLib.pdfv.CRDVPage#function-topdfy)**(double y, double scrolly)<br>map y position in view to PDF coordinate  |
| double | **[ToDIBX](RDDLib.pdfv.CRDVPage#function-todibx)**(double x)<br>map x to DIB coordinate  |
| double | **[ToDIBY](RDDLib.pdfv.CRDVPage#function-todiby)**(double y)<br>map y to DIB coordinate  |
| double | **[GetVX](RDDLib.pdfv.CRDVPage#function-getvx)**(double pdfx) |
| double | **[GetVY](RDDLib.pdfv.CRDVPage#function-getvy)**(double pdfy) |
| double | **[GetScale](RDDLib.pdfv.CRDVPage#function-getscale)**() |
| double | **[ToPDFSize](RDDLib.pdfv.CRDVPage#function-topdfsize)**(double val) |
| [RDMatrix](RDDLib.comm.RDMatrix) ^ | **[CreateInvertMatrix](RDDLib.pdfv.CRDVPage#function-createinvertmatrix)**(double scrollx, double scrolly) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [PDFDoc](RDDLib.pdf.PDFDoc) ^ | **[m_doc](RDDLib.pdfv.CRDVPage#variable-m-doc)**  |
| int | **[m_pageno](RDDLib.pdfv.CRDVPage#variable-m-pageno)**  |
| double | **[m_left](RDDLib.pdfv.CRDVPage#variable-m-left)**  |
| double | **[m_top](RDDLib.pdfv.CRDVPage#variable-m-top)**  |
| double | **[m_right](RDDLib.pdfv.CRDVPage#variable-m-right)**  |
| double | **[m_bottom](RDDLib.pdfv.CRDVPage#variable-m-bottom)**  |
| double | **[m_pw](RDDLib.pdfv.CRDVPage#variable-m-pw)**  |
| double | **[m_ph](RDDLib.pdfv.CRDVPage#variable-m-ph)**  |
| double | **[m_scale](RDDLib.pdfv.CRDVPage#variable-m-scale)**  |
| bool | **[m_dirty](RDDLib.pdfv.CRDVPage#variable-m-dirty)**  |
| [CRDVBlk](RDDLib.pdfv.CRDVBlk) ** | **[m_blks](RDDLib.pdfv.CRDVPage#variable-m-blks)**  |
| int | **[m_blks_cnt](RDDLib.pdfv.CRDVPage#variable-m-blks-cnt)**  |
| [CRDVBlk](RDDLib.pdfv.CRDVBlk) ** | **[m_blks_zoom](RDDLib.pdfv.CRDVPage#variable-m-blks-zoom)**  |
| int | **[m_blks_zoom_cnt](RDDLib.pdfv.CRDVPage#variable-m-blks-zoom-cnt)**  |
| TextBlock ^ | **[m_pno](RDDLib.pdfv.CRDVPage#variable-m-pno)**  |

## Public Functions Documentation

### function free_blks

```cpp
inline void free_blks()
```


### function free_blks_zoom

```cpp
inline void free_blks_zoom()
```


### function CRDVPage

```cpp
inline CRDVPage()
```


### function init

```cpp
inline void init(
    PDFDoc ^ doc,
    int pageno
)
```


### function ui_layout

```cpp
inline void ui_layout(
    double x,
    double y,
    double scale
)
```


### function ui_alloc

```cpp
inline void ui_alloc()
```


### function ui_set_dirty

```cpp
inline void ui_set_dirty()
```


### function ui_draw_pno

```cpp
inline void ui_draw_pno(
    IVCallback^ canvas
)
```


### function ui_end_pno

```cpp
inline void ui_end_pno(
    IVCallback^ canvas
)
```


### function ui_draw

```cpp
inline void ui_draw(
    IVCallback^ canvas,
    CRDVThread & thread,
    int orgx,
    int orgy,
    int w,
    int h
)
```


### function ui_reset

```cpp
inline void ui_reset(
    IVCallback^ canvas,
    CRDVThread & thread
)
```


### function ui_end

```cpp
inline void ui_end(
    IVCallback^ canvas,
    CRDVThread & thread
)
```


### function ui_end_zoom

```cpp
inline void ui_end_zoom(
    IVCallback^ canvas,
    CRDVThread & thread
)
```


### function ui_zoom_start

```cpp
inline void ui_zoom_start(
    IVCallback^ canvas,
    CRDVThread & thread
)
```


### function GetPageNo

```cpp
inline int GetPageNo()
```


### function GetLeft

```cpp
inline int GetLeft()
```


### function GetTop

```cpp
inline int GetTop()
```


### function GetRight

```cpp
inline int GetRight()
```


### function GetBottom

```cpp
inline int GetBottom()
```


### function GetWidth

```cpp
inline int GetWidth()
```


### function GetHeight

```cpp
inline int GetHeight()
```


### function GetPDFX

```cpp
inline double GetPDFX(
    double vx
)
```


### function GetPDFY

```cpp
inline double GetPDFY(
    double vy
)
```


### function ToPDFX

```cpp
inline double ToPDFX(
    double x,
    double scrollx
)
```

map x position in view to PDF coordinate 

**Parameters**: 

  * **x** x position in view 
  * **scrollx** x scroll position 


**Return**: 

### function ToPDFY

```cpp
inline double ToPDFY(
    double y,
    double scrolly
)
```

map y position in view to PDF coordinate 

**Parameters**: 

  * **y** y position in view 
  * **scrolly** y scroll position 


**Return**: 

### function ToDIBX

```cpp
inline double ToDIBX(
    double x
)
```

map x to DIB coordinate 

**Parameters**: 

  * **x** x position in PDF coordinate 


**Return**: 

### function ToDIBY

```cpp
inline double ToDIBY(
    double y
)
```

map y to DIB coordinate 

**Parameters**: 

  * **y** y position in PDF coordinate 


**Return**: 

### function GetVX

```cpp
inline double GetVX(
    double pdfx
)
```


### function GetVY

```cpp
inline double GetVY(
    double pdfy
)
```


### function GetScale

```cpp
inline double GetScale()
```


### function ToPDFSize

```cpp
inline double ToPDFSize(
    double val
)
```


### function CreateInvertMatrix

```cpp
inline RDMatrix ^ CreateInvertMatrix(
    double scrollx,
    double scrolly
)
```


## Public Attributes Documentation

### variable m_doc

```cpp
PDFDoc ^ m_doc;
```


### variable m_pageno

```cpp
int m_pageno;
```


### variable m_left

```cpp
double m_left;
```


### variable m_top

```cpp
double m_top;
```


### variable m_right

```cpp
double m_right;
```


### variable m_bottom

```cpp
double m_bottom;
```


### variable m_pw

```cpp
double m_pw;
```


### variable m_ph

```cpp
double m_ph;
```


### variable m_scale

```cpp
double m_scale;
```


### variable m_dirty

```cpp
bool m_dirty;
```


### variable m_blks

```cpp
CRDVBlk ** m_blks;
```


### variable m_blks_cnt

```cpp
int m_blks_cnt;
```


### variable m_blks_zoom

```cpp
CRDVBlk ** m_blks_zoom;
```


### variable m_blks_zoom_cnt

```cpp
int m_blks_zoom_cnt;
```


### variable m_pno

```cpp
TextBlock ^ m_pno;
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100