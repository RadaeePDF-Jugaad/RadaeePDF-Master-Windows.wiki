---
title: RDPDFReader.PDFPageList

---

# RDPDFReader::PDFPageList





## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[vOnUpdatePage](RDPDFReader.UIPageItem) item) |
| void | **[PDFOpen](classRDPDFReader.PDFPageList#function-pdfopen)**(ScrollViewer view, PDFDoc doc) |
| delegate void | **[PageClickCallback](classRDPDFReader.PDFPageList#function-pageclickcallback)**(int pageNo) |
| void | **[PDFClose](classRDPDFReader.PDFPageList#function-pdfclose)**() |
| int[] | **[PDFGetRotate](classRDPDFReader.PDFPageList#function-pdfgetrotate)**() |
| bool[] | **[PDFGetRemove](classRDPDFReader.PDFPageList#function-pdfgetremove)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [PageClickCallback](classRDPDFReader.PDFPageList#function-pageclickcallback) | **[mPageClickCallback](classRDPDFReader.PDFPageList#variable-mpageclickcallback)**  |

## Public Functions Documentation

### function vOnUpdatePage

```csharp
void vOnUpdatePage(
    UIPageItem item
)
```


### function PDFOpen

```csharp
void PDFOpen(
    ScrollViewer view,
    PDFDoc doc
)
```


### function PageClickCallback

```csharp
delegate void PageClickCallback(
    int pageNo
)
```


### function PDFClose

```csharp
void PDFClose()
```


### function PDFGetRotate

```csharp
int[] PDFGetRotate()
```


### function PDFGetRemove

```csharp
bool[] PDFGetRemove()
```


## Public Attributes Documentation

### variable mPageClickCallback

```csharp
PageClickCallback mPageClickCallback;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100