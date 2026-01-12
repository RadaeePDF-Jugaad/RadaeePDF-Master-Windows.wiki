---
title: RDDLib.docxv.CRDVLayoutDualH

---

# RDDLib::docxv::CRDVLayoutDualH






`#include <RDDOCXVLayout.h>`

Inherits from [RDDLib::docxv::CRDVLayout](RDDLib.docxv.CRDVLayout)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[SCALEMODE](RDDLib.docxv.CRDVLayoutDualH#enum-scalemode)** { SCALE_NONE = 0, SCALE_SAME_WIDTH = 1, SCALE_SAME_HEIGHT = 2, SCALE_FIT = 3} |
| enum| **[ALIGNTYPE](RDDLib.docxv.CRDVLayoutDualH#enum-aligntype)** { ALIGN_CENTER = 0, ALIGN_TOP = 1, ALIGN_BOTTOM = 2} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayoutDualH](RDDLib.docxv.CRDVLayoutDualH#function-crdvlayoutdualh)**([SCALEMODE](RDDLib.docxv.CRDVLayoutDualH#enum-scalemode) scale_mode, [ALIGNTYPE](RDDLib.docxv.CRDVLayoutDualH#enum-aligntype) align_type, bool rtol, const bool * vert_dual, int vert_dual_cnt, const bool * horz_dual, int horz_dual_cnt) |
| virtual | **[~CRDVLayoutDualH](RDDLib.docxv.CRDVLayoutDualH#function-~crdvlayoutdualh)**() |
| virtual int | **[vGetPage](RDDLib.docxv.CRDVLayoutDualH#function-vgetpage)**(double vx, double vy) |
| void | **[layout_ltor](RDDLib.docxv.CRDVLayoutDualH#function-layout-ltor)**(double scale, bool * para, int para_cnt) |
| virtual void | **[vLayout](RDDLib.docxv.CRDVLayoutDualH#function-vlayout)**(double scale) |

## Additional inherited members

**Public Functions inherited from [RDDLib::docxv::CRDVLayout](RDDLib.docxv.CRDVLayout)**

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayout](RDDLib.docxv.CRDVLayout#function-crdvlayout)**() |
| virtual | **[~CRDVLayout](RDDLib.docxv.CRDVLayout#function-~crdvlayout)**() |
| void | **[vOpen](RDDLib.docxv.CRDVLayout#function-vopen)**([DOCXDoc](RDDLib.docx.DOCXDoc) ^ doc, [IVCallback](RDDLib.docxv.IVCallback) ^ callback, int page_gap) |
| void | **[vClose](RDDLib.docxv.CRDVLayout#function-vclose)**() |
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
| void | **[vFindStart](RDDLib.docxv.CRDVLayout#function-vfindstart)**(String ^ key, bool match_case, bool whole_word) |
| void | **[vFindGoto](RDDLib.docxv.CRDVLayout#function-vfindgoto)**() |
| int | **[vFind](RDDLib.docxv.CRDVLayout#function-vfind)**(int dir) |
| void | **[vFindEnd](RDDLib.docxv.CRDVLayout#function-vfindend)**() |
| bool | **[vHasFind](RDDLib.docxv.CRDVLayout#function-vhasfind)**() |
| double | **[vGetLayW](RDDLib.docxv.CRDVLayout#function-vgetlayw)**() |
| double | **[vGetLayH](RDDLib.docxv.CRDVLayout#function-vgetlayh)**() |
| double | **[vGetVW](RDDLib.docxv.CRDVLayout#function-vgetvw)**() |
| double | **[vGetVH](RDDLib.docxv.CRDVLayout#function-vgetvh)**() |

**Protected Functions inherited from [RDDLib::docxv::CRDVLayout](RDDLib.docxv.CRDVLayout)**

|                | Name           |
| -------------- | -------------- |
| virtual void | **[v_flush_range](RDDLib.docxv.CRDVLayout#function-v-flush-range)**() |

**Protected Attributes inherited from [RDDLib::docxv::CRDVLayout](RDDLib.docxv.CRDVLayout)**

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


**Reimplements**: [RDDLib::docxv::CRDVLayout::vGetPage](RDDLib.docxv.CRDVLayout#function-vgetpage)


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


**Reimplements**: [RDDLib::docxv::CRDVLayout::vLayout](RDDLib.docxv.CRDVLayout#function-vlayout)


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100