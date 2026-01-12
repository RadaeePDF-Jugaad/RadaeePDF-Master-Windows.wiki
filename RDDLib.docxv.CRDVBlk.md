---
title: RDDLib.docxv.CRDVBlk

---

# RDDLib::docxv::CRDVBlk






`#include <RDDOCXVBlk.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVBlk](RDDLib.docxv.CRDVBlk#function-crdvblk)**([DOCXDoc](RDDLib.docx.DOCXDoc)^ doc, int pageno, double scale, int x, int y, int w, int h, double ph) |
| | **[CRDVBlk](RDDLib.docxv.CRDVBlk#function-crdvblk)**(const CRDVBlk * src) |
| | **[~CRDVBlk](RDDLib.docxv.CRDVBlk#function-~crdvblk)**() |
| void | **[bk_render](RDDLib.docxv.CRDVBlk#function-bk-render)**() |
| bool | **[ui_start](RDDLib.docxv.CRDVBlk#function-ui-start)**() |
| bool | **[ui_end](RDDLib.docxv.CRDVBlk#function-ui-end)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas) |
| void | **[ui_cancel](RDDLib.docxv.CRDVBlk#function-ui-cancel)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas) |
| bool | **[ui_is_cancel](RDDLib.docxv.CRDVBlk#function-ui-is-cancel)**() |
| void | **[ui_draw](RDDLib.docxv.CRDVBlk#function-ui-draw)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas, double orgx, double orgy) |
| void | **[ui_draw](RDDLib.docxv.CRDVBlk#function-ui-draw)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas, int orgx, int orgy) |
| bool | **[isCross](RDDLib.docxv.CRDVBlk#function-iscross)**(double left, double top, double right, double bottom) |
| bool | **[isRender](RDDLib.docxv.CRDVBlk#function-isrender)**() |
| bool | **[isFinished](RDDLib.docxv.CRDVBlk#function-isfinished)**() |
| double | **[GetX](RDDLib.docxv.CRDVBlk#function-getx)**() |
| double | **[GetY](RDDLib.docxv.CRDVBlk#function-gety)**() |
| double | **[GetRight](RDDLib.docxv.CRDVBlk#function-getright)**() |
| double | **[GetBottom](RDDLib.docxv.CRDVBlk#function-getbottom)**() |
| double | **[GetW](RDDLib.docxv.CRDVBlk#function-getw)**() |
| double | **[GetH](RDDLib.docxv.CRDVBlk#function-geth)**() |
| int | **[GetPageNo](RDDLib.docxv.CRDVBlk#function-getpageno)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[m_x](RDDLib.docxv.CRDVBlk#variable-m-x)**  |
| int | **[m_y](RDDLib.docxv.CRDVBlk#variable-m-y)**  |
| int | **[m_w](RDDLib.docxv.CRDVBlk#variable-m-w)**  |
| int | **[m_h](RDDLib.docxv.CRDVBlk#variable-m-h)**  |
| double | **[m_ph](RDDLib.docxv.CRDVBlk#variable-m-ph)**  |
| int | **[m_status](RDDLib.docxv.CRDVBlk#variable-m-status)**  |
| int | **[m_pageno](RDDLib.docxv.CRDVBlk#variable-m-pageno)**  |
| double | **[m_scale](RDDLib.docxv.CRDVBlk#variable-m-scale)**  |
| [DOCX_DOC](UWPDOCX.h#typedef-docx-doc) | **[m_doc](RDDLib.docxv.CRDVBlk#variable-m-doc)**  |
| [DOCX_PAGE](UWPDOCX.h#typedef-docx-page) | **[m_page](RDDLib.docxv.CRDVBlk#variable-m-page)**  |
| [PDF_DIB](UWPCom.h#typedef-pdf-dib) | **[m_dib](RDDLib.docxv.CRDVBlk#variable-m-dib)**  |
| Image ^ | **[m_img](RDDLib.docxv.CRDVBlk#variable-m-img)**  |
| WriteableBitmap ^ | **[m_bmp](RDDLib.docxv.CRDVBlk#variable-m-bmp)**  |
| bool | **[m_attached](RDDLib.docxv.CRDVBlk#variable-m-attached)**  |
| [RDBmp](RDDLib.comm.RDBmp) ^ | **[m_def_bmp](RDDLib.docxv.CRDVBlk#variable-m-def-bmp)**  |
| int | **[m_cell_size](RDDLib.docxv.CRDVBlk#variable-m-cell-size)**  |

## Public Functions Documentation

### function CRDVBlk

```cpp
inline CRDVBlk(
    DOCXDoc^ doc,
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
DOCX_DOC m_doc;
```


### variable m_page

```cpp
DOCX_PAGE m_page;
```


### variable m_dib

```cpp
PDF_DIB m_dib;
```


### variable m_img

```cpp
Image ^ m_img;
```


### variable m_bmp

```cpp
WriteableBitmap ^ m_bmp;
```


### variable m_attached

```cpp
bool m_attached;
```


### variable m_def_bmp

```cpp
static RDBmp ^ m_def_bmp = nullptr;
```


### variable m_cell_size

```cpp
static int m_cell_size = 0;
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100