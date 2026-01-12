---
title: RDDLib.docxv.CRDVLayoutVert

---

# RDDLib::docxv::CRDVLayoutVert






`#include <RDDOCXVLayout.h>`

Inherits from [RDDLib::docxv::CRDVLayout](RDDLib.docxv.CRDVLayout)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[ALIGN](RDDLib.docxv.CRDVLayoutVert#enum-align)** { ALIGN_CENTER = 0, ALIGN_LEFT = 1, ALIGN_RIGHT = 2} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVLayoutVert](RDDLib.docxv.CRDVLayoutVert#function-crdvlayoutvert)**([ALIGN](RDDLib.docxv.CRDVLayoutVert#enum-align) align, bool same_width) |
| virtual int | **[vGetPage](RDDLib.docxv.CRDVLayoutVert#function-vgetpage)**(double vx, double vy) |
| virtual void | **[vLayout](RDDLib.docxv.CRDVLayoutVert#function-vlayout)**(double scale) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ALIGN](RDDLib.docxv.CRDVLayoutVert#enum-align) | **[m_align](RDDLib.docxv.CRDVLayoutVert#variable-m-align)**  |
| bool | **[m_same_width](RDDLib.docxv.CRDVLayoutVert#variable-m-same-width)**  |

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

### enum ALIGN

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| ALIGN_CENTER | 0|   |
| ALIGN_LEFT | 1|   |
| ALIGN_RIGHT | 2|   |




## Public Functions Documentation

### function CRDVLayoutVert

```cpp
inline CRDVLayoutVert(
    ALIGN align,
    bool same_width
)
```


### function vGetPage

```cpp
inline virtual int vGetPage(
    double vx,
    double vy
)
```


**Reimplements**: [RDDLib::docxv::CRDVLayout::vGetPage](RDDLib.docxv.CRDVLayout#function-vgetpage)


### function vLayout

```cpp
inline virtual void vLayout(
    double scale
)
```


**Reimplements**: [RDDLib::docxv::CRDVLayout::vLayout](RDDLib.docxv.CRDVLayout#function-vlayout)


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

Updated on 2026-01-12 at 15:52:22 +0100