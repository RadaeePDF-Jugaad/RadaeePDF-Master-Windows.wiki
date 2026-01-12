---
title: RDDLib.pdf.PDFEditNode

---

# RDDLib::pdf::PDFEditNode






`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[SetDefFont](RDDLib.pdf.PDFEditNode#function-setdeffont)**(String^ fname) |
| void | **[SetDefCJKFont](RDDLib.pdf.PDFEditNode#function-setdefcjkfont)**(String^ fname) |
| bool | **[caret_is_end](RDDLib.pdf.PDFEditNode#function-caret-is-end)**(long long pos) |
| bool | **[caret_is_vert](RDDLib.pdf.PDFEditNode#function-caret-is-vert)**(long long pos) |
| bool | **[caret_is_same](RDDLib.pdf.PDFEditNode#function-caret-is-same)**(long long pos0, long long pos1) |
| long long | **[caret_regular_end](RDDLib.pdf.PDFEditNode#function-caret-regular-end)**(long long pos) |
| bool | **[caret_is_first](RDDLib.pdf.PDFEditNode#function-caret-is-first)**(long long pos) |
| long long | **[caret_regular_start](RDDLib.pdf.PDFEditNode#function-caret-regular-start)**(long long pos) |
| long long | **[GetCharPos](RDDLib.pdf.PDFEditNode#function-getcharpos)**(float pdfx, float pdfy) |
| long long | **[GetCharPrev](RDDLib.pdf.PDFEditNode#function-getcharprev)**(long long pos) |
| long long | **[GetCharNext](RDDLib.pdf.PDFEditNode#function-getcharnext)**(long long pos) |
| long long | **[GetCharPrevLine](RDDLib.pdf.PDFEditNode#function-getcharprevline)**(float y, long long pos) |
| long long | **[GetCharNextLine](RDDLib.pdf.PDFEditNode#function-getcharnextline)**(float y, long long pos) |
| [RDRect](RDDLib.comm.RDRect) | **[GetCharRect](RDDLib.pdf.PDFEditNode#function-getcharrect)**(long long pos)<br>get relative rect area in Text block  |
| void | **[CharDelete](RDDLib.pdf.PDFEditNode#function-chardelete)**(long long start, long long end) |
| String ^ | **[CharGetString](RDDLib.pdf.PDFEditNode#function-chargetstring)**(long long start, long long end) |
| void | **[CharReturn](RDDLib.pdf.PDFEditNode#function-charreturn)**(long long pos) |
| long long | **[CharInsert](RDDLib.pdf.PDFEditNode#function-charinsert)**(long long pos, String^ sval) |
| long long | **[CharHome](RDDLib.pdf.PDFEditNode#function-charhome)**(long long pos) |
| long long | **[CharEnd](RDDLib.pdf.PDFEditNode#function-charend)**(long long pos) |
| void | **[UpdateRect](RDDLib.pdf.PDFEditNode#function-updaterect)**()<br>update text block size, after text deleted/text inserted/line returned.  |
| void | **[Delete](RDDLib.pdf.PDFEditNode#function-delete)**() |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| int | **[Type](RDDLib.pdf.PDFEditNode#property-type)**  |
| [RDRect](RDDLib.comm.RDRect) | **[Rect](RDDLib.pdf.PDFEditNode#property-rect)** <br>rect area in PDF coordinate  |

## Public Functions Documentation

### function SetDefFont

```cpp
static inline void SetDefFont(
    String^ fname
)
```


### function SetDefCJKFont

```cpp
static inline void SetDefCJKFont(
    String^ fname
)
```


### function caret_is_end

```cpp
static inline bool caret_is_end(
    long long pos
)
```


### function caret_is_vert

```cpp
static inline bool caret_is_vert(
    long long pos
)
```


### function caret_is_same

```cpp
static inline bool caret_is_same(
    long long pos0,
    long long pos1
)
```


### function caret_regular_end

```cpp
static inline long long caret_regular_end(
    long long pos
)
```


### function caret_is_first

```cpp
static inline bool caret_is_first(
    long long pos
)
```


### function caret_regular_start

```cpp
inline long long caret_regular_start(
    long long pos
)
```


### function GetCharPos

```cpp
inline long long GetCharPos(
    float pdfx,
    float pdfy
)
```


### function GetCharPrev

```cpp
inline long long GetCharPrev(
    long long pos
)
```


### function GetCharNext

```cpp
inline long long GetCharNext(
    long long pos
)
```


### function GetCharPrevLine

```cpp
inline long long GetCharPrevLine(
    float y,
    long long pos
)
```


### function GetCharNextLine

```cpp
inline long long GetCharNextLine(
    float y,
    long long pos
)
```


### function GetCharRect

```cpp
inline RDRect GetCharRect(
    long long pos
)
```

get relative rect area in Text block 

**Parameters**: 

  * **pos** return from GetCharPos 


**Return**: relative rect area in Text block 

### function CharDelete

```cpp
inline void CharDelete(
    long long start,
    long long end
)
```


### function CharGetString

```cpp
inline String ^ CharGetString(
    long long start,
    long long end
)
```


### function CharReturn

```cpp
inline void CharReturn(
    long long pos
)
```


### function CharInsert

```cpp
inline long long CharInsert(
    long long pos,
    String^ sval
)
```


### function CharHome

```cpp
inline long long CharHome(
    long long pos
)
```


### function CharEnd

```cpp
inline long long CharEnd(
    long long pos
)
```


### function UpdateRect

```cpp
inline void UpdateRect()
```

update text block size, after text deleted/text inserted/line returned. 

### function Delete

```cpp
inline void Delete()
```


## Public Property Documentation

### property Type

```cpp
int Type;
```


### property Rect

```cpp
RDRect Rect;
```

rect area in PDF coordinate 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100