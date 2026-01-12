---
title: RDDLib.reader.PDFOPAdd

---

# RDDLib::reader::PDFOPAdd





Inherits from RDDLib::reader::PDFOPItem

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFOPAdd](RDDLib.reader.PDFOPAdd#function-pdfopadd)**(int pageno, [PDFPage](RDDLib.pdf.PDFPage)^ page, int idx) |
| void | **[undo](RDDLib.reader.PDFOPAdd#function-undo)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc) override |
| void | **[redo](RDDLib.reader.PDFOPAdd#function-redo)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc) override |
| int | **[get_pgno](RDDLib.reader.PDFOPAdd#function-get-pgno)**(int idx) override |

## Public Functions Documentation

### function PDFOPAdd

```cpp
inline PDFOPAdd(
    int pageno,
    PDFPage^ page,
    int idx
)
```


### function undo

```cpp
inline void undo(
    PDFDoc^ doc
) override
```


### function redo

```cpp
inline void redo(
    PDFDoc^ doc
) override
```


### function get_pgno

```cpp
inline int get_pgno(
    int idx
) override
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100