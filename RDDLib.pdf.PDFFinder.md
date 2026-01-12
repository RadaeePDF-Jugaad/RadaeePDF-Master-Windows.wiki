---
title: RDDLib.pdf.PDFFinder

---

# RDDLib::pdf::PDFFinder






`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| int | **[GetCount](RDDLib.pdf.PDFFinder#function-getcount)**()<br>get matched count in this page.  |
| int | **[GetFirstChar](RDDLib.pdf.PDFFinder#function-getfirstchar)**(int index)<br>get first char index.  |
| int | **[GetLastChar](RDDLib.pdf.PDFFinder#function-getlastchar)**(int index) |

## Public Functions Documentation

### function GetCount

```cpp
inline int GetCount()
```

get matched count in this page. 

**Return**: count or 0 if no found. 

### function GetFirstChar

```cpp
inline int GetFirstChar(
    int index
)
```

get first char index. 

**Parameters**: 

  * **index** 0 based index value. range:[0, FindGetCount()-1] 


**Return**: the first char index of texts, see: ObjsGetString. range:[0, ObjsGetCharCount()-1] 

### function GetLastChar

```cpp
inline int GetLastChar(
    int index
)
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100