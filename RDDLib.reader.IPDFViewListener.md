---
title: RDDLib.reader.IPDFViewListener

---

# RDDLib::reader::IPDFViewListener






`#include <PDFViewer.h>`

Inherited by [RDPDFReader.PDFReaderPage](RDPDFReader.PDFReaderPage)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[OnPDFPageUpdated](interfaceRDDLib.reader.IPDFViewListener#function-onpdfpageupdated)**(int pageno) |
| void | **[OnPDFScaleChanged](interfaceRDDLib.reader.IPDFViewListener#function-onpdfscalechanged)**(double scale) |
| void | **[OnPDFPageChanged](interfaceRDDLib.reader.IPDFViewListener#function-onpdfpagechanged)**(int pageno)<br>fired when page no changed.  |
| void | **[OnPDFSingleTapped](interfaceRDDLib.reader.IPDFViewListener#function-onpdfsingletapped)**(float x, float y)<br>fired when single tapped on page, without annotations.  |
| void | **[OnPDFPageTapped](interfaceRDDLib.reader.IPDFViewListener#function-onpdfpagetapped)**(int pageno) |
| void | **[OnPDFLongPressed](interfaceRDDLib.reader.IPDFViewListener#function-onpdflongpressed)**(float x, float y) |
| void | **[OnPDFFound](interfaceRDDLib.reader.IPDFViewListener#function-onpdffound)**(Boolean found)<br>fired when text found.  |
| void | **[OnPDFSelecting](RDDLib.comm.RDRect) rect2)<br>fired when selecting.  |
| void | **[OnPDFSelected](interfaceRDDLib.reader.IPDFViewListener#function-onpdfselected)**()<br>fired when text selected.  |
| void | **[OnPDFAnnotClicked](RDDLib.comm.RDRect) rect)<br>fired when an annotation single tapped.  |
| void | **[OnPDFAnnotEnd](interfaceRDDLib.reader.IPDFViewListener#function-onpdfannotend)**()<br>fired when annotation status leaved.  |
| void | **[OnPDFAnnotGoto](interfaceRDDLib.reader.IPDFViewListener#function-onpdfannotgoto)**(int pageno)<br>fired when goto link annotation performed.  |
| void | **[OnPDFAnnotURI](interfaceRDDLib.reader.IPDFViewListener#function-onpdfannoturi)**(String^ uri)<br>fired when uri link annotation performed.  |
| void | **[OnPDFAnnotRichMedia](interfaceRDDLib.reader.IPDFViewListener#function-onpdfannotrichmedia)**(PDFAnnot^ annot)<br>fired when an annotation with rich media performed  |
| void | **[OnPDFAnnotRendition](interfaceRDDLib.reader.IPDFViewListener#function-onpdfannotrendition)**(PDFAnnot^ annot) |
| void | **[OnPDFAnnotPopup](interfaceRDDLib.reader.IPDFViewListener#function-onpdfannotpopup)**(PDFAnnot^ annot, String^ subj, String^ text)<br>fired when vAnnotPerform invoked or Note Annotation added.  |
| void | **[OnPDFAnnotRemoteDest](interfaceRDDLib.reader.IPDFViewListener#function-onpdfannotremotedest)**(String^ dest)<br>fired when remote destination (external file) annotation performed.  |
| void | **[OnPDFAnnotFileLink](interfaceRDDLib.reader.IPDFViewListener#function-onpdfannotfilelink)**(String^ filelink)<br>fired when file link annotation performed.  |

## Public Functions Documentation

### function OnPDFPageUpdated

```cpp
void OnPDFPageUpdated(
    int pageno
)
```


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFPageUpdated](classRDPDFReader.PDFReaderPage#function-onpdfpageupdated)


### function OnPDFScaleChanged

```cpp
void OnPDFScaleChanged(
    double scale
)
```


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFScaleChanged](classRDPDFReader.PDFReaderPage#function-onpdfscalechanged)


### function OnPDFPageChanged

```cpp
void OnPDFPageChanged(
    int pageno
)
```

fired when page no changed. 

**Parameters**: 

  * **pageno** page NO.


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFPageChanged](classRDPDFReader.PDFReaderPage#function-onpdfpagechanged)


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

**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFSingleTapped](classRDPDFReader.PDFReaderPage#function-onpdfsingletapped)


### function OnPDFPageTapped

```cpp
void OnPDFPageTapped(
    int pageno
)
```


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFPageTapped](classRDPDFReader.PDFReaderPage#function-onpdfpagetapped)


### function OnPDFLongPressed

```cpp
void OnPDFLongPressed(
    float x,
    float y
)
```


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFLongPressed](classRDPDFReader.PDFReaderPage#function-onpdflongpressed)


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

**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFSelected](classRDPDFReader.PDFReaderPage#function-onpdfselected)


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

**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFAnnotEnd](classRDPDFReader.PDFReaderPage#function-onpdfannotend)


### function OnPDFAnnotGoto

```cpp
void OnPDFAnnotGoto(
    int pageno
)
```

fired when goto link annotation performed. 

**Parameters**: 

  * **pageno** 


**Reimplemented by**: [RDPDFReader::PDFReaderPage::OnPDFAnnotGoto](classRDPDFReader.PDFReaderPage#function-onpdfannotgoto)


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

Updated on 2026-01-12 at 11:46:16 +0100