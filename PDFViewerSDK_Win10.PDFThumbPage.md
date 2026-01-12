---
title: PDFViewerSDK_Win10.PDFThumbPage
summary: An empty page that can be used on its own or navigated to within a Frame. 

---

# PDFViewerSDK_Win10::PDFThumbPage



An empty page that can be used on its own or navigated to within a Frame. 

Inherits from Page, PDFView.PDFViewListener

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFThumbPage](classPDFViewerSDK_Win10.PDFThumbPage#function-pdfthumbpage)**() |
| void | **[OnPDFPageChanged](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfpagechanged)**(int pageno) |
| bool | **[OnPDFSingleTapped](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfsingletapped)**(float x, float y) |
| void | **[OnPDFLongPressed](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdflongpressed)**(float x, float y) |
| void | **[OnPDFFound](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdffound)**(bool found) |
| void | **[OnPDFPageDisplayed](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfpagedisplayed)**(Canvas canvas, PDFVPage vpage) |
| void | **[OnPDFSelecting](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfselecting)**(Canvas canvas, PDFRect rect1, PDFRect rect2) |
| void | **[OnPDFSelected](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfselected)**() |
| void | **[OnPDFAnnotClicked](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfannotclicked)**(PDFPage page, PDFAnnot annot) |
| void | **[OnPDFAnnotEnd](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfannotend)**() |
| void | **[OnPDFAnnotGoto](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfannotgoto)**(int pageno) |
| void | **[OnPDFAnnotURI](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfannoturi)**(string uri) |
| void | **[OnPDFAnnotPopup](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfannotpopup)**(PDFAnnot annot, string subj, string text) |
| void | **[OnPDFAnnotRemoteDest](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfannotremotedest)**(string dest) |
| void | **[OnPDFAnnotFileLink](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfannotfilelink)**(string filelink) |
| void | **[OnPDFPageTapped](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfpagetapped)**(PDFVPage vpage) |
| System.Threading.Tasks.Task | **[OnPDFAnnotRichMediaAsync](classPDFViewerSDK_Win10.PDFThumbPage#function-onpdfannotrichmediaasync)**(PDFAnnot annot) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| override void | **[OnNavigatedTo](classPDFViewerSDK_Win10.PDFThumbPage#function-onnavigatedto)**(NavigationEventArgs e) |

## Public Functions Documentation

### function PDFThumbPage

```csharp
PDFThumbPage()
```


### function OnPDFPageChanged

```csharp
void OnPDFPageChanged(
    int pageno
)
```


### function OnPDFSingleTapped

```csharp
bool OnPDFSingleTapped(
    float x,
    float y
)
```


### function OnPDFLongPressed

```csharp
void OnPDFLongPressed(
    float x,
    float y
)
```


### function OnPDFFound

```csharp
void OnPDFFound(
    bool found
)
```


### function OnPDFPageDisplayed

```csharp
void OnPDFPageDisplayed(
    Canvas canvas,
    PDFVPage vpage
)
```


### function OnPDFSelecting

```csharp
void OnPDFSelecting(
    Canvas canvas,
    PDFRect rect1,
    PDFRect rect2
)
```


### function OnPDFSelected

```csharp
void OnPDFSelected()
```


### function OnPDFAnnotClicked

```csharp
void OnPDFAnnotClicked(
    PDFPage page,
    PDFAnnot annot
)
```


### function OnPDFAnnotEnd

```csharp
void OnPDFAnnotEnd()
```


### function OnPDFAnnotGoto

```csharp
void OnPDFAnnotGoto(
    int pageno
)
```


### function OnPDFAnnotURI

```csharp
void OnPDFAnnotURI(
    string uri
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


### function OnPDFPageTapped

```csharp
void OnPDFPageTapped(
    PDFVPage vpage
)
```


### function OnPDFAnnotRichMediaAsync

```csharp
System.Threading.Tasks.Task OnPDFAnnotRichMediaAsync(
    PDFAnnot annot
)
```


## Protected Functions Documentation

### function OnNavigatedTo

```csharp
override void OnNavigatedTo(
    NavigationEventArgs e
)
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100