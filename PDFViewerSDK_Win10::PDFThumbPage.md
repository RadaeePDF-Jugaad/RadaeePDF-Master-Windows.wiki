# class `PDFViewerSDK_Win10::PDFThumbPage` {#classPDFViewerSDK__Win10_1_1PDFThumbPage}

```
class PDFViewerSDK_Win10::PDFThumbPage
  : public Page
  : public PDFView.PDFViewListener
```  

An empty page that can be used on its own or navigated to within a Frame.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`PDFThumbPage`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a0fdcfbdd2cbfbf7996999b17cc95d557)`()` | 
`public inline void `[`OnPDFPageChanged`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1aad663792c05a774a1e6ba8281861e464)`(int pageno)` | 
`public inline bool `[`OnPDFSingleTapped`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1afcae0beca5280eb068375a83baec9ace)`(float x,float y)` | 
`public inline void `[`OnPDFLongPressed`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1abffb64fc57cbe6c661c4d751fbf51c69)`(float x,float y)` | 
`public inline void `[`OnPDFFound`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1aef9295ea18c11f11e92e3d9827c59800)`(bool found)` | 
`public inline void `[`OnPDFPageDisplayed`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a29c309a69ea669155f7af5f637626a16)`(Canvas canvas,PDFVPage vpage)` | 
`public inline void `[`OnPDFSelecting`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a22b4f4dfbac621a9b3a63fed3daf1e7a)`(Canvas canvas,PDFRect rect1,PDFRect rect2)` | 
`public inline void `[`OnPDFSelected`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a93b4cc6fe82f2b5b946474abb61d0305)`()` | 
`public inline void `[`OnPDFAnnotClicked`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a64cb18c1ba326f52e8cfe23dd902c2d2)`(PDFPage page,PDFAnnot annot)` | 
`public inline void `[`OnPDFAnnotEnd`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1ae099583e51b6a54769877bab94557399)`()` | 
`public inline void `[`OnPDFAnnotGoto`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1ae76a181bae2f28cf5180e60db493b575)`(int pageno)` | 
`public inline void `[`OnPDFAnnotURI`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a32f52704fe1145162d07eb27ba49b1cf)`(string uri)` | 
`public inline void `[`OnPDFAnnotPopup`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1ac20449b45bcceffd55f6b3d130b52b6d)`(PDFAnnot annot,string subj,string text)` | 
`public inline void `[`OnPDFAnnotRemoteDest`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a4b230bd57c0aa26fc501e18c37adfdac)`(string dest)` | 
`public inline void `[`OnPDFAnnotFileLink`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a62beb189894a5d3cf33ac826706731a7)`(string filelink)` | 
`public inline void `[`OnPDFPageTapped`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a10e9ebb1cdd777297c5de55380d44183)`(PDFVPage vpage)` | 
`public inline System.Threading.Tasks.Task `[`OnPDFAnnotRichMediaAsync`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a1b92937bb2e26f8da8ed33053606d0a8)`(PDFAnnot annot)` | 
`protected inline override void `[`OnNavigatedTo`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1aec96fec2ddc7f1cb9aae00a91f7da825)`(NavigationEventArgs e)` | 

## Members

#### `public inline  `[`PDFThumbPage`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a0fdcfbdd2cbfbf7996999b17cc95d557)`()` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a0fdcfbdd2cbfbf7996999b17cc95d557}

#### `public inline void `[`OnPDFPageChanged`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1aad663792c05a774a1e6ba8281861e464)`(int pageno)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1aad663792c05a774a1e6ba8281861e464}

#### `public inline bool `[`OnPDFSingleTapped`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1afcae0beca5280eb068375a83baec9ace)`(float x,float y)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1afcae0beca5280eb068375a83baec9ace}

#### `public inline void `[`OnPDFLongPressed`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1abffb64fc57cbe6c661c4d751fbf51c69)`(float x,float y)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1abffb64fc57cbe6c661c4d751fbf51c69}

#### `public inline void `[`OnPDFFound`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1aef9295ea18c11f11e92e3d9827c59800)`(bool found)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1aef9295ea18c11f11e92e3d9827c59800}

#### `public inline void `[`OnPDFPageDisplayed`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a29c309a69ea669155f7af5f637626a16)`(Canvas canvas,PDFVPage vpage)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a29c309a69ea669155f7af5f637626a16}

#### `public inline void `[`OnPDFSelecting`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a22b4f4dfbac621a9b3a63fed3daf1e7a)`(Canvas canvas,PDFRect rect1,PDFRect rect2)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a22b4f4dfbac621a9b3a63fed3daf1e7a}

#### `public inline void `[`OnPDFSelected`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a93b4cc6fe82f2b5b946474abb61d0305)`()` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a93b4cc6fe82f2b5b946474abb61d0305}

#### `public inline void `[`OnPDFAnnotClicked`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a64cb18c1ba326f52e8cfe23dd902c2d2)`(PDFPage page,PDFAnnot annot)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a64cb18c1ba326f52e8cfe23dd902c2d2}

#### `public inline void `[`OnPDFAnnotEnd`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1ae099583e51b6a54769877bab94557399)`()` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1ae099583e51b6a54769877bab94557399}

#### `public inline void `[`OnPDFAnnotGoto`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1ae76a181bae2f28cf5180e60db493b575)`(int pageno)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1ae76a181bae2f28cf5180e60db493b575}

#### `public inline void `[`OnPDFAnnotURI`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a32f52704fe1145162d07eb27ba49b1cf)`(string uri)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a32f52704fe1145162d07eb27ba49b1cf}

#### `public inline void `[`OnPDFAnnotPopup`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1ac20449b45bcceffd55f6b3d130b52b6d)`(PDFAnnot annot,string subj,string text)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1ac20449b45bcceffd55f6b3d130b52b6d}

#### `public inline void `[`OnPDFAnnotRemoteDest`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a4b230bd57c0aa26fc501e18c37adfdac)`(string dest)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a4b230bd57c0aa26fc501e18c37adfdac}

#### `public inline void `[`OnPDFAnnotFileLink`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a62beb189894a5d3cf33ac826706731a7)`(string filelink)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a62beb189894a5d3cf33ac826706731a7}

#### `public inline void `[`OnPDFPageTapped`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a10e9ebb1cdd777297c5de55380d44183)`(PDFVPage vpage)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a10e9ebb1cdd777297c5de55380d44183}

#### `public inline System.Threading.Tasks.Task `[`OnPDFAnnotRichMediaAsync`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a1b92937bb2e26f8da8ed33053606d0a8)`(PDFAnnot annot)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1a1b92937bb2e26f8da8ed33053606d0a8}

#### `protected inline override void `[`OnNavigatedTo`](#classPDFViewerSDK__Win10_1_1PDFThumbPage_1aec96fec2ddc7f1cb9aae00a91f7da825)`(NavigationEventArgs e)` {#classPDFViewerSDK__Win10_1_1PDFThumbPage_1aec96fec2ddc7f1cb9aae00a91f7da825}

