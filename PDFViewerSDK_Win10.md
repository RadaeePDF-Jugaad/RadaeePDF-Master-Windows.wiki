---
title: PDFViewerSDK_Win10

---

# PDFViewerSDK_Win10



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[PDFViewerSDK_Win10::AboutPage](PDFViewerSDK_Win10.AboutPage)** <br>An empty page that can be used on its own or navigated to within a Frame.  |
| class | **[PDFViewerSDK_Win10::Item](PDFViewerSDK_Win10.Item)**  |
| class | **[PDFViewerSDK_Win10::RecentListData](PDFViewerSDK_Win10.RecentListData)**  |
| class | **[PDFViewerSDK_Win10::MainPage](PDFViewerSDK_Win10.MainPage)** <br>An empty page that can be used on its own or navigated to within a Frame.  |
| class | **[PDFViewerSDK_Win10::MenuItem](PDFViewerSDK_Win10.MenuItem)**  |
| class | **[PDFViewerSDK_Win10::MenuDataSet](PDFViewerSDK_Win10.MenuDataSet)**  |
| class | **[PDFViewerSDK_Win10::PasswordControl](PDFViewerSDK_Win10.PasswordControl)**  |
| class | **[PDFViewerSDK_Win10::PDFReaderPage](PDFViewerSDK_Win10.PDFReaderPage)** <br>An empty page that can be used on its own or navigated to within a Frame.  |
| class | **[PDFViewerSDK_Win10::PDFThumbPage](PDFViewerSDK_Win10.PDFThumbPage)** <br>An empty page that can be used on its own or navigated to within a Frame.  |
| class | **[PDFViewerSDK_Win10::SaveDocControl](PDFViewerSDK_Win10.SaveDocControl)**  |
| class | **[PDFViewerSDK_Win10::TextAnnotControl](PDFViewerSDK_Win10.TextAnnotControl)**  |
| class | **[PDFViewerSDK_Win10::TextSelectionControl](PDFViewerSDK_Win10.TextSelectionControl)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| delegate void | **[OnDialogCloseHandler](namespacePDFViewerSDK_Win10#function-ondialogclosehandler)**(string password) |
| delegate void | **[OnPageCloseHandler](namespacePDFViewerSDK_Win10#function-onpageclosehandler)**(PDFView.PDFPos pos) |
| delegate void | **[OnCloseSaveDialogHandler](namespacePDFViewerSDK_Win10#function-onclosesavedialoghandler)**(int button) |
| delegate void | **[OnCloseDialogHandler](namespacePDFViewerSDK_Win10#function-onclosedialoghandler)**(String subject, String content, bool cancel, bool edit) |
| delegate void | **[OnCloseSelectDialogHandler](namespacePDFViewerSDK_Win10#function-oncloseselectdialoghandler)**(string selection, int selectType, bool cancel) |


## Functions Documentation

### function OnDialogCloseHandler

```csharp
delegate void OnDialogCloseHandler(
    string password
)
```


### function OnPageCloseHandler

```csharp
delegate void OnPageCloseHandler(
    PDFView.PDFPos pos
)
```


### function OnCloseSaveDialogHandler

```csharp
delegate void OnCloseSaveDialogHandler(
    int button
)
```


### function OnCloseDialogHandler

```csharp
delegate void OnCloseDialogHandler(
    String subject,
    String content,
    bool cancel,
    bool edit
)
```


### function OnCloseSelectDialogHandler

```csharp
delegate void OnCloseSelectDialogHandler(
    string selection,
    int selectType,
    bool cancel
)
```






-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100