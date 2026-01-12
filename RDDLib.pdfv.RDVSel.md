---
title: RDDLib.pdfv.RDVSel
summary: inner class 

---

# RDDLib::pdfv::RDVSel



inner class 


`#include <RDPDFVSel.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDVSel](RDDLib.pdfv.RDVSel#function-rdvsel)**(PDFDoc^ doc, int pageno, double offx, double offy) |
| void | **[Clear](RDDLib.pdfv.RDVSel#function-clear)**() |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect1](RDDLib.pdfv.RDVSel#function-getrect1)**(float scale, float page_height, float orgx, float orgy) |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect2](RDDLib.pdfv.RDVSel#function-getrect2)**(float scale, float page_height, float orgx, float orgy) |
| int | **[GetPageNo](RDDLib.pdfv.RDVSel#function-getpageno)**() |
| PDFPage ^ | **[GetPage](RDDLib.pdfv.RDVSel#function-getpage)**() |
| void | **[SetSel](RDDLib.pdfv.RDVSel#function-setsel)**(float x1, float y1, float x2, float y2) |
| bool | **[SetSelMarkup](RDDLib.pdfv.RDVSel#function-setselmarkup)**(unsigned int color, int type) |
| bool | **[EraseSel](RDDLib.pdfv.RDVSel#function-erasesel)**() |
| String ^ | **[GetSelString](RDDLib.pdfv.RDVSel#function-getselstring)**() |
| void | **[DrawSel](RDDLib.pdfv.RDVSel#function-drawsel)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, long long vpage) |

## Public Functions Documentation

### function RDVSel

```cpp
inline RDVSel(
    PDFDoc^ doc,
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


### function GetPage

```cpp
inline PDFPage ^ GetPage()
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


### function EraseSel

```cpp
inline bool EraseSel()
```


### function GetSelString

```cpp
inline String ^ GetSelString()
```


### function DrawSel

```cpp
inline void DrawSel(
    IVCallback^ canvas,
    long long vpage
)
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100