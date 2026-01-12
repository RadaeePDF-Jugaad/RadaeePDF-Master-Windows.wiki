---
title: RDDLib.reader.IPDFViewListener

---

# RDDLib::reader::IPDFViewListener






`#include <PDFViewer.h>`

Inherited by [RDPDFReader.PDFReaderPage](RDPDFReader.PDFReaderPage)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[OnPDFPageUpdated](RDDLib.reader.IPDFViewListener#function-onpdfpageupdated)**(int pageno) |
| void | **[OnPDFScaleChanged](RDDLib.reader.IPDFViewListener#function-onpdfscalechanged)**(double scale) |
| void | **[OnPDFPageChanged](RDDLib.reader.IPDFViewListener#function-onpdfpagechanged)**(int pageno)<br>fired when page no changed.  |
| void | **[OnPDFSingleTapped](RDDLib.reader.IPDFViewListener#function-onpdfsingletapped)**(float x, float y)<br>fired when single tapped on page, without annotations.  |
| void | **[OnPDFPageTapped](RDDLib.reader.IPDFViewListener#function-onpdfpagetapped)**(int pageno) |
| void | **[OnPDFLongPressed](RDDLib.reader.IPDFViewListener#function-onpdflongpressed)**(float x, float y) |
| void | **[OnPDFFound](RDDLib.reader.IPDFViewListener#function-onpdffound)**(Boolean found)<br>fired when text found.  |
| void | **[OnPDFSelecting](RDDLib.reader.IPDFViewListener#function-onpdfselecting)**(Canvas^ canvas, [RDRect](RDDLib.comm.RDRect) rect1, [RDRect](RDDLib.comm.RDRect) rect2)<br>fired when selecting.  |
| void | **[OnPDFSelected](RDDLib.reader.IPDFViewListener#function-onpdfselected)**()<br>fired when text selected.  |
| void | **[OnPDFAnnotClicked](RDDLib.reader.IPDFViewListener#function-onpdfannotclicked)**([PDFPage](RDDLib.pdf.PDFPage)^ page, int pageno, [PDFAnnot](RDDLib.pdf.PDFAnnot)^ annot, [RDRect](RDDLib.comm.RDRect) rect)<br>fired when an annotation single tapped.  |
| void | **[OnPDFAnnotEnd](RDDLib.reader.IPDFViewListener#function-onpdfannotend)**()<br>fired when annotation status leaved.  |
| void | **[OnPDFAnnotGoto](RDDLib.reader.IPDFViewListener#function-onpdfannotgoto)**(int pageno)<br>fired when goto link annotation performed.  |
| void | **[OnPDFAnnotURI](RDDLib.reader.IPDFViewListener#function-onpdfannoturi)**(String^ uri)<br>fired when uri link annotation performed.  |
| void | **[OnPDFAnnotRichMedia](RDDLib.reader.IPDFViewListener#function-onpdfannotrichmedia)**([PDFAnnot](RDDLib.pdf.PDFAnnot)^ annot)<br>fired when an annotation with rich media performed  |
| void | **[OnPDFAnnotRendition](RDDLib.reader.IPDFViewListener#function-onpdfannotrendition)**([PDFAnnot](RDDLib.pdf.PDFAnnot)^ annot) |
| void | **[OnPDFAnnotPopup](RDDLib.reader.IPDFViewListener#function-onpdfannotpopup)**([PDFAnnot](RDDLib.pdf.PDFAnnot)^ annot, String^ subj, String^ text)<br>fired when vAnnotPerform invoked or Note Annotation added.  |
| void | **[OnPDFAnnotRemoteDest](RDDLib.reader.IPDFViewListener#function-onpdfannotremotedest)**(String^ dest)<br>fired when remote destination (external file) annotation performed.  |
| void | **[OnPDFAnnotFileLink](RDDLib.reader.IPDFViewListener#function-onpdfannotfilelink)**(String^ filelink)<br>fired when file link annotation performed.  |

## Public Functions Documentation

### function OnPDFPageUpdated

```cpp
void OnPDFPageUpdated(
    int pageno
)
```


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFPageUpdated](RDPDFReader.PDFReaderPage#function-onpdfpageupdated)


### function OnPDFScaleChanged

```cpp
void OnPDFScaleChanged(
    double scale
)
```


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFScaleChanged](RDPDFReader.PDFReaderPage#function-onpdfscalechanged)


### function OnPDFPageChanged

```cpp
void OnPDFPageChanged(
    int pageno
)
```

fired when page no changed. 

**Parameters**: 

  * **pageno** page NO.


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFPageChanged](RDPDFReader.PDFReaderPage#function-onpdfpagechanged)


### function OnPDFSingleTapped

```cpp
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

**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFSingleTapped](RDPDFReader.PDFReaderPage#function-onpdfsingletapped)


### function OnPDFPageTapped

```cpp
void OnPDFPageTapped(
    int pageno
)
```


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFPageTapped](RDPDFReader.PDFReaderPage#function-onpdfpagetapped)


### function OnPDFLongPressed

```cpp
void OnPDFLongPressed(
    float x,
    float y
)
```


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFLongPressed](RDPDFReader.PDFReaderPage#function-onpdflongpressed)


### function OnPDFFound

```cpp
void OnPDFFound(
    Boolean found
)
```

fired when text found. 

**Parameters**: 

  * **found** true if found, false if end of PDF.


### function OnPDFSelecting

```cpp
void OnPDFSelecting(
    Canvas^ canvas,
    RDRect rect1,
    RDRect rect2
)
```

fired when selecting. 

**Parameters**: 

  * **canvas** Canvas object to draw.
  * **rect1** first char's location, in Canvas coordinate.
  * **rect2** last char's location, in Canvas coordinate.


### function OnPDFSelected

```cpp
void OnPDFSelected()
```

fired when text selected. 

**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFSelected](RDPDFReader.PDFReaderPage#function-onpdfselected)


using vGetSelText to get texts. using vSelEnd to end selecting status. using vSelMarkup to set markup annotation. 


### function OnPDFAnnotClicked

```cpp
void OnPDFAnnotClicked(
    PDFPage^ page,
    int pageno,
    PDFAnnot^ annot,
    RDRect rect
)
```

fired when an annotation single tapped. 

**Parameters**: 

  * **page** page object annotation included.
  * **annot** clicked annotation.


this means enter into annotation status.


### function OnPDFAnnotEnd

```cpp
void OnPDFAnnotEnd()
```

fired when annotation status leaved. 

**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFAnnotEnd](RDPDFReader.PDFReaderPage#function-onpdfannotend)


### function OnPDFAnnotGoto

```cpp
void OnPDFAnnotGoto(
    int pageno
)
```

fired when goto link annotation performed. 

**Parameters**: 

  * **pageno** 


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFAnnotGoto](RDPDFReader.PDFReaderPage#function-onpdfannotgoto)


### function OnPDFAnnotURI

```cpp
void OnPDFAnnotURI(
    String^ uri
)
```

fired when uri link annotation performed. 

**Parameters**: 

  * **uri** uri address.


### function OnPDFAnnotRichMedia

```cpp
void OnPDFAnnotRichMedia(
    PDFAnnot^ annot
)
```

fired when an annotation with rich media performed 

**Parameters**: 

  * **annot** Annotation object


### function OnPDFAnnotRendition

```cpp
void OnPDFAnnotRendition(
    PDFAnnot^ annot
)
```


### function OnPDFAnnotPopup

```cpp
void OnPDFAnnotPopup(
    PDFAnnot^ annot,
    String^ subj,
    String^ text
)
```

fired when vAnnotPerform invoked or Note Annotation added. 

**Parameters**: 

  * **annot** Annotation object
  * **subj** subject
  * **text** text in popup window


### function OnPDFAnnotRemoteDest

```cpp
void OnPDFAnnotRemoteDest(
    String^ dest
)
```

fired when remote destination (external file) annotation performed. 

**Parameters**: 

  * **dest** remote dest (the external file name with optional page number).


### function OnPDFAnnotFileLink

```cpp
void OnPDFAnnotFileLink(
    String^ filelink
)
```

fired when file link annotation performed. 

**Parameters**: 

  * **filelink** file link annotation path.


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100