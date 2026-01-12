---
title: UWPDOCX.h

---

# RDDLIb/UWPDOCX.h



## Types

|                | Name           |
| -------------- | -------------- |
| typedef struct _DOCX_DOC_ * | **[DOCX_DOC](Files/UWPDOCX_8h.md#typedef-docx-doc)**  |
| typedef struct _DOCX_PAGE_ * | **[DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page)**  |
| typedef struct _DOCX_PAGE_ * | **[DOCX_FINDER](Files/UWPDOCX_8h.md#typedef-docx-finder)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| [DOCX_DOC](Files/UWPDOCX_8h.md#typedef-docx-doc) | **[DOCX_Document_open](Files/UWPDOCX_8h.md#function-docx-document-open)**(IRandomAccessStream^ rstream, String^ password, [PDF_ERR](Files/UWPCom_8h.md#enum-pdf-err) * err) |
| [DOCX_DOC](Files/UWPDOCX_8h.md#typedef-docx-doc) | **[DOCX_Document_openStream](Files/UWPDOCX_8h.md#function-docx-document-openstream)**(IPDFStream * str_obj, String^ password, [PDF_ERR](Files/UWPCom_8h.md#enum-pdf-err) * err) |
| [DOCX_DOC](Files/UWPDOCX_8h.md#typedef-docx-doc) | **[DOCX_Document_openPath](Files/UWPDOCX_8h.md#function-docx-document-openpath)**(String^ path, String^ password, [PDF_ERR](Files/UWPCom_8h.md#enum-pdf-err) * err) |
| void | **[DOCX_Document_close](Files/UWPDOCX_8h.md#function-docx-document-close)**([DOCX_DOC](Files/UWPDOCX_8h.md#typedef-docx-doc) doc) |
| bool | **[DOCX_Document_getPagesMaxSize](Files/UWPDOCX_8h.md#function-docx-document-getpagesmaxsize)**([DOCX_DOC](Files/UWPDOCX_8h.md#typedef-docx-doc) doc, [PDF_POINT](Classes/structPDF__POINT.md) * ret) |
| float | **[DOCX_Document_getPageWidth](Files/UWPDOCX_8h.md#function-docx-document-getpagewidth)**([DOCX_DOC](Files/UWPDOCX_8h.md#typedef-docx-doc) doc, int pageno) |
| float | **[DOCX_Document_getPageHeight](Files/UWPDOCX_8h.md#function-docx-document-getpageheight)**([DOCX_DOC](Files/UWPDOCX_8h.md#typedef-docx-doc) doc, int pageno) |
| int | **[DOCX_Document_getPageCount](Files/UWPDOCX_8h.md#function-docx-document-getpagecount)**([DOCX_DOC](Files/UWPDOCX_8h.md#typedef-docx-doc) doc) |
| bool | **[DOCX_Document_exportPDF](Files/UWPDOCX_8h.md#function-docx-document-exportpdf)**([DOCX_DOC](Files/UWPDOCX_8h.md#typedef-docx-doc) doc, [PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) pdf) |
| [DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) | **[DOCX_Document_getPage](Files/UWPDOCX_8h.md#function-docx-document-getpage)**([DOCX_DOC](Files/UWPDOCX_8h.md#typedef-docx-doc) doc, int pageno) |
| void | **[DOCX_Page_renderPrepare](Files/UWPDOCX_8h.md#function-docx-page-renderprepare)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page, [PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib) |
| bool | **[DOCX_Page_render](Files/UWPDOCX_8h.md#function-docx-page-render)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page, [PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib, float scale, int orgx, int orgy, int quality) |
| void | **[DOCX_Page_renderCancel](Files/UWPDOCX_8h.md#function-docx-page-rendercancel)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page) |
| bool | **[DOCX_Page_renderIsFinished](Files/UWPDOCX_8h.md#function-docx-page-renderisfinished)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page) |
| void | **[DOCX_Page_objsStart](Files/UWPDOCX_8h.md#function-docx-page-objsstart)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page) |
| String | **[DOCX_Page_getHLink](Files/UWPDOCX_8h.md#function-docx-page-gethlink)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page, float x, float y) |
| int | **[DOCX_Page_objsGetCharCount](Files/UWPDOCX_8h.md#function-docx-page-objsgetcharcount)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page) |
| int | **[DOCX_Page_objsGetCharIndex](Files/UWPDOCX_8h.md#function-docx-page-objsgetcharindex)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page, const [PDF_POINT](Classes/structPDF__POINT.md) * pt) |
| String | **[DOCX_Page_objsGetString](Files/UWPDOCX_8h.md#function-docx-page-objsgetstring)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page, int from, int to) |
| int | **[DOCX_Page_objsAlignWord](Files/UWPDOCX_8h.md#function-docx-page-objsalignword)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page, int from, int dir) |
| bool | **[DOCX_Page_objsGetCharRect](Files/UWPDOCX_8h.md#function-docx-page-objsgetcharrect)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page, int index, [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| void | **[DOCX_Page_close](Files/UWPDOCX_8h.md#function-docx-page-close)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page) |
| [DOCX_FINDER](Files/UWPDOCX_8h.md#typedef-docx-finder) | **[DOCX_Page_findOpen](Files/UWPDOCX_8h.md#function-docx-page-findopen)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page, String^ str, bool match_case, bool whole_word) |
| [DOCX_FINDER](Files/UWPDOCX_8h.md#typedef-docx-finder) | **[DOCX_Page_findOpen2](Files/UWPDOCX_8h.md#function-docx-page-findopen2)**([DOCX_PAGE](Files/UWPDOCX_8h.md#typedef-docx-page) page, String^ str, bool match_case, bool whole_word, bool skip_blanks) |
| int | **[DOCX_Page_findGetCount](Files/UWPDOCX_8h.md#function-docx-page-findgetcount)**([DOCX_FINDER](Files/UWPDOCX_8h.md#typedef-docx-finder) finder) |
| int | **[DOCX_Page_findGetFirstChar](Files/UWPDOCX_8h.md#function-docx-page-findgetfirstchar)**([DOCX_FINDER](Files/UWPDOCX_8h.md#typedef-docx-finder) finder, int index) |
| int | **[DOCX_Page_findGetEndChar](Files/UWPDOCX_8h.md#function-docx-page-findgetendchar)**([DOCX_FINDER](Files/UWPDOCX_8h.md#typedef-docx-finder) finder, int index) |
| void | **[DOCX_Page_findClose](Files/UWPDOCX_8h.md#function-docx-page-findclose)**([DOCX_FINDER](Files/UWPDOCX_8h.md#typedef-docx-finder) finder) |

## Types Documentation

### typedef DOCX_DOC

```cpp
typedef struct _DOCX_DOC_* DOCX_DOC;
```


### typedef DOCX_PAGE

```cpp
typedef struct _DOCX_PAGE_* DOCX_PAGE;
```


### typedef DOCX_FINDER

```cpp
typedef struct _DOCX_PAGE_* DOCX_FINDER;
```



## Functions Documentation

### function DOCX_Document_open

```cpp
DOCX_DOC DOCX_Document_open(
    IRandomAccessStream^ rstream,
    String^ password,
    PDF_ERR * err
)
```


### function DOCX_Document_openStream

```cpp
DOCX_DOC DOCX_Document_openStream(
    IPDFStream * str_obj,
    String^ password,
    PDF_ERR * err
)
```


### function DOCX_Document_openPath

```cpp
DOCX_DOC DOCX_Document_openPath(
    String^ path,
    String^ password,
    PDF_ERR * err
)
```


### function DOCX_Document_close

```cpp
void DOCX_Document_close(
    DOCX_DOC doc
)
```


### function DOCX_Document_getPagesMaxSize

```cpp
bool DOCX_Document_getPagesMaxSize(
    DOCX_DOC doc,
    PDF_POINT * ret
)
```


### function DOCX_Document_getPageWidth

```cpp
float DOCX_Document_getPageWidth(
    DOCX_DOC doc,
    int pageno
)
```


### function DOCX_Document_getPageHeight

```cpp
float DOCX_Document_getPageHeight(
    DOCX_DOC doc,
    int pageno
)
```


### function DOCX_Document_getPageCount

```cpp
int DOCX_Document_getPageCount(
    DOCX_DOC doc
)
```


### function DOCX_Document_exportPDF

```cpp
bool DOCX_Document_exportPDF(
    DOCX_DOC doc,
    PDF_DOC pdf
)
```


### function DOCX_Document_getPage

```cpp
DOCX_PAGE DOCX_Document_getPage(
    DOCX_DOC doc,
    int pageno
)
```


### function DOCX_Page_renderPrepare

```cpp
void DOCX_Page_renderPrepare(
    DOCX_PAGE page,
    PDF_DIB dib
)
```


### function DOCX_Page_render

```cpp
bool DOCX_Page_render(
    DOCX_PAGE page,
    PDF_DIB dib,
    float scale,
    int orgx,
    int orgy,
    int quality
)
```


### function DOCX_Page_renderCancel

```cpp
void DOCX_Page_renderCancel(
    DOCX_PAGE page
)
```


### function DOCX_Page_renderIsFinished

```cpp
bool DOCX_Page_renderIsFinished(
    DOCX_PAGE page
)
```


### function DOCX_Page_objsStart

```cpp
void DOCX_Page_objsStart(
    DOCX_PAGE page
)
```


### function DOCX_Page_getHLink

```cpp
String DOCX_Page_getHLink(
    DOCX_PAGE page,
    float x,
    float y
)
```


### function DOCX_Page_objsGetCharCount

```cpp
int DOCX_Page_objsGetCharCount(
    DOCX_PAGE page
)
```


### function DOCX_Page_objsGetCharIndex

```cpp
int DOCX_Page_objsGetCharIndex(
    DOCX_PAGE page,
    const PDF_POINT * pt
)
```


### function DOCX_Page_objsGetString

```cpp
String DOCX_Page_objsGetString(
    DOCX_PAGE page,
    int from,
    int to
)
```


### function DOCX_Page_objsAlignWord

```cpp
int DOCX_Page_objsAlignWord(
    DOCX_PAGE page,
    int from,
    int dir
)
```


### function DOCX_Page_objsGetCharRect

```cpp
bool DOCX_Page_objsGetCharRect(
    DOCX_PAGE page,
    int index,
    PDF_RECT * rect
)
```


### function DOCX_Page_close

```cpp
void DOCX_Page_close(
    DOCX_PAGE page
)
```


### function DOCX_Page_findOpen

```cpp
DOCX_FINDER DOCX_Page_findOpen(
    DOCX_PAGE page,
    String^ str,
    bool match_case,
    bool whole_word
)
```


### function DOCX_Page_findOpen2

```cpp
DOCX_FINDER DOCX_Page_findOpen2(
    DOCX_PAGE page,
    String^ str,
    bool match_case,
    bool whole_word,
    bool skip_blanks
)
```


### function DOCX_Page_findGetCount

```cpp
int DOCX_Page_findGetCount(
    DOCX_FINDER finder
)
```


### function DOCX_Page_findGetFirstChar

```cpp
int DOCX_Page_findGetFirstChar(
    DOCX_FINDER finder,
    int index
)
```


### function DOCX_Page_findGetEndChar

```cpp
int DOCX_Page_findGetEndChar(
    DOCX_FINDER finder,
    int index
)
```


### function DOCX_Page_findClose

```cpp
void DOCX_Page_findClose(
    DOCX_FINDER finder
)
```




## Source code

```cpp
#pragma once

#include "UWPCom.h"
#ifdef __cplusplus
extern "C" {
#endif

typedef struct _DOCX_DOC_* DOCX_DOC;
typedef struct _DOCX_PAGE_* DOCX_PAGE;
typedef struct _DOCX_PAGE_* DOCX_FINDER;
DOCX_DOC DOCX_Document_open(IRandomAccessStream^ rstream, String^ password, PDF_ERR* err);
DOCX_DOC DOCX_Document_openStream(IPDFStream* str_obj, String^ password, PDF_ERR* err);
DOCX_DOC DOCX_Document_openPath(String^ path, String^ password, PDF_ERR* err);
void DOCX_Document_close(DOCX_DOC doc);
bool DOCX_Document_getPagesMaxSize(DOCX_DOC doc, PDF_POINT* ret);
float DOCX_Document_getPageWidth(DOCX_DOC doc, int pageno);
float DOCX_Document_getPageHeight(DOCX_DOC doc, int pageno);
int DOCX_Document_getPageCount(DOCX_DOC doc);
bool DOCX_Document_exportPDF(DOCX_DOC doc, PDF_DOC pdf);
DOCX_PAGE DOCX_Document_getPage(DOCX_DOC doc, int pageno);
void DOCX_Page_renderPrepare(DOCX_PAGE page, PDF_DIB dib);
bool DOCX_Page_render(DOCX_PAGE page, PDF_DIB dib, float scale, int orgx, int orgy, int quality);
void DOCX_Page_renderCancel(DOCX_PAGE page);
bool DOCX_Page_renderIsFinished(DOCX_PAGE page);
void DOCX_Page_objsStart(DOCX_PAGE page);
String^ DOCX_Page_getHLink(DOCX_PAGE page, float x, float y);
int DOCX_Page_objsGetCharCount(DOCX_PAGE page);
int DOCX_Page_objsGetCharIndex(DOCX_PAGE page, const PDF_POINT* pt);
String^ DOCX_Page_objsGetString(DOCX_PAGE page, int from, int to);
int DOCX_Page_objsAlignWord(DOCX_PAGE page, int from, int dir);
bool DOCX_Page_objsGetCharRect(DOCX_PAGE page, int index, PDF_RECT* rect);
void DOCX_Page_close(DOCX_PAGE page);
DOCX_FINDER DOCX_Page_findOpen(DOCX_PAGE page, String^ str, bool match_case, bool whole_word);
DOCX_FINDER DOCX_Page_findOpen2(DOCX_PAGE page, String^ str, bool match_case, bool whole_word, bool skip_blanks);
int DOCX_Page_findGetCount(DOCX_FINDER finder);
int DOCX_Page_findGetFirstChar(DOCX_FINDER finder, int index);
int DOCX_Page_findGetEndChar(DOCX_FINDER finder, int index);
void DOCX_Page_findClose(DOCX_FINDER finder);


#ifdef __cplusplus
}
#endif
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
