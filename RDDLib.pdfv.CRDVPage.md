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
| void | **[free_blks](Classes/classRDDLib.pdfv.CRDVPage.md#function-free-blks)**() |
| void | **[free_blks_zoom](Classes/classRDDLib.pdfv.CRDVPage.md#function-free-blks-zoom)**() |
| | **[CRDVPage](Classes/classRDDLib.pdfv.CRDVPage.md#function-crdvpage)**() |
| void | **[init](Classes/classRDDLib.pdfv.CRDVPage.md#function-init)**(PDFDoc ^ doc, int pageno) |
| void | **[ui_layout](Classes/classRDDLib.pdfv.CRDVPage.md#function-ui-layout)**(double x, double y, double scale) |
| void | **[ui_alloc](Classes/classRDDLib.pdfv.CRDVPage.md#function-ui-alloc)**() |
| void | **[ui_set_dirty](Classes/classRDDLib.pdfv.CRDVPage.md#function-ui-set-dirty)**() |
| void | **[ui_draw_pno](RDDLib.pdfv.IVCallback)^ canvas) |
| void | **[ui_end_pno](RDDLib.pdfv.IVCallback)^ canvas) |
| void | **[ui_draw](RDDLib.pdfv.CRDVThread) & thread, int orgx, int orgy, int w, int h) |
| void | **[ui_reset](RDDLib.pdfv.CRDVThread) & thread) |
| void | **[ui_end](RDDLib.pdfv.CRDVThread) & thread) |
| void | **[ui_end_zoom](RDDLib.pdfv.CRDVThread) & thread) |
| void | **[ui_zoom_start](RDDLib.pdfv.CRDVThread) & thread) |
| int | **[GetPageNo](Classes/classRDDLib.pdfv.CRDVPage.md#function-getpageno)**() |
| int | **[GetLeft](Classes/classRDDLib.pdfv.CRDVPage.md#function-getleft)**() |
| int | **[GetTop](Classes/classRDDLib.pdfv.CRDVPage.md#function-gettop)**() |
| int | **[GetRight](Classes/classRDDLib.pdfv.CRDVPage.md#function-getright)**() |
| int | **[GetBottom](Classes/classRDDLib.pdfv.CRDVPage.md#function-getbottom)**() |
| int | **[GetWidth](Classes/classRDDLib.pdfv.CRDVPage.md#function-getwidth)**() |
| int | **[GetHeight](Classes/classRDDLib.pdfv.CRDVPage.md#function-getheight)**() |
| double | **[GetPDFX](Classes/classRDDLib.pdfv.CRDVPage.md#function-getpdfx)**(double vx) |
| double | **[GetPDFY](Classes/classRDDLib.pdfv.CRDVPage.md#function-getpdfy)**(double vy) |
| double | **[ToPDFX](Classes/classRDDLib.pdfv.CRDVPage.md#function-topdfx)**(double x, double scrollx)<br>map x position in view to PDF coordinate  |
| double | **[ToPDFY](Classes/classRDDLib.pdfv.CRDVPage.md#function-topdfy)**(double y, double scrolly)<br>map y position in view to PDF coordinate  |
| double | **[ToDIBX](Classes/classRDDLib.pdfv.CRDVPage.md#function-todibx)**(double x)<br>map x to DIB coordinate  |
| double | **[ToDIBY](Classes/classRDDLib.pdfv.CRDVPage.md#function-todiby)**(double y)<br>map y to DIB coordinate  |
| double | **[GetVX](Classes/classRDDLib.pdfv.CRDVPage.md#function-getvx)**(double pdfx) |
| double | **[GetVY](Classes/classRDDLib.pdfv.CRDVPage.md#function-getvy)**(double pdfy) |
| double | **[GetScale](Classes/classRDDLib.pdfv.CRDVPage.md#function-getscale)**() |
| double | **[ToPDFSize](Classes/classRDDLib.pdfv.CRDVPage.md#function-topdfsize)**(double val) |
| RDMatrix | **[CreateInvertMatrix](Classes/classRDDLib.pdfv.CRDVPage.md#function-createinvertmatrix)**(double scrollx, double scrolly) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| PDFDoc | **[m_doc](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-doc)**  |
| int | **[m_pageno](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-pageno)**  |
| double | **[m_left](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-left)**  |
| double | **[m_top](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-top)**  |
| double | **[m_right](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-right)**  |
| double | **[m_bottom](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-bottom)**  |
| double | **[m_pw](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-pw)**  |
| double | **[m_ph](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-ph)**  |
| double | **[m_scale](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-scale)**  |
| bool | **[m_dirty](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-dirty)**  |
| [CRDVBlk](RDDLib.pdfv.CRDVBlk) ** | **[m_blks](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-blks)**  |
| int | **[m_blks_cnt](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-blks-cnt)**  |
| [CRDVBlk](RDDLib.pdfv.CRDVBlk) ** | **[m_blks_zoom](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-blks-zoom)**  |
| int | **[m_blks_zoom_cnt](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-blks-zoom-cnt)**  |
| TextBlock | **[m_pno](Classes/classRDDLib.pdfv.CRDVPage.md#variable-m-pno)**  |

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
inline RDMatrix CreateInvertMatrix(
    double scrollx,
    double scrolly
)
```


## Public Attributes Documentation

### variable m_doc

```cpp
PDFDoc m_doc;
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