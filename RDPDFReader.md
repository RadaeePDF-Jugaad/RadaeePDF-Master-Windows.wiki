---
title: RDPDFReader

---

# RDPDFReader



## Namespaces

| Name           |
| -------------- |
| **[RDPDFReader::Dialogs](RDPDFReader.Dialogs)**  |
| **[RDPDFReader::annotui](RDPDFReader.annotui)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[RDPDFReader::PDFPageUIHandler](RDPDFReader.PDFPageUIHandler)**  |
| class | **[RDPDFReader::PDFPageThread](RDPDFReader.PDFPageThread)**  |
| class | **[RDPDFReader::PDFPageCanvas](RDPDFReader.PDFPageCanvas)**  |
| class | **[RDPDFReader::PDFPageList](RDPDFReader.PDFPageList)**  |
| class | **[RDPDFReader::AppBarEmpty](RDPDFReader.AppBarEmpty)**  |
| class | **[RDPDFReader::PDFPagesView](RDPDFReader.PDFPagesView)**  |
| class | **[RDPDFReader::PDFReaderPara](RDPDFReader.PDFReaderPara)**  |
| class | **[RDPDFReader::AttachmentItem](RDPDFReader.AttachmentItem)**  |
| class | **[RDPDFReader::PDFReaderPage](RDPDFReader.PDFReaderPage)** <br>可用于自身或导航至 Frame 内部的空白页。  |
| class | **[RDPDFReader::UIPageItem](RDPDFReader.UIPageItem)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| delegate void | **[OnPageConfirmHandler](RDPDFReader#function-onpageconfirmhandler)**(int[] rotates, bool[] deletes) |
| delegate void | **[OnPageClickedHandler](RDPDFReader#function-onpageclickedhandler)**(int pageNo) |
| delegate void | **[OnPDFPageCloseHandler](RDPDFReader#function-onpdfpageclosehandler)**(int vmode, [PDFPos](RDDLib.pdfv.PDFPos) pos) |
| delegate void | **[OnPageClicked](RDPDFReader#function-onpageclicked)**(int pageNo) |


## Functions Documentation

### function OnPageConfirmHandler

```csharp
delegate void OnPageConfirmHandler(
    int[] rotates,
    bool[] deletes
)
```


### function OnPageClickedHandler

```csharp
delegate void OnPageClickedHandler(
    int pageNo
)
```


### function OnPDFPageCloseHandler

```csharp
delegate void OnPDFPageCloseHandler(
    int vmode,
    PDFPos pos
)
```


### function OnPageClicked

```csharp
delegate void OnPageClicked(
    int pageNo
)
```






-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100