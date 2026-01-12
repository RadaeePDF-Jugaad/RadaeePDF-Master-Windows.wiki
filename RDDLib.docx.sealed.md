---
title: RDDLib.docx.sealed

---

# RDDLib::docx::sealed






`#include <RDDOCX.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| int | **[GetCount](classRDDLib.docx.sealed#function-getcount)**()<br>Get find count in current page.  |
| int | **[GetFirstChar](classRDDLib.docx.sealed#function-getfirstchar)**(int index)<br>Get first char index.  |
| int | **[GetLastChar](classRDDLib.docx.sealed#function-getlastchar)**(int index)<br>Get last char index.  |
| void | **[RenderPrepare](classRDDLib.docx.sealed#function-renderprepare)**(RDDIB^ dib)<br>prepare to render.  |
| void | **[RenderPrepare](classRDDLib.docx.sealed#function-renderprepare)**()<br>Prepare to render.  |
| Boolean | **[Render](classRDDLib.docx.sealed#function-render)**(RDDIB^ dib, float scale, int orgx, int orgy, int quality)<br>Render page to RDDIB object.  |
| void | **[RenderCancel](classRDDLib.docx.sealed#function-rendercancel)**()<br>set page status to cancelled and cancel render function.  |
| Boolean | **[RenderIsFinished](classRDDLib.docx.sealed#function-renderisfinished)**()<br>check if page rendering is finished.  |
| void | **[ObjsStart](classRDDLib.docx.sealed#function-objsstart)**()<br>get text objects to memory.  |
| int | **[ObjsGetCharCount](classRDDLib.docx.sealed#function-objsgetcharcount)**()<br>get chars count in this page.  |
| [RDRect](RDDLib.comm.RDRect) | **[ObjsGetCharRect](classRDDLib.docx.sealed#function-objsgetcharrect)**(int index)<br>get char's box in PDF coordinate system, this can be invoked after ObjsStart  |
| int | **[ObjsGetCharIndex](classRDDLib.docx.sealed#function-objsgetcharindex)**(float x, float y)<br>get char index nearest to point  |
| int | **[ObjsAlignWord](classRDDLib.docx.sealed#function-objsalignword)**(int index, int dir)<br>get index aligned by word.  |
| String | **[ObjsGetString](classRDDLib.docx.sealed#function-objsgetstring)**(int from, int to)<br>get string from range.  |
| String | **[GetHLink](classRDDLib.docx.sealed#function-gethlink)**(float x, float y) |
| [DOCXFinder](classRDDLib.docx.sealed#function-docxfinder) | **[GetFinder](classRDDLib.docx.sealed#function-getfinder)**(String^ key, Boolean match_case, Boolean whole_word)<br>create a find session.  |
| [DOCXFinder](classRDDLib.docx.sealed#function-docxfinder) | **[GetFinder](classRDDLib.docx.sealed#function-getfinder)**(String^ key, Boolean match_case, Boolean whole_word, Boolean skip_blanks)<br>create a find session.  |
| void | **[Close](classRDDLib.docx.sealed#function-close)**()<br>Close page object and free memory.  |
| | **[DOCXDoc](classRDDLib.docx.sealed#function-docxdoc)**() |
| [RD_ERROR](namespaceRDDLib.comm#enum-rd-error) | **[Open](classRDDLib.docx.sealed#function-open)**(IRandomAccessStream^ stream, String^ password)<br>open document.  |
| [RD_ERROR](RDDLib.comm.IRDStream)^ stream, String^ password)<br>Open a document in stream mode.  |
| [RD_ERROR](namespaceRDDLib.comm#enum-rd-error) | **[OpenPath](classRDDLib.docx.sealed#function-openpath)**(String^ path, String ^ password)<br>open document.  |
| void | **[Close](classRDDLib.docx.sealed#function-close)**()<br>Close opened document.  |
| | **[~DOCXDoc](classRDDLib.docx.sealed#function-~docxdoc)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| property [RDPoint](RDDLib.comm.RDPoint) | **[MaxPageSize](classRDDLib.docx.sealed#variable-maxpagesize)** <br>max width and max height of all pages.  |
| [DOCX_DOC](UWPDOCX.h#typedef-docx-doc) | **[m_doc](classRDDLib.docx.sealed#variable-m-doc)**  |
| DOCXStreamInner * | **[m_inner](classRDDLib.docx.sealed#variable-m-inner)**  |

## Public Functions Documentation

### function GetCount

```cpp
inline int GetCount()
```

Get find count in current page. 

**Return**: Count or 0 if no found.

### function GetFirstChar

```cpp
inline int GetFirstChar(
    int index
)
```

Get first char index. 

**Parameters**: 

  * **index** 0 based index value. range:[0, FindGetCount()-1]


**Return**: The first char index of texts, see: ObjsGetString. range:[0, [ObjsGetCharCount()](classRDDLib.docx.sealed#function-objsgetcharcount)-1]

### function GetLastChar

```cpp
inline int GetLastChar(
    int index
)
```

Get last char index. 

**Parameters**: 

  * **index** 0 based index value. range:[0, FindGetCount()-1]


**Return**: The last char index of texts, see: ObjsGetString. range:[0, [ObjsGetCharCount()](classRDDLib.docx.sealed#function-objsgetcharcount)-1]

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

Render page to RDDIB object. 

**Parameters**: 

  * **dib** RDDIB object to render to
  * **scale** Scale size which will be applied for rendering
  * **orgx** Original x coordinate to start rendering
  * **orgy** Original y coordinate to start rendering
  * **quality** Render quality. Available values: 0: poor quality 1: normal quality 2: best quality


**Return**: True if successed, otherwise false

this function returned for cancelled or finished. Before render, [RenderPrepare()](classRDDLib.docx.sealed#function-renderprepare) method must be invoked.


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
inline String ObjsGetString(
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
inline String GetHLink(
    float x,
    float y
)
```


### function GetFinder

```cpp
inline DOCXFinder GetFinder(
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
inline DOCXFinder GetFinder(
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

### function DOCXDoc

```cpp
inline DOCXDoc()
```


### function Open

```cpp
inline RD_ERROR Open(
    IRandomAccessStream^ stream,
    String^ password
)
```

open document. 

**Parameters**: 

  * **stream** IRandomAccessStream object. 
  * **password** password or null. 


**Return**: error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error 



 first time, SDK try password as user password, and then try password as owner password. 


### function OpenStream

```cpp
inline RD_ERROR OpenStream(
    IRDStream^ stream,
    String^ password
)
```

Open a document in stream mode. 

**Parameters**: 

  * **stream** A [IRDStream](RDDLib.comm.IRDStream) which provides the document content
  * **password** Password if the document is a password protected document


**Return**: A [RD_ERROR](namespaceRDDLib.comm#enum-rd-error) which indicate the result of opening the document. Please refer to definition of [RD_ERROR](namespaceRDDLib.comm#enum-rd-error) class for more details

### function OpenPath

```cpp
inline RD_ERROR OpenPath(
    String^ path,
    String ^ password
)
```

open document. 

**Parameters**: 

  * **path** PDF file to be open. 
  * **password** password or null. 


**Return**: error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error 



 first time, SDK try password as user password, and then try password as owner password. 


### function Close

```cpp
inline void Close()
```

Close opened document. 

### function ~DOCXDoc

```cpp
inline ~DOCXDoc()
```


## Public Attributes Documentation

### variable MaxPageSize

```cpp
property RDPoint MaxPageSize;
```

max width and max height of all pages. 

### variable m_doc

```cpp
DOCX_DOC m_doc;
```


### variable m_inner

```cpp
DOCXStreamInner * m_inner;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100