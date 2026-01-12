---
title: RDDLib.docxv.CRDVPage

---

# RDDLib::docxv::CRDVPage






`#include <RDDOCXVPage.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[free_blks](RDDLib.docxv.CRDVPage#function-free-blks)**() |
| void | **[free_blks_zoom](RDDLib.docxv.CRDVPage#function-free-blks-zoom)**() |
| | **[CRDVPage](RDDLib.docxv.CRDVPage#function-crdvpage)**() |
| void | **[init](RDDLib.docxv.CRDVPage#function-init)**([DOCXDoc](RDDLib.docx.DOCXDoc) ^ doc, int pageno) |
| void | **[ui_layout](RDDLib.docxv.CRDVPage#function-ui-layout)**(double x, double y, double scale) |
| void | **[ui_alloc](RDDLib.docxv.CRDVPage#function-ui-alloc)**() |
| void | **[ui_set_dirty](RDDLib.docxv.CRDVPage#function-ui-set-dirty)**() |
| void | **[ui_draw_pno](RDDLib.docxv.CRDVPage#function-ui-draw-pno)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas) |
| void | **[ui_end_pno](RDDLib.docxv.CRDVPage#function-ui-end-pno)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas) |
| void | **[ui_draw](RDDLib.docxv.CRDVPage#function-ui-draw)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas, [CRDVThread](RDDLib.docxv.CRDVThread) & thread, int orgx, int orgy, int w, int h) |
| void | **[ui_reset](RDDLib.docxv.CRDVPage#function-ui-reset)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas, [CRDVThread](RDDLib.docxv.CRDVThread) & thread) |
| void | **[ui_end](RDDLib.docxv.CRDVPage#function-ui-end)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas, [CRDVThread](RDDLib.docxv.CRDVThread) & thread) |
| void | **[ui_end_zoom](RDDLib.docxv.CRDVPage#function-ui-end-zoom)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas, [CRDVThread](RDDLib.docxv.CRDVThread) & thread) |
| void | **[ui_zoom_start](RDDLib.docxv.CRDVPage#function-ui-zoom-start)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas, [CRDVThread](RDDLib.docxv.CRDVThread) & thread) |
| int | **[GetPageNo](RDDLib.docxv.CRDVPage#function-getpageno)**() |
| int | **[GetLeft](RDDLib.docxv.CRDVPage#function-getleft)**() |
| int | **[GetTop](RDDLib.docxv.CRDVPage#function-gettop)**() |
| int | **[GetRight](RDDLib.docxv.CRDVPage#function-getright)**() |
| int | **[GetBottom](RDDLib.docxv.CRDVPage#function-getbottom)**() |
| int | **[GetWidth](RDDLib.docxv.CRDVPage#function-getwidth)**() |
| int | **[GetHeight](RDDLib.docxv.CRDVPage#function-getheight)**() |
| double | **[GetPDFX](RDDLib.docxv.CRDVPage#function-getpdfx)**(double vx) |
| double | **[GetPDFY](RDDLib.docxv.CRDVPage#function-getpdfy)**(double vy) |
| double | **[ToPDFX](RDDLib.docxv.CRDVPage#function-topdfx)**(double x, double scrollx)<br>map x position in view to PDF coordinate  |
| double | **[ToPDFY](RDDLib.docxv.CRDVPage#function-topdfy)**(double y, double scrolly)<br>map y position in view to PDF coordinate  |
| double | **[ToDIBX](RDDLib.docxv.CRDVPage#function-todibx)**(double x)<br>map x to DIB coordinate  |
| double | **[ToDIBY](RDDLib.docxv.CRDVPage#function-todiby)**(double y)<br>map y to DIB coordinate  |
| double | **[GetVX](RDDLib.docxv.CRDVPage#function-getvx)**(double pdfx) |
| double | **[GetVY](RDDLib.docxv.CRDVPage#function-getvy)**(double pdfy) |
| double | **[GetScale](RDDLib.docxv.CRDVPage#function-getscale)**() |
| double | **[ToPDFSize](RDDLib.docxv.CRDVPage#function-topdfsize)**(double val) |
| [RDMatrix](RDDLib.comm.RDMatrix) ^ | **[CreateInvertMatrix](RDDLib.docxv.CRDVPage#function-createinvertmatrix)**(double scrollx, double scrolly) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [DOCXDoc](RDDLib.docx.DOCXDoc) ^ | **[m_doc](RDDLib.docxv.CRDVPage#variable-m-doc)**  |
| int | **[m_pageno](RDDLib.docxv.CRDVPage#variable-m-pageno)**  |
| double | **[m_left](RDDLib.docxv.CRDVPage#variable-m-left)**  |
| double | **[m_top](RDDLib.docxv.CRDVPage#variable-m-top)**  |
| double | **[m_right](RDDLib.docxv.CRDVPage#variable-m-right)**  |
| double | **[m_bottom](RDDLib.docxv.CRDVPage#variable-m-bottom)**  |
| double | **[m_pw](RDDLib.docxv.CRDVPage#variable-m-pw)**  |
| double | **[m_ph](RDDLib.docxv.CRDVPage#variable-m-ph)**  |
| double | **[m_scale](RDDLib.docxv.CRDVPage#variable-m-scale)**  |
| bool | **[m_dirty](RDDLib.docxv.CRDVPage#variable-m-dirty)**  |
| [CRDVBlk](RDDLib.docxv.CRDVBlk) ** | **[m_blks](RDDLib.docxv.CRDVPage#variable-m-blks)**  |
| int | **[m_blks_cnt](RDDLib.docxv.CRDVPage#variable-m-blks-cnt)**  |
| [CRDVBlk](RDDLib.docxv.CRDVBlk) ** | **[m_blks_zoom](RDDLib.docxv.CRDVPage#variable-m-blks-zoom)**  |
| int | **[m_blks_zoom_cnt](RDDLib.docxv.CRDVPage#variable-m-blks-zoom-cnt)**  |
| TextBlock ^ | **[m_pno](RDDLib.docxv.CRDVPage#variable-m-pno)**  |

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
    DOCXDoc ^ doc,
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
DOCXDoc ^ m_doc;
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