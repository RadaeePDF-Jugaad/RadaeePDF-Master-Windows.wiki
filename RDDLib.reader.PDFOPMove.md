---
title: RDDLib.reader.PDFOPMove

---

# RDDLib::reader::PDFOPMove





Inherits from RDDLib::reader::PDFOPItem

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFOPMove](RDDLib.reader.PDFOPMove#function-pdfopmove)**(int src_pageno, [RDRect](RDDLib.comm.RDRect) src_rect, int dst_pageno, int dst_idx, [RDRect](RDDLib.comm.RDRect) dst_rect) |
| void | **[undo](RDDLib.reader.PDFOPMove#function-undo)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc) override |
| void | **[redo](RDDLib.reader.PDFOPMove#function-redo)**([PDFDoc](RDDLib.pdf.PDFDoc)^ doc) override |
| int | **[get_pgno](RDDLib.reader.PDFOPMove#function-get-pgno)**(int idx) override |

## Public Functions Documentation

### function PDFOPMove

```cpp
inline PDFOPMove(
    int src_pageno,
    RDRect src_rect,
    int dst_pageno,
    int dst_idx,
    RDRect dst_rect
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