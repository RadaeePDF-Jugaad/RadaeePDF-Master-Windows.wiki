# class `com::radaee::master::PDFReader` {#classcom_1_1radaee_1_1master_1_1PDFReader}

```
class com::radaee::master::PDFReader
  : public RDDLib::reader::IContentListener
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} float `[`inkWidth`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a833019093645b01fe573c4a7552ce040) | 
`{property} uint `[`inkColor`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a3803561ea2a0a80e2259c1cf4e2ba63d) | 
`{property} float `[`rectWidth`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a6e907de83877260051db3dd040115c32) | 
`{property} uint `[`rectColor`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a54ef42cff93daf6b00041457ed0c1779) | 
`{property} float `[`ovalWidth`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a06d4c1e12c8c78bd1a873ad62e7fb89d) | 
`{property} uint `[`ovalColor`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ac7b431ccbabbc9c4564af4c88534e29c) | 
`{property} float `[`lineWidth`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a32785a545ac17a99e4272edc7c2c0332) | 
`{property} uint `[`lineColor`](#classcom_1_1radaee_1_1master_1_1PDFReader_1af9626011bdc2d61ec8bff2dd12984501) | 
`{property} uint `[`textColor`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a5f4cc57f0d4a9e6f08e75d299903c911) | 
`{property} `[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` `[`viewMode`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a1ca9e2e9b2d20c1421664b0dc74872b6) | 
`{property} Boolean `[`PDFModified`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a815ebf8b4451d4c392ed61a815de0c41) | 
`{property} Boolean `[`PDFAutoFit`](#classcom_1_1radaee_1_1master_1_1PDFReader_1abbad1e5d99ab368b7078a6a542ec8ff6) | 
`{property} `[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` `[`PDFViewMode`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aed510fadde2ab9c318467c4839e10bf0) | 
`public inline void `[`cFillRect`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a1cc36682ab8ad1182b7d56ccfba607bd)`(ref `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,Color clr)` | 
`public inline void `[`cSetPos`](#classcom_1_1radaee_1_1master_1_1PDFReader_1af7511f0d91c0bf1bb6f2bf2b74039443)`(double vx,double vy)` | 
`public inline void `[`cDetachBmp`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a10e4548964abee5c0a1d946cda1673a0)`(WriteableBitmap bmp)` | 
`public inline void `[`cAttachBmp`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a31c491c17a7a8ef6196ffaa15721a915)`(WriteableBitmap bmp,byte[] data)` | 
`public inline void `[`cFound`](#classcom_1_1radaee_1_1master_1_1PDFReader_1adbe0bdbac0cae18b592278c130ae7f0e)`(bool found)` | 
`public inline  `[`PDFReader`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aa94d87b940e69c352253471fa9265e78)`()` | 
`public inline bool `[`PDFOpen`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a6593266fbc9ed8511f34fc9ff87aae1a)`(RelativePanel parent,PDFDoc doc,`[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` lmode,`[`IPDFViewListener`](docs/wiki/RDDLib::reader::IPDFViewListener.md#interfaceRDDLib_1_1reader_1_1IPDFViewListener)` listener)` | 
`public inline void `[`PDFSaveView`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a51713e1395f32cf4572dbbe5f126a015)`()` | 
`public inline void `[`PDFRestoreView`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aab6c335d1b83b93575b3c3716b466d57)`()` | 
`public inline void `[`PDFClose`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a074591907cdbda6c7f5fd5916142a558)`()` | 
`public inline int `[`PDFGetCurPageNo`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a6a67a08c17ce64127fff93d8f9d4174d)`()` | 
`public inline `[`PDFPos`](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos)` `[`PDFGetCurPos`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a47cdbac2d3ad45dcbbc13cba6daa81f7)`()` | 
`public inline float `[`PDFGetScale`](#classcom_1_1radaee_1_1master_1_1PDFReader_1abf2b762bf36be21ab84c323f1bead7b2)`()` | 
`public inline void `[`PDFGotoPage`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aac083af225916b505fe8c986557198f2)`(int pageno)` | 
`public inline void `[`PDFRenderPage`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a7807e02c983805b06f189f4e9c3cd955)`(int pageno)` | 
`public inline void `[`PDFUndo`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a7de29aa2819c1694164797aae74c2eec)`()` | 
`public inline void `[`PDFRedo`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a327e71152839c46c5bb5893cbdfb5593)`()` | 
`public inline void `[`PDFSelStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a809fe56dc35dd816c8134eff02a8f29d)`()` | 
`public inline void `[`PDFSelEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a319ad8e01e91fdc4612603874ca82867)`()` | 
`public inline void `[`PDFSelCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae2ef5e03ae88bf49a25ae183fb1b1dcb)`()` | 
`public inline String `[`PDFSelGetText`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a3ee068b33f7b58884fa49c714d6e808d)`()` | 
`public inline bool `[`PDFSelSetMarkup`](#classcom_1_1radaee_1_1master_1_1PDFReader_1afa2ec172e3b01bd57d970854c2b01d23)`(uint color,int type)` | 
`public inline bool `[`PDFSelRemove`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a751a88bf7b4a4b471eda1be47f703b3c)`()` | 
`public inline void `[`PDFAnnotPerform`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a84848ec767c9971317fc2bff9993909a)`()` | 
`public inline void `[`PDFAnnotRemove`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a0df0d6ce2760232e26f1f3e521b110f4)`()` | 
`public inline void `[`PDFAnnotEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1acb9374ce1e9e14c8ad675a3e079b7b28)`()` | 
`public inline void `[`PDFUpdateAnnotPage`](#classcom_1_1radaee_1_1master_1_1PDFReader_1afb94fc453924695b61cf7fcd11eea2b8)`()` | 
`public inline bool `[`PDFEllipseStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ac6528625527c6a3b4917373c5c00c834)`()` | 
`public inline void `[`PDFEllipseCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a5f9a145b34f52a4ea48557b5aa2cfdae)`()` | 
`public inline void `[`PDFEllipseEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aee38bd75875a81f69bf6a59d75ee2306)`()` | 
`public inline bool `[`PDFRectStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a6e0bb9b797a75e9afbbe736fdf134674)`()` | 
`public inline void `[`PDFRectCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a45b60cfef4082282cf8797f7e4e792df)`()` | 
`public inline void `[`PDFRectEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a1c607a3423626f2dcd52900e72f85806)`()` | 
`public inline bool `[`PDFStampStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a123eeb0e681f6165889ec25c26e115b6)`()` | 
`public inline void `[`PDFStampCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a865be305d5901cb702fa7f2d68b33b5c)`()` | 
`public inline void `[`PDFStampEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a37f83e00611bf7470bccfe75003d212f)`()` | 
`public inline bool `[`PDFInkStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1abb7dccd13d43985ff30c0ff5cf2ba40b)`()` | 
`public inline void `[`PDFInkCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a604d3e3f293336bd9db63b4d9ce9f531)`()` | 
`public inline void `[`PDFInkEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1afdc13e244883551e89bc60732f72b0ab)`()` | 
`public inline bool `[`PDFPolygonStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a7076033e43309235050b93ab27fccb8b)`()` | 
`public inline void `[`PDFPolygonCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aeb5f5433cfe2dd097ef19b0a25b0e578)`()` | 
`public inline void `[`PDFPolygonEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ab5f953f55539ca9e1880a6dbdf04e19d)`()` | 
`public inline bool `[`PDFPolylineStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a61d8b0bebf0c526b0f1de9ca665a7906)`()` | 
`public inline void `[`PDFPolylineCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae2ce6a4b1976ca5589c3082a879745c2)`()` | 
`public inline void `[`PDFPolylineEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a47694ae587c4a9d3576f8b2a0dacb610)`()` | 
`public inline bool `[`PDFLineStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ab3449acfdbc923e9aab695b176eadcbf)`()` | 
`public inline void `[`PDFLineCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1afd32b11c68f8c3912f3d68672a318d93)`()` | 
`public inline void `[`PDFLineEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae16d9ad9e74a07c47b76c9a130bd4fc4)`()` | 
`public inline bool `[`PDFNoteStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a6788ce671fbacc5746eb84bd8c40173d)`()` | 
`public inline void `[`PDFNoteRemoveLast`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a8549b6b08cf1b7e3c9ef6bd217074104)`()` | 
`public inline void `[`PDFNoteCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae5674b5c32fb7fcb2aae11d36924e6b2)`()` | 
`public inline void `[`PDFNoteEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a66c0a8b1d6e5beee57ef8aa3e65d7234)`()` | 
`public inline bool `[`PDFEditTextStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ab1d8f310281c1563354cf0928b0d811a)`()` | 
`public inline void `[`PDFEditTextCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a925b4f98dbbc37fb078d2880f01ea979)`()` | 
`public inline void `[`PDFEditTextEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a3e16f2ec043eda0f1138dec248c5738d)`()` | 
`public inline bool `[`PDFFieldEditTextStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a4a9f909f99533cc92718a308376bae41)`()` | 
`public inline void `[`PDFFieldEditTextCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a0113bb94b6d57c611e97b30b92ed5563)`()` | 
`public inline void `[`PDFFieldEditTextEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1acb2a6fea4b8b181cedd5b2fc8e298310)`()` | 
`public inline bool `[`PDFFieldCheckStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a335caecb24363a39c53e339e077a807d)`()` | 
`public inline void `[`PDFFieldCheckCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ac0cd0419a599b635e7a81815842231f3)`()` | 
`public inline void `[`PDFFieldCheckEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1af248b41ce3f53b67c3a6cf1ee8ae39bb)`()` | 
`public inline bool `[`PDFFieldSignStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a3ea91cdc731b817e0120ec069ff8c1a5)`()` | 
`public inline void `[`PDFFieldSignCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae1317da41a1e8f0a3f2dd7c273eee37a)`()` | 
`public inline void `[`PDFFieldSignEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a3edf336f6331eb8622309610fe67b4a4)`()` | 
`public inline bool `[`PDFFieldRadioStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a0077d1a666ecd8e1b643a33f0f72c9c6)`()` | 
`public inline void `[`PDFFieldRadioCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a931c9aa4f936bf17ec78f1a92f47c219)`()` | 
`public inline void `[`PDFFieldRadioEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ad55857951375307666825fa81912216c)`()` | 
`public inline bool `[`PDFPageEditStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a4fc628f5249d2354b76aa595df190629)`()` | 
`public inline void `[`PDFPageEditCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae0cc28c0aa7b5ddef77d2367b7c7f16b)`()` | 
`public inline void `[`PDFPageEditEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a1d151f62fdacc60a1e871a1409b34f11)`()` | 
`public inline void `[`PDFFindStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a57ac3e28957ff8eedf5999fb9eda2081)`(String pat,bool match_case,bool whole_word)` | 
`public inline void `[`PDFFind`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a14b36d1f07e0c3420ace5d6ba6d4dec7)`(int dir)` | 
`public inline void `[`PDFFindEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ac5143197311e8dd1ff3d958d049b2bc2)`()` | 
`public inline void `[`PDFSetFTSRect`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a42c75ace49e210acd34a2384c3eb5e64)`(Object rect,int pageno)` | 
`public inline double `[`GetScale`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a1caba50f484adbebeb6dfe3ebcd412dc)`()` | 

## Members

#### `{property} float `[`inkWidth`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a833019093645b01fe573c4a7552ce040) {#classcom_1_1radaee_1_1master_1_1PDFReader_1a833019093645b01fe573c4a7552ce040}

#### `{property} uint `[`inkColor`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a3803561ea2a0a80e2259c1cf4e2ba63d) {#classcom_1_1radaee_1_1master_1_1PDFReader_1a3803561ea2a0a80e2259c1cf4e2ba63d}

#### `{property} float `[`rectWidth`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a6e907de83877260051db3dd040115c32) {#classcom_1_1radaee_1_1master_1_1PDFReader_1a6e907de83877260051db3dd040115c32}

#### `{property} uint `[`rectColor`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a54ef42cff93daf6b00041457ed0c1779) {#classcom_1_1radaee_1_1master_1_1PDFReader_1a54ef42cff93daf6b00041457ed0c1779}

#### `{property} float `[`ovalWidth`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a06d4c1e12c8c78bd1a873ad62e7fb89d) {#classcom_1_1radaee_1_1master_1_1PDFReader_1a06d4c1e12c8c78bd1a873ad62e7fb89d}

#### `{property} uint `[`ovalColor`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ac7b431ccbabbc9c4564af4c88534e29c) {#classcom_1_1radaee_1_1master_1_1PDFReader_1ac7b431ccbabbc9c4564af4c88534e29c}

#### `{property} float `[`lineWidth`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a32785a545ac17a99e4272edc7c2c0332) {#classcom_1_1radaee_1_1master_1_1PDFReader_1a32785a545ac17a99e4272edc7c2c0332}

#### `{property} uint `[`lineColor`](#classcom_1_1radaee_1_1master_1_1PDFReader_1af9626011bdc2d61ec8bff2dd12984501) {#classcom_1_1radaee_1_1master_1_1PDFReader_1af9626011bdc2d61ec8bff2dd12984501}

#### `{property} uint `[`textColor`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a5f4cc57f0d4a9e6f08e75d299903c911) {#classcom_1_1radaee_1_1master_1_1PDFReader_1a5f4cc57f0d4a9e6f08e75d299903c911}

#### `{property} `[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` `[`viewMode`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a1ca9e2e9b2d20c1421664b0dc74872b6) {#classcom_1_1radaee_1_1master_1_1PDFReader_1a1ca9e2e9b2d20c1421664b0dc74872b6}

#### `{property} Boolean `[`PDFModified`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a815ebf8b4451d4c392ed61a815de0c41) {#classcom_1_1radaee_1_1master_1_1PDFReader_1a815ebf8b4451d4c392ed61a815de0c41}

#### `{property} Boolean `[`PDFAutoFit`](#classcom_1_1radaee_1_1master_1_1PDFReader_1abbad1e5d99ab368b7078a6a542ec8ff6) {#classcom_1_1radaee_1_1master_1_1PDFReader_1abbad1e5d99ab368b7078a6a542ec8ff6}

#### `{property} `[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` `[`PDFViewMode`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aed510fadde2ab9c318467c4839e10bf0) {#classcom_1_1radaee_1_1master_1_1PDFReader_1aed510fadde2ab9c318467c4839e10bf0}

#### `public inline void `[`cFillRect`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a1cc36682ab8ad1182b7d56ccfba607bd)`(ref `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,Color clr)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a1cc36682ab8ad1182b7d56ccfba607bd}

#### `public inline void `[`cSetPos`](#classcom_1_1radaee_1_1master_1_1PDFReader_1af7511f0d91c0bf1bb6f2bf2b74039443)`(double vx,double vy)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1af7511f0d91c0bf1bb6f2bf2b74039443}

#### `public inline void `[`cDetachBmp`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a10e4548964abee5c0a1d946cda1673a0)`(WriteableBitmap bmp)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a10e4548964abee5c0a1d946cda1673a0}

#### `public inline void `[`cAttachBmp`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a31c491c17a7a8ef6196ffaa15721a915)`(WriteableBitmap bmp,byte[] data)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a31c491c17a7a8ef6196ffaa15721a915}

#### `public inline void `[`cFound`](#classcom_1_1radaee_1_1master_1_1PDFReader_1adbe0bdbac0cae18b592278c130ae7f0e)`(bool found)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1adbe0bdbac0cae18b592278c130ae7f0e}

#### `public inline  `[`PDFReader`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aa94d87b940e69c352253471fa9265e78)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1aa94d87b940e69c352253471fa9265e78}

#### `public inline bool `[`PDFOpen`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a6593266fbc9ed8511f34fc9ff87aae1a)`(RelativePanel parent,PDFDoc doc,`[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` lmode,`[`IPDFViewListener`](docs/wiki/RDDLib::reader::IPDFViewListener.md#interfaceRDDLib_1_1reader_1_1IPDFViewListener)` listener)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a6593266fbc9ed8511f34fc9ff87aae1a}

#### `public inline void `[`PDFSaveView`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a51713e1395f32cf4572dbbe5f126a015)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a51713e1395f32cf4572dbbe5f126a015}

#### `public inline void `[`PDFRestoreView`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aab6c335d1b83b93575b3c3716b466d57)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1aab6c335d1b83b93575b3c3716b466d57}

#### `public inline void `[`PDFClose`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a074591907cdbda6c7f5fd5916142a558)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a074591907cdbda6c7f5fd5916142a558}

#### `public inline int `[`PDFGetCurPageNo`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a6a67a08c17ce64127fff93d8f9d4174d)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a6a67a08c17ce64127fff93d8f9d4174d}

#### `public inline `[`PDFPos`](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos)` `[`PDFGetCurPos`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a47cdbac2d3ad45dcbbc13cba6daa81f7)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a47cdbac2d3ad45dcbbc13cba6daa81f7}

#### `public inline float `[`PDFGetScale`](#classcom_1_1radaee_1_1master_1_1PDFReader_1abf2b762bf36be21ab84c323f1bead7b2)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1abf2b762bf36be21ab84c323f1bead7b2}

#### `public inline void `[`PDFGotoPage`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aac083af225916b505fe8c986557198f2)`(int pageno)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1aac083af225916b505fe8c986557198f2}

#### `public inline void `[`PDFRenderPage`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a7807e02c983805b06f189f4e9c3cd955)`(int pageno)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a7807e02c983805b06f189f4e9c3cd955}

#### `public inline void `[`PDFUndo`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a7de29aa2819c1694164797aae74c2eec)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a7de29aa2819c1694164797aae74c2eec}

#### `public inline void `[`PDFRedo`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a327e71152839c46c5bb5893cbdfb5593)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a327e71152839c46c5bb5893cbdfb5593}

#### `public inline void `[`PDFSelStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a809fe56dc35dd816c8134eff02a8f29d)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a809fe56dc35dd816c8134eff02a8f29d}

#### `public inline void `[`PDFSelEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a319ad8e01e91fdc4612603874ca82867)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a319ad8e01e91fdc4612603874ca82867}

#### `public inline void `[`PDFSelCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae2ef5e03ae88bf49a25ae183fb1b1dcb)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ae2ef5e03ae88bf49a25ae183fb1b1dcb}

#### `public inline String `[`PDFSelGetText`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a3ee068b33f7b58884fa49c714d6e808d)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a3ee068b33f7b58884fa49c714d6e808d}

#### `public inline bool `[`PDFSelSetMarkup`](#classcom_1_1radaee_1_1master_1_1PDFReader_1afa2ec172e3b01bd57d970854c2b01d23)`(uint color,int type)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1afa2ec172e3b01bd57d970854c2b01d23}

#### `public inline bool `[`PDFSelRemove`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a751a88bf7b4a4b471eda1be47f703b3c)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a751a88bf7b4a4b471eda1be47f703b3c}

#### `public inline void `[`PDFAnnotPerform`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a84848ec767c9971317fc2bff9993909a)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a84848ec767c9971317fc2bff9993909a}

#### `public inline void `[`PDFAnnotRemove`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a0df0d6ce2760232e26f1f3e521b110f4)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a0df0d6ce2760232e26f1f3e521b110f4}

#### `public inline void `[`PDFAnnotEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1acb9374ce1e9e14c8ad675a3e079b7b28)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1acb9374ce1e9e14c8ad675a3e079b7b28}

#### `public inline void `[`PDFUpdateAnnotPage`](#classcom_1_1radaee_1_1master_1_1PDFReader_1afb94fc453924695b61cf7fcd11eea2b8)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1afb94fc453924695b61cf7fcd11eea2b8}

#### `public inline bool `[`PDFEllipseStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ac6528625527c6a3b4917373c5c00c834)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ac6528625527c6a3b4917373c5c00c834}

#### `public inline void `[`PDFEllipseCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a5f9a145b34f52a4ea48557b5aa2cfdae)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a5f9a145b34f52a4ea48557b5aa2cfdae}

#### `public inline void `[`PDFEllipseEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aee38bd75875a81f69bf6a59d75ee2306)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1aee38bd75875a81f69bf6a59d75ee2306}

#### `public inline bool `[`PDFRectStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a6e0bb9b797a75e9afbbe736fdf134674)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a6e0bb9b797a75e9afbbe736fdf134674}

#### `public inline void `[`PDFRectCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a45b60cfef4082282cf8797f7e4e792df)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a45b60cfef4082282cf8797f7e4e792df}

#### `public inline void `[`PDFRectEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a1c607a3423626f2dcd52900e72f85806)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a1c607a3423626f2dcd52900e72f85806}

#### `public inline bool `[`PDFStampStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a123eeb0e681f6165889ec25c26e115b6)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a123eeb0e681f6165889ec25c26e115b6}

#### `public inline void `[`PDFStampCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a865be305d5901cb702fa7f2d68b33b5c)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a865be305d5901cb702fa7f2d68b33b5c}

#### `public inline void `[`PDFStampEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a37f83e00611bf7470bccfe75003d212f)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a37f83e00611bf7470bccfe75003d212f}

#### `public inline bool `[`PDFInkStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1abb7dccd13d43985ff30c0ff5cf2ba40b)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1abb7dccd13d43985ff30c0ff5cf2ba40b}

#### `public inline void `[`PDFInkCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a604d3e3f293336bd9db63b4d9ce9f531)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a604d3e3f293336bd9db63b4d9ce9f531}

#### `public inline void `[`PDFInkEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1afdc13e244883551e89bc60732f72b0ab)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1afdc13e244883551e89bc60732f72b0ab}

#### `public inline bool `[`PDFPolygonStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a7076033e43309235050b93ab27fccb8b)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a7076033e43309235050b93ab27fccb8b}

#### `public inline void `[`PDFPolygonCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1aeb5f5433cfe2dd097ef19b0a25b0e578)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1aeb5f5433cfe2dd097ef19b0a25b0e578}

#### `public inline void `[`PDFPolygonEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ab5f953f55539ca9e1880a6dbdf04e19d)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ab5f953f55539ca9e1880a6dbdf04e19d}

#### `public inline bool `[`PDFPolylineStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a61d8b0bebf0c526b0f1de9ca665a7906)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a61d8b0bebf0c526b0f1de9ca665a7906}

#### `public inline void `[`PDFPolylineCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae2ce6a4b1976ca5589c3082a879745c2)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ae2ce6a4b1976ca5589c3082a879745c2}

#### `public inline void `[`PDFPolylineEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a47694ae587c4a9d3576f8b2a0dacb610)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a47694ae587c4a9d3576f8b2a0dacb610}

#### `public inline bool `[`PDFLineStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ab3449acfdbc923e9aab695b176eadcbf)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ab3449acfdbc923e9aab695b176eadcbf}

#### `public inline void `[`PDFLineCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1afd32b11c68f8c3912f3d68672a318d93)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1afd32b11c68f8c3912f3d68672a318d93}

#### `public inline void `[`PDFLineEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae16d9ad9e74a07c47b76c9a130bd4fc4)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ae16d9ad9e74a07c47b76c9a130bd4fc4}

#### `public inline bool `[`PDFNoteStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a6788ce671fbacc5746eb84bd8c40173d)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a6788ce671fbacc5746eb84bd8c40173d}

#### `public inline void `[`PDFNoteRemoveLast`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a8549b6b08cf1b7e3c9ef6bd217074104)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a8549b6b08cf1b7e3c9ef6bd217074104}

#### `public inline void `[`PDFNoteCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae5674b5c32fb7fcb2aae11d36924e6b2)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ae5674b5c32fb7fcb2aae11d36924e6b2}

#### `public inline void `[`PDFNoteEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a66c0a8b1d6e5beee57ef8aa3e65d7234)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a66c0a8b1d6e5beee57ef8aa3e65d7234}

#### `public inline bool `[`PDFEditTextStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ab1d8f310281c1563354cf0928b0d811a)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ab1d8f310281c1563354cf0928b0d811a}

#### `public inline void `[`PDFEditTextCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a925b4f98dbbc37fb078d2880f01ea979)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a925b4f98dbbc37fb078d2880f01ea979}

#### `public inline void `[`PDFEditTextEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a3e16f2ec043eda0f1138dec248c5738d)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a3e16f2ec043eda0f1138dec248c5738d}

#### `public inline bool `[`PDFFieldEditTextStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a4a9f909f99533cc92718a308376bae41)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a4a9f909f99533cc92718a308376bae41}

#### `public inline void `[`PDFFieldEditTextCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a0113bb94b6d57c611e97b30b92ed5563)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a0113bb94b6d57c611e97b30b92ed5563}

#### `public inline void `[`PDFFieldEditTextEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1acb2a6fea4b8b181cedd5b2fc8e298310)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1acb2a6fea4b8b181cedd5b2fc8e298310}

#### `public inline bool `[`PDFFieldCheckStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a335caecb24363a39c53e339e077a807d)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a335caecb24363a39c53e339e077a807d}

#### `public inline void `[`PDFFieldCheckCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ac0cd0419a599b635e7a81815842231f3)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ac0cd0419a599b635e7a81815842231f3}

#### `public inline void `[`PDFFieldCheckEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1af248b41ce3f53b67c3a6cf1ee8ae39bb)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1af248b41ce3f53b67c3a6cf1ee8ae39bb}

#### `public inline bool `[`PDFFieldSignStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a3ea91cdc731b817e0120ec069ff8c1a5)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a3ea91cdc731b817e0120ec069ff8c1a5}

#### `public inline void `[`PDFFieldSignCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae1317da41a1e8f0a3f2dd7c273eee37a)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ae1317da41a1e8f0a3f2dd7c273eee37a}

#### `public inline void `[`PDFFieldSignEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a3edf336f6331eb8622309610fe67b4a4)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a3edf336f6331eb8622309610fe67b4a4}

#### `public inline bool `[`PDFFieldRadioStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a0077d1a666ecd8e1b643a33f0f72c9c6)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a0077d1a666ecd8e1b643a33f0f72c9c6}

#### `public inline void `[`PDFFieldRadioCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a931c9aa4f936bf17ec78f1a92f47c219)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a931c9aa4f936bf17ec78f1a92f47c219}

#### `public inline void `[`PDFFieldRadioEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ad55857951375307666825fa81912216c)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ad55857951375307666825fa81912216c}

#### `public inline bool `[`PDFPageEditStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a4fc628f5249d2354b76aa595df190629)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a4fc628f5249d2354b76aa595df190629}

#### `public inline void `[`PDFPageEditCancel`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ae0cc28c0aa7b5ddef77d2367b7c7f16b)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ae0cc28c0aa7b5ddef77d2367b7c7f16b}

#### `public inline void `[`PDFPageEditEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a1d151f62fdacc60a1e871a1409b34f11)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a1d151f62fdacc60a1e871a1409b34f11}

#### `public inline void `[`PDFFindStart`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a57ac3e28957ff8eedf5999fb9eda2081)`(String pat,bool match_case,bool whole_word)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a57ac3e28957ff8eedf5999fb9eda2081}

#### `public inline void `[`PDFFind`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a14b36d1f07e0c3420ace5d6ba6d4dec7)`(int dir)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a14b36d1f07e0c3420ace5d6ba6d4dec7}

#### `public inline void `[`PDFFindEnd`](#classcom_1_1radaee_1_1master_1_1PDFReader_1ac5143197311e8dd1ff3d958d049b2bc2)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1ac5143197311e8dd1ff3d958d049b2bc2}

#### `public inline void `[`PDFSetFTSRect`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a42c75ace49e210acd34a2384c3eb5e64)`(Object rect,int pageno)` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a42c75ace49e210acd34a2384c3eb5e64}

#### `public inline double `[`GetScale`](#classcom_1_1radaee_1_1master_1_1PDFReader_1a1caba50f484adbebeb6dfe3ebcd412dc)`()` {#classcom_1_1radaee_1_1master_1_1PDFReader_1a1caba50f484adbebeb6dfe3ebcd412dc}

