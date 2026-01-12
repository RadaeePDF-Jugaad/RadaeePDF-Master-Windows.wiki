# class `PDFViewerSDK_Win10::PDFReaderPage` {#classPDFViewerSDK__Win10_1_1PDFReaderPage}

```
class PDFViewerSDK_Win10::PDFReaderPage
  : public Page
  : public PDFView.PDFViewListener
```  

An empty page that can be used on its own or navigated to within a Frame.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`PDFReaderPage`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1abd954937285d8a2347e214a2d01291ce)`()` | 
`public inline void `[`OnPDFPageChanged`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1ae1f89104a7dbefdc8da66c19035bab5a)`(int pageno)` | 
`public inline bool `[`OnPDFSingleTapped`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a6a26194c672f2c49f599b1a89f233b87)`(float x,float y)` | 
`public inline void `[`OnPDFLongPressed`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a55179f63061cd2b09cfdc50edf08f3f1)`(float x,float y)` | 
`public inline void `[`OnPDFFound`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a80aebf131856054bfbcafe74b6624b5a)`(bool found)` | 
`public inline void `[`OnPDFPageDisplayed`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a349ca130a4c21774cec58c6ed7a76914)`(Canvas canvas,PDFVPage vpage)` | 
`public inline void `[`OnPDFSelecting`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a19ad1071be3e0045e7173e99cbc90496)`(Canvas canvas,PDFRect rect1,PDFRect rect2)` | 
`public inline string `[`Between`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a85f9f86c41b3d79bd3618867a804ec5c)`(string STR,string FirstString,string LastString)` | 
`public inline void `[`OnPDFSelected`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a63f1cf8e723ef2eb447bb5db0fc5dab4)`()` | 
`public inline void `[`OnPDFAnnotClicked`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1ac6d3f506b952806ccfbfc91d56a9d064)`(PDFPage page,PDFAnnot annot)` | 
`public inline void `[`OnPDFAnnotEnd`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1af26447f55de39120310f3f17fb738059)`()` | 
`public inline void `[`OnPDFAnnotGoto`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a9b434e6f7176a8eef39cab6e452464d7)`(int pageno)` | 
`public inline async void `[`OnPDFAnnotURI`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1af2d30c0bd3127e0176f7a5271745f3a1)`(string uri)` | 
`public inline async Task `[`OnPDFAnnotRichMediaAsync`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1adf6f46a7a9c4b5a061e759ac806cd861)`(PDFAnnot annot)` | 
`public inline void `[`OnPDFAnnotPopup`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a3a6eb513b1b4f78aab4f3e2709a573e3)`(PDFAnnot annot,string subj,string text)` | 
`public inline async void `[`OnPDFAnnotRemoteDest`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a3e3912fd1445e66c8ecaa723ee60abb1)`(string dest)` | 
`public inline async void `[`OnPDFAnnotFileLink`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1abce2ffebcb2735250a913ec8a1a338f4)`(string filelink)` | 
`public inline void `[`OnPDFPageTapped`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a3e674e34bf8de4f9fb8eff968d764268)`(PDFVPage vpage)` | 
`protected inline override void `[`OnNavigatedTo`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a4ee211629b4f9bd1a1cef51fa786471d)`(NavigationEventArgs e)` | 在此页将要在 Frame 中显示时进行调用。

## Members

#### `public inline  `[`PDFReaderPage`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1abd954937285d8a2347e214a2d01291ce)`()` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1abd954937285d8a2347e214a2d01291ce}

#### `public inline void `[`OnPDFPageChanged`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1ae1f89104a7dbefdc8da66c19035bab5a)`(int pageno)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1ae1f89104a7dbefdc8da66c19035bab5a}

#### `public inline bool `[`OnPDFSingleTapped`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a6a26194c672f2c49f599b1a89f233b87)`(float x,float y)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a6a26194c672f2c49f599b1a89f233b87}

#### `public inline void `[`OnPDFLongPressed`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a55179f63061cd2b09cfdc50edf08f3f1)`(float x,float y)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a55179f63061cd2b09cfdc50edf08f3f1}

#### `public inline void `[`OnPDFFound`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a80aebf131856054bfbcafe74b6624b5a)`(bool found)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a80aebf131856054bfbcafe74b6624b5a}

#### `public inline void `[`OnPDFPageDisplayed`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a349ca130a4c21774cec58c6ed7a76914)`(Canvas canvas,PDFVPage vpage)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a349ca130a4c21774cec58c6ed7a76914}

#### `public inline void `[`OnPDFSelecting`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a19ad1071be3e0045e7173e99cbc90496)`(Canvas canvas,PDFRect rect1,PDFRect rect2)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a19ad1071be3e0045e7173e99cbc90496}

#### `public inline string `[`Between`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a85f9f86c41b3d79bd3618867a804ec5c)`(string STR,string FirstString,string LastString)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a85f9f86c41b3d79bd3618867a804ec5c}

#### `public inline void `[`OnPDFSelected`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a63f1cf8e723ef2eb447bb5db0fc5dab4)`()` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a63f1cf8e723ef2eb447bb5db0fc5dab4}

#### `public inline void `[`OnPDFAnnotClicked`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1ac6d3f506b952806ccfbfc91d56a9d064)`(PDFPage page,PDFAnnot annot)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1ac6d3f506b952806ccfbfc91d56a9d064}

#### `public inline void `[`OnPDFAnnotEnd`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1af26447f55de39120310f3f17fb738059)`()` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1af26447f55de39120310f3f17fb738059}

#### `public inline void `[`OnPDFAnnotGoto`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a9b434e6f7176a8eef39cab6e452464d7)`(int pageno)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a9b434e6f7176a8eef39cab6e452464d7}

#### `public inline async void `[`OnPDFAnnotURI`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1af2d30c0bd3127e0176f7a5271745f3a1)`(string uri)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1af2d30c0bd3127e0176f7a5271745f3a1}

#### `public inline async Task `[`OnPDFAnnotRichMediaAsync`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1adf6f46a7a9c4b5a061e759ac806cd861)`(PDFAnnot annot)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1adf6f46a7a9c4b5a061e759ac806cd861}

#### `public inline void `[`OnPDFAnnotPopup`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a3a6eb513b1b4f78aab4f3e2709a573e3)`(PDFAnnot annot,string subj,string text)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a3a6eb513b1b4f78aab4f3e2709a573e3}

#### `public inline async void `[`OnPDFAnnotRemoteDest`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a3e3912fd1445e66c8ecaa723ee60abb1)`(string dest)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a3e3912fd1445e66c8ecaa723ee60abb1}

#### `public inline async void `[`OnPDFAnnotFileLink`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1abce2ffebcb2735250a913ec8a1a338f4)`(string filelink)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1abce2ffebcb2735250a913ec8a1a338f4}

#### `public inline void `[`OnPDFPageTapped`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a3e674e34bf8de4f9fb8eff968d764268)`(PDFVPage vpage)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a3e674e34bf8de4f9fb8eff968d764268}

#### `protected inline override void `[`OnNavigatedTo`](#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a4ee211629b4f9bd1a1cef51fa786471d)`(NavigationEventArgs e)` {#classPDFViewerSDK__Win10_1_1PDFReaderPage_1a4ee211629b4f9bd1a1cef51fa786471d}

在此页将要在 Frame 中显示时进行调用。

#### Parameters
* `e` 描述如何访问此页的事件数据。Parameter 属性通常用于配置页。

