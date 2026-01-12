---
title: RDDLib.pdfv.CRDVLayoutThumbV

---

# RDDLib::pdfv::CRDVLayoutThumbV






`#include <RDPDFVLayout.h>`

Inherits from [RDDLib::pdfv::CRDVLayout](RDDLib.pdfv.CRDVLayout)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[ALIGN](Classes/classRDDLib.pdfv.CRDVLayoutThumbV.md#enum-align)** { ALIGN_CENTER = 0, ALIGN_LEFT = 1, ALIGN_RIGHT = 2} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayoutThumbV](Classes/classRDDLib.pdfv.CRDVLayoutThumbV.md#function-crdvlayoutthumbv)**([ALIGN](Classes/classRDDLib.pdfv.CRDVLayoutThumbV.md#enum-align) align, bool same_width) |
| virtual void | **[v_flush_range](Classes/classRDDLib.pdfv.CRDVLayoutThumbV.md#function-v-flush-range)**() |
| virtual int | **[vGetPage](Classes/classRDDLib.pdfv.CRDVLayoutThumbV.md#function-vgetpage)**(double vx, double vy) |
| virtual void | **[vLayout](Classes/classRDDLib.pdfv.CRDVLayoutThumbV.md#function-vlayout)**(double scale) |
| virtual void | **[vDraw](Classes/classRDDLib.pdfv.CRDVLayoutThumbV.md#function-vdraw)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ALIGN](Classes/classRDDLib.pdfv.CRDVLayoutThumbV.md#enum-align) | **[m_align](Classes/classRDDLib.pdfv.CRDVLayoutThumbV.md#variable-m-align)**  |
| bool | **[m_same_width](Classes/classRDDLib.pdfv.CRDVLayoutThumbV.md#variable-m-same-width)**  |

## Additional inherited members

**Public Functions inherited from [RDDLib::pdfv::CRDVLayout](RDDLib.pdfv.CRDVLayout)**

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayout](Classes/classRDDLib.pdfv.CRDVLayout.md#function-crdvlayout)**() |
| virtual | **[~CRDVLayout](Classes/classRDDLib.pdfv.CRDVLayout.md#function-~crdvlayout)**() |
| void | **[vOpen](RDDLib.pdfv.IVCallback) ^ callback, int page_gap) |
| void | **[vClose](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vclose)**() |
| void | **[vSetPos](RDDLib.pdfv.PDFPos) & pos) |
| void | **[vGotoPage](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vgotopage)**(int pageno) |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[vGetPos](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vgetpos)**(double vx, double vy) |
| void | **[vResize](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vresize)**(double cx, double cy) |
| void | **[vZoomStart](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vzoomstart)**() |
| void | **[vZoomConfirm](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vzoomconfirm)**() |
| void | **[vZoomSet](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vzoomset)**(double zoom) |
| void | **[vDrawFind](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vdrawfind)**(double offx, double offy) |
| double | **[vGetX](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vgetx)**() |
| void | **[vSetX](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vsetx)**(double x) |
| double | **[vGetY](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vgety)**() |
| void | **[vSetY](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vsety)**(double y) |
| bool | **[vGetAutoFit](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vgetautofit)**() |
| void | **[vSetAutoFit](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vsetautofit)**(bool val) |
| double | **[vGetScale](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vgetscale)**() |
| void | **[vFindStart](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vfindstart)**(String ^ key, bool match_case, bool whole_word) |
| void | **[vFindGoto](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vfindgoto)**() |
| int | **[vFind](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vfind)**(int dir) |
| void | **[vFindEnd](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vfindend)**() |
| bool | **[vHasFind](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vhasfind)**() |
| double | **[vGetLayW](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vgetlayw)**() |
| double | **[vGetLayH](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vgetlayh)**() |
| double | **[vGetVW](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vgetvw)**() |
| double | **[vGetVH](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vgetvh)**() |

**Protected Attributes inherited from [RDDLib::pdfv::CRDVLayout](RDDLib.pdfv.CRDVLayout)**

|                | Name           |
| -------------- | -------------- |
| [IVCallback](RDDLib.pdfv.IVCallback) | **[m_callback](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-callback)**  |
| PDFDoc | **[m_doc](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-doc)**  |
| [CRDVPage](RDDLib.pdfv.CRDVPage) * | **[m_pages](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-pages)**  |
| [CRDVFinder](RDDLib.pdfv.CRDVFinder) | **[m_finder](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-finder)**  |
| int | **[m_pages_cnt](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-pages-cnt)**  |
| int | **[m_page_gap](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-page-gap)**  |
| double | **[m_scale](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-scale)**  |
| double | **[m_vx](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-vx)**  |
| double | **[m_vy](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-vy)**  |
| double | **[m_vw](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-vw)**  |
| double | **[m_vh](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-vh)**  |
| double | **[m_layw](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-layw)**  |
| double | **[m_layh](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-layh)**  |
| int | **[m_pageno1](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-pageno1)**  |
| int | **[m_pageno2](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-pageno2)**  |
| double | **[m_dpi](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-dpi)**  |
| bool | **[m_auto_fit](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-auto-fit)**  |
| bool | **[m_closing](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-closing)**  |
| [CRDVThread](RDDLib.pdfv.CRDVThread) | **[m_thread](Classes/classRDDLib.pdfv.CRDVLayout.md#variable-m-thread)**  |


## Public Types Documentation

### enum ALIGN

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| ALIGN_CENTER | 0|   |
| ALIGN_LEFT | 1|   |
| ALIGN_RIGHT | 2|   |




## Public Functions Documentation

### function CRDVLayoutThumbV

```cpp
inline CRDVLayoutThumbV(
    ALIGN align,
    bool same_width
)
```


### function v_flush_range

```cpp
inline virtual void v_flush_range()
```


**Reimplements**: [RDDLib::pdfv::CRDVLayout::v_flush_range](Classes/classRDDLib.pdfv.CRDVLayout.md#function-v-flush-range)


### function vGetPage

```cpp
inline virtual int vGetPage(
    double vx,
    double vy
)
```


**Reimplements**: [RDDLib::pdfv::CRDVLayout::vGetPage](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vgetpage)


### function vLayout

```cpp
inline virtual void vLayout(
    double scale
)
```


**Reimplements**: [RDDLib::pdfv::CRDVLayout::vLayout](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vlayout)


### function vDraw

```cpp
inline virtual void vDraw()
```


**Reimplements**: [RDDLib::pdfv::CRDVLayout::vDraw](Classes/classRDDLib.pdfv.CRDVLayout.md#function-vdraw)


## Public Attributes Documentation

### variable m_align

```cpp
ALIGN m_align;
```


### variable m_same_width

```cpp
bool m_same_width;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100