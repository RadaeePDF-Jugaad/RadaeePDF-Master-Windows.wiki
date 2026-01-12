---
title: RDDLib.reader.PDFOPStack

---

# RDDLib::reader::PDFOPStack






`#include <PDFViewer.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFOPStack](RDDLib.reader.PDFOPStack#function-pdfopstack)**() |
| void | **[push](RDDLib.reader.PDFOPStack#function-push)**([IPDFOPItem](RDDLib.reader.IPDFOPItem)^ item) |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) ^ | **[undo](RDDLib.reader.PDFOPStack#function-undo)**() |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) ^ | **[redo](RDDLib.reader.PDFOPStack#function-redo)**() |
| bool | **[has_undo](RDDLib.reader.PDFOPStack#function-has-undo)**() |
| bool | **[has_redo](RDDLib.reader.PDFOPStack#function-has-redo)**() |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) ^ | **[new_add](RDDLib.reader.PDFOPStack#function-new-add)**(int pageno, [PDFPage](RDDLib.pdf.PDFPage)^ page, int idx) |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) ^ | **[new_del](RDDLib.reader.PDFOPStack#function-new-del)**(int pageno, [PDFPage](RDDLib.pdf.PDFPage)^ page, int idx) |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) ^ | **[new_move](RDDLib.reader.PDFOPStack#function-new-move)**(int src_pageno, [RDRect](RDDLib.comm.RDRect) src_rect, int dst_pageno, int dst_idx, [RDRect](RDDLib.comm.RDRect) dst_rect) |

## Public Functions Documentation

### function PDFOPStack

```cpp
inline PDFOPStack()
```


### function push

```cpp
inline void push(
    IPDFOPItem^ item
)
```


### function undo

```cpp
inline IPDFOPItem ^ undo()
```


### function redo

```cpp
inline IPDFOPItem ^ redo()
```


### function has_undo

```cpp
inline bool has_undo()
```


### function has_redo

```cpp
inline bool has_redo()
```


### function new_add

```cpp
static inline IPDFOPItem ^ new_add(
    int pageno,
    PDFPage^ page,
    int idx
)
```


### function new_del

```cpp
static inline IPDFOPItem ^ new_del(
    int pageno,
    PDFPage^ page,
    int idx
)
```


### function new_move

```cpp
static inline IPDFOPItem ^ new_move(
    int src_pageno,
    RDRect src_rect,
    int dst_pageno,
    int dst_idx,
    RDRect dst_rect
)
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100