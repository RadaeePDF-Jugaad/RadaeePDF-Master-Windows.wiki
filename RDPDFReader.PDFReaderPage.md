---
title: RDPDFReader.PDFReaderPage
summary: 可用于自身或导航至 Frame 内部的空白页。 

---

# RDPDFReader::PDFReaderPage



可用于自身或导航至 Frame 内部的空白页。 

Inherits from Page, [RDDLib::reader::IPDFViewListener](RDDLib.reader.IThumbListener)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFReaderPage](classRDPDFReader.PDFReaderPage#function-pdfreaderpage)**() |
| void | **[OnPDFPageUpdated](classRDPDFReader.PDFReaderPage#function-onpdfpageupdated)**(int pageno) |
| void | **[OnPDFScaleChanged](classRDPDFReader.PDFReaderPage#function-onpdfscalechanged)**(double scale) |
| void | **[OnPDFPageChanged](classRDPDFReader.PDFReaderPage#function-onpdfpagechanged)**(int pageno)<br>fired when page no changed.  |
| void | **[OnPDFSingleTapped](classRDPDFReader.PDFReaderPage#function-onpdfsingletapped)**(float x, float y)<br>fired when single tapped on page, without annotations.  |
| void | **[OnPDFPageTapped](classRDPDFReader.PDFReaderPage#function-onpdfpagetapped)**(int pageno) |
| void | **[OnPDFLongPressed](classRDPDFReader.PDFReaderPage#function-onpdflongpressed)**(float x, float y) |
| void | **[OnPDFFound](classRDPDFReader.PDFReaderPage#function-onpdffound)**(bool found) |
| void | **[OnPDFSelecting](RDDLib.comm.RDRect) rect2) |
| void | **[OnPDFSelected](classRDPDFReader.PDFReaderPage#function-onpdfselected)**()<br>fired when text selected.  |
| async void | **[OnPDFAnnotClicked](RDDLib.comm.RDRect) rect) |
| void | **[OnPDFAnnotEnd](classRDPDFReader.PDFReaderPage#function-onpdfannotend)**()<br>fired when annotation status leaved.  |
| void | **[OnPDFAnnotGoto](classRDPDFReader.PDFReaderPage#function-onpdfannotgoto)**(int pageno)<br>fired when goto link annotation performed.  |
| void | **[OnPDFAnnotURI](classRDPDFReader.PDFReaderPage#function-onpdfannoturi)**(string uri) |
| void | **[OnPDFAnnotRichMedia](classRDPDFReader.PDFReaderPage#function-onpdfannotrichmedia)**(PDFAnnot annot) |
| void | **[OnPDFAnnotRendition](classRDPDFReader.PDFReaderPage#function-onpdfannotrendition)**(PDFAnnot annot) |
| void | **[OnPDFAnnotPopup](classRDPDFReader.PDFReaderPage#function-onpdfannotpopup)**(PDFAnnot annot, string subj, string text) |
| void | **[OnPDFAnnotRemoteDest](classRDPDFReader.PDFReaderPage#function-onpdfannotremotedest)**(string dest) |
| void | **[OnPDFAnnotFileLink](classRDPDFReader.PDFReaderPage#function-onpdfannotfilelink)**(string filelink) |
| void | **[vClose](classRDPDFReader.PDFReaderPage#function-vclose)**(bool close_doc) |
| void | **[OnAppClose](classRDPDFReader.PDFReaderPage#function-onappclose)**(SystemNavigationCloseRequestedPreviewEventArgs eve) |
| void | **[OnPageSelected](classRDPDFReader.PDFReaderPage#function-onpageselected)**(int pageno) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| override void | **[OnNavigatedTo](classRDPDFReader.PDFReaderPage#function-onnavigatedto)**(NavigationEventArgs e) |
| override void | **[OnNavigatingFrom](classRDPDFReader.PDFReaderPage#function-onnavigatingfrom)**(NavigatingCancelEventArgs e) |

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


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFPageUpdated](interfaceRDDLib.reader.IPDFViewListener#function-onpdfpageupdated)


### function OnPDFScaleChanged

```csharp
void OnPDFScaleChanged(
    double scale
)
```


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFScaleChanged](interfaceRDDLib.reader.IPDFViewListener#function-onpdfscalechanged)


### function OnPDFPageChanged

```csharp
void OnPDFPageChanged(
    int pageno
)
```

fired when page no changed. 

**Parameters**: 

  * **pageno** page NO.


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFPageChanged](interfaceRDDLib.reader.IPDFViewListener#function-onpdfpagechanged)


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

**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFSingleTapped](interfaceRDDLib.reader.IPDFViewListener#function-onpdfsingletapped)


### function OnPDFPageTapped

```csharp
void OnPDFPageTapped(
    int pageno
)
```


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFPageTapped](interfaceRDDLib.reader.IPDFViewListener#function-onpdfpagetapped)


### function OnPDFLongPressed

```csharp
void OnPDFLongPressed(
    float x,
    float y
)
```


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFLongPressed](interfaceRDDLib.reader.IPDFViewListener#function-onpdflongpressed)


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

**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFSelected](interfaceRDDLib.reader.IPDFViewListener#function-onpdfselected)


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

**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFAnnotEnd](interfaceRDDLib.reader.IPDFViewListener#function-onpdfannotend)


### function OnPDFAnnotGoto

```csharp
void OnPDFAnnotGoto(
    int pageno
)
```

fired when goto link annotation performed. 

**Parameters**: 

  * **pageno** 


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFAnnotGoto](interfaceRDDLib.reader.IPDFViewListener#function-onpdfannotgoto)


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


**Reimplements**: [RDDLib::reader::IThumbListener::OnPageSelected](interfaceRDDLib.reader.IThumbListener#function-onpageselected)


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

Updated on 2026-01-12 at 11:46:16 +0100