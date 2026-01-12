---
title: RDDLib.pdfv.sealed
summary: inner class 

---

# RDDLib::pdfv::sealed



inner class 


`#include <RDPDFVSel.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDVSel](RDDLib.pdfv.sealed#function-rdvsel)**(PDFDoc^ doc, int pageno, double offx, double offy) |
| void | **[Clear](RDDLib.pdfv.sealed#function-clear)**() |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect1](RDDLib.pdfv.sealed#function-getrect1)**(float scale, float page_height, float orgx, float orgy) |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect2](RDDLib.pdfv.sealed#function-getrect2)**(float scale, float page_height, float orgx, float orgy) |
| int | **[GetPageNo](RDDLib.pdfv.sealed#function-getpageno)**() |
| PDFPage | **[GetPage](RDDLib.pdfv.sealed#function-getpage)**() |
| void | **[SetSel](RDDLib.pdfv.sealed#function-setsel)**(float x1, float y1, float x2, float y2) |
| bool | **[SetSelMarkup](RDDLib.pdfv.sealed#function-setselmarkup)**(unsigned int color, int type) |
| bool | **[EraseSel](RDDLib.pdfv.sealed#function-erasesel)**() |
| String | **[GetSelString](RDDLib.pdfv.sealed#function-getselstring)**() |
| void | **[DrawSel](RDDLib.pdfv.sealed#function-drawsel)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, long long vpage) |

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
inline PDFPage GetPage()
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
inline String GetSelString()
```


### function DrawSel

```cpp
inline void DrawSel(
    IVCallback^ canvas,
    long long vpage
)
```


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100