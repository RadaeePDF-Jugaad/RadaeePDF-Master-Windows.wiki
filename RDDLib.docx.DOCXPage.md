---
title: RDDLib.docx.DOCXPage

---

# RDDLib::docx::DOCXPage






`#include <RDDOCX.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[RenderPrepare](RDDLib.docx.DOCXPage#function-renderprepare)**([RDDIB](RDDLib.comm.RDDIB)^ dib)<br>prepare to render.  |
| void | **[RenderPrepare](RDDLib.docx.DOCXPage#function-renderprepare)**()<br>Prepare to render.  |
| Boolean | **[Render](RDDLib.docx.DOCXPage#function-render)**([RDDIB](RDDLib.comm.RDDIB)^ dib, float scale, int orgx, int orgy, int quality)<br>Render page to [RDDIB]() object.  |
| void | **[RenderCancel](RDDLib.docx.DOCXPage#function-rendercancel)**()<br>set page status to cancelled and cancel render function.  |
| Boolean | **[RenderIsFinished](RDDLib.docx.DOCXPage#function-renderisfinished)**()<br>check if page rendering is finished.  |
| void | **[ObjsStart](RDDLib.docx.DOCXPage#function-objsstart)**()<br>get text objects to memory.  |
| int | **[ObjsGetCharCount](RDDLib.docx.DOCXPage#function-objsgetcharcount)**()<br>get chars count in this page.  |
| [RDRect](RDDLib.comm.RDRect) | **[ObjsGetCharRect](RDDLib.docx.DOCXPage#function-objsgetcharrect)**(int index)<br>get char's box in PDF coordinate system, this can be invoked after ObjsStart  |
| int | **[ObjsGetCharIndex](RDDLib.docx.DOCXPage#function-objsgetcharindex)**(float x, float y)<br>get char index nearest to point  |
| int | **[ObjsAlignWord](RDDLib.docx.DOCXPage#function-objsalignword)**(int index, int dir)<br>get index aligned by word.  |
| String ^ | **[ObjsGetString](RDDLib.docx.DOCXPage#function-objsgetstring)**(int from, int to)<br>get string from range.  |
| String ^ | **[GetHLink](RDDLib.docx.DOCXPage#function-gethlink)**(float x, float y) |
| [DOCXFinder](RDDLib.docx.DOCXFinder) ^ | **[GetFinder](RDDLib.docx.DOCXPage#function-getfinder)**(String^ key, Boolean match_case, Boolean whole_word)<br>create a find session.  |
| [DOCXFinder](RDDLib.docx.DOCXFinder) ^ | **[GetFinder](RDDLib.docx.DOCXPage#function-getfinder)**(String^ key, Boolean match_case, Boolean whole_word, Boolean skip_blanks)<br>create a find session.  |
| void | **[Close](RDDLib.docx.DOCXPage#function-close)**()<br>Close page object and free memory.  |

## Public Functions Documentation

### function RenderPrepare

```cpp
inline void RenderPrepare(
    RDDIB^ dib
)
```

prepare to render. 

**Parameters**: 

  * **dib** DIB object to render. get from Global.dibGet() or null. 


it reset dib pixels to white value, and reset page status.

 if dib is null, only to reset page status. 


### function RenderPrepare

```cpp
inline void RenderPrepare()
```

Prepare to render. 

### function Render

```cpp
inline Boolean Render(
    RDDIB^ dib,
    float scale,
    int orgx,
    int orgy,
    int quality
)
```

Render page to [RDDIB]() object. 

**Parameters**: 

  * **dib** [RDDIB](RDDLib.comm.RDDIB) object to render to
  * **scale** Scale size which will be applied for rendering
  * **orgx** Original x coordinate to start rendering
  * **orgy** Original y coordinate to start rendering
  * **quality** Render quality. Available values: 0: poor quality 1: normal quality 2: best quality


**Return**: True if successed, otherwise false

this function returned for cancelled or finished. Before render, [RenderPrepare()](RDDLib.docx.DOCXPage#function-renderprepare) method must be invoked.


### function RenderCancel

```cpp
inline void RenderCancel()
```

set page status to cancelled and cancel render function. 

### function RenderIsFinished

```cpp
inline Boolean RenderIsFinished()
```

check if page rendering is finished. 

**Return**: true or false 

### function ObjsStart

```cpp
inline void ObjsStart()
```

get text objects to memory. 



 a standard license is required for this method 


### function ObjsGetCharCount

```cpp
inline int ObjsGetCharCount()
```

get chars count in this page. 

**Return**: count or 0 if ObjsStart not invoked. 

this can be invoked after ObjsStart

 a standard license is required for this method 


### function ObjsGetCharRect

```cpp
inline RDRect ObjsGetCharRect(
    int index
)
```

get char's box in PDF coordinate system, this can be invoked after ObjsStart 

**Parameters**: 

  * **index** 0 based unicode index. 
  * **vals** return 4 elements for PDF rectangle. 


### function ObjsGetCharIndex

```cpp
inline int ObjsGetCharIndex(
    float x,
    float y
)
```

get char index nearest to point 

**Parameters**: 

  * **pt** point as [x,y] in PDF coordinate. 


**Return**: char index or -1 failed. 

### function ObjsAlignWord

```cpp
inline int ObjsAlignWord(
    int index,
    int dir
)
```

get index aligned by word. 

**Parameters**: 

  * **from** 0 based unicode index. 
  * **dir** if dir < 0, get start index of the word. otherwise get last index of the word. 


**Return**: new index value. 

this can be invoked after ObjsStart 


### function ObjsGetString

```cpp
inline String ^ ObjsGetString(
    int from,
    int to
)
```

get string from range. 

**Parameters**: 

  * **from** 0 based unicode index. 
  * **to** 0 based unicode index. 


**Return**: string or null. 

this can be invoked after ObjsStart 


### function GetHLink

```cpp
inline String ^ GetHLink(
    float x,
    float y
)
```


### function GetFinder

```cpp
inline DOCXFinder ^ GetFinder(
    String^ key,
    Boolean match_case,
    Boolean whole_word
)
```

create a find session. 

**Parameters**: 

  * **str** key string to find. 
  * **match_case** match case? 
  * **whole_word** match whole word? 


**Return**: handle of find session, or 0 if no found. 

this can be invoked after ObjsStart 


### function GetFinder

```cpp
inline DOCXFinder ^ GetFinder(
    String^ key,
    Boolean match_case,
    Boolean whole_word,
    Boolean skip_blanks
)
```

create a find session. 

**Parameters**: 

  * **str** key string to find. 
  * **match_case** match case? 
  * **whole_word** match whole word? 
  * **skip_blank** skip blank? 


**Return**: handle of find session, or 0 if no found. 

this can be invoked after ObjsStart

 this function treats line break as blank char. 


### function Close

```cpp
inline void Close()
```

Close page object and free memory. 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100