---
title: RDDLib.docxv.sealed

---

# RDDLib::docxv::sealed






`#include <RDDOCXVSel.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDVSel](Classes/classRDDLib.docxv.sealed.md#function-rdvsel)**(DOCXDoc^ doc, int pageno, double offx, double offy) |
| void | **[Clear](Classes/classRDDLib.docxv.sealed.md#function-clear)**() |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect1](Classes/classRDDLib.docxv.sealed.md#function-getrect1)**(float scale, float page_height, float orgx, float orgy) |
| [RDRect](RDDLib.comm.RDRect) | **[GetRect2](Classes/classRDDLib.docxv.sealed.md#function-getrect2)**(float scale, float page_height, float orgx, float orgy) |
| int | **[GetPageNo](Classes/classRDDLib.docxv.sealed.md#function-getpageno)**() |
| DOCXPage | **[GetPage](Classes/classRDDLib.docxv.sealed.md#function-getpage)**() |
| void | **[SetSel](Classes/classRDDLib.docxv.sealed.md#function-setsel)**(float x1, float y1, float x2, float y2) |
| String | **[GetSelString](Classes/classRDDLib.docxv.sealed.md#function-getselstring)**() |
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