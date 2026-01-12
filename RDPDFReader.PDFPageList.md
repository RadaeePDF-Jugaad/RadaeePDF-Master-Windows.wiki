---
title: RDPDFReader.PDFPageList

---

# RDPDFReader::PDFPageList





## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[vOnUpdatePage](RDPDFReader.PDFPageList#function-vonupdatepage)**([UIPageItem](RDPDFReader.UIPageItem) item) |
| void | **[PDFOpen](RDPDFReader.PDFPageList#function-pdfopen)**(ScrollViewer view, [PDFDoc](RDDLib.pdf.PDFDoc) doc) |
| delegate void | **[PageClickCallback](RDPDFReader.PDFPageList#function-pageclickcallback)**(int pageNo) |
| void | **[PDFClose](RDPDFReader.PDFPageList#function-pdfclose)**() |
| int[] | **[PDFGetRotate](RDPDFReader.PDFPageList#function-pdfgetrotate)**() |
| bool[] | **[PDFGetRemove](RDPDFReader.PDFPageList#function-pdfgetremove)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [PageClickCallback](RDPDFReader.PDFPageList#function-pageclickcallback) | **[mPageClickCallback](RDPDFReader.PDFPageList#variable-mpageclickcallback)**  |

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

Updated on 2026-01-12 at 15:52:22 +0100