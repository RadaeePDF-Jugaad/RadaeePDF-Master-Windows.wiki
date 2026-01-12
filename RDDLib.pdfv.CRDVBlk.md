---
title: RDDLib.pdfv.CRDVBlk
summary: inner class 

---

# RDDLib::pdfv::CRDVBlk



inner class 


`#include <RDPDFVBlk.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVBlk](classRDDLib.pdfv.CRDVBlk#function-crdvblk)**(PDFDoc^ doc, int pageno, double scale, int x, int y, int w, int h, double ph) |
| | **[CRDVBlk](classRDDLib.pdfv.CRDVBlk#function-crdvblk)**(const CRDVBlk * src) |
| | **[~CRDVBlk](classRDDLib.pdfv.CRDVBlk#function-~crdvblk)**() |
| void | **[bk_render](classRDDLib.pdfv.CRDVBlk#function-bk-render)**() |
| bool | **[ui_start](classRDDLib.pdfv.CRDVBlk#function-ui-start)**() |
| bool | **[ui_end](RDDLib.pdfv.IVCallback)^ canvas) |
| void | **[ui_cancel](RDDLib.pdfv.IVCallback)^ canvas) |
| bool | **[ui_is_cancel](classRDDLib.pdfv.CRDVBlk#function-ui-is-cancel)**() |
| void | **[ui_draw](RDDLib.pdfv.IVCallback)^ canvas, double orgx, double orgy) |
| void | **[ui_draw](RDDLib.pdfv.IVCallback)^ canvas, int orgx, int orgy) |
| bool | **[isCross](classRDDLib.pdfv.CRDVBlk#function-iscross)**(double left, double top, double right, double bottom) |
| bool | **[isRender](classRDDLib.pdfv.CRDVBlk#function-isrender)**() |
| bool | **[isFinished](classRDDLib.pdfv.CRDVBlk#function-isfinished)**() |
| double | **[GetX](classRDDLib.pdfv.CRDVBlk#function-getx)**() |
| double | **[GetY](classRDDLib.pdfv.CRDVBlk#function-gety)**() |
| double | **[GetRight](classRDDLib.pdfv.CRDVBlk#function-getright)**() |
| double | **[GetBottom](classRDDLib.pdfv.CRDVBlk#function-getbottom)**() |
| double | **[GetW](classRDDLib.pdfv.CRDVBlk#function-getw)**() |
| double | **[GetH](classRDDLib.pdfv.CRDVBlk#function-geth)**() |
| int | **[GetPageNo](classRDDLib.pdfv.CRDVBlk#function-getpageno)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[m_x](classRDDLib.pdfv.CRDVBlk#variable-m-x)**  |
| int | **[m_y](classRDDLib.pdfv.CRDVBlk#variable-m-y)**  |
| int | **[m_w](classRDDLib.pdfv.CRDVBlk#variable-m-w)**  |
| int | **[m_h](classRDDLib.pdfv.CRDVBlk#variable-m-h)**  |
| double | **[m_ph](classRDDLib.pdfv.CRDVBlk#variable-m-ph)**  |
| int | **[m_status](classRDDLib.pdfv.CRDVBlk#variable-m-status)**  |
| int | **[m_pageno](classRDDLib.pdfv.CRDVBlk#variable-m-pageno)**  |
| double | **[m_scale](classRDDLib.pdfv.CRDVBlk#variable-m-scale)**  |
| [PDF_DOC](UWPCom.h#typedef-pdf-doc) | **[m_doc](classRDDLib.pdfv.CRDVBlk#variable-m-doc)**  |
| [PDF_PAGE](UWPPDF.h#typedef-pdf-page) | **[m_page](classRDDLib.pdfv.CRDVBlk#variable-m-page)**  |
| [PDF_DIB](UWPCom.h#typedef-pdf-dib) | **[m_dib](classRDDLib.pdfv.CRDVBlk#variable-m-dib)**  |
| Image | **[m_img](classRDDLib.pdfv.CRDVBlk#variable-m-img)**  |
| WriteableBitmap | **[m_bmp](classRDDLib.pdfv.CRDVBlk#variable-m-bmp)**  |
| bool | **[m_attached](classRDDLib.pdfv.CRDVBlk#variable-m-attached)**  |
| RDBmp | **[m_def_bmp](classRDDLib.pdfv.CRDVBlk#variable-m-def-bmp)**  |
| int | **[m_cell_size](classRDDLib.pdfv.CRDVBlk#variable-m-cell-size)**  |

## Public Functions Documentation

### function CRDVBlk

```cpp
inline CRDVBlk(
    PDFDoc^ doc,
    int pageno,
    double scale,
    int x,
    int y,
    int w,
    int h,
    double ph
)
```


### function CRDVBlk

```cpp
inline CRDVBlk(
    const CRDVBlk * src
)
```


### function ~CRDVBlk

```cpp
inline ~CRDVBlk()
```


### function bk_render

```cpp
inline void bk_render()
```


### function ui_start

```cpp
inline bool ui_start()
```


### function ui_end

```cpp
inline bool ui_end(
    IVCallback^ canvas
)
```


### function ui_cancel

```cpp
inline void ui_cancel(
    IVCallback^ canvas
)
```


### function ui_is_cancel

```cpp
inline bool ui_is_cancel()
```


### function ui_draw

```cpp
inline void ui_draw(
    IVCallback^ canvas,
    double orgx,
    double orgy
)
```


### function ui_draw

```cpp
inline void ui_draw(
    IVCallback^ canvas,
    int orgx,
    int orgy
)
```


### function isCross

```cpp
inline bool isCross(
    double left,
    double top,
    double right,
    double bottom
)
```


### function isRender

```cpp
inline bool isRender()
```


### function isFinished

```cpp
inline bool isFinished()
```


### function GetX

```cpp
inline double GetX()
```


### function GetY

```cpp
inline double GetY()
```


### function GetRight

```cpp
inline double GetRight()
```


### function GetBottom

```cpp
inline double GetBottom()
```


### function GetW

```cpp
inline double GetW()
```


### function GetH

```cpp
inline double GetH()
```


### function GetPageNo

```cpp
inline int GetPageNo()
```


## Public Attributes Documentation

### variable m_x

```cpp
int m_x;
```


### variable m_y

```cpp
int m_y;
```


### variable m_w

```cpp
int m_w;
```


### variable m_h

```cpp
int m_h;
```


### variable m_ph

```cpp
double m_ph;
```


### variable m_status

```cpp
int m_status;
```


### variable m_pageno

```cpp
int m_pageno;
```


### variable m_scale

```cpp
double m_scale;
```


### variable m_doc

```cpp
PDF_DOC m_doc;
```


### variable m_page

```cpp
PDF_PAGE m_page;
```


### variable m_dib

```cpp
PDF_DIB m_dib;
```


### variable m_img

```cpp
Image m_img;
```


### variable m_bmp

```cpp
WriteableBitmap m_bmp;
```


### variable m_attached

```cpp
bool m_attached;
```


### variable m_def_bmp

```cpp
static RDBmp m_def_bmp = nullptr;
```


### variable m_cell_size

```cpp
static int m_cell_size = 0;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100