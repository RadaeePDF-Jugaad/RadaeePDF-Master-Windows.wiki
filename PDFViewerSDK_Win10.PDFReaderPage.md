---
title: PDFViewerSDK_Win10.PDFReaderPage
summary: An empty page that can be used on its own or navigated to within a Frame. 

---

# PDFViewerSDK_Win10::PDFReaderPage



An empty page that can be used on its own or navigated to within a Frame. 

Inherits from Page, PDFView.PDFViewListener

## Public Events

|                | Name           |
| -------------- | -------------- |
| [OnPageCloseHandler](PDFViewerSDK_Win10#function-onpageclosehandler) | **[OnPageClose](PDFViewerSDK_Win10.PDFReaderPage#event-onpageclose)**() |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFReaderPage](PDFViewerSDK_Win10.PDFReaderPage#function-pdfreaderpage)**() |
| void | **[OnPDFPageChanged](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfpagechanged)**(int pageno) |
| bool | **[OnPDFSingleTapped](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfsingletapped)**(float x, float y) |
| void | **[OnPDFLongPressed](PDFViewerSDK_Win10.PDFReaderPage#function-onpdflongpressed)**(float x, float y) |
| void | **[OnPDFFound](PDFViewerSDK_Win10.PDFReaderPage#function-onpdffound)**(bool found) |
| void | **[OnPDFPageDisplayed](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfpagedisplayed)**(Canvas canvas, PDFVPage vpage) |
| void | **[OnPDFSelecting](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfselecting)**(Canvas canvas, PDFRect rect1, PDFRect rect2) |
| string | **[Between](PDFViewerSDK_Win10.PDFReaderPage#function-between)**(string STR, string FirstString, string LastString) |
| void | **[OnPDFSelected](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfselected)**() |
| void | **[OnPDFAnnotClicked](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfannotclicked)**(PDFPage page, PDFAnnot annot) |
| void | **[OnPDFAnnotEnd](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfannotend)**() |
| void | **[OnPDFAnnotGoto](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfannotgoto)**(int pageno) |
| async void | **[OnPDFAnnotURI](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfannoturi)**(string uri) |
| async Task | **[OnPDFAnnotRichMediaAsync](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfannotrichmediaasync)**(PDFAnnot annot) |
| void | **[OnPDFAnnotPopup](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfannotpopup)**(PDFAnnot annot, string subj, string text) |
| async void | **[OnPDFAnnotRemoteDest](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfannotremotedest)**(string dest) |
| async void | **[OnPDFAnnotFileLink](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfannotfilelink)**(string filelink) |
| void | **[OnPDFPageTapped](PDFViewerSDK_Win10.PDFReaderPage#function-onpdfpagetapped)**(PDFVPage vpage) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| override void | **[OnNavigatedTo](PDFViewerSDK_Win10.PDFReaderPage#function-onnavigatedto)**(NavigationEventArgs e)<br>在此页将要在 Frame 中显示时进行调用。  |

## Public Events Documentation

### event OnPageClose

```csharp
static OnPageCloseHandler OnPageClose()
```


## Public Functions Documentation

### function PDFReaderPage

```csharp
PDFReaderPage()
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


### function Between

```csharp
string Between(
    string STR,
    string FirstString,
    string LastString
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
async void OnPDFAnnotURI(
    string uri
)
```


### function OnPDFAnnotRichMediaAsync

```csharp
async Task OnPDFAnnotRichMediaAsync(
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
async void OnPDFAnnotRemoteDest(
    string dest
)
```


### function OnPDFAnnotFileLink

```csharp
async void OnPDFAnnotFileLink(
    string filelink
)
```


### function OnPDFPageTapped

```csharp
void OnPDFPageTapped(
    PDFVPage vpage
)
```


## Protected Functions Documentation

### function OnNavigatedTo

```csharp
override void OnNavigatedTo(
    NavigationEventArgs e
)
```

在此页将要在 Frame 中显示时进行调用。 

**Parameters**: 

  * **e** 描述如何访问此页的事件数据。Parameter 属性通常用于配置页。


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100