---
title: RDDLib.pdfv.CRDVFinder
summary: inner class 

---

# RDDLib::pdfv::CRDVFinder



inner class 


`#include <RDPDFVFinder.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVFinder](RDDLib.pdfv.CRDVFinder#function-crdvfinder)**() |
| | **[~CRDVFinder](RDDLib.pdfv.CRDVFinder#function-~crdvfinder)**() |
| void | **[find_start](RDDLib.pdfv.CRDVFinder#function-find-start)**([PDFDoc](RDDLib.pdf.PDFDoc) ^ doc, int page_start, String^ str, bool match_case, bool whole)<br>Set and activate text search mode.  |
| void | **[find_start](RDDLib.pdfv.CRDVFinder#function-find-start)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc, int page_start, String ^ str, bool match_case, bool whole, bool skipBlank)<br>Set and activate text search mode.  |
| int | **[find_prepare](RDDLib.pdfv.CRDVFinder#function-find-prepare)**(int dir)<br>Prepare for text search mode.  |
| int | **[find](RDDLib.pdfv.CRDVFinder#function-find)**()<br>Search for pre-set key word.  |
| [RDRect](RDDLib.comm.RDRect) | **[find_get_pos](RDDLib.pdfv.CRDVFinder#function-find-get-pos)**()<br>get current found's bound.  |
| void | **[find_draw_sel](RDDLib.pdfv.CRDVFinder#function-find-draw-sel)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, [CRDVPage](RDDLib.pdfv.CRDVPage) * page, int index, double scrollx, double scrolly) |
| void | **[find_draw_mark](RDDLib.pdfv.CRDVFinder#function-find-draw-mark)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, [CRDVPage](RDDLib.pdfv.CRDVPage) * page, int index, double scrollx, double scrolly) |
| void | **[find_draw](RDDLib.pdfv.CRDVFinder#function-find-draw)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, [CRDVPage](RDDLib.pdfv.CRDVPage) * page, double scrollx, double scrolly) |
| int | **[find_get_page](RDDLib.pdfv.CRDVFinder#function-find-get-page)**() |
| void | **[find_end](RDDLib.pdfv.CRDVFinder#function-find-end)**() |
| int | **[ucs_find](RDDLib.pdfv.CRDVFinder#function-ucs-find)**(const wchar_t * str, wchar_t code) |
| bool | **[doesArabicSpecialCharsExist](RDDLib.pdfv.CRDVFinder#function-doesarabicspecialcharsexist)**(const wchar_t * input) |

## Public Functions Documentation

### function CRDVFinder

```cpp
inline CRDVFinder()
```


### function ~CRDVFinder

```cpp
inline ~CRDVFinder()
```


### function find_start

```cpp
inline void find_start(
    PDFDoc ^ doc,
    int page_start,
    String^ str,
    bool match_case,
    bool whole
)
```

Set and activate text search mode. 

**Parameters**: 

  * **doc** PDF document to search
  * **page_start** First page to start search
  * **str** Key word to search
  * **match_case** True if search with case sensitive, otherwise false
  * **whole** True if search with match whole word, otherwise false


### function find_start

```cpp
inline void find_start(
    PDFDoc^ doc,
    int page_start,
    String ^ str,
    bool match_case,
    bool whole,
    bool skipBlank
)
```

Set and activate text search mode. 

**Parameters**: 

  * **doc** PDF document to search
  * **page_start** First page to start search
  * **str** Key word to search
  * **match_case** True if search with case sensitive, otherwise false
  * **whole** True if search with match whole word, otherwise false
  * **skipBlank** Line break will be taken as a blank symbol. Set this to true to search ignore the blank symbols, other wise false


### function find_prepare

```cpp
inline int find_prepare(
    int dir
)
```

Prepare for text search mode. 

**Parameters**: 

  * **dir** Search direction. dir <0: search backward else: search forward 


**Return**: -1: canceled 0: search has reached end of document 1: ready 

### function find

```cpp
inline int find()
```

Search for pre-set key word. 

**Return**: 0: search error 1: search finished 

### function find_get_pos

```cpp
inline RDRect find_get_pos()
```

get current found's bound. 

**Return**: A PDFRect represent the bound

### function find_draw_sel

```cpp
inline void find_draw_sel(
    IVCallback^ canvas,
    CRDVPage * page,
    int index,
    double scrollx,
    double scrolly
)
```


### function find_draw_mark

```cpp
inline void find_draw_mark(
    IVCallback^ canvas,
    CRDVPage * page,
    int index,
    double scrollx,
    double scrolly
)
```


### function find_draw

```cpp
inline void find_draw(
    IVCallback^ canvas,
    CRDVPage * page,
    double scrollx,
    double scrolly
)
```


### function find_get_page

```cpp
inline int find_get_page()
```


### function find_end

```cpp
inline void find_end()
```


### function ucs_find

```cpp
static inline int ucs_find(
    const wchar_t * str,
    wchar_t code
)
```


### function doesArabicSpecialCharsExist

```cpp
static inline bool doesArabicSpecialCharsExist(
    const wchar_t * input
)
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100