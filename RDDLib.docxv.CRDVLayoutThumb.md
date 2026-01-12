---
title: RDDLib.docxv.CRDVLayoutThumb

---

# RDDLib::docxv::CRDVLayoutThumb






`#include <RDDOCXVLayout.h>`

Inherits from [RDDLib::docxv::CRDVLayout](RDDLib.docxv.CRDVLayout)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[ALIGN](classRDDLib.docxv.CRDVLayoutThumb#enum-align)** { ALIGN_CENTER = 0, ALIGN_TOP = 1, ALIGN_BOTTOM = 2} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayoutThumb](classRDDLib.docxv.CRDVLayoutThumb#function-crdvlayoutthumb)**([ALIGN](classRDDLib.docxv.CRDVLayoutThumb#enum-align) align, bool same_height) |
| virtual int | **[vGetPage](classRDDLib.docxv.CRDVLayoutThumb#function-vgetpage)**(double vx, double vy) |
| virtual void | **[vLayout](classRDDLib.docxv.CRDVLayoutThumb#function-vlayout)**(double scale) |
| virtual void | **[v_flush_range](classRDDLib.docxv.CRDVLayoutThumb#function-v-flush-range)**() |
| virtual void | **[vDraw](classRDDLib.docxv.CRDVLayoutThumb#function-vdraw)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ALIGN](classRDDLib.docxv.CRDVLayoutThumb#enum-align) | **[m_align](classRDDLib.docxv.CRDVLayoutThumb#variable-m-align)**  |
| bool | **[m_same_height](classRDDLib.docxv.CRDVLayoutThumb#variable-m-same-height)**  |

## Additional inherited members

**Public Functions inherited from [RDDLib::docxv::CRDVLayout](RDDLib.docxv.CRDVLayout)**

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayout](classRDDLib.docxv.CRDVLayout#function-crdvlayout)**() |
| virtual | **[~CRDVLayout](classRDDLib.docxv.CRDVLayout#function-~crdvlayout)**() |
| void | **[vOpen](RDDLib.docxv.IVCallback) ^ callback, int page_gap) |
| void | **[vClose](classRDDLib.docxv.CRDVLayout#function-vclose)**() |
| void | **[vSetPos](RDDLib.docxv.DOCXPos) & pos) |
| void | **[vGotoPage](classRDDLib.docxv.CRDVLayout#function-vgotopage)**(int pageno) |
| [DOCXPos](RDDLib.docxv.DOCXPos) | **[vGetPos](classRDDLib.docxv.CRDVLayout#function-vgetpos)**(double vx, double vy) |
| void | **[vResize](classRDDLib.docxv.CRDVLayout#function-vresize)**(double cx, double cy) |
| void | **[vZoomStart](classRDDLib.docxv.CRDVLayout#function-vzoomstart)**() |
| void | **[vZoomConfirm](classRDDLib.docxv.CRDVLayout#function-vzoomconfirm)**() |
| void | **[vZoomSet](classRDDLib.docxv.CRDVLayout#function-vzoomset)**(double zoom) |
| void | **[vDrawFind](classRDDLib.docxv.CRDVLayout#function-vdrawfind)**(double offx, double offy) |
| double | **[vGetX](classRDDLib.docxv.CRDVLayout#function-vgetx)**() |
| void | **[vSetX](classRDDLib.docxv.CRDVLayout#function-vsetx)**(double x) |
| double | **[vGetY](classRDDLib.docxv.CRDVLayout#function-vgety)**() |
| void | **[vSetY](classRDDLib.docxv.CRDVLayout#function-vsety)**(double y) |
| bool | **[vGetAutoFit](classRDDLib.docxv.CRDVLayout#function-vgetautofit)**() |
| void | **[vSetAutoFit](classRDDLib.docxv.CRDVLayout#function-vsetautofit)**(bool val) |
| double | **[vGetScale](classRDDLib.docxv.CRDVLayout#function-vgetscale)**() |
| void | **[vFindStart](classRDDLib.docxv.CRDVLayout#function-vfindstart)**(String ^ key, bool match_case, bool whole_word) |
| void | **[vFindGoto](classRDDLib.docxv.CRDVLayout#function-vfindgoto)**() |
| int | **[vFind](classRDDLib.docxv.CRDVLayout#function-vfind)**(int dir) |
| void | **[vFindEnd](classRDDLib.docxv.CRDVLayout#function-vfindend)**() |
| bool | **[vHasFind](classRDDLib.docxv.CRDVLayout#function-vhasfind)**() |
| double | **[vGetLayW](classRDDLib.docxv.CRDVLayout#function-vgetlayw)**() |
| double | **[vGetLayH](classRDDLib.docxv.CRDVLayout#function-vgetlayh)**() |
| double | **[vGetVW](classRDDLib.docxv.CRDVLayout#function-vgetvw)**() |
| double | **[vGetVH](classRDDLib.docxv.CRDVLayout#function-vgetvh)**() |

**Protected Attributes inherited from [RDDLib::docxv::CRDVLayout](RDDLib.docxv.CRDVLayout)**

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


## Public Types Documentation

### enum ALIGN

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| ALIGN_CENTER | 0|   |
| ALIGN_TOP | 1|   |
| ALIGN_BOTTOM | 2|   |




## Public Functions Documentation

### function CRDVLayoutThumb

```cpp
inline CRDVLayoutThumb(
    ALIGN align,
    bool same_height
)
```


### function vGetPage

```cpp
inline virtual int vGetPage(
    double vx,
    double vy
)
```


**Reimplements**: [RDDLib::docxv::CRDVLayout::vGetPage](classRDDLib.docxv.CRDVLayout#function-vgetpage)


### function vLayout

```cpp
inline virtual void vLayout(
    double scale
)
```


**Reimplements**: [RDDLib::docxv::CRDVLayout::vLayout](classRDDLib.docxv.CRDVLayout#function-vlayout)


### function v_flush_range

```cpp
inline virtual void v_flush_range()
```


**Reimplements**: [RDDLib::docxv::CRDVLayout::v_flush_range](classRDDLib.docxv.CRDVLayout#function-v-flush-range)


### function vDraw

```cpp
inline virtual void vDraw()
```


**Reimplements**: [RDDLib::docxv::CRDVLayout::vDraw](classRDDLib.docxv.CRDVLayout#function-vdraw)


## Public Attributes Documentation

### variable m_align

```cpp
ALIGN m_align;
```


### variable m_same_height

```cpp
bool m_same_height;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100