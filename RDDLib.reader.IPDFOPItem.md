---
title: RDDLib.reader.IPDFOPItem

---

# RDDLib::reader::IPDFOPItem






`#include <PDFViewer.h>`

Inherited by [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[undo](RDDLib.reader.IPDFOPItem#function-undo)**(PDFDoc^ doc)<br>Perform an undo to last operation.  |
| void | **[redo](RDDLib.reader.IPDFOPItem#function-redo)**(PDFDoc^ doc)<br>Perform an redo to last operation.  |
| int | **[get_cur](RDDLib.reader.IPDFOPItem#function-get-cur)**()<br>Get current operation.  |
| int | **[get_pgno](RDDLib.reader.IPDFOPItem#function-get-pgno)**(int idx)<br>Get 0 based page index of specified operation.  |

## Public Functions Documentation

### function undo

```cpp
void undo(
    PDFDoc^ doc
)
```

Perform an undo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the undo operation


**Reimplemented by**: [RDDLib::reader::PDFOPItem::undo](RDDLib.reader.PDFOPItem#function-undo), [RDDLib::reader::sealed::undo](RDDLib.reader.sealed#function-undo), [RDDLib::reader::sealed::undo](RDDLib.reader.sealed#function-undo), [RDDLib::reader::sealed::undo](RDDLib.reader.sealed#function-undo)


### function redo

```cpp
void redo(
    PDFDoc^ doc
)
```

Perform an redo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the redo operation


**Reimplemented by**: [RDDLib::reader::PDFOPItem::redo](RDDLib.reader.PDFOPItem#function-redo), [RDDLib::reader::sealed::redo](RDDLib.reader.sealed#function-redo), [RDDLib::reader::sealed::redo](RDDLib.reader.sealed#function-redo), [RDDLib::reader::sealed::redo](RDDLib.reader.sealed#function-redo)


### function get_cur

```cpp
int get_cur()
```

Get current operation. 

**Return**: 

**Reimplemented by**: [RDDLib::reader::PDFOPItem::get_cur](RDDLib.reader.PDFOPItem#function-get-cur)


### function get_pgno

```cpp
int get_pgno(
    int idx
)
```

Get 0 based page index of specified operation. 

**Parameters**: 

  * **idx** Index of operation


**Return**: 

**Reimplemented by**: [RDDLib::reader::PDFOPItem::get_pgno](RDDLib.reader.PDFOPItem#function-get-pgno), [RDDLib::reader::sealed::get_pgno](RDDLib.reader.sealed#function-get-pgno), [RDDLib::reader::sealed::get_pgno](RDDLib.reader.sealed#function-get-pgno), [RDDLib::reader::sealed::get_pgno](RDDLib.reader.sealed#function-get-pgno)


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100