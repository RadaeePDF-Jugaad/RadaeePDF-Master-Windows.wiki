---
title: RDDLib.pdfv.CRDVLayout
summary: inner class 

---

# RDDLib::pdfv::CRDVLayout



inner class 


`#include <RDPDFVLayout.h>`

Inherited by [RDDLib::pdfv::CRDVLayoutDual](RDDLib.pdfv.CRDVLayoutVert)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayout](classRDDLib.pdfv.CRDVLayout#function-crdvlayout)**() |
| virtual | **[~CRDVLayout](classRDDLib.pdfv.CRDVLayout#function-~crdvlayout)**() |
| void | **[vOpen](RDDLib.pdfv.IVCallback) ^ callback, int page_gap) |
| void | **[vClose](classRDDLib.pdfv.CRDVLayout#function-vclose)**() |
| virtual void | **[vLayout](classRDDLib.pdfv.CRDVLayout#function-vlayout)**(double scale) =0 |
| virtual int | **[vGetPage](classRDDLib.pdfv.CRDVLayout#function-vgetpage)**(double vx, double vy) =0 |
| void | **[vSetPos](RDDLib.pdfv.PDFPos) & pos) |
| void | **[vGotoPage](classRDDLib.pdfv.CRDVLayout#function-vgotopage)**(int pageno) |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[vGetPos](classRDDLib.pdfv.CRDVLayout#function-vgetpos)**(double vx, double vy) |
| void | **[vResize](classRDDLib.pdfv.CRDVLayout#function-vresize)**(double cx, double cy) |
| void | **[vZoomStart](classRDDLib.pdfv.CRDVLayout#function-vzoomstart)**() |
| void | **[vZoomConfirm](classRDDLib.pdfv.CRDVLayout#function-vzoomconfirm)**() |
| void | **[vZoomSet](classRDDLib.pdfv.CRDVLayout#function-vzoomset)**(double zoom) |
| virtual void | **[vDraw](classRDDLib.pdfv.CRDVLayout#function-vdraw)**() |
| void | **[vDrawFind](classRDDLib.pdfv.CRDVLayout#function-vdrawfind)**(double offx, double offy) |
| double | **[vGetX](classRDDLib.pdfv.CRDVLayout#function-vgetx)**() |
| void | **[vSetX](classRDDLib.pdfv.CRDVLayout#function-vsetx)**(double x) |
| double | **[vGetY](classRDDLib.pdfv.CRDVLayout#function-vgety)**() |
| void | **[vSetY](classRDDLib.pdfv.CRDVLayout#function-vsety)**(double y) |
| bool | **[vGetAutoFit](classRDDLib.pdfv.CRDVLayout#function-vgetautofit)**() |
| void | **[vSetAutoFit](classRDDLib.pdfv.CRDVLayout#function-vsetautofit)**(bool val) |
| double | **[vGetScale](classRDDLib.pdfv.CRDVLayout#function-vgetscale)**() |
| [CRDVPage](RDDLib.pdfv.CRDVPage) * | **[vGetPage](classRDDLib.pdfv.CRDVLayout#function-vgetpage)**(int pageno) |
| void | **[vFindStart](classRDDLib.pdfv.CRDVLayout#function-vfindstart)**(String ^ key, bool match_case, bool whole_word) |
| void | **[vFindGoto](classRDDLib.pdfv.CRDVLayout#function-vfindgoto)**() |
| int | **[vFind](classRDDLib.pdfv.CRDVLayout#function-vfind)**(int dir) |
| void | **[vFindEnd](classRDDLib.pdfv.CRDVLayout#function-vfindend)**() |
| bool | **[vHasFind](classRDDLib.pdfv.CRDVLayout#function-vhasfind)**() |
| double | **[vGetLayW](classRDDLib.pdfv.CRDVLayout#function-vgetlayw)**() |
| double | **[vGetLayH](classRDDLib.pdfv.CRDVLayout#function-vgetlayh)**() |
| double | **[vGetVW](classRDDLib.pdfv.CRDVLayout#function-vgetvw)**() |
| double | **[vGetVH](classRDDLib.pdfv.CRDVLayout#function-vgetvh)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| virtual void | **[v_flush_range](classRDDLib.pdfv.CRDVLayout#function-v-flush-range)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [IVCallback](RDDLib.pdfv.IVCallback) | **[m_callback](classRDDLib.pdfv.CRDVLayout#variable-m-callback)**  |
| PDFDoc | **[m_doc](classRDDLib.pdfv.CRDVLayout#variable-m-doc)**  |
| [CRDVPage](RDDLib.pdfv.CRDVPage) * | **[m_pages](classRDDLib.pdfv.CRDVLayout#variable-m-pages)**  |
| [CRDVFinder](RDDLib.pdfv.CRDVFinder) | **[m_finder](classRDDLib.pdfv.CRDVLayout#variable-m-finder)**  |
| int | **[m_pages_cnt](classRDDLib.pdfv.CRDVLayout#variable-m-pages-cnt)**  |
| int | **[m_page_gap](classRDDLib.pdfv.CRDVLayout#variable-m-page-gap)**  |
| double | **[m_scale](classRDDLib.pdfv.CRDVLayout#variable-m-scale)**  |
| double | **[m_vx](classRDDLib.pdfv.CRDVLayout#variable-m-vx)**  |
| double | **[m_vy](classRDDLib.pdfv.CRDVLayout#variable-m-vy)**  |
| double | **[m_vw](classRDDLib.pdfv.CRDVLayout#variable-m-vw)**  |
| double | **[m_vh](classRDDLib.pdfv.CRDVLayout#variable-m-vh)**  |
| double | **[m_layw](classRDDLib.pdfv.CRDVLayout#variable-m-layw)**  |
| double | **[m_layh](classRDDLib.pdfv.CRDVLayout#variable-m-layh)**  |
| int | **[m_pageno1](classRDDLib.pdfv.CRDVLayout#variable-m-pageno1)**  |
| int | **[m_pageno2](classRDDLib.pdfv.CRDVLayout#variable-m-pageno2)**  |
| double | **[m_dpi](classRDDLib.pdfv.CRDVLayout#variable-m-dpi)**  |
| bool | **[m_auto_fit](classRDDLib.pdfv.CRDVLayout#variable-m-auto-fit)**  |
| bool | **[m_closing](classRDDLib.pdfv.CRDVLayout#variable-m-closing)**  |
| [CRDVThread](RDDLib.pdfv.CRDVThread) | **[m_thread](classRDDLib.pdfv.CRDVLayout#variable-m-thread)**  |

## Public Functions Documentation

### function CRDVLayout

```cpp
inline CRDVLayout()
```


### function ~CRDVLayout

```cpp
inline virtual ~CRDVLayout()
```


### function vOpen

```cpp
inline void vOpen(
    PDFDoc ^ doc,
    IVCallback ^ callback,
    int page_gap
)
```


### function vClose

```cpp
inline void vClose()
```


### function vLayout

```cpp
virtual void vLayout(
    double scale
) =0
```


**Reimplemented by**: [RDDLib::pdfv::CRDVLayoutDual::vLayout](classRDDLib.pdfv.CRDVLayoutDual#function-vlayout), [RDDLib::pdfv::CRDVLayoutDualH::vLayout](classRDDLib.pdfv.CRDVLayoutDualH#function-vlayout), [RDDLib::pdfv::CRDVLayoutHorz::vLayout](classRDDLib.pdfv.CRDVLayoutHorz#function-vlayout), [RDDLib::pdfv::CRDVLayoutThumbH::vLayout](classRDDLib.pdfv.CRDVLayoutThumbH#function-vlayout), [RDDLib::pdfv::CRDVLayoutThumbV::vLayout](classRDDLib.pdfv.CRDVLayoutThumbV#function-vlayout), [RDDLib::pdfv::CRDVLayoutVert::vLayout](classRDDLib.pdfv.CRDVLayoutVert#function-vlayout)


### function vGetPage

```cpp
virtual int vGetPage(
    double vx,
    double vy
) =0
```


**Reimplemented by**: [RDDLib::pdfv::CRDVLayoutDual::vGetPage](classRDDLib.pdfv.CRDVLayoutDual#function-vgetpage), [RDDLib::pdfv::CRDVLayoutDualH::vGetPage](classRDDLib.pdfv.CRDVLayoutDualH#function-vgetpage), [RDDLib::pdfv::CRDVLayoutHorz::vGetPage](classRDDLib.pdfv.CRDVLayoutHorz#function-vgetpage), [RDDLib::pdfv::CRDVLayoutThumbH::vGetPage](classRDDLib.pdfv.CRDVLayoutThumbH#function-vgetpage), [RDDLib::pdfv::CRDVLayoutThumbV::vGetPage](classRDDLib.pdfv.CRDVLayoutThumbV#function-vgetpage), [RDDLib::pdfv::CRDVLayoutVert::vGetPage](classRDDLib.pdfv.CRDVLayoutVert#function-vgetpage)


### function vSetPos

```cpp
inline void vSetPos(
    double vx,
    double vy,
    const PDFPos & pos
)
```


### function vGotoPage

```cpp
inline void vGotoPage(
    int pageno
)
```


### function vGetPos

```cpp
inline PDFPos vGetPos(
    double vx,
    double vy
)
```


### function vResize

```cpp
inline void vResize(
    double cx,
    double cy
)
```


### function vZoomStart

```cpp
inline void vZoomStart()
```


### function vZoomConfirm

```cpp
inline void vZoomConfirm()
```


### function vZoomSet

```cpp
inline void vZoomSet(
    double zoom
)
```


### function vDraw

```cpp
inline virtual void vDraw()
```


**Reimplemented by**: [RDDLib::pdfv::CRDVLayoutThumbH::vDraw](classRDDLib.pdfv.CRDVLayoutThumbH#function-vdraw), [RDDLib::pdfv::CRDVLayoutThumbV::vDraw](classRDDLib.pdfv.CRDVLayoutThumbV#function-vdraw)


### function vDrawFind

```cpp
inline void vDrawFind(
    double offx,
    double offy
)
```


### function vGetX

```cpp
inline double vGetX()
```


### function vSetX

```cpp
inline void vSetX(
    double x
)
```


### function vGetY

```cpp
inline double vGetY()
```


### function vSetY

```cpp
inline void vSetY(
    double y
)
```


### function vGetAutoFit

```cpp
inline bool vGetAutoFit()
```


### function vSetAutoFit

```cpp
inline void vSetAutoFit(
    bool val
)
```


### function vGetScale

```cpp
inline double vGetScale()
```


### function vGetPage

```cpp
inline CRDVPage * vGetPage(
    int pageno
)
```


### function vFindStart

```cpp
inline void vFindStart(
    String ^ key,
    bool match_case,
    bool whole_word
)
```


### function vFindGoto

```cpp
inline void vFindGoto()
```


### function vFind

```cpp
inline int vFind(
    int dir
)
```


### function vFindEnd

```cpp
inline void vFindEnd()
```


### function vHasFind

```cpp
inline bool vHasFind()
```


### function vGetLayW

```cpp
inline double vGetLayW()
```


### function vGetLayH

```cpp
inline double vGetLayH()
```


### function vGetVW

```cpp
inline double vGetVW()
```


### function vGetVH

```cpp
inline double vGetVH()
```


## Protected Functions Documentation

### function v_flush_range

```cpp
inline virtual void v_flush_range()
```


**Reimplemented by**: [RDDLib::pdfv::CRDVLayoutThumbH::v_flush_range](classRDDLib.pdfv.CRDVLayoutThumbH#function-v-flush-range), [RDDLib::pdfv::CRDVLayoutThumbV::v_flush_range](classRDDLib.pdfv.CRDVLayoutThumbV#function-v-flush-range)


## Protected Attributes Documentation

### variable m_callback

```cpp
IVCallback m_callback;
```


### variable m_doc

```cpp
PDFDoc m_doc;
```


### variable m_pages

```cpp
CRDVPage * m_pages;
```


### variable m_finder

```cpp
CRDVFinder m_finder;
```


### variable m_pages_cnt

```cpp
int m_pages_cnt;
```


### variable m_page_gap

```cpp
int m_page_gap;
```


### variable m_scale

```cpp
double m_scale;
```


### variable m_vx

```cpp
double m_vx;
```


### variable m_vy

```cpp
double m_vy;
```


### variable m_vw

```cpp
double m_vw;
```


### variable m_vh

```cpp
double m_vh;
```


### variable m_layw

```cpp
double m_layw;
```


### variable m_layh

```cpp
double m_layh;
```


### variable m_pageno1

```cpp
int m_pageno1;
```


### variable m_pageno2

```cpp
int m_pageno2;
```


### variable m_dpi

```cpp
double m_dpi;
```


### variable m_auto_fit

```cpp
bool m_auto_fit;
```


### variable m_closing

```cpp
bool m_closing;
```


### variable m_thread

```cpp
CRDVThread m_thread;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100