---
title: RDDLib.pdfv.CRDVSel
summary: inner class 

---

# RDDLib::pdfv::CRDVSel



inner class 


`#include <RDPDFVSel.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVSel](RDDLib.pdfv.CRDVSel#function-crdvsel)**(PDFDoc ^ doc, int pageno, double offx, double offy) |
| void | **[Clear](RDDLib.pdfv.CRDVSel#function-clear)**() |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect1](RDDLib.pdfv.CRDVSel#function-getrect1)**(float scale, float page_height, float orgx, float orgy) |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect2](RDDLib.pdfv.CRDVSel#function-getrect2)**(float scale, float page_height, float orgx, float orgy) |
| int | **[GetPageNo](RDDLib.pdfv.CRDVSel#function-getpageno)**() |
| void | **[SetSel](RDDLib.pdfv.CRDVSel#function-setsel)**(float x1, float y1, float x2, float y2) |
| bool | **[SetSelMarkup](RDDLib.pdfv.CRDVSel#function-setselmarkup)**(unsigned int color, int type) |
| bool | **[EsaseSel](RDDLib.pdfv.CRDVSel#function-esasesel)**() |
| String ^ | **[GetSelString](RDDLib.pdfv.CRDVSel#function-getselstring)**() |
| void | **[DrawSel](RDDLib.pdfv.CRDVSel#function-drawsel)**([IVCallback](RDDLib.pdfv.IVCallback) ^ canvas, [CRDVPage](RDDLib.pdfv.CRDVPage) * page) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[m_pageno](RDDLib.pdfv.CRDVSel#variable-m-pageno)**  |
| double | **[m_offx](RDDLib.pdfv.CRDVSel#variable-m-offx)**  |
| double | **[m_offy](RDDLib.pdfv.CRDVSel#variable-m-offy)**  |
| PDFPage ^ | **[m_page](RDDLib.pdfv.CRDVSel#variable-m-page)**  |
| int | **[m_index1](RDDLib.pdfv.CRDVSel#variable-m-index1)**  |
| int | **[m_index2](RDDLib.pdfv.CRDVSel#variable-m-index2)**  |
| bool | **[m_ok](RDDLib.pdfv.CRDVSel#variable-m-ok)**  |
| bool | **[m_swiped](RDDLib.pdfv.CRDVSel#variable-m-swiped)**  |

## Public Functions Documentation

### function CRDVSel

```cpp
inline CRDVSel(
    PDFDoc ^ doc,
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


### function SetSelMarkup

```cpp
inline bool SetSelMarkup(
    unsigned int color,
    int type
)
```


### function EsaseSel

```cpp
inline bool EsaseSel()
```


### function GetSelString

```cpp
inline String ^ GetSelString()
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
PDFPage ^ m_page;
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

Updated on 2026-01-12 at 15:52:22 +0100