---
title: RDDLib.pdf.PDFObj

---

# RDDLib::pdf::PDFObj






`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFObj](RDDLib.pdf.PDFObj#function-pdfobj)**() |
| void | **[SetDictionary](RDDLib.pdf.PDFObj#function-setdictionary)**()<br>Set a [PDF_OBJ]() as dictionary.  |
| int | **[DictGetItemCount](RDDLib.pdf.PDFObj#function-dictgetitemcount)**()<br>Get dictionary item count.  |
| String ^ | **[DictGetItemTag](RDDLib.pdf.PDFObj#function-dictgetitemtag)**(int index)<br>Get tag of a dictionary item.  |
| [PDFObj](RDDLib.pdf.PDFObj#function-pdfobj) ^ | **[DictGetItem](RDDLib.pdf.PDFObj#function-dictgetitem)**(int index)<br>Get a dictionary item with index.  |
| [PDFObj](RDDLib.pdf.PDFObj#function-pdfobj) ^ | **[DictGetItem](RDDLib.pdf.PDFObj#function-dictgetitem)**(String ^ tag)<br>Get a dictionary item with tag.  |
| void | **[DictSetItem](RDDLib.pdf.PDFObj#function-dictsetitem)**(String ^ tag)<br>Set a dictionary item with tag.  |
| void | **[DictRemoveItem](RDDLib.pdf.PDFObj#function-dictremoveitem)**(String ^ tag)<br>Remove a dictionary item with tag.  |
| void | **[SetArray](RDDLib.pdf.PDFObj#function-setarray)**()<br>Set a [PDF_OBJ]() object as an array.  |
| int | **[ArrayGetItemCount](RDDLib.pdf.PDFObj#function-arraygetitemcount)**()<br>Get item count of an array.  |
| [PDFObj](RDDLib.pdf.PDFObj#function-pdfobj) ^ | **[ArrayGetItem](RDDLib.pdf.PDFObj#function-arraygetitem)**(int index)<br>Get an item from the array with index.  |
| void | **[ArrayAppendItem](RDDLib.pdf.PDFObj#function-arrayappenditem)**()<br>Append a new item to existing array.  |
| void | **[ArrayInsertItem](RDDLib.pdf.PDFObj#function-arrayinsertitem)**(int index)<br>Insert a new item to existing array with specified position.  |
| void | **[ArrayRemoveItem](RDDLib.pdf.PDFObj#function-arrayremoveitem)**(int index)<br>Remove an item from existing array with specified position.  |
| void | **[ArrayClear](RDDLib.pdf.PDFObj#function-arrayclear)**()<br>Clear all elements in existing array.  |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| int | **[type](RDDLib.pdf.PDFObj#property-type)**  |
| int | **[IntVal](RDDLib.pdf.PDFObj#property-intval)**  |
| float | **[RealVal](RDDLib.pdf.PDFObj#property-realval)**  |
| bool | **[BoolVal](RDDLib.pdf.PDFObj#property-boolval)**  |
| String^ | **[NameVal](RDDLib.pdf.PDFObj#property-nameval)**  |
| String^ | **[AsciiStringVal](RDDLib.pdf.PDFObj#property-asciistringval)**  |
| String^ | **[TextStringVal](RDDLib.pdf.PDFObj#property-textstringval)**  |
| Array< BYTE >^ | **[HexStringVal](RDDLib.pdf.PDFObj#property-hexstringval)**  |
| [PDFRef](RDDLib.pdf.PDFRef) | **[RefVal](RDDLib.pdf.PDFObj#property-refval)**  |

## Public Functions Documentation

### function PDFObj

```cpp
inline PDFObj()
```


### function SetDictionary

```cpp
inline void SetDictionary()
```

Set a [PDF_OBJ]() as dictionary. 

### function DictGetItemCount

```cpp
inline int DictGetItemCount()
```

Get dictionary item count. 

**Return**: Item count

### function DictGetItemTag

```cpp
inline String ^ DictGetItemTag(
    int index
)
```

Get tag of a dictionary item. 

**Parameters**: 

  * **index** Index of the item


**Return**: The tag content

### function DictGetItem

```cpp
inline PDFObj ^ DictGetItem(
    int index
)
```

Get a dictionary item with index. 

**Parameters**: 

  * **index** Index of the item


**Return**: A [PDFObj](RDDLib.pdf.PDFObj) object which is the item

### function DictGetItem

```cpp
inline PDFObj ^ DictGetItem(
    String ^ tag
)
```

Get a dictionary item with tag. 

**Parameters**: 

  * **tag** Tag of the item


**Return**: A [PDFObj](RDDLib.pdf.PDFObj) object which is the item

### function DictSetItem

```cpp
inline void DictSetItem(
    String ^ tag
)
```

Set a dictionary item with tag. 

**Parameters**: 

  * **tag** Tag of the item


### function DictRemoveItem

```cpp
inline void DictRemoveItem(
    String ^ tag
)
```

Remove a dictionary item with tag. 

**Parameters**: 

  * **tag** Tag of the item


### function SetArray

```cpp
inline void SetArray()
```

Set a [PDF_OBJ]() object as an array. 

### function ArrayGetItemCount

```cpp
inline int ArrayGetItemCount()
```

Get item count of an array. 

**Return**: The number of item count

### function ArrayGetItem

```cpp
inline PDFObj ^ ArrayGetItem(
    int index
)
```

Get an item from the array with index. 

**Parameters**: 

  * **index** Index of the item


**Return**: The item with the index if found

### function ArrayAppendItem

```cpp
inline void ArrayAppendItem()
```

Append a new item to existing array. 

### function ArrayInsertItem

```cpp
inline void ArrayInsertItem(
    int index
)
```

Insert a new item to existing array with specified position. 

**Parameters**: 

  * **index** The position to insert the item


### function ArrayRemoveItem

```cpp
inline void ArrayRemoveItem(
    int index
)
```

Remove an item from existing array with specified position. 

**Parameters**: 

  * **index** The position of the item to remove


### function ArrayClear

```cpp
inline void ArrayClear()
```

Clear all elements in existing array. 

## Public Property Documentation

### property type

```cpp
int type;
```


### property IntVal

```cpp
int IntVal;
```


### property RealVal

```cpp
float RealVal;
```


### property BoolVal

```cpp
bool BoolVal;
```


### property NameVal

```cpp
String^ NameVal;
```


### property AsciiStringVal

```cpp
String^ AsciiStringVal;
```


### property TextStringVal

```cpp
String^ TextStringVal;
```


### property HexStringVal

```cpp
Array< BYTE >^ HexStringVal;
```


### property RefVal

```cpp
PDFRef RefVal;
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100