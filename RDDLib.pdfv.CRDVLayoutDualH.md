---
title: RDDLib.pdfv.CRDVLayoutDualH
summary: inner class 

---

# RDDLib::pdfv::CRDVLayoutDualH



inner class 


`#include <RDPDFVLayout.h>`

Inherits from [RDDLib::pdfv::CRDVLayout](RDDLib.pdfv.CRDVLayout)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[SCALEMODE](RDDLib.pdfv.CRDVLayoutDualH#enum-scalemode)** { SCALE_NONE = 0, SCALE_SAME_WIDTH = 1, SCALE_SAME_HEIGHT = 2, SCALE_FIT = 3} |
| enum| **[ALIGNTYPE](RDDLib.pdfv.CRDVLayoutDualH#enum-aligntype)** { ALIGN_CENTER = 0, ALIGN_TOP = 1, ALIGN_BOTTOM = 2} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayoutDualH](RDDLib.pdfv.CRDVLayoutDualH#function-crdvlayoutdualh)**([SCALEMODE](RDDLib.pdfv.CRDVLayoutDualH#enum-scalemode) scale_mode, [ALIGNTYPE](RDDLib.pdfv.CRDVLayoutDualH#enum-aligntype) align_type, bool rtol, const bool * vert_dual, int vert_dual_cnt, const bool * horz_dual, int horz_dual_cnt) |
| virtual | **[~CRDVLayoutDualH](RDDLib.pdfv.CRDVLayoutDualH#function-~crdvlayoutdualh)**() |
| virtual int | **[vGetPage](RDDLib.pdfv.CRDVLayoutDualH#function-vgetpage)**(double vx, double vy) |
| void | **[layout_ltor](RDDLib.pdfv.CRDVLayoutDualH#function-layout-ltor)**(double scale, bool * para, int para_cnt) |
| virtual void | **[vLayout](RDDLib.pdfv.CRDVLayoutDualH#function-vlayout)**(double scale) |

## Additional inherited members

**Public Functions inherited from [RDDLib::pdfv::CRDVLayout](RDDLib.pdfv.CRDVLayout)**

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayout](RDDLib.pdfv.CRDVLayout#function-crdvlayout)**() |
| virtual | **[~CRDVLayout](RDDLib.pdfv.CRDVLayout#function-~crdvlayout)**() |
| void | **[vOpen](RDDLib.pdfv.CRDVLayout#function-vopen)**([PDFDoc](RDDLib.pdf.PDFDoc) ^ doc, [IVCallback](RDDLib.pdfv.IVCallback) ^ callback, int page_gap) |
| void | **[vClose](RDDLib.pdfv.CRDVLayout#function-vclose)**() |
| void | **[vSetPos](RDDLib.pdfv.CRDVLayout#function-vsetpos)**(double vx, double vy, const [PDFPos](RDDLib.pdfv.PDFPos) & pos) |
| void | **[vGotoPage](RDDLib.pdfv.CRDVLayout#function-vgotopage)**(int pageno) |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[vGetPos](RDDLib.pdfv.CRDVLayout#function-vgetpos)**(double vx, double vy) |
| void | **[vResize](RDDLib.pdfv.CRDVLayout#function-vresize)**(double cx, double cy) |
| void | **[vZoomStart](RDDLib.pdfv.CRDVLayout#function-vzoomstart)**() |
| void | **[vZoomConfirm](RDDLib.pdfv.CRDVLayout#function-vzoomconfirm)**() |
| void | **[vZoomSet](RDDLib.pdfv.CRDVLayout#function-vzoomset)**(double zoom) |
| virtual void | **[vDraw](RDDLib.pdfv.CRDVLayout#function-vdraw)**() |
| void | **[vDrawFind](RDDLib.pdfv.CRDVLayout#function-vdrawfind)**(double offx, double offy) |
| double | **[vGetX](RDDLib.pdfv.CRDVLayout#function-vgetx)**() |
| void | **[vSetX](RDDLib.pdfv.CRDVLayout#function-vsetx)**(double x) |
| double | **[vGetY](RDDLib.pdfv.CRDVLayout#function-vgety)**() |
| void | **[vSetY](RDDLib.pdfv.CRDVLayout#function-vsety)**(double y) |
| bool | **[vGetAutoFit](RDDLib.pdfv.CRDVLayout#function-vgetautofit)**() |
| void | **[vSetAutoFit](RDDLib.pdfv.CRDVLayout#function-vsetautofit)**(bool val) |
| double | **[vGetScale](RDDLib.pdfv.CRDVLayout#function-vgetscale)**() |
| void | **[vFindStart](RDDLib.pdfv.CRDVLayout#function-vfindstart)**(String ^ key, bool match_case, bool whole_word) |
| void | **[vFindGoto](RDDLib.pdfv.CRDVLayout#function-vfindgoto)**() |
| int | **[vFind](RDDLib.pdfv.CRDVLayout#function-vfind)**(int dir) |
| void | **[vFindEnd](RDDLib.pdfv.CRDVLayout#function-vfindend)**() |
| bool | **[vHasFind](RDDLib.pdfv.CRDVLayout#function-vhasfind)**() |
| double | **[vGetLayW](RDDLib.pdfv.CRDVLayout#function-vgetlayw)**() |
| double | **[vGetLayH](RDDLib.pdfv.CRDVLayout#function-vgetlayh)**() |
| double | **[vGetVW](RDDLib.pdfv.CRDVLayout#function-vgetvw)**() |
| double | **[vGetVH](RDDLib.pdfv.CRDVLayout#function-vgetvh)**() |

**Protected Functions inherited from [RDDLib::pdfv::CRDVLayout](RDDLib.pdfv.CRDVLayout)**

|                | Name           |
| -------------- | -------------- |
| virtual void | **[v_flush_range](RDDLib.pdfv.CRDVLayout#function-v-flush-range)**() |

**Protected Attributes inherited from [RDDLib::pdfv::CRDVLayout](RDDLib.pdfv.CRDVLayout)**

|                | Name           |
| -------------- | -------------- |
| [IVCallback](RDDLib.pdfv.IVCallback) ^ | **[m_callback](RDDLib.pdfv.CRDVLayout#variable-m-callback)**  |
| [PDFDoc](RDDLib.pdf.PDFDoc) ^ | **[m_doc](RDDLib.pdfv.CRDVLayout#variable-m-doc)**  |
| [CRDVPage](RDDLib.pdfv.CRDVPage) * | **[m_pages](RDDLib.pdfv.CRDVLayout#variable-m-pages)**  |
| [CRDVFinder](RDDLib.pdfv.CRDVFinder) | **[m_finder](RDDLib.pdfv.CRDVLayout#variable-m-finder)**  |
| int | **[m_pages_cnt](RDDLib.pdfv.CRDVLayout#variable-m-pages-cnt)**  |
| int | **[m_page_gap](RDDLib.pdfv.CRDVLayout#variable-m-page-gap)**  |
| double | **[m_scale](RDDLib.pdfv.CRDVLayout#variable-m-scale)**  |
| double | **[m_vx](RDDLib.pdfv.CRDVLayout#variable-m-vx)**  |
| double | **[m_vy](RDDLib.pdfv.CRDVLayout#variable-m-vy)**  |
| double | **[m_vw](RDDLib.pdfv.CRDVLayout#variable-m-vw)**  |
| double | **[m_vh](RDDLib.pdfv.CRDVLayout#variable-m-vh)**  |
| double | **[m_layw](RDDLib.pdfv.CRDVLayout#variable-m-layw)**  |
| double | **[m_layh](RDDLib.pdfv.CRDVLayout#variable-m-layh)**  |
| int | **[m_pageno1](RDDLib.pdfv.CRDVLayout#variable-m-pageno1)**  |
| int | **[m_pageno2](RDDLib.pdfv.CRDVLayout#variable-m-pageno2)**  |
| double | **[m_dpi](RDDLib.pdfv.CRDVLayout#variable-m-dpi)**  |
| bool | **[m_auto_fit](RDDLib.pdfv.CRDVLayout#variable-m-auto-fit)**  |
| bool | **[m_closing](RDDLib.pdfv.CRDVLayout#variable-m-closing)**  |
| [CRDVThread](RDDLib.pdfv.CRDVThread) | **[m_thread](RDDLib.pdfv.CRDVLayout#variable-m-thread)**  |


## Public Types Documentation

### enum SCALEMODE

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| SCALE_NONE | 0|   |
| SCALE_SAME_WIDTH | 1|   |
| SCALE_SAME_HEIGHT | 2|   |
| SCALE_FIT | 3|   |




### enum ALIGNTYPE

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| ALIGN_CENTER | 0|   |
| ALIGN_TOP | 1|   |
| ALIGN_BOTTOM | 2|   |




## Public Functions Documentation

### function CRDVLayoutDualH

```cpp
inline CRDVLayoutDualH(
    SCALEMODE scale_mode,
    ALIGNTYPE align_type,
    bool rtol,
    const bool * vert_dual,
    int vert_dual_cnt,
    const bool * horz_dual,
    int horz_dual_cnt
)
```


### function ~CRDVLayoutDualH

```cpp
inline virtual ~CRDVLayoutDualH()
```


### function vGetPage

```cpp
inline virtual int vGetPage(
    double vx,
    double vy
)
```


**Reimplements**: [RDDLib::pdfv::CRDVLayout::vGetPage](RDDLib.pdfv.CRDVLayout#function-vgetpage)


### function layout_ltor

```cpp
inline void layout_ltor(
    double scale,
    bool * para,
    int para_cnt
)
```


### function vLayout

```cpp
inline virtual void vLayout(
    double scale
)
```


**Reimplements**: [RDDLib::pdfv::CRDVLayout::vLayout](RDDLib.pdfv.CRDVLayout#function-vlayout)


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100