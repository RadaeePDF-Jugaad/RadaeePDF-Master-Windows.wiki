# class `RDPDFReader::PDFReaderPage` {#classRDPDFReader_1_1PDFReaderPage}

```
class RDPDFReader::PDFReaderPage
  : public Page
  : public RDDLib::reader::IPDFViewListener
  : public RDDLib::reader::IThumbListener
```  

可用于自身或导航至 Frame 内部的空白页。

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`PDFReaderPage`](#classRDPDFReader_1_1PDFReaderPage_1a9a229b84013b2f9f48684e62383fee31)`()` | 
`public inline void `[`OnPDFPageUpdated`](#classRDPDFReader_1_1PDFReaderPage_1a42f9ca649c0a84189db86137b8c03fd5)`(int pageno)` | 
`public inline void `[`OnPDFScaleChanged`](#classRDPDFReader_1_1PDFReaderPage_1a0c592d29cc0d8c657e10658e2258a834)`(double scale)` | 
`public inline void `[`OnPDFPageChanged`](#classRDPDFReader_1_1PDFReaderPage_1a44296670cbe064c2591a2373681b0e22)`(int pageno)` | fired when page no changed.
`public inline void `[`OnPDFSingleTapped`](#classRDPDFReader_1_1PDFReaderPage_1afba21300a185c7ae69288f170492446c)`(float x,float y)` | fired when single tapped on page, without annotations.
`public inline void `[`OnPDFPageTapped`](#classRDPDFReader_1_1PDFReaderPage_1a7fb1623f092a7c141fca390b0a77f1b9)`(int pageno)` | 
`public inline void `[`OnPDFLongPressed`](#classRDPDFReader_1_1PDFReaderPage_1a0fe24ad5d55d9609383cc01634c87ea6)`(float x,float y)` | 
`public inline void `[`OnPDFFound`](#classRDPDFReader_1_1PDFReaderPage_1a4001b0e42ba04281b4be7bba04be8f82)`(bool found)` | 
`public inline void `[`OnPDFSelecting`](#classRDPDFReader_1_1PDFReaderPage_1a6bc53a75904948c6161a4eaaae91f46d)`(Canvas canvas,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect1,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect2)` | 
`public inline void `[`OnPDFSelected`](#classRDPDFReader_1_1PDFReaderPage_1af1f28872711cb6872270d10fa4d83b7f)`()` | fired when text selected.
`public inline async void `[`OnPDFAnnotClicked`](#classRDPDFReader_1_1PDFReaderPage_1a9d87ad4afc79e9a723db3a8c4c3205fc)`(PDFPage page,int pageno,PDFAnnot annot,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` | 
`public inline void `[`OnPDFAnnotEnd`](#classRDPDFReader_1_1PDFReaderPage_1abe35c34e54dbfa86c94b53df3442ca18)`()` | fired when annotation status leaved.
`public inline void `[`OnPDFAnnotGoto`](#classRDPDFReader_1_1PDFReaderPage_1a0866117cbfbda1af32de4753f35c0314)`(int pageno)` | fired when goto link annotation performed.
`public inline void `[`OnPDFAnnotURI`](#classRDPDFReader_1_1PDFReaderPage_1acbf333b25d313e2d75318a8123c22014)`(string uri)` | 
`public inline void `[`OnPDFAnnotRichMedia`](#classRDPDFReader_1_1PDFReaderPage_1afcb957f1f20aea62ea528f3504d20733)`(PDFAnnot annot)` | 
`public inline void `[`OnPDFAnnotRendition`](#classRDPDFReader_1_1PDFReaderPage_1abac9d9e6c742ef4d9ae7fb30fbc8a8a5)`(PDFAnnot annot)` | 
`public inline void `[`OnPDFAnnotPopup`](#classRDPDFReader_1_1PDFReaderPage_1a7a2eab5204e6818f3702d5e243579010)`(PDFAnnot annot,string subj,string text)` | 
`public inline void `[`OnPDFAnnotRemoteDest`](#classRDPDFReader_1_1PDFReaderPage_1a49c8550d328e2489649a30c05d0993d7)`(string dest)` | 
`public inline void `[`OnPDFAnnotFileLink`](#classRDPDFReader_1_1PDFReaderPage_1ae63bd47422055b82ba3dc0ead42bff32)`(string filelink)` | 
`public inline void `[`vClose`](#classRDPDFReader_1_1PDFReaderPage_1a7d20fc01b071914b10e70df0b4983de8)`(bool close_doc)` | 
`public inline void `[`OnAppClose`](#classRDPDFReader_1_1PDFReaderPage_1a47552cfbc6c720613b474e3f850a77eb)`(SystemNavigationCloseRequestedPreviewEventArgs eve)` | 
`public inline void `[`OnPageSelected`](#classRDPDFReader_1_1PDFReaderPage_1a98328b01ce8b915b70fa8a11fad0ac3d)`(int pageno)` | 
`protected inline override void `[`OnNavigatedTo`](#classRDPDFReader_1_1PDFReaderPage_1a4669121a4e88a847e4b889d83c1955ec)`(NavigationEventArgs e)` | 
`protected inline override void `[`OnNavigatingFrom`](#classRDPDFReader_1_1PDFReaderPage_1aed39501f15011eee50ebf07730938d5c)`(NavigatingCancelEventArgs e)` | 

## Members

#### `public inline  `[`PDFReaderPage`](#classRDPDFReader_1_1PDFReaderPage_1a9a229b84013b2f9f48684e62383fee31)`()` {#classRDPDFReader_1_1PDFReaderPage_1a9a229b84013b2f9f48684e62383fee31}

#### `public inline void `[`OnPDFPageUpdated`](#classRDPDFReader_1_1PDFReaderPage_1a42f9ca649c0a84189db86137b8c03fd5)`(int pageno)` {#classRDPDFReader_1_1PDFReaderPage_1a42f9ca649c0a84189db86137b8c03fd5}

#### `public inline void `[`OnPDFScaleChanged`](#classRDPDFReader_1_1PDFReaderPage_1a0c592d29cc0d8c657e10658e2258a834)`(double scale)` {#classRDPDFReader_1_1PDFReaderPage_1a0c592d29cc0d8c657e10658e2258a834}

#### `public inline void `[`OnPDFPageChanged`](#classRDPDFReader_1_1PDFReaderPage_1a44296670cbe064c2591a2373681b0e22)`(int pageno)` {#classRDPDFReader_1_1PDFReaderPage_1a44296670cbe064c2591a2373681b0e22}

fired when page no changed.

#### Parameters
* `pageno` page NO.

#### `public inline void `[`OnPDFSingleTapped`](#classRDPDFReader_1_1PDFReaderPage_1afba21300a185c7ae69288f170492446c)`(float x,float y)` {#classRDPDFReader_1_1PDFReaderPage_1afba21300a185c7ae69288f170492446c}

fired when single tapped on page, without annotations.

#### Parameters
* `x` 
* `y` 

#### Returns

#### `public inline void `[`OnPDFPageTapped`](#classRDPDFReader_1_1PDFReaderPage_1a7fb1623f092a7c141fca390b0a77f1b9)`(int pageno)` {#classRDPDFReader_1_1PDFReaderPage_1a7fb1623f092a7c141fca390b0a77f1b9}

#### `public inline void `[`OnPDFLongPressed`](#classRDPDFReader_1_1PDFReaderPage_1a0fe24ad5d55d9609383cc01634c87ea6)`(float x,float y)` {#classRDPDFReader_1_1PDFReaderPage_1a0fe24ad5d55d9609383cc01634c87ea6}

#### `public inline void `[`OnPDFFound`](#classRDPDFReader_1_1PDFReaderPage_1a4001b0e42ba04281b4be7bba04be8f82)`(bool found)` {#classRDPDFReader_1_1PDFReaderPage_1a4001b0e42ba04281b4be7bba04be8f82}

#### `public inline void `[`OnPDFSelecting`](#classRDPDFReader_1_1PDFReaderPage_1a6bc53a75904948c6161a4eaaae91f46d)`(Canvas canvas,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect1,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect2)` {#classRDPDFReader_1_1PDFReaderPage_1a6bc53a75904948c6161a4eaaae91f46d}

#### `public inline void `[`OnPDFSelected`](#classRDPDFReader_1_1PDFReaderPage_1af1f28872711cb6872270d10fa4d83b7f)`()` {#classRDPDFReader_1_1PDFReaderPage_1af1f28872711cb6872270d10fa4d83b7f}

fired when text selected.

using vGetSelText to get texts. using vSelEnd to end selecting status. using vSelMarkup to set markup annotation.

#### `public inline async void `[`OnPDFAnnotClicked`](#classRDPDFReader_1_1PDFReaderPage_1a9d87ad4afc79e9a723db3a8c4c3205fc)`(PDFPage page,int pageno,PDFAnnot annot,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` {#classRDPDFReader_1_1PDFReaderPage_1a9d87ad4afc79e9a723db3a8c4c3205fc}

#### `public inline void `[`OnPDFAnnotEnd`](#classRDPDFReader_1_1PDFReaderPage_1abe35c34e54dbfa86c94b53df3442ca18)`()` {#classRDPDFReader_1_1PDFReaderPage_1abe35c34e54dbfa86c94b53df3442ca18}

fired when annotation status leaved.

#### `public inline void `[`OnPDFAnnotGoto`](#classRDPDFReader_1_1PDFReaderPage_1a0866117cbfbda1af32de4753f35c0314)`(int pageno)` {#classRDPDFReader_1_1PDFReaderPage_1a0866117cbfbda1af32de4753f35c0314}

fired when goto link annotation performed.

#### Parameters
* `pageno`

#### `public inline void `[`OnPDFAnnotURI`](#classRDPDFReader_1_1PDFReaderPage_1acbf333b25d313e2d75318a8123c22014)`(string uri)` {#classRDPDFReader_1_1PDFReaderPage_1acbf333b25d313e2d75318a8123c22014}

#### `public inline void `[`OnPDFAnnotRichMedia`](#classRDPDFReader_1_1PDFReaderPage_1afcb957f1f20aea62ea528f3504d20733)`(PDFAnnot annot)` {#classRDPDFReader_1_1PDFReaderPage_1afcb957f1f20aea62ea528f3504d20733}

#### `public inline void `[`OnPDFAnnotRendition`](#classRDPDFReader_1_1PDFReaderPage_1abac9d9e6c742ef4d9ae7fb30fbc8a8a5)`(PDFAnnot annot)` {#classRDPDFReader_1_1PDFReaderPage_1abac9d9e6c742ef4d9ae7fb30fbc8a8a5}

#### `public inline void `[`OnPDFAnnotPopup`](#classRDPDFReader_1_1PDFReaderPage_1a7a2eab5204e6818f3702d5e243579010)`(PDFAnnot annot,string subj,string text)` {#classRDPDFReader_1_1PDFReaderPage_1a7a2eab5204e6818f3702d5e243579010}

#### `public inline void `[`OnPDFAnnotRemoteDest`](#classRDPDFReader_1_1PDFReaderPage_1a49c8550d328e2489649a30c05d0993d7)`(string dest)` {#classRDPDFReader_1_1PDFReaderPage_1a49c8550d328e2489649a30c05d0993d7}

#### `public inline void `[`OnPDFAnnotFileLink`](#classRDPDFReader_1_1PDFReaderPage_1ae63bd47422055b82ba3dc0ead42bff32)`(string filelink)` {#classRDPDFReader_1_1PDFReaderPage_1ae63bd47422055b82ba3dc0ead42bff32}

#### `public inline void `[`vClose`](#classRDPDFReader_1_1PDFReaderPage_1a7d20fc01b071914b10e70df0b4983de8)`(bool close_doc)` {#classRDPDFReader_1_1PDFReaderPage_1a7d20fc01b071914b10e70df0b4983de8}

#### `public inline void `[`OnAppClose`](#classRDPDFReader_1_1PDFReaderPage_1a47552cfbc6c720613b474e3f850a77eb)`(SystemNavigationCloseRequestedPreviewEventArgs eve)` {#classRDPDFReader_1_1PDFReaderPage_1a47552cfbc6c720613b474e3f850a77eb}

#### `public inline void `[`OnPageSelected`](#classRDPDFReader_1_1PDFReaderPage_1a98328b01ce8b915b70fa8a11fad0ac3d)`(int pageno)` {#classRDPDFReader_1_1PDFReaderPage_1a98328b01ce8b915b70fa8a11fad0ac3d}

#### `protected inline override void `[`OnNavigatedTo`](#classRDPDFReader_1_1PDFReaderPage_1a4669121a4e88a847e4b889d83c1955ec)`(NavigationEventArgs e)` {#classRDPDFReader_1_1PDFReaderPage_1a4669121a4e88a847e4b889d83c1955ec}

#### `protected inline override void `[`OnNavigatingFrom`](#classRDPDFReader_1_1PDFReaderPage_1aed39501f15011eee50ebf07730938d5c)`(NavigatingCancelEventArgs e)` {#classRDPDFReader_1_1PDFReaderPage_1aed39501f15011eee50ebf07730938d5c}

