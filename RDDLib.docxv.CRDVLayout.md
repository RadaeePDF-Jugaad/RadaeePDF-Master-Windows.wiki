---
title: RDDLib.docxv.CRDVLayout

---

# RDDLib::docxv::CRDVLayout






`#include <RDDOCXVLayout.h>`

Inherited by [RDDLib::docxv::CRDVLayoutDual](RDDLib.docxv.CRDVLayoutVert)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayout](classRDDLib.docxv.CRDVLayout#function-crdvlayout)**() |
| virtual | **[~CRDVLayout](classRDDLib.docxv.CRDVLayout#function-~crdvlayout)**() |
| void | **[vOpen](RDDLib.docxv.IVCallback) ^ callback, int page_gap) |
| void | **[vClose](classRDDLib.docxv.CRDVLayout#function-vclose)**() |
| virtual void | **[vLayout](classRDDLib.docxv.CRDVLayout#function-vlayout)**(double scale) =0 |
| virtual int | **[vGetPage](classRDDLib.docxv.CRDVLayout#function-vgetpage)**(double vx, double vy) =0 |
| void | **[vSetPos](RDDLib.docxv.DOCXPos) & pos) |
| void | **[vGotoPage](classRDDLib.docxv.CRDVLayout#function-vgotopage)**(int pageno) |
| [DOCXPos](RDDLib.docxv.DOCXPos) | **[vGetPos](classRDDLib.docxv.CRDVLayout#function-vgetpos)**(double vx, double vy) |
| void | **[vResize](classRDDLib.docxv.CRDVLayout#function-vresize)**(double cx, double cy) |
| void | **[vZoomStart](classRDDLib.docxv.CRDVLayout#function-vzoomstart)**() |
| void | **[vZoomConfirm](classRDDLib.docxv.CRDVLayout#function-vzoomconfirm)**() |
| void | **[vZoomSet](classRDDLib.docxv.CRDVLayout#function-vzoomset)**(double zoom) |
| virtual void | **[vDraw](classRDDLib.docxv.CRDVLayout#function-vdraw)**() |
| void | **[vDrawFind](classRDDLib.docxv.CRDVLayout#function-vdrawfind)**(double offx, double offy) |
| double | **[vGetX](classRDDLib.docxv.CRDVLayout#function-vgetx)**() |
| void | **[vSetX](classRDDLib.docxv.CRDVLayout#function-vsetx)**(double x) |
| double | **[vGetY](classRDDLib.docxv.CRDVLayout#function-vgety)**() |
| void | **[vSetY](classRDDLib.docxv.CRDVLayout#function-vsety)**(double y) |
| bool | **[vGetAutoFit](classRDDLib.docxv.CRDVLayout#function-vgetautofit)**() |
| void | **[vSetAutoFit](classRDDLib.docxv.CRDVLayout#function-vsetautofit)**(bool val) |
| double | **[vGetScale](classRDDLib.docxv.CRDVLayout#function-vgetscale)**() |
| [CRDVPage](RDDLib.docxv.CRDVPage) * | **[vGetPage](classRDDLib.docxv.CRDVLayout#function-vgetpage)**(int pageno) |
| void | **[vFindStart](classRDDLib.docxv.CRDVLayout#function-vfindstart)**(String ^ key, bool match_case, bool whole_word) |
| void | **[vFindGoto](classRDDLib.docxv.CRDVLayout#function-vfindgoto)**() |
| int | **[vFind](classRDDLib.docxv.CRDVLayout#function-vfind)**(int dir) |
| void | **[vFindEnd](classRDDLib.docxv.CRDVLayout#function-vfindend)**() |
| bool | **[vHasFind](classRDDLib.docxv.CRDVLayout#function-vhasfind)**() |
| double | **[vGetLayW](classRDDLib.docxv.CRDVLayout#function-vgetlayw)**() |
| double | **[vGetLayH](classRDDLib.docxv.CRDVLayout#function-vgetlayh)**() |
| double | **[vGetVW](classRDDLib.docxv.CRDVLayout#function-vgetvw)**() |
| double | **[vGetVH](classRDDLib.docxv.CRDVLayout#function-vgetvh)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| virtual void | **[v_flush_range](classRDDLib.docxv.CRDVLayout#function-v-flush-range)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [IVCallback](RDDLib.docxv.IVCallback) | **[m_callback](classRDDLib.docxv.CRDVLayout#variable-m-callback)**  |
| DOCXDoc | **[m_doc](classRDDLib.docxv.CRDVLayout#variable-m-doc)**  |
| [CRDVPage](RDDLib.docxv.CRDVPage) * | **[m_pages](classRDDLib.docxv.CRDVLayout#variable-m-pages)**  |
| [CRDVFinder](RDDLib.docxv.CRDVFinder) | **[m_finder](classRDDLib.docxv.CRDVLayout#variable-m-finder)**  |
| int | **[m_pages_cnt](classRDDLib.docxv.CRDVLayout#variable-m-pages-cnt)**  |
| int | **[m_page_gap](classRDDLib.docxv.CRDVLayout#variable-m-page-gap)**  |
| double | **[m_scale](classRDDLib.docxv.CRDVLayout#variable-m-scale)**  |
| double | **[m_vx](classRDDLib.docxv.CRDVLayout#variable-m-vx)**  |
| double | **[m_vy](classRDDLib.docxv.CRDVLayout#variable-m-vy)**  |
| double | **[m_vw](classRDDLib.docxv.CRDVLayout#variable-m-vw)**  |
| double | **[m_vh](classRDDLib.docxv.CRDVLayout#variable-m-vh)**  |
| double | **[m_layw](classRDDLib.docxv.CRDVLayout#variable-m-layw)**  |
| double | **[m_layh](classRDDLib.docxv.CRDVLayout#variable-m-layh)**  |
| int | **[m_pageno1](classRDDLib.docxv.CRDVLayout#variable-m-pageno1)**  |
| int | **[m_pageno2](classRDDLib.docxv.CRDVLayout#variable-m-pageno2)**  |
| double | **[m_dpi](classRDDLib.docxv.CRDVLayout#variable-m-dpi)**  |
| bool | **[m_auto_fit](classRDDLib.docxv.CRDVLayout#variable-m-auto-fit)**  |
| bool | **[m_closing](classRDDLib.docxv.CRDVLayout#variable-m-closing)**  |
| [CRDVThread](RDDLib.docxv.CRDVThread) | **[m_thread](classRDDLib.docxv.CRDVLayout#variable-m-thread)**  |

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
    DOCXDoc ^ doc,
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


**Reimplemented by**: [RDDLib::docxv::CRDVLayoutDual::vLayout](classRDDLib.docxv.CRDVLayoutDual#function-vlayout), [RDDLib::docxv::CRDVLayoutDualH::vLayout](classRDDLib.docxv.CRDVLayoutDualH#function-vlayout), [RDDLib::docxv::CRDVLayoutHorz::vLayout](classRDDLib.docxv.CRDVLayoutHorz#function-vlayout), [RDDLib::docxv::CRDVLayoutThumb::vLayout](classRDDLib.docxv.CRDVLayoutThumb#function-vlayout), [RDDLib::docxv::CRDVLayoutVert::vLayout](classRDDLib.docxv.CRDVLayoutVert#function-vlayout)


### function vGetPage

```cpp
virtual int vGetPage(
    double vx,
    double vy
) =0
```


**Reimplemented by**: [RDDLib::docxv::CRDVLayoutDual::vGetPage](classRDDLib.docxv.CRDVLayoutDual#function-vgetpage), [RDDLib::docxv::CRDVLayoutDualH::vGetPage](classRDDLib.docxv.CRDVLayoutDualH#function-vgetpage), [RDDLib::docxv::CRDVLayoutHorz::vGetPage](classRDDLib.docxv.CRDVLayoutHorz#function-vgetpage), [RDDLib::docxv::CRDVLayoutThumb::vGetPage](classRDDLib.docxv.CRDVLayoutThumb#function-vgetpage), [RDDLib::docxv::CRDVLayoutVert::vGetPage](classRDDLib.docxv.CRDVLayoutVert#function-vgetpage)


### function vSetPos

```cpp
inline void vSetPos(
    double vx,
    double vy,
    const DOCXPos & pos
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
inline DOCXPos vGetPos(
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


**Reimplemented by**: [RDDLib::docxv::CRDVLayoutThumb::vDraw](classRDDLib.docxv.CRDVLayoutThumb#function-vdraw)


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


**Reimplemented by**: [RDDLib::docxv::CRDVLayoutThumb::v_flush_range](classRDDLib.docxv.CRDVLayoutThumb#function-v-flush-range)


## Protected Attributes Documentation

### variable m_callback

```cpp
IVCallback m_callback;
```


### variable m_doc

```cpp
DOCXDoc m_doc;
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