---
title: RDDLib.pdfv.CRDVLayoutThumbH
summary: inner class 

---

# RDDLib::pdfv::CRDVLayoutThumbH



inner class 


`#include <RDPDFVLayout.h>`

Inherits from [RDDLib::pdfv::CRDVLayout](RDDLib.pdfv.CRDVLayout)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[ALIGN](classRDDLib.pdfv.CRDVLayoutThumbH#enum-align)** { ALIGN_CENTER = 0, ALIGN_TOP = 1, ALIGN_BOTTOM = 2} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayoutThumbH](classRDDLib.pdfv.CRDVLayoutThumbH#function-crdvlayoutthumbh)**([ALIGN](classRDDLib.pdfv.CRDVLayoutThumbH#enum-align) align, bool same_height) |
| virtual int | **[vGetPage](classRDDLib.pdfv.CRDVLayoutThumbH#function-vgetpage)**(double vx, double vy) |
| virtual void | **[vLayout](classRDDLib.pdfv.CRDVLayoutThumbH#function-vlayout)**(double scale) |
| virtual void | **[v_flush_range](classRDDLib.pdfv.CRDVLayoutThumbH#function-v-flush-range)**() |
| virtual void | **[vDraw](classRDDLib.pdfv.CRDVLayoutThumbH#function-vdraw)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ALIGN](classRDDLib.pdfv.CRDVLayoutThumbH#enum-align) | **[m_align](classRDDLib.pdfv.CRDVLayoutThumbH#variable-m-align)**  |
| bool | **[m_same_height](classRDDLib.pdfv.CRDVLayoutThumbH#variable-m-same-height)**  |

## Additional inherited members

**Public Functions inherited from [RDDLib::pdfv::CRDVLayout](RDDLib.pdfv.CRDVLayout)**

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayout](classRDDLib.pdfv.CRDVLayout#function-crdvlayout)**() |
| virtual | **[~CRDVLayout](classRDDLib.pdfv.CRDVLayout#function-~crdvlayout)**() |
| void | **[vOpen](RDDLib.pdfv.IVCallback) ^ callback, int page_gap) |
| void | **[vClose](classRDDLib.pdfv.CRDVLayout#function-vclose)**() |
| void | **[vSetPos](RDDLib.pdfv.PDFPos) & pos) |
| void | **[vGotoPage](classRDDLib.pdfv.CRDVLayout#function-vgotopage)**(int pageno) |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[vGetPos](classRDDLib.pdfv.CRDVLayout#function-vgetpos)**(double vx, double vy) |
| void | **[vResize](classRDDLib.pdfv.CRDVLayout#function-vresize)**(double cx, double cy) |
| void | **[vZoomStart](classRDDLib.pdfv.CRDVLayout#function-vzoomstart)**() |
| void | **[vZoomConfirm](classRDDLib.pdfv.CRDVLayout#function-vzoomconfirm)**() |
| void | **[vZoomSet](classRDDLib.pdfv.CRDVLayout#function-vzoomset)**(double zoom) |
| void | **[vDrawFind](classRDDLib.pdfv.CRDVLayout#function-vdrawfind)**(double offx, double offy) |
| double | **[vGetX](classRDDLib.pdfv.CRDVLayout#function-vgetx)**() |
| void | **[vSetX](classRDDLib.pdfv.CRDVLayout#function-vsetx)**(double x) |
| double | **[vGetY](classRDDLib.pdfv.CRDVLayout#function-vgety)**() |
| void | **[vSetY](classRDDLib.pdfv.CRDVLayout#function-vsety)**(double y) |
| bool | **[vGetAutoFit](classRDDLib.pdfv.CRDVLayout#function-vgetautofit)**() |
| void | **[vSetAutoFit](classRDDLib.pdfv.CRDVLayout#function-vsetautofit)**(bool val) |
| double | **[vGetScale](classRDDLib.pdfv.CRDVLayout#function-vgetscale)**() |
| void | **[vFindStart](classRDDLib.pdfv.CRDVLayout#function-vfindstart)**(String ^ key, bool match_case, bool whole_word) |
| void | **[vFindGoto](classRDDLib.pdfv.CRDVLayout#function-vfindgoto)**() |
| int | **[vFind](classRDDLib.pdfv.CRDVLayout#function-vfind)**(int dir) |
| void | **[vFindEnd](classRDDLib.pdfv.CRDVLayout#function-vfindend)**() |
| bool | **[vHasFind](classRDDLib.pdfv.CRDVLayout#function-vhasfind)**() |
| double | **[vGetLayW](classRDDLib.pdfv.CRDVLayout#function-vgetlayw)**() |
| double | **[vGetLayH](classRDDLib.pdfv.CRDVLayout#function-vgetlayh)**() |
| double | **[vGetVW](classRDDLib.pdfv.CRDVLayout#function-vgetvw)**() |
| double | **[vGetVH](classRDDLib.pdfv.CRDVLayout#function-vgetvh)**() |

**Protected Attributes inherited from [RDDLib::pdfv::CRDVLayout](RDDLib.pdfv.CRDVLayout)**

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


## Public Types Documentation

### enum ALIGN

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| ALIGN_CENTER | 0|   |
| ALIGN_TOP | 1|   |
| ALIGN_BOTTOM | 2|   |




## Public Functions Documentation

### function CRDVLayoutThumbH

```cpp
inline CRDVLayoutThumbH(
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


**Reimplements**: [RDDLib::pdfv::CRDVLayout::vGetPage](classRDDLib.pdfv.CRDVLayout#function-vgetpage)


### function vLayout

```cpp
inline virtual void vLayout(
    double scale
)
```


**Reimplements**: [RDDLib::pdfv::CRDVLayout::vLayout](classRDDLib.pdfv.CRDVLayout#function-vlayout)


### function v_flush_range

```cpp
inline virtual void v_flush_range()
```


**Reimplements**: [RDDLib::pdfv::CRDVLayout::v_flush_range](classRDDLib.pdfv.CRDVLayout#function-v-flush-range)


### function vDraw

```cpp
inline virtual void vDraw()
```


**Reimplements**: [RDDLib::pdfv::CRDVLayout::vDraw](classRDDLib.pdfv.CRDVLayout#function-vdraw)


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