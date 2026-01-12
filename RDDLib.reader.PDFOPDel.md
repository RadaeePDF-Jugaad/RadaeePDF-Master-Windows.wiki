---
title: RDDLib.reader.PDFOPDel

---

# RDDLib::reader::PDFOPDel





Inherits from RDDLib::reader::PDFOPItem

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFOPDel](RDDLib.reader.PDFOPDel#function-pdfopdel)**(int pageno, [PDFPage](RDDLib.pdf.PDFPage)^ page, int idx) |
| void | **[undo](RDDLib.reader.PDFOPDel#function-undo)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc) override |
| void | **[redo](RDDLib.reader.PDFOPDel#function-redo)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc) override |
| int | **[get_pgno](RDDLib.reader.PDFOPDel#function-get-pgno)**(int idx) override |

## Public Functions Documentation

### function PDFOPDel

```cpp
inline PDFOPDel(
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