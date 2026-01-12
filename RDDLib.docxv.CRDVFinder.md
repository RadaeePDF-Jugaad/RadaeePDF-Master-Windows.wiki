---
title: RDDLib.docxv.CRDVFinder

---

# RDDLib::docxv::CRDVFinder






`#include <RDDOCXVFinder.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVFinder](RDDLib.docxv.CRDVFinder#function-crdvfinder)**() |
| | **[~CRDVFinder](RDDLib.docxv.CRDVFinder#function-~crdvfinder)**() |
| void | **[find_start](RDDLib.docxv.CRDVFinder#function-find-start)**([DOCXDoc](RDDLib.docx.DOCXDoc) ^ doc, int page_start, String^ str, bool match_case, bool whole)<br>Set and activate text search mode.  |
| void | **[find_start](RDDLib.docxv.CRDVFinder#function-find-start)**([DOCXDoc](RDDLib.docx.DOCXDoc)^ doc, int page_start, String ^ str, bool match_case, bool whole, bool skipBlank)<br>Set and activate text search mode.  |
| int | **[find_prepare](RDDLib.docxv.CRDVFinder#function-find-prepare)**(int dir) |
| int | **[find](RDDLib.docxv.CRDVFinder#function-find)**()<br>Start searching.  |
| [RDRect](RDDLib.comm.RDRect) | **[find_get_pos](RDDLib.docxv.CRDVFinder#function-find-get-pos)**()<br>get current found's bound.  |
| void | **[find_draw_sel](RDDLib.docxv.CRDVFinder#function-find-draw-sel)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas, [CRDVPage](RDDLib.docxv.CRDVPage) * page, int index, double scrollx, double scrolly) |
| void | **[find_draw_mark](RDDLib.docxv.CRDVFinder#function-find-draw-mark)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas, [CRDVPage](RDDLib.docxv.CRDVPage) * page, int index, double scrollx, double scrolly) |
| void | **[find_draw](RDDLib.docxv.CRDVFinder#function-find-draw)**([IVCallback](RDDLib.docxv.IVCallback)^ canvas, [CRDVPage](RDDLib.docxv.CRDVPage) * page, double scrollx, double scrolly) |
| int | **[find_get_page](RDDLib.docxv.CRDVFinder#function-find-get-page)**() |
| void | **[find_end](RDDLib.docxv.CRDVFinder#function-find-end)**() |
| int | **[ucs_find](RDDLib.docxv.CRDVFinder#function-ucs-find)**(const wchar_t * str, wchar_t code) |
| bool | **[doesArabicSpecialCharsExist](RDDLib.docxv.CRDVFinder#function-doesarabicspecialcharsexist)**(const wchar_t * input) |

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
    DOCXDoc ^ doc,
    int page_start,
    String^ str,
    bool match_case,
    bool whole
)
```

Set and activate text search mode. 

**Parameters**: 

  * **doc** Document to search
  * **page_start** First page to start search
  * **str** Key word to search
  * **match_case** True if search with case sensitive, otherwise false
  * **whole** True if search with match whole word, otherwise false


### function find_start

```cpp
inline void find_start(
    DOCXDoc^ doc,
    int page_start,
    String ^ str,
    bool match_case,
    bool whole,
    bool skipBlank
)
```

Set and activate text search mode. 

**Parameters**: 

  * **doc** Document to search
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


### function find

```cpp
inline int find()
```

Start searching. 

**Return**: 0: Searching error 1: Searching finished 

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