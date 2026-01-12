---
title: RDDLib.docxv.CRDVSel

---

# RDDLib::docxv::CRDVSel






`#include <RDDOCXVSel.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVSel](Classes/classRDDLib.docxv.CRDVSel.md#function-crdvsel)**(DOCXDoc ^ doc, int pageno, double offx, double offy) |
| void | **[Clear](Classes/classRDDLib.docxv.CRDVSel.md#function-clear)**() |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect1](Classes/classRDDLib.docxv.CRDVSel.md#function-getrect1)**(float scale, float page_height, float orgx, float orgy) |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect2](Classes/classRDDLib.docxv.CRDVSel.md#function-getrect2)**(float scale, float page_height, float orgx, float orgy) |
| int | **[GetPageNo](Classes/classRDDLib.docxv.CRDVSel.md#function-getpageno)**() |
| void | **[SetSel](Classes/classRDDLib.docxv.CRDVSel.md#function-setsel)**(float x1, float y1, float x2, float y2) |
| String | **[GetSelString](Classes/classRDDLib.docxv.CRDVSel.md#function-getselstring)**() |
| void | **[DrawSel](RDDLib.docxv.CRDVPage) * page) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[m_pageno](Classes/classRDDLib.docxv.CRDVSel.md#variable-m-pageno)**  |
| double | **[m_offx](Classes/classRDDLib.docxv.CRDVSel.md#variable-m-offx)**  |
| double | **[m_offy](Classes/classRDDLib.docxv.CRDVSel.md#variable-m-offy)**  |
| DOCXPage | **[m_page](Classes/classRDDLib.docxv.CRDVSel.md#variable-m-page)**  |
| int | **[m_index1](Classes/classRDDLib.docxv.CRDVSel.md#variable-m-index1)**  |
| int | **[m_index2](Classes/classRDDLib.docxv.CRDVSel.md#variable-m-index2)**  |
| bool | **[m_ok](Classes/classRDDLib.docxv.CRDVSel.md#variable-m-ok)**  |
| bool | **[m_swiped](Classes/classRDDLib.docxv.CRDVSel.md#variable-m-swiped)**  |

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