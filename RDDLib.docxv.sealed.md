---
title: RDDLib.docxv.sealed

---

# RDDLib::docxv::sealed






`#include <RDDOCXVSel.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDVSel](classRDDLib.docxv.sealed#function-rdvsel)**(DOCXDoc^ doc, int pageno, double offx, double offy) |
| void | **[Clear](classRDDLib.docxv.sealed#function-clear)**() |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect1](classRDDLib.docxv.sealed#function-getrect1)**(float scale, float page_height, float orgx, float orgy) |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect2](classRDDLib.docxv.sealed#function-getrect2)**(float scale, float page_height, float orgx, float orgy) |
| int | **[GetPageNo](classRDDLib.docxv.sealed#function-getpageno)**() |
| DOCXPage | **[GetPage](classRDDLib.docxv.sealed#function-getpage)**() |
| void | **[SetSel](classRDDLib.docxv.sealed#function-setsel)**(float x1, float y1, float x2, float y2) |
| String | **[GetSelString](classRDDLib.docxv.sealed#function-getselstring)**() |
| void | **[DrawSel](RDDLib.docxv.IVCallback)^ canvas, long long vpage) |

## Public Functions Documentation

### function RDVSel

```cpp
inline RDVSel(
    DOCXDoc^ doc,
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
inline DOCXPage GetPage()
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
    IVCallback^ canvas,
    long long vpage
)
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100