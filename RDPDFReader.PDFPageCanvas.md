---
title: RDPDFReader.PDFPageCanvas

---

# RDPDFReader::PDFPageCanvas





Inherits from Canvas

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFPageCanvas](classRDPDFReader.PDFPageCanvas#function-pdfpagecanvas)**(PDFDoc doc) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| override Windows.Foundation.Size | **[MeasureOverride](classRDPDFReader.PDFPageCanvas#function-measureoverride)**(Windows.Foundation.Size size) |
| override Windows.Foundation.Size | **[ArrangeOverride](classRDPDFReader.PDFPageCanvas#function-arrangeoverride)**(Windows.Foundation.Size finalSize) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const int | **[CELL_W](classRDPDFReader.PDFPageCanvas#variable-cell-w)**  |
| const int | **[CELL_H](classRDPDFReader.PDFPageCanvas#variable-cell-h)**  |
| const int | **[CELL_GAP](classRDPDFReader.PDFPageCanvas#variable-cell-gap)**  |

## Public Functions Documentation

### function PDFPageCanvas

```csharp
PDFPageCanvas(
    PDFDoc doc
)
```


## Protected Functions Documentation

### function MeasureOverride

```csharp
override Windows.Foundation.Size MeasureOverride(
    Windows.Foundation.Size size
)
```


### function ArrangeOverride

```csharp
override Windows.Foundation.Size ArrangeOverride(
    Windows.Foundation.Size finalSize
)
```


## Public Attributes Documentation

### variable CELL_W

```csharp
static const int CELL_W = 200;
```


### variable CELL_H

```csharp
static const int CELL_H = 200 + 32;
```


### variable CELL_GAP

```csharp
static const int CELL_GAP = 8;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100