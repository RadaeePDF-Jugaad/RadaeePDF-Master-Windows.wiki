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
| | **[PDFReaderPage](Classes/classRDPDFReader.PDFReaderPage.md#function-pdfreaderpage)**() |
| void | **[OnPDFPageUpdated](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfpageupdated)**(int pageno) |
| void | **[OnPDFScaleChanged](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfscalechanged)**(double scale) |
| void | **[OnPDFPageChanged](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfpagechanged)**(int pageno)<br>fired when page no changed.  |
| void | **[OnPDFSingleTapped](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfsingletapped)**(float x, float y)<br>fired when single tapped on page, without annotations.  |
| void | **[OnPDFPageTapped](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfpagetapped)**(int pageno) |
| void | **[OnPDFLongPressed](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdflongpressed)**(float x, float y) |
| void | **[OnPDFFound](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdffound)**(bool found) |
| void | **[OnPDFSelecting](RDDLib.comm.RDRect) rect2) |
| void | **[OnPDFSelected](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfselected)**()<br>fired when text selected.  |
| async void | **[OnPDFAnnotClicked](RDDLib.comm.RDRect) rect) |
| void | **[OnPDFAnnotEnd](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfannotend)**()<br>fired when annotation status leaved.  |
| void | **[OnPDFAnnotGoto](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfannotgoto)**(int pageno)<br>fired when goto link annotation performed.  |
| void | **[OnPDFAnnotURI](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfannoturi)**(string uri) |
| void | **[OnPDFAnnotRichMedia](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfannotrichmedia)**(PDFAnnot annot) |
| void | **[OnPDFAnnotRendition](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfannotrendition)**(PDFAnnot annot) |
| void | **[OnPDFAnnotPopup](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfannotpopup)**(PDFAnnot annot, string subj, string text) |
| void | **[OnPDFAnnotRemoteDest](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfannotremotedest)**(string dest) |
| void | **[OnPDFAnnotFileLink](Classes/classRDPDFReader.PDFReaderPage.md#function-onpdfannotfilelink)**(string filelink) |
| void | **[vClose](Classes/classRDPDFReader.PDFReaderPage.md#function-vclose)**(bool close_doc) |
| void | **[OnAppClose](Classes/classRDPDFReader.PDFReaderPage.md#function-onappclose)**(SystemNavigationCloseRequestedPreviewEventArgs eve) |
| void | **[OnPageSelected](Classes/classRDPDFReader.PDFReaderPage.md#function-onpageselected)**(int pageno) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| override void | **[OnNavigatedTo](Classes/classRDPDFReader.PDFReaderPage.md#function-onnavigatedto)**(NavigationEventArgs e) |
| override void | **[OnNavigatingFrom](Classes/classRDPDFReader.PDFReaderPage.md#function-onnavigatingfrom)**(NavigatingCancelEventArgs e) |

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


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFPageUpdated](Classes/interfaceRDDLib.reader.IPDFViewListener.md#function-onpdfpageupdated)


### function OnPDFScaleChanged

```csharp
void OnPDFScaleChanged(
    double scale
)
```


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFScaleChanged](Classes/interfaceRDDLib.reader.IPDFViewListener.md#function-onpdfscalechanged)


### function OnPDFPageChanged

```csharp
void OnPDFPageChanged(
    int pageno
)
```

fired when page no changed. 

**Parameters**: 

  * **pageno** page NO.


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFPageChanged](Classes/interfaceRDDLib.reader.IPDFViewListener.md#function-onpdfpagechanged)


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

**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFSingleTapped](Classes/interfaceRDDLib.reader.IPDFViewListener.md#function-onpdfsingletapped)


### function OnPDFPageTapped

```csharp
void OnPDFPageTapped(
    int pageno
)
```


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFPageTapped](Classes/interfaceRDDLib.reader.IPDFViewListener.md#function-onpdfpagetapped)


### function OnPDFLongPressed

```csharp
void OnPDFLongPressed(
    float x,
    float y
)
```


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFLongPressed](Classes/interfaceRDDLib.reader.IPDFViewListener.md#function-onpdflongpressed)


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

**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFSelected](Classes/interfaceRDDLib.reader.IPDFViewListener.md#function-onpdfselected)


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

**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFAnnotEnd](Classes/interfaceRDDLib.reader.IPDFViewListener.md#function-onpdfannotend)


### function OnPDFAnnotGoto

```csharp
void OnPDFAnnotGoto(
    int pageno
)
```

fired when goto link annotation performed. 

**Parameters**: 

  * **pageno** 


**Reimplements**: [RDDLib::reader::IPDFViewListener::OnPDFAnnotGoto](Classes/interfaceRDDLib.reader.IPDFViewListener.md#function-onpdfannotgoto)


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


**Reimplements**: [RDDLib::reader::IThumbListener::OnPageSelected](Classes/interfaceRDDLib.reader.IThumbListener.md#function-onpageselected)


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