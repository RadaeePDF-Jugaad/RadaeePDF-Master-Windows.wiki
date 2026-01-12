---
title: RDDLib.reader.PDFOPItem

---

# RDDLib::reader::PDFOPItem





Inherits from [RDDLib::reader::IPDFOPItem](RDDLib.reader.IPDFOPItem)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual void | **[undo](RDDLib.reader.PDFOPItem#function-undo)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc) =0 |
| virtual void | **[redo](RDDLib.reader.PDFOPItem#function-redo)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc) =0 |
| virtual int | **[get_pgno](RDDLib.reader.PDFOPItem#function-get-pgno)**(int idx) =0 |
| virtual int | **[get_cur](RDDLib.reader.PDFOPItem#function-get-cur)**() |

## Public Functions Documentation

### function undo

```cpp
virtual void undo(
    PDFDoc^ doc
) =0
```


### function redo

```cpp
virtual void redo(
    PDFDoc^ doc
) =0
```


### function get_pgno

```cpp
virtual int get_pgno(
    int idx
) =0
```


### function get_cur

```cpp
inline virtual int get_cur()
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100