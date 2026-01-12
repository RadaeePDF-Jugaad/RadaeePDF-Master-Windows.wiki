---
title: RDDLib.docx.DOCXFinder

---

# RDDLib::docx::DOCXFinder






`#include <RDDOCX.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| int | **[GetCount](RDDLib.docx.DOCXFinder#function-getcount)**()<br>Get find count in current page.  |
| int | **[GetFirstChar](RDDLib.docx.DOCXFinder#function-getfirstchar)**(int index)<br>Get first char index.  |
| int | **[GetLastChar](RDDLib.docx.DOCXFinder#function-getlastchar)**(int index)<br>Get last char index.  |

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


**Return**: The first char index of texts, see: ObjsGetString. range:[0, ObjsGetCharCount()-1]

### function GetLastChar

```cpp
inline int GetLastChar(
    int index
)
```

Get last char index. 

**Parameters**: 

  * **index** 0 based index value. range:[0, FindGetCount()-1]


**Return**: The last char index of texts, see: ObjsGetString. range:[0, ObjsGetCharCount()-1]

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100