---
title: RDDLib.reader.IPDFOPItem

---

# RDDLib::reader::IPDFOPItem






`#include <PDFViewer.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[undo](RDDLib.reader.IPDFOPItem#function-undo)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc)<br>Perform an undo to last operation.  |
| void | **[redo](RDDLib.reader.IPDFOPItem#function-redo)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc)<br>Perform an redo to last operation.  |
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

  * **doc** [PDFDoc](RDDLib.pdf.PDFDoc) object to perform the undo operation


### function redo

```cpp
void redo(
    PDFDoc^ doc
)
```

Perform an redo to last operation. 

**Parameters**: 

  * **doc** [PDFDoc](RDDLib.pdf.PDFDoc) object to perform the redo operation


### function get_cur

```cpp
int get_cur()
```

Get current operation. 

**Return**: 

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

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100