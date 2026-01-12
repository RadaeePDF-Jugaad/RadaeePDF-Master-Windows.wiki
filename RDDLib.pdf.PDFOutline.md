---
title: RDDLib.pdf.PDFOutline
summary: Outline node class. 

---

# RDDLib::pdf::PDFOutline



Outline node class. 


`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| PDFOutline ^ | **[GetNext](RDDLib.pdf.PDFOutline#function-getnext)**()<br>get next outline node.  |
| PDFOutline ^ | **[GetChild](RDDLib.pdf.PDFOutline#function-getchild)**()<br>get first child outline node.  |
| Boolean | **[AddNext](RDDLib.pdf.PDFOutline#function-addnext)**(String ^ label, int dest, float y)<br>insert outline after of this Outline.  |
| Boolean | **[AddChild](RDDLib.pdf.PDFOutline#function-addchild)**(String ^ label, int dest, float y)<br>insert outline as first child of this Outline.  |
| Boolean | **[RemoveFromDoc](RDDLib.pdf.PDFOutline#function-removefromdoc)**()<br>remove this Outline, and all children of this Outline.  |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| String^ | **[label](RDDLib.pdf.PDFOutline#property-label)** <br>label of Outline  |
| int | **[dest](RDDLib.pdf.PDFOutline#property-dest)** <br>destination jumping page NO of Outline.  |
| Array< int >^ | **[dest_para](RDDLib.pdf.PDFOutline#property-dest-para)**  |

## Public Functions Documentation

### function GetNext

```cpp
PDFOutline ^ GetNext()
```

get next outline node. 

**Return**: Next PDF outline node if exist, otherwise nullptr

Get next PDF outline node.


### function GetChild

```cpp
PDFOutline ^ GetChild()
```

get first child outline node. 

**Return**: First child node of current PDF outline node if exist, otherwise nullptr

Get first child of current PDF outline node.


### function AddNext

```cpp
Boolean AddNext(
    String ^ label,
    int dest,
    float y
)
```

insert outline after of this Outline. 

**Parameters**: 

  * **label** Label of the new node
  * **dest** Destiny postion which the new node is pointing at
  * **y** Offset of the destiny postion


**Return**: True if successed, otherwise false

Append a PDF outline node to current.


### function AddChild

```cpp
Boolean AddChild(
    String ^ label,
    int dest,
    float y
)
```

insert outline as first child of this Outline. 

**Parameters**: 

  * **label** Label of the new node
  * **dest** Destiny postion which the new node is pointing at
  * **y** Offset of the destiny postion


**Return**: True if successed, otherwise false

Add a PDF outline node as child to current.


### function RemoveFromDoc

```cpp
Boolean RemoveFromDoc()
```

remove this Outline, and all children of this Outline. 

**Return**: True if successed, otherwise false

Remove a PDF outline node from PDF document.


## Public Property Documentation

### property label

```cpp
String^ label;
```

label of Outline 

### property dest

```cpp
int dest;
```

destination jumping page NO of Outline. 

### property dest_para

```cpp
Array< int >^ dest_para;
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100