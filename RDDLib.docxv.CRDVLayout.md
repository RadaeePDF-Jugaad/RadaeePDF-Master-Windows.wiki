---
title: RDDLib.docxv.CRDVLayout

---

# RDDLib::docxv::CRDVLayout






`#include <RDDOCXVLayout.h>`

Inherited by [RDDLib::docxv::CRDVLayoutDual](RDDLib.docxv.CRDVLayoutDual), [RDDLib::docxv::CRDVLayoutDualH](RDDLib.docxv.CRDVLayoutDualH), [RDDLib::docxv::CRDVLayoutHorz](RDDLib.docxv.CRDVLayoutHorz), [RDDLib::docxv::CRDVLayoutThumb](RDDLib.docxv.CRDVLayoutThumb), [RDDLib::docxv::CRDVLayoutVert](RDDLib.docxv.CRDVLayoutVert)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayout](RDDLib.docxv.CRDVLayout#function-crdvlayout)**() |
| virtual | **[~CRDVLayout](RDDLib.docxv.CRDVLayout#function-~crdvlayout)**() |
| void | **[vOpen](RDDLib.docxv.CRDVLayout#function-vopen)**([DOCXDoc](RDDLib.docx.DOCXDoc) ^ doc, [IVCallback](RDDLib.docxv.IVCallback) ^ callback, int page_gap) |
| void | **[vClose](RDDLib.docxv.CRDVLayout#function-vclose)**() |
| virtual void | **[vLayout](RDDLib.docxv.CRDVLayout#function-vlayout)**(double scale) =0 |
| virtual int | **[vGetPage](RDDLib.docxv.CRDVLayout#function-vgetpage)**(double vx, double vy) =0 |
| void | **[vSetPos](RDDLib.docxv.CRDVLayout#function-vsetpos)**(double vx, double vy, const [DOCXPos](RDDLib.docxv.DOCXPos) & pos) |
| void | **[vGotoPage](RDDLib.docxv.CRDVLayout#function-vgotopage)**(int pageno) |
| [DOCXPos](RDDLib.docxv.DOCXPos) | **[vGetPos](RDDLib.docxv.CRDVLayout#function-vgetpos)**(double vx, double vy) |
| void | **[vResize](RDDLib.docxv.CRDVLayout#function-vresize)**(double cx, double cy) |
| void | **[vZoomStart](RDDLib.docxv.CRDVLayout#function-vzoomstart)**() |
| void | **[vZoomConfirm](RDDLib.docxv.CRDVLayout#function-vzoomconfirm)**() |
| void | **[vZoomSet](RDDLib.docxv.CRDVLayout#function-vzoomset)**(double zoom) |
| virtual void | **[vDraw](RDDLib.docxv.CRDVLayout#function-vdraw)**() |
| void | **[vDrawFind](RDDLib.docxv.CRDVLayout#function-vdrawfind)**(double offx, double offy) |
| double | **[vGetX](RDDLib.docxv.CRDVLayout#function-vgetx)**() |
| void | **[vSetX](RDDLib.docxv.CRDVLayout#function-vsetx)**(double x) |
| double | **[vGetY](RDDLib.docxv.CRDVLayout#function-vgety)**() |
| void | **[vSetY](RDDLib.docxv.CRDVLayout#function-vsety)**(double y) |
| bool | **[vGetAutoFit](RDDLib.docxv.CRDVLayout#function-vgetautofit)**() |
| void | **[vSetAutoFit](RDDLib.docxv.CRDVLayout#function-vsetautofit)**(bool val) |
| double | **[vGetScale](RDDLib.docxv.CRDVLayout#function-vgetscale)**() |
| [CRDVPage](RDDLib.docxv.CRDVPage) * | **[vGetPage](RDDLib.docxv.CRDVLayout#function-vgetpage)**(int pageno) |
| void | **[vFindStart](RDDLib.docxv.CRDVLayout#function-vfindstart)**(String ^ key, bool match_case, bool whole_word) |
| void | **[vFindGoto](RDDLib.docxv.CRDVLayout#function-vfindgoto)**() |
| int | **[vFind](RDDLib.docxv.CRDVLayout#function-vfind)**(int dir) |
| void | **[vFindEnd](RDDLib.docxv.CRDVLayout#function-vfindend)**() |
| bool | **[vHasFind](RDDLib.docxv.CRDVLayout#function-vhasfind)**() |
| double | **[vGetLayW](RDDLib.docxv.CRDVLayout#function-vgetlayw)**() |
| double | **[vGetLayH](RDDLib.docxv.CRDVLayout#function-vgetlayh)**() |
| double | **[vGetVW](RDDLib.docxv.CRDVLayout#function-vgetvw)**() |
| double | **[vGetVH](RDDLib.docxv.CRDVLayout#function-vgetvh)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| virtual void | **[v_flush_range](RDDLib.docxv.CRDVLayout#function-v-flush-range)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [IVCallback](RDDLib.docxv.IVCallback) ^ | **[m_callback](RDDLib.docxv.CRDVLayout#variable-m-callback)**  |
| [DOCXDoc](RDDLib.docx.DOCXDoc) ^ | **[m_doc](RDDLib.docxv.CRDVLayout#variable-m-doc)**  |
| [CRDVPage](RDDLib.docxv.CRDVPage) * | **[m_pages](RDDLib.docxv.CRDVLayout#variable-m-pages)**  |
| [CRDVFinder](RDDLib.docxv.CRDVFinder) | **[m_finder](RDDLib.docxv.CRDVLayout#variable-m-finder)**  |
| int | **[m_pages_cnt](RDDLib.docxv.CRDVLayout#variable-m-pages-cnt)**  |
| int | **[m_page_gap](RDDLib.docxv.CRDVLayout#variable-m-page-gap)**  |
| double | **[m_scale](RDDLib.docxv.CRDVLayout#variable-m-scale)**  |
| double | **[m_vx](RDDLib.docxv.CRDVLayout#variable-m-vx)**  |
| double | **[m_vy](RDDLib.docxv.CRDVLayout#variable-m-vy)**  |
| double | **[m_vw](RDDLib.docxv.CRDVLayout#variable-m-vw)**  |
| double | **[m_vh](RDDLib.docxv.CRDVLayout#variable-m-vh)**  |
| double | **[m_layw](RDDLib.docxv.CRDVLayout#variable-m-layw)**  |
| double | **[m_layh](RDDLib.docxv.CRDVLayout#variable-m-layh)**  |
| int | **[m_pageno1](RDDLib.docxv.CRDVLayout#variable-m-pageno1)**  |
| int | **[m_pageno2](RDDLib.docxv.CRDVLayout#variable-m-pageno2)**  |
| double | **[m_dpi](RDDLib.docxv.CRDVLayout#variable-m-dpi)**  |
| bool | **[m_auto_fit](RDDLib.docxv.CRDVLayout#variable-m-auto-fit)**  |
| bool | **[m_closing](RDDLib.docxv.CRDVLayout#variable-m-closing)**  |
| [CRDVThread](RDDLib.docxv.CRDVThread) | **[m_thread](RDDLib.docxv.CRDVLayout#variable-m-thread)**  |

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


**Reimplemented by**: [RDDLib::docxv::CRDVLayoutDual::vLayout](RDDLib.docxv.CRDVLayoutDual#function-vlayout), [RDDLib::docxv::CRDVLayoutDualH::vLayout](RDDLib.docxv.CRDVLayoutDualH#function-vlayout), [RDDLib::docxv::CRDVLayoutHorz::vLayout](RDDLib.docxv.CRDVLayoutHorz#function-vlayout), [RDDLib::docxv::CRDVLayoutThumb::vLayout](RDDLib.docxv.CRDVLayoutThumb#function-vlayout), [RDDLib::docxv::CRDVLayoutVert::vLayout](RDDLib.docxv.CRDVLayoutVert#function-vlayout)


### function vGetPage

```cpp
virtual int vGetPage(
    double vx,
    double vy
) =0
```


**Reimplemented by**: [RDDLib::docxv::CRDVLayoutDual::vGetPage](RDDLib.docxv.CRDVLayoutDual#function-vgetpage), [RDDLib::docxv::CRDVLayoutDualH::vGetPage](RDDLib.docxv.CRDVLayoutDualH#function-vgetpage), [RDDLib::docxv::CRDVLayoutHorz::vGetPage](RDDLib.docxv.CRDVLayoutHorz#function-vgetpage), [RDDLib::docxv::CRDVLayoutThumb::vGetPage](RDDLib.docxv.CRDVLayoutThumb#function-vgetpage), [RDDLib::docxv::CRDVLayoutVert::vGetPage](RDDLib.docxv.CRDVLayoutVert#function-vgetpage)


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


**Reimplemented by**: [RDDLib::docxv::CRDVLayoutThumb::vDraw](RDDLib.docxv.CRDVLayoutThumb#function-vdraw)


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


**Reimplemented by**: [RDDLib::docxv::CRDVLayoutThumb::v_flush_range](RDDLib.docxv.CRDVLayoutThumb#function-v-flush-range)


## Protected Attributes Documentation

### variable m_callback

```cpp
IVCallback ^ m_callback;
```


### variable m_doc

```cpp
DOCXDoc ^ m_doc;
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

Updated on 2026-01-12 at 15:52:22 +0100