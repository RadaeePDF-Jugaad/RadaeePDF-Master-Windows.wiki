---
title: RDPDFReader.PDFReaderPage
summary: 可用于自身或导航至 Frame 内部的空白页。 

---

# RDPDFReader::PDFReaderPage



可用于自身或导航至 Frame 内部的空白页。 

Inherits from Page, [RDDLib::reader::IPDFViewListener](RDDLib.reader.IPDFViewListener), [RDDLib::reader::IThumbListener](RDDLib.reader.IThumbListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFReaderPage](RDPDFReader.PDFReaderPage#function-pdfreaderpage)**() |
| void | **[OnPDFPageUpdated](RDPDFReader.PDFReaderPage#function-onpdfpageupdated)**(int pageno) |
| void | **[OnPDFScaleChanged](RDPDFReader.PDFReaderPage#function-onpdfscalechanged)**(double scale) |
| void | **[OnPDFPageChanged](RDPDFReader.PDFReaderPage#function-onpdfpagechanged)**(int pageno)<br>fired when page no changed.  |
| void | **[OnPDFSingleTapped](RDPDFReader.PDFReaderPage#function-onpdfsingletapped)**(float x, float y)<br>fired when single tapped on page, without annotations.  |
| void | **[OnPDFPageTapped](RDPDFReader.PDFReaderPage#function-onpdfpagetapped)**(int pageno) |
| void | **[OnPDFLongPressed](RDPDFReader.PDFReaderPage#function-onpdflongpressed)**(float x, float y) |
| void | **[OnPDFFound](RDPDFReader.PDFReaderPage#function-onpdffound)**(bool found) |
| void | **[OnPDFSelecting](RDPDFReader.PDFReaderPage#function-onpdfselecting)**(Canvas canvas, [RDRect](RDDLib.comm.RDRect) rect1, [RDRect](RDDLib.comm.RDRect) rect2) |
| void | **[OnPDFSelected](RDPDFReader.PDFReaderPage#function-onpdfselected)**()<br>fired when text selected.  |
| async void | **[OnPDFAnnotClicked](RDPDFReader.PDFReaderPage#function-onpdfannotclicked)**([PDFPage](RDDLib.pdf.PDFPage) page, int pageno, [PDFAnnot](RDDLib.pdf.PDFAnnot) annot, [RDRect](RDDLib.comm.RDRect) rect) |
| void | **[OnPDFAnnotEnd](RDPDFReader.PDFReaderPage#function-onpdfannotend)**()<br>fired when annotation status leaved.  |
| void | **[OnPDFAnnotGoto](RDPDFReader.PDFReaderPage#function-onpdfannotgoto)**(int pageno)<br>fired when goto link annotation performed.  |
| void | **[OnPDFAnnotURI](RDPDFReader.PDFReaderPage#function-onpdfannoturi)**(string uri) |
| void | **[OnPDFAnnotRichMedia](RDPDFReader.PDFReaderPage#function-onpdfannotrichmedia)**([PDFAnnot](RDDLib.pdf.PDFAnnot) annot) |
| void | **[OnPDFAnnotRendition](RDPDFReader.PDFReaderPage#function-onpdfannotrendition)**([PDFAnnot](RDDLib.pdf.PDFAnnot) annot) |
| void | **[OnPDFAnnotPopup](RDPDFReader.PDFReaderPage#function-onpdfannotpopup)**([PDFAnnot](RDDLib.pdf.PDFAnnot) annot, string subj, string text) |
| void | **[OnPDFAnnotRemoteDest](RDPDFReader.PDFReaderPage#function-onpdfannotremotedest)**(string dest) |
| void | **[OnPDFAnnotFileLink](RDPDFReader.PDFReaderPage#function-onpdfannotfilelink)**(string filelink) |
| void | **[vClose](RDPDFReader.PDFReaderPage#function-vclose)**(bool close_doc) |
| void | **[OnAppClose](RDPDFReader.PDFReaderPage#function-onappclose)**(SystemNavigationCloseRequestedPreviewEventArgs eve) |
| void | **[OnPageSelected](RDPDFReader.PDFReaderPage#function-onpageselected)**(int pageno) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| override void | **[OnNavigatedTo](RDPDFReader.PDFReaderPage#function-onnavigatedto)**(NavigationEventArgs e) |
| override void | **[OnNavigatingFrom](RDPDFReader.PDFReaderPage#function-onnavigatingfrom)**(NavigatingCancelEventArgs e) |

## Public Functions Documentation

### function PDFReaderPage

```csharp
PDFReaderPage()
```


### function OnPDFPageUpdated

```csharp
void OnPDFPageUpdated(
    int pageno
)
```


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFPageUpdated](RDDLib.reader.IPDFViewListener#function-onpdfpageupdated)


### function OnPDFScaleChanged

```csharp
void OnPDFScaleChanged(
    double scale
)
```


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFScaleChanged](RDDLib.reader.IPDFViewListener#function-onpdfscalechanged)


### function OnPDFPageChanged

```csharp
void OnPDFPageChanged(
    int pageno
)
```

fired when page no changed. 

**Parameters**: 

  * **pageno** page NO.


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFPageChanged](RDDLib.reader.IPDFViewListener#function-onpdfpagechanged)


### function OnPDFSingleTapped

```csharp
void OnPDFSingleTapped(
    float x,
    float y
)
```

fired when single tapped on page, without annotations. 

**Parameters**: 

  * **x** 
  * **y** 


**Return**: 

**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFSingleTapped](RDDLib.reader.IPDFViewListener#function-onpdfsingletapped)


### function OnPDFPageTapped

```csharp
void OnPDFPageTapped(
    int pageno
)
```


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFPageTapped](RDDLib.reader.IPDFViewListener#function-onpdfpagetapped)


### function OnPDFLongPressed

```csharp
void OnPDFLongPressed(
    float x,
    float y
)
```


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFLongPressed](RDDLib.reader.IPDFViewListener#function-onpdflongpressed)


### function OnPDFFound

```csharp
void OnPDFFound(
    bool found
)
```


### function OnPDFSelecting

```csharp
void OnPDFSelecting(
    Canvas canvas,
    RDRect rect1,
    RDRect rect2
)
```


### function OnPDFSelected

```csharp
void OnPDFSelected()
```

fired when text selected. 

**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFSelected](RDDLib.reader.IPDFViewListener#function-onpdfselected)


using vGetSelText to get texts. using vSelEnd to end selecting status. using vSelMarkup to set markup annotation. 


### function OnPDFAnnotClicked

```csharp
async void OnPDFAnnotClicked(
    PDFPage page,
    int pageno,
    PDFAnnot annot,
    RDRect rect
)
```


### function OnPDFAnnotEnd

```csharp
void OnPDFAnnotEnd()
```

fired when annotation status leaved. 

**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFAnnotEnd](RDDLib.reader.IPDFViewListener#function-onpdfannotend)


### function OnPDFAnnotGoto

```csharp
void OnPDFAnnotGoto(
    int pageno
)
```

fired when goto link annotation performed. 

**Parameters**: 

  * **pageno** 


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFAnnotGoto](RDDLib.reader.IPDFViewListener#function-onpdfannotgoto)


### function OnPDFAnnotURI

```csharp
void OnPDFAnnotURI(
    string uri
)
```


### function OnPDFAnnotRichMedia

```csharp
void OnPDFAnnotRichMedia(
    PDFAnnot annot
)
```


### function OnPDFAnnotRendition

```csharp
void OnPDFAnnotRendition(
    PDFAnnot annot
)
```


### function OnPDFAnnotPopup

```csharp
void OnPDFAnnotPopup(
    PDFAnnot annot,
    string subj,
    string text
)
```


### function OnPDFAnnotRemoteDest

```csharp
void OnPDFAnnotRemoteDest(
    string dest
)
```


### function OnPDFAnnotFileLink

```csharp
void OnPDFAnnotFileLink(
    string filelink
)
```


### function vClose

```csharp
void vClose(
    bool close_doc
)
```


### function OnAppClose

```csharp
void OnAppClose(
    SystemNavigationCloseRequestedPreviewEventArgs eve
)
```


### function OnPageSelected

```csharp
void OnPageSelected(
    int pageno
)
```


**Reimplements**: [RDDLib::reader::IThumbListener::OnPageSelected](RDDLib.reader.IThumbListener#function-onpageselected)


## Protected Functions Documentation

### function OnNavigatedTo

```csharp
override void OnNavigatedTo(
    NavigationEventArgs e
)
```


### function OnNavigatingFrom

```csharp
override void OnNavigatingFrom(
    NavigatingCancelEventArgs e
)
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100