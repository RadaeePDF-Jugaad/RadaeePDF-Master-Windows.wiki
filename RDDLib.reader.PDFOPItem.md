---
title: RDDLib.reader.PDFOPItem

---

# RDDLib::reader::PDFOPItem





Inherits from [RDDLib::reader::IPDFOPItem](RDDLib.reader.IPDFOPItem)

Inherited by [RDDLib::reader::sealed](RDDLib.reader.sealed)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual void | **[undo](classRDDLib.reader.PDFOPItem#function-undo)**(PDFDoc^ doc) =0<br>Perform an undo to last operation.  |
| virtual void | **[redo](classRDDLib.reader.PDFOPItem#function-redo)**(PDFDoc^ doc) =0<br>Perform an redo to last operation.  |
| virtual int | **[get_pgno](classRDDLib.reader.PDFOPItem#function-get-pgno)**(int idx) =0<br>Get 0 based page index of specified operation.  |
| virtual int | **[get_cur](classRDDLib.reader.PDFOPItem#function-get-cur)**()<br>Get current operation.  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| internal | **[__pad0__](classRDDLib.reader.PDFOPItem#variable---pad0--)**  |
| internal int | **[idx](classRDDLib.reader.PDFOPItem#variable-idx)**  |
| | **[m_idx](classRDDLib.reader.PDFOPItem#variable-m-idx)**  |
| | **[m_prev](classRDDLib.reader.PDFOPItem#variable-m-prev)**  |
| | **[m_next](classRDDLib.reader.PDFOPItem#variable-m-next)**  |
| int | **[m_pageno](classRDDLib.reader.PDFOPItem#variable-m-pageno)**  |
| int | **[m_idx](classRDDLib.reader.PDFOPItem#variable-m-idx)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_prev](classRDDLib.reader.PDFOPItem#variable-m-prev)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_next](classRDDLib.reader.PDFOPItem#variable-m-next)**  |

## Public Functions Documentation

### function undo

```cpp
virtual void undo(
    PDFDoc^ doc
) =0
```

Perform an undo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the undo operation


**Reimplements**: [RDDLib::reader::IPDFOPItem::undo](interfaceRDDLib.reader.IPDFOPItem#function-undo)


**Reimplemented by**: [RDDLib::reader::sealed::undo](classRDDLib.reader.sealed#function-undo), [RDDLib::reader::sealed::undo](classRDDLib.reader.sealed#function-undo), [RDDLib::reader::sealed::undo](classRDDLib.reader.sealed#function-undo)


### function redo

```cpp
virtual void redo(
    PDFDoc^ doc
) =0
```

Perform an redo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the redo operation


**Reimplements**: [RDDLib::reader::IPDFOPItem::redo](interfaceRDDLib.reader.IPDFOPItem#function-redo)


**Reimplemented by**: [RDDLib::reader::sealed::redo](classRDDLib.reader.sealed#function-redo), [RDDLib::reader::sealed::redo](classRDDLib.reader.sealed#function-redo), [RDDLib::reader::sealed::redo](classRDDLib.reader.sealed#function-redo)


### function get_pgno

```cpp
virtual int get_pgno(
    int idx
) =0
```

Get 0 based page index of specified operation. 

**Parameters**: 

  * **idx** Index of operation


**Return**: 

**Reimplements**: [RDDLib::reader::IPDFOPItem::get_pgno](interfaceRDDLib.reader.IPDFOPItem#function-get-pgno)


**Reimplemented by**: [RDDLib::reader::sealed::get_pgno](classRDDLib.reader.sealed#function-get-pgno), [RDDLib::reader::sealed::get_pgno](classRDDLib.reader.sealed#function-get-pgno), [RDDLib::reader::sealed::get_pgno](classRDDLib.reader.sealed#function-get-pgno)


### function get_cur

```cpp
inline virtual int get_cur()
```

Get current operation. 

**Return**: 

**Reimplements**: [RDDLib::reader::IPDFOPItem::get_cur](interfaceRDDLib.reader.IPDFOPItem#function-get-cur)


## Public Attributes Documentation

### variable __pad0__

```cpp
internal __pad0__;
```


### variable idx

```cpp
internal int idx {
                m_pageno = pageno;
```


### variable m_idx

```cpp
m_idx = idx;
```


### variable m_prev

```cpp
m_prev = nullptr;
```


### variable m_next

```cpp
m_next = nullptr;
```


### variable m_pageno

```cpp
int m_pageno;
```


### variable m_idx

```cpp
int m_idx;
```


### variable m_prev

```cpp
PDFOPItem m_prev;
```


### variable m_next

```cpp
PDFOPItem m_next;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100