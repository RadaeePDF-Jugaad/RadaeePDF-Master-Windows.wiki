---
title: RDDLib.docxv.CRDVPage

---

# RDDLib::docxv::CRDVPage






`#include <RDDOCXVPage.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[free_blks](classRDDLib.docxv.CRDVPage#function-free-blks)**() |
| void | **[free_blks_zoom](classRDDLib.docxv.CRDVPage#function-free-blks-zoom)**() |
| | **[CRDVPage](classRDDLib.docxv.CRDVPage#function-crdvpage)**() |
| void | **[init](classRDDLib.docxv.CRDVPage#function-init)**(DOCXDoc ^ doc, int pageno) |
| void | **[ui_layout](classRDDLib.docxv.CRDVPage#function-ui-layout)**(double x, double y, double scale) |
| void | **[ui_alloc](classRDDLib.docxv.CRDVPage#function-ui-alloc)**() |
| void | **[ui_set_dirty](classRDDLib.docxv.CRDVPage#function-ui-set-dirty)**() |
| void | **[ui_draw_pno](RDDLib.docxv.IVCallback)^ canvas) |
| void | **[ui_end_pno](RDDLib.docxv.IVCallback)^ canvas) |
| void | **[ui_draw](RDDLib.docxv.CRDVThread) & thread, int orgx, int orgy, int w, int h) |
| void | **[ui_reset](RDDLib.docxv.CRDVThread) & thread) |
| void | **[ui_end](RDDLib.docxv.CRDVThread) & thread) |
| void | **[ui_end_zoom](RDDLib.docxv.CRDVThread) & thread) |
| void | **[ui_zoom_start](RDDLib.docxv.CRDVThread) & thread) |
| int | **[GetPageNo](classRDDLib.docxv.CRDVPage#function-getpageno)**() |
| int | **[GetLeft](classRDDLib.docxv.CRDVPage#function-getleft)**() |
| int | **[GetTop](classRDDLib.docxv.CRDVPage#function-gettop)**() |
| int | **[GetRight](classRDDLib.docxv.CRDVPage#function-getright)**() |
| int | **[GetBottom](classRDDLib.docxv.CRDVPage#function-getbottom)**() |
| int | **[GetWidth](classRDDLib.docxv.CRDVPage#function-getwidth)**() |
| int | **[GetHeight](classRDDLib.docxv.CRDVPage#function-getheight)**() |
| double | **[GetPDFX](classRDDLib.docxv.CRDVPage#function-getpdfx)**(double vx) |
| double | **[GetPDFY](classRDDLib.docxv.CRDVPage#function-getpdfy)**(double vy) |
| double | **[ToPDFX](classRDDLib.docxv.CRDVPage#function-topdfx)**(double x, double scrollx)<br>map x position in view to PDF coordinate  |
| double | **[ToPDFY](classRDDLib.docxv.CRDVPage#function-topdfy)**(double y, double scrolly)<br>map y position in view to PDF coordinate  |
| double | **[ToDIBX](classRDDLib.docxv.CRDVPage#function-todibx)**(double x)<br>map x to DIB coordinate  |
| double | **[ToDIBY](classRDDLib.docxv.CRDVPage#function-todiby)**(double y)<br>map y to DIB coordinate  |
| double | **[GetVX](classRDDLib.docxv.CRDVPage#function-getvx)**(double pdfx) |
| double | **[GetVY](classRDDLib.docxv.CRDVPage#function-getvy)**(double pdfy) |
| double | **[GetScale](classRDDLib.docxv.CRDVPage#function-getscale)**() |
| double | **[ToPDFSize](classRDDLib.docxv.CRDVPage#function-topdfsize)**(double val) |
| RDMatrix | **[CreateInvertMatrix](classRDDLib.docxv.CRDVPage#function-createinvertmatrix)**(double scrollx, double scrolly) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| DOCXDoc | **[m_doc](classRDDLib.docxv.CRDVPage#variable-m-doc)**  |
| int | **[m_pageno](classRDDLib.docxv.CRDVPage#variable-m-pageno)**  |
| double | **[m_left](classRDDLib.docxv.CRDVPage#variable-m-left)**  |
| double | **[m_top](classRDDLib.docxv.CRDVPage#variable-m-top)**  |
| double | **[m_right](classRDDLib.docxv.CRDVPage#variable-m-right)**  |
| double | **[m_bottom](classRDDLib.docxv.CRDVPage#variable-m-bottom)**  |
| double | **[m_pw](classRDDLib.docxv.CRDVPage#variable-m-pw)**  |
| double | **[m_ph](classRDDLib.docxv.CRDVPage#variable-m-ph)**  |
| double | **[m_scale](classRDDLib.docxv.CRDVPage#variable-m-scale)**  |
| bool | **[m_dirty](classRDDLib.docxv.CRDVPage#variable-m-dirty)**  |
| [CRDVBlk](RDDLib.docxv.CRDVBlk) ** | **[m_blks](classRDDLib.docxv.CRDVPage#variable-m-blks)**  |
| int | **[m_blks_cnt](classRDDLib.docxv.CRDVPage#variable-m-blks-cnt)**  |
| [CRDVBlk](RDDLib.docxv.CRDVBlk) ** | **[m_blks_zoom](classRDDLib.docxv.CRDVPage#variable-m-blks-zoom)**  |
| int | **[m_blks_zoom_cnt](classRDDLib.docxv.CRDVPage#variable-m-blks-zoom-cnt)**  |
| TextBlock | **[m_pno](classRDDLib.docxv.CRDVPage#variable-m-pno)**  |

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
inline RDMatrix CreateInvertMatrix(
    double scrollx,
    double scrolly
)
```


## Public Attributes Documentation

### variable m_doc

```cpp
DOCXDoc m_doc;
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
TextBlock m_pno;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100