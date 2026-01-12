---
title: RDDLib.docxv.CRDVSel

---

# RDDLib::docxv::CRDVSel






`#include <RDDOCXVSel.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVSel](classRDDLib.docxv.CRDVSel#function-crdvsel)**(DOCXDoc ^ doc, int pageno, double offx, double offy) |
| void | **[Clear](classRDDLib.docxv.CRDVSel#function-clear)**() |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect1](classRDDLib.docxv.CRDVSel#function-getrect1)**(float scale, float page_height, float orgx, float orgy) |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect2](classRDDLib.docxv.CRDVSel#function-getrect2)**(float scale, float page_height, float orgx, float orgy) |
| int | **[GetPageNo](classRDDLib.docxv.CRDVSel#function-getpageno)**() |
| void | **[SetSel](classRDDLib.docxv.CRDVSel#function-setsel)**(float x1, float y1, float x2, float y2) |
| String | **[GetSelString](classRDDLib.docxv.CRDVSel#function-getselstring)**() |
| void | **[DrawSel](RDDLib.docxv.CRDVPage) * page) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[m_pageno](classRDDLib.docxv.CRDVSel#variable-m-pageno)**  |
| double | **[m_offx](classRDDLib.docxv.CRDVSel#variable-m-offx)**  |
| double | **[m_offy](classRDDLib.docxv.CRDVSel#variable-m-offy)**  |
| DOCXPage | **[m_page](classRDDLib.docxv.CRDVSel#variable-m-page)**  |
| int | **[m_index1](classRDDLib.docxv.CRDVSel#variable-m-index1)**  |
| int | **[m_index2](classRDDLib.docxv.CRDVSel#variable-m-index2)**  |
| bool | **[m_ok](classRDDLib.docxv.CRDVSel#variable-m-ok)**  |
| bool | **[m_swiped](classRDDLib.docxv.CRDVSel#variable-m-swiped)**  |

## Public Functions Documentation

### function CRDVSel

```cpp
inline CRDVSel(
    DOCXDoc ^ doc,
    int pageno,
    double offx,
    double offy
)
```


### function Clear

```cpp
inline void Clear()
```


### function GetRect1

```cpp
inline RDRect GetRect1(
    float scale,
    float page_height,
    float orgx,
    float orgy
)
```


### function GetRect2

```cpp
inline RDRect GetRect2(
    float scale,
    float page_height,
    float orgx,
    float orgy
)
```


### function GetPageNo

```cpp
inline int GetPageNo()
```


### function SetSel

```cpp
inline void SetSel(
    float x1,
    float y1,
    float x2,
    float y2
)
```


### function GetSelString

```cpp
inline String GetSelString()
```


### function DrawSel

```cpp
inline void DrawSel(
    IVCallback ^ canvas,
    CRDVPage * page
)
```


## Protected Attributes Documentation

### variable m_pageno

```cpp
int m_pageno;
```


### variable m_offx

```cpp
double m_offx;
```


### variable m_offy

```cpp
double m_offy;
```


### variable m_page

```cpp
DOCXPage m_page;
```


### variable m_index1

```cpp
int m_index1;
```


### variable m_index2

```cpp
int m_index2;
```


### variable m_ok

```cpp
bool m_ok = false;
```


### variable m_swiped

```cpp
bool m_swiped = false;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100