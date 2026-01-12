# class `RDDLib::pdf::sealed` {#classRDDLib_1_1pdf_1_1sealed}

class for HTML exporting.

Outline node class.

Context handle for importing.

class to record handle value of graphic status object.

class to record handle value of font object.

class to record handle value of image object.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public internal `[`__pad0__`](#classRDDLib_1_1pdf_1_1sealed_1a771eaa71af2655b1874bdcfebb4a0286) | 
`public property int `[`type`](#classRDDLib_1_1pdf_1_1sealed_1a8cb142a8ee1cf88f0202f7782ee33c7e) | 
`public `[`PDF_OBJ`](docs/wiki/PDF_OBJ.md#UWPPDF_8h_1acbe1bfad5df45c608e6356efacf1b425)` `[`m_obj`](#classRDDLib_1_1pdf_1_1sealed_1a445e7b4f66cec19de8294c205a594767) | 
`public bool `[`m_ref`](#classRDDLib_1_1pdf_1_1sealed_1a3ec89f1d6e739ab5623fa9befecbea15) | 
`public internal `[`PDF_HTML_EXPORTER`](docs/wiki/PDF_HTML_EXPORTER.md#UWPPDF_8h_1a08508807fd2725f162e8d4b701362a5a)` `[`exp`](#classRDDLib_1_1pdf_1_1sealed_1aec72bc4f715fed8b7d4477ed4e96ea55) | 
`public  `[`m_exp`](#classRDDLib_1_1pdf_1_1sealed_1a5c3f8ab81b086fe37012fe1c2d71820c) | 
`public property int `[`LinearizedStatus`](#classRDDLib_1_1pdf_1_1sealed_1aaf74d269d4bbd12eed505f7be5c435f6) | linearizied status.
`public property `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` `[`MaxPageSize`](#classRDDLib_1_1pdf_1_1sealed_1ac6aea1a60eaff2f6ccf92403d9cfaf17) | max width and max height of all pages.
`public property unsigned long long `[`Handler`](#classRDDLib_1_1pdf_1_1sealed_1ad998d56fd2b223919eb7a5fce3d999ed) | 
`public property String `[`Issue`](#classRDDLib_1_1pdf_1_1sealed_1a9a888b36dfa4d619ef7436c84f641787) | 
`public friend `[`PDFAnnot`](#classRDDLib_1_1pdf_1_1sealed_1a4f1c05dab6c0a0b24f7507ffad8b208c) | 
`public `[`PDF_SIGN`](docs/wiki/PDF_SIGN.md#UWPPDF_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` `[`m_sign`](#classRDDLib_1_1pdf_1_1sealed_1a2925e780641ab7d2ffa7870f4d221d6c) | 
`public property float `[`Ascent`](#classRDDLib_1_1pdf_1_1sealed_1a59af469969eb5cf9ecdcc89e69016926) | get ascent ascent based in 1, for example: 0.88f
`public friend `[`PDFPageContent`](#classRDDLib_1_1pdf_1_1sealed_1a7ad8445dbdaa67b477d95125be1a7597) | 
`public `[`PDF_DOC_FONT`](docs/wiki/PDF_DOC_FONT.md#UWPPDF_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` `[`m_font`](#classRDDLib_1_1pdf_1_1sealed_1a1a0c46a0176d944071f5dd35970d1cdc) | 
`public property String `[`label`](#classRDDLib_1_1pdf_1_1sealed_1ac3f51de22a6001ed0ebb43f529c723f7) | label of Outline
`public `[`PDF_OUTLINE`](docs/wiki/PDF_OUTLINE.md#UWPPDF_8h_1a85c17d45e9e94d7f03769b000d5bf2ef)` `[`m_outline`](#classRDDLib_1_1pdf_1_1sealed_1ab0e759c4ad80ec535433f62dd199096a) | 
`public property int `[`Type`](#classRDDLib_1_1pdf_1_1sealed_1a74b95f31de7a8ed66d5c0150951d467c) | annotation type.
`public property `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`CropBox`](#classRDDLib_1_1pdf_1_1sealed_1a850d5af88584e63489e38945c4ab19b1) | rotated CropBox.
`public property int `[`AnnotCount`](#classRDDLib_1_1pdf_1_1sealed_1a605a2bd889ca015d39d344cc8d48faa3) | get annotations count in this page.
`public property int `[`PGEditorNodeCount`](#classRDDLib_1_1pdf_1_1sealed_1a1a73675287595fb6eb3885135b624790) | 
`public `[`PDF_PAGE`](docs/wiki/PDF_PAGE.md#UWPPDF_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`m_page`](#classRDDLib_1_1pdf_1_1sealed_1a9552aaf7fbd7d580f6f5ab3dd3d97427) | 
`public `[`PDFPage`](docs/wiki/PDFPage.md#classRDDLib_1_1pdf_1_1sealed_1a749bea6ab16a8946f259906f2f6a40b9)` `[`m_page`](#classRDDLib_1_1pdf_1_1sealed_1acb51ef4530b11239af3603359ff846e0) | 
`public `[`PDF_ANNOT`](docs/wiki/PDF_ANNOT.md#UWPPDF_8h_1a901b01506e8ee6e9efb8e4d6ffce81ae)` `[`m_annot`](#classRDDLib_1_1pdf_1_1sealed_1ae2efc895561b1812f02b004532583430) | 
`public inline  `[`PDFObj`](#classRDDLib_1_1pdf_1_1sealed_1a39ea34b63411487885775cd0204d1650)`()` | 
`public inline bool `[`ExportPage`](#classRDDLib_1_1pdf_1_1sealed_1aae03b6ef3992906fb22b5a6459d17dc7)`(int pageno)` | export page to destination file.
`public inline void `[`ExportEnd`](#classRDDLib_1_1pdf_1_1sealed_1ab9247cbc664018ac3d513d4684ca69a0)`(bool binary)` | finish exporting and release all related resources.
`public  `[`PDFDoc`](#classRDDLib_1_1pdf_1_1sealed_1a4ca581e01f8e97aa17417f627aec044e)`()` | 
`public `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`Open`](#classRDDLib_1_1pdf_1_1sealed_1a0867c5b9ae0abb544f402b9bd60a1218)`(IRandomAccessStream ^ stream,String ^ password)` | open document.
`public `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`OpenStream`](#classRDDLib_1_1pdf_1_1sealed_1ac38e77b35e9284bdf56ead9cc385db5d)`(`[`IRDStream`](docs/wiki/RDDLib::comm::IRDStream.md#interfaceRDDLib_1_1comm_1_1IRDStream)`^ stream,String ^ password)` | open document from customer stream.
`public `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`OpenPath`](#classRDDLib_1_1pdf_1_1sealed_1a7e24633a70ed02d473260a20c18adaa5)`(String ^ path,String ^ password)` | open document.
`public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`Create`](#classRDDLib_1_1pdf_1_1sealed_1a9b1647fd65f0c397499b7030d44a7312)`(IRandomAccessStream ^ stream)` | create a empty PDF document
`public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`CreateStream`](#classRDDLib_1_1pdf_1_1sealed_1a1990cbb7dcf3b647fa4e97007a0ecc1b)`(`[`IRDStream`](docs/wiki/RDDLib::comm::IRDStream.md#interfaceRDDLib_1_1comm_1_1IRDStream)`^ stream)` | create a empty PDF document
`public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`CreatePath`](#classRDDLib_1_1pdf_1_1sealed_1a62264859f66edfc05f941a9c04eed450)`(String ^ path)` | create a empty PDF document
`public inline Boolean `[`SaveAs`](#classRDDLib_1_1pdf_1_1sealed_1a10b3ee6dd975f13056ffa00132b1aea5)`(String ^ path)` | save as the document to another file.
`public inline Boolean `[`SaveAs`](#classRDDLib_1_1pdf_1_1sealed_1a0f379688f6624896121479b8fc1c6b6f)`(String^ path,const Array< unsigned char >^ opts,float img_dpi)` | save to file using optimize flags
`public inline Boolean `[`EncryptAs`](#classRDDLib_1_1pdf_1_1sealed_1a88678b638d395f784e789ddcaf229440)`(String^ dst,String ^ User_pswd,String ^ Owner_pswd,int perm,int method,const Array< BYTE > ^ fid)` | encrypt document and save as the document to another file.
`public void `[`Close`](#classRDDLib_1_1pdf_1_1sealed_1a9299c0628476413e247438538b4eb3f5)`()` | 
`public float `[`GetPageHeight`](#classRDDLib_1_1pdf_1_1sealed_1a72ce2a3e1db4ba30a2af8f5bbb9bab91)`(int pageno)` | get page height by page NO.
`public inline String `[`GetPageLabel`](#classRDDLib_1_1pdf_1_1sealed_1a549cffa6fcb77c9f396453247124c8d5)`(int pageno)` | get label of page
`public inline bool `[`SetPageRotate`](#classRDDLib_1_1pdf_1_1sealed_1ad529828fd44fe9b67726fffd7b24c4bd)`(int pageno,int degree)` | set page rotate.
`public String `[`GetMeta`](#classRDDLib_1_1pdf_1_1sealed_1a697eea04de62d8faa3fa6488a8d8a534)`(String ^ tag)` | get meta data of document.
`public bool `[`SetMeta`](#classRDDLib_1_1pdf_1_1sealed_1a7521c20ac0b28d98df25b95c8173dae3)`(String^ tag,String^ val)` | set meta data for document.
`public String `[`ExportForm`](#classRDDLib_1_1pdf_1_1sealed_1acc668ade491fe8268d62c13fe7895aa0)`()` | export form data as xml string.
`public String `[`ExportXFDF`](#classRDDLib_1_1pdf_1_1sealed_1a108714ed0acc406f5915bdcc55658224)`(String^ href)` | export XFDF format from PDF document.
`public bool `[`ImportXFDF`](#classRDDLib_1_1pdf_1_1sealed_1ac299c7dc68d1e911dadb2cc082424e97)`(String^ xfdf)` | import XFDF to PDF document.
`public `[`PDFOutline`](docs/wiki/PDFOutline.md#classRDDLib_1_1pdf_1_1sealed_1acfade8def18344f9e1c2899ca1b5c092)` `[`GetRootOutline`](#classRDDLib_1_1pdf_1_1sealed_1a15facbd2e9e6d0dab9a43b160e52bbcc)`()` | 
`public Boolean `[`AddRootOutline`](#classRDDLib_1_1pdf_1_1sealed_1a49e2057aa08c2e550e9ef41c310f2089)`(String ^ label,int dest,float y)` | 
`public `[`PDFPage`](docs/wiki/PDFPage.md#classRDDLib_1_1pdf_1_1sealed_1a749bea6ab16a8946f259906f2f6a40b9)` `[`GetPage`](#classRDDLib_1_1pdf_1_1sealed_1a92541b1da22eeb313fe59352002fbca9)`(int pageno)` | get a Page object for page NO.
`public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImage`](#classRDDLib_1_1pdf_1_1sealed_1a00f6558069a4d991926a102b590149d6)`(WriteableBitmap ^ bitmap,bool has_alpha,bool interpolate)` | create an image from Bitmap object.
`public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImage`](#classRDDLib_1_1pdf_1_1sealed_1a3d0ad164651d81917e58053c52d8d70c)`(SoftwareBitmap^ bitmap,bool has_alpha,bool interpolate)` | 
`public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImage`](#classRDDLib_1_1pdf_1_1sealed_1a0062bd14ae08a83160c4e549daeec39c)`(WriteableBitmap^ bitmap,unsigned int matte,bool interpolate)` | 
`public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImage`](#classRDDLib_1_1pdf_1_1sealed_1af8349a5b2187c6f1a54f438927f0f9f7)`(SoftwareBitmap^ bitmap,unsigned int matte,bool interpolate)` | 
`public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImageJPEG`](#classRDDLib_1_1pdf_1_1sealed_1a1ba035fb4ea9fc1d1ae1c36b42600a7e)`(String ^ path,bool interpolate)` | create an image from JPEG/JPG file.
`public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImageJPX`](#classRDDLib_1_1pdf_1_1sealed_1a7449c00e8a7f494c18df502512b9f06d)`(String ^ path,bool interpolate)` | create an image from JPX/JPEG 2k file.
`public `[`PDFDocFont`](docs/wiki/PDFDocFont.md#classRDDLib_1_1pdf_1_1sealed_1ad36f56429248cf41908cdb173d049573)` `[`NewFontCID`](#classRDDLib_1_1pdf_1_1sealed_1a38a5526beb849f3a6a19a50302d6329f)`(String ^ name,int style)` | create a font object, used to write texts.
`public `[`PDFDocGState`](docs/wiki/PDFDocGState.md#classRDDLib_1_1pdf_1_1sealed_1a99a5c93e7718d133371e0dff9a3d52c8)` `[`NewGState`](#classRDDLib_1_1pdf_1_1sealed_1a8a53035ec263d6a40f17980ef2b4aa5f)`()` | create a ExtGraphicState object, used to set alpha values.
`public `[`PDFDocForm`](docs/wiki/PDFDocForm.md#classRDDLib_1_1pdf_1_1sealed_1acf6ded2c51024edfd81dc3bcb3e2eea1)` `[`NewForm`](#classRDDLib_1_1pdf_1_1sealed_1a71780f3edb29ebadba25a6e67b90e828)`()` | new a form from Document level.
`public `[`PDFPage`](docs/wiki/PDFPage.md#classRDDLib_1_1pdf_1_1sealed_1a749bea6ab16a8946f259906f2f6a40b9)` `[`NewPage`](#classRDDLib_1_1pdf_1_1sealed_1a15134d91a739f816839409791cf88164)`(int pageno,float w,float h)` | insert a page to Document<br/> if pagheno >= page_count, it do same as append.
`public Boolean `[`RemovePage`](#classRDDLib_1_1pdf_1_1sealed_1ad053e0ca7f07ef79aa4e81b97f20d883)`(int pageno)` | remove page by page NO.
`public Boolean `[`MovePage`](#classRDDLib_1_1pdf_1_1sealed_1aefae7fa698f8e7fc281cb9621f6e7511)`(int srcno,int dstno)` | move the page to other position.
`public `[`PDFImportCtx`](docs/wiki/PDFImportCtx.md#classRDDLib_1_1pdf_1_1sealed_1ae0f645284d5a91c1169fb6e4ceac65d2)` `[`ImportStart`](#classRDDLib_1_1pdf_1_1sealed_1a026f59352427803ab68d7729a6738150)`(`[`PDFDoc`](docs/wiki/PDFDoc.md#classRDDLib_1_1pdf_1_1sealed_1aaf4381ad75b6f5e897df0c355a828aa7)` ^ src)` | Start import operations, import page from src<br/> you shall maintenance the source Document object until all pages are imported and ImportContext.Destroy() invoked.
`public inline PDFHtmlExporter `[`HtmlExportStart`](#classRDDLib_1_1pdf_1_1sealed_1a315bdf82748c0cd5053067ed54dd147b)`(String ^ path)` | 
`public inline void `[`SetFillAlpha`](#classRDDLib_1_1pdf_1_1sealed_1aa3fad3503439208f8e742515bd6400b1)`(int alpha)` | set alpha value for fill and other non-stroke operation
`public inline void `[`SetStrokeAlpha`](#classRDDLib_1_1pdf_1_1sealed_1a3bc78d0323be1d93dc7d035c07c5d23a)`(int alpha)` | set alpha value for stroke operation
`public inline void `[`SetStrokeDash`](#classRDDLib_1_1pdf_1_1sealed_1afe5b0e62ff8a19385277c18c2674e639)`(const Array< float > ^ dash,float phase)` | set dash for stroke operation.
`public inline void `[`SetBlendMode`](#classRDDLib_1_1pdf_1_1sealed_1a98ccf05359d88ee780c0feff21999143)`(int bmode)` | set blend mode to graphic state.
`public `[`PDFResForm`](docs/wiki/PDFResForm.md#classRDDLib_1_1pdf_1_1sealed_1a32eb9ea92b5adb0078c328a95dc8a223)` `[`AddResForm`](#classRDDLib_1_1pdf_1_1sealed_1aeb4e29d05f7cf3a589aa984e018a5b94)`(`[`PDFDocForm`](docs/wiki/PDFDocForm.md#classRDDLib_1_1pdf_1_1sealed_1acf6ded2c51024edfd81dc3bcb3e2eea1)` ^ sub)` | add sub-form as resource of form.
`public `[`PDFResFont`](docs/wiki/PDFResFont.md#classRDDLib_1_1pdf_1_1sealed_1a6e5424e4a4e002d04da9e5bbafcbb5eb)` `[`AddResFont`](#classRDDLib_1_1pdf_1_1sealed_1aacec65099a53a1bffcf42cb69b7dc606)`(`[`PDFDocFont`](docs/wiki/PDFDocFont.md#classRDDLib_1_1pdf_1_1sealed_1ad36f56429248cf41908cdb173d049573)` ^ font)` | add font as resource of form.
`public `[`PDFResGState`](docs/wiki/PDFResGState.md#classRDDLib_1_1pdf_1_1sealed_1ab40d0ab212fe4d2ff701eb87e6b106ce)` `[`AddResGState`](#classRDDLib_1_1pdf_1_1sealed_1a1e9cc8850d38420b4b053d86dd1b4abd)`(`[`PDFDocGState`](docs/wiki/PDFDocGState.md#classRDDLib_1_1pdf_1_1sealed_1a99a5c93e7718d133371e0dff9a3d52c8)` ^ gs)` | add Graphic State as resource of form.
`public `[`PDFResImage`](docs/wiki/PDFResImage.md#classRDDLib_1_1pdf_1_1sealed_1ab107812a340c86e3c1df3c7df1f55730)` `[`AddResImage`](#classRDDLib_1_1pdf_1_1sealed_1a5a170fba129f12bde4304f6f05929fe6)`(`[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` ^ img)` | add image as resource of form.
`public void `[`SetContent`](#classRDDLib_1_1pdf_1_1sealed_1a8c1873f76a4dd2c247a39454a5061611)`(`[`PDFPageContent`](docs/wiki/PDFPageContent.md#classRDDLib_1_1pdf_1_1sealed_1a7ad8445dbdaa67b477d95125be1a7597)` ^ content,float x,float y,float w,float h)` | set content of form, need a box defined in form.
`public inline void `[`SetTransparency`](#classRDDLib_1_1pdf_1_1sealed_1a68d1b1f63aededbf12307ddc202663a7)`(bool isolate,bool knockout)` | set this form as transparency.
`public inline Boolean `[`ImportPage`](#classRDDLib_1_1pdf_1_1sealed_1a60e738f776bef34d97d8eef3906455ba)`(int srcno,int dstno)` | import a page to the document Do not forget to invoke ImportContext.Destroy() after all pages are imported.
`public inline Boolean `[`ImportPage2Page`](#classRDDLib_1_1pdf_1_1sealed_1afc2c9ee1e8489979ce4dd944ded9c954)`(int srcno,int dstno,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` | import a page to another page.
`public `[`PDFOutline`](docs/wiki/PDFOutline.md#classRDDLib_1_1pdf_1_1sealed_1acfade8def18344f9e1c2899ca1b5c092)` `[`GetNext`](#classRDDLib_1_1pdf_1_1sealed_1afe8a32b15e973a038d2b5cb3d32cb5e7)`()` | get next outline node.
`public `[`PDFOutline`](docs/wiki/PDFOutline.md#classRDDLib_1_1pdf_1_1sealed_1acfade8def18344f9e1c2899ca1b5c092)` `[`GetChild`](#classRDDLib_1_1pdf_1_1sealed_1aead45670881bc681b1c7501c57914db7)`()` | get first child outline node.
`public Boolean `[`AddNext`](#classRDDLib_1_1pdf_1_1sealed_1ad0b64a6e1eb2c066d9983ff41e490d05)`(String ^ label,int dest,float y)` | insert outline after of this Outline.
`public Boolean `[`AddChild`](#classRDDLib_1_1pdf_1_1sealed_1a62844db4d5d85bd31b9c9f9b8e2d215a)`(String ^ label,int dest,float y)` | insert outline as first child of this Outline.
`public Boolean `[`RemoveFromDoc`](#classRDDLib_1_1pdf_1_1sealed_1a75c2e8580573a421e4e712c737c32e8c)`()` | remove this Outline, and all children of this Outline.
`public inline  `[`PDFPageContent`](#classRDDLib_1_1pdf_1_1sealed_1ac7ad91acfe336d377e3967e701ebe7e3)`()` | 
`public inline void `[`GSSave`](#classRDDLib_1_1pdf_1_1sealed_1afe8226eac5630d32611f95af42f03107)`()` | PDF operator: gs_save, save current GraphicState.
`public inline void `[`GSRestore`](#classRDDLib_1_1pdf_1_1sealed_1a8693940ec67ceea8cff7936e0f6e6377)`()` | PDF operator: gs_restore, restore GraphicState.
`public inline void `[`GSSet`](#classRDDLib_1_1pdf_1_1sealed_1a70641675ae9f8efb73054037294fad4e)`(`[`PDFResGState`](docs/wiki/PDFResGState.md#classRDDLib_1_1pdf_1_1sealed_1ab40d0ab212fe4d2ff701eb87e6b106ce)` ^ gs)` | PDF operator: set ExtGraphicState.
`public inline void `[`GSSetMatrix`](#classRDDLib_1_1pdf_1_1sealed_1a87719ef8c0f8bc5a37f0a5ec6d04a3de)`(RDMatrix^ mat)` | PDF operator: set matrix.
`public inline void `[`TextBegin`](#classRDDLib_1_1pdf_1_1sealed_1ac4bf4306967c0ea1be10faf7b8a742bf)`()` | PDF operator: begin text and set text position to (0,0).
`public inline void `[`TextEnd`](#classRDDLib_1_1pdf_1_1sealed_1a8c8b2fa0844bdcf91b76a8b48596877a)`()` | PDF operator: text end.
`public inline void `[`DrawImage`](#classRDDLib_1_1pdf_1_1sealed_1ae2749d7ac6d44bbee296cd099e010fae)`(`[`PDFResImage`](docs/wiki/PDFResImage.md#classRDDLib_1_1pdf_1_1sealed_1ab107812a340c86e3c1df3c7df1f55730)` ^ img)` | PDF operator: show image.
`public inline void `[`DrawForm`](#classRDDLib_1_1pdf_1_1sealed_1ac49e71eb4871512a95e6e6bd1c0ebafc)`(`[`PDFResForm`](docs/wiki/PDFResForm.md#classRDDLib_1_1pdf_1_1sealed_1a32eb9ea92b5adb0078c328a95dc8a223)` ^ form)` | PDF operator: show form.
`public inline void `[`DrawText`](#classRDDLib_1_1pdf_1_1sealed_1a79068693f280ac9795ff108b93a1f924)`(String ^ text)` | show text
`public inline int `[`DrawText`](#classRDDLib_1_1pdf_1_1sealed_1a2c10aa347f97100425a9e7b6ed0df1f9)`(String^ text,int align,float width)` | show text with special width
`public inline `[`PDFTextRet`](docs/wiki/RDDLib::pdf::PDFTextRet.md#structRDDLib_1_1pdf_1_1PDFTextRet)` `[`DrawText`](#classRDDLib_1_1pdf_1_1sealed_1ad920cb6822cdae463384ba513d758f7a)`(String^ text,int align,float width,int max_lines)` | show text with special width
`public inline `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` `[`GetTextSize`](#classRDDLib_1_1pdf_1_1sealed_1a5048e0b2878b08be18237b1665b30cf2)`(String ^ text,`[`PDFResFont`](docs/wiki/PDFResFont.md#classRDDLib_1_1pdf_1_1sealed_1a6e5424e4a4e002d04da9e5bbafcbb5eb)` ^ pfont,float width,float height,float char_space,float word_space)` | 
`public inline void `[`StrokePath`](#classRDDLib_1_1pdf_1_1sealed_1ad1658c1fb735f68d6cb91abb7ab61c08)`(RDPath ^ path)` | stroke path.
`public inline void `[`FillPath`](#classRDDLib_1_1pdf_1_1sealed_1a522abbb4c5fbf515bf2d24128e565c3f)`(RDPath ^ path,Boolean winding)` | stroke path.
`public inline void `[`ClipPath`](#classRDDLib_1_1pdf_1_1sealed_1aa4da3fea1285e33d713d41c8cabd5d8b)`(RDPath ^ path,Boolean winding)` | set the path as clip path.
`public inline void `[`SetFillColor`](#classRDDLib_1_1pdf_1_1sealed_1adeb9917c633d409ff94c989b266720d1)`(unsigned int color)` | PDF operator: set fill and other operations color.
`public inline void `[`SetStrokeColor`](#classRDDLib_1_1pdf_1_1sealed_1ae32644f4c08e16f01ffde225fdecf926)`(unsigned int color)` | PDF operator: set stroke color.
`public inline void `[`SetStrokeCap`](#classRDDLib_1_1pdf_1_1sealed_1a665e77767a0308f9812c77693525642a)`(int cap)` | PDF operator: set line cap.
`public inline void `[`SetStrokeJoin`](#classRDDLib_1_1pdf_1_1sealed_1acb46f2af5bf091d3a5ba51e1730cb829)`(int join)` | PDF operator: set line join.
`public inline void `[`SetStrokeWidth`](#classRDDLib_1_1pdf_1_1sealed_1a2a7f73c71dcb2eaec9de3bb6b191123b)`(float w)` | PDF operator: set line width.
`public inline void `[`SetStrokeMiter`](#classRDDLib_1_1pdf_1_1sealed_1a95408ab35c9f67d115caa05c184e2708)`(float miter)` | PDF operator: set miter limit.
`public inline void `[`SetStrokeDash`](#classRDDLib_1_1pdf_1_1sealed_1a84bd75aa37742fd5cb838ce4b3672926)`(const Array< float >^ dash,float phase)` | 
`public inline void `[`TextSetCharSpace`](#classRDDLib_1_1pdf_1_1sealed_1a9acdb57abc9a394efabdec2027b5ed22)`(float space)` | PDF operator: set char space(extra space between chars).
`public inline void `[`TextSetWordSpace`](#classRDDLib_1_1pdf_1_1sealed_1ae4398e7a4dbd282130e938748d5b9d97)`(float space)` | PDF operator: set word space(extra space between words spit by blank char ' ' ).
`public inline void `[`TextSetLeading`](#classRDDLib_1_1pdf_1_1sealed_1aa5976765c59c85baa137d66a75ed8c17)`(float leading)` | PDF operator: set text leading, height between 2 text lines.
`public inline void `[`TextSetRise`](#classRDDLib_1_1pdf_1_1sealed_1ab05d3381d236d6ac02193820e81b7554)`(float rise)` | PDF operator: set text rise.
`public inline void `[`TextSetHScale`](#classRDDLib_1_1pdf_1_1sealed_1aa48cf4e60c26ef8c7a1c8b6bd4bef77f)`(int scale)` | PDF operator: set horizon scale for chars.
`public inline void `[`TextNextLine`](#classRDDLib_1_1pdf_1_1sealed_1a123e0df8cc1a563de315049e871f49c6)`()` | PDF operator: new a text line.
`public inline void `[`TextMove`](#classRDDLib_1_1pdf_1_1sealed_1a3d538c6ebeea56e9821820b00eaa3cac)`(float x,float y)` | PDF operator: move text position relative to previous line.
`public inline void `[`TextSetFont`](#classRDDLib_1_1pdf_1_1sealed_1a5318da6016d64acfd8c6385d3069c311)`(`[`PDFResFont`](docs/wiki/PDFResFont.md#classRDDLib_1_1pdf_1_1sealed_1a6e5424e4a4e002d04da9e5bbafcbb5eb)` ^ font,float size)` | set text font
`public inline void `[`TextSetRenderMode`](#classRDDLib_1_1pdf_1_1sealed_1ab65b9287bb24902a4f993ce636e368b8)`(int mode)` | PDF operator: set text render mode.
`public inline void `[`TagStart`](#classRDDLib_1_1pdf_1_1sealed_1a88879aaf975c70b805fad09193de9792)`(PDFPageTag^ tag)` | start a tag, this function shall pair with [TagEnd()](docs/wiki/TagEnd.md#classRDDLib_1_1pdf_1_1sealed_1aa90cb34f11353921db093ea86148cec3).
`public inline void `[`TagEnd`](#classRDDLib_1_1pdf_1_1sealed_1aa90cb34f11353921db093ea86148cec3)`()` | end a tag, this function shall pair with TagBlockStart();
`public inline int `[`GetCount`](#classRDDLib_1_1pdf_1_1sealed_1a3300c0409914ebe31da4c94c5ca6a6bb)`()` | get matched count in this page.
`public inline int `[`GetFirstChar`](#classRDDLib_1_1pdf_1_1sealed_1afe7f67538dd745cc9c5cbb69e7a3038f)`(int index)` | get first char index.
`public inline int `[`GetLastChar`](#classRDDLib_1_1pdf_1_1sealed_1affeb9a129b69b6e3ce9c897a507d3630)`(int index)` | 
`public inline long long `[`caret_regular_start`](#classRDDLib_1_1pdf_1_1sealed_1a4d0bf916eeb93ac17c3b5d80b92695ca)`(long long pos)` | 
`public inline long long `[`GetCharPos`](#classRDDLib_1_1pdf_1_1sealed_1acfade45c12db72f17e41e2dbbfa7fc5e)`(float pdfx,float pdfy)` | 
`public inline long long `[`GetCharPrev`](#classRDDLib_1_1pdf_1_1sealed_1a8783663e5f1f71244c5c63a1e15de157)`(long long pos)` | 
`public inline long long `[`GetCharNext`](#classRDDLib_1_1pdf_1_1sealed_1a724993629d02b4f9e90871cbc39ad5bf)`(long long pos)` | 
`public inline long long `[`GetCharPrevLine`](#classRDDLib_1_1pdf_1_1sealed_1a61bff7dc67edbb0624ef80ba3827ee51)`(float y,long long pos)` | 
`public inline long long `[`GetCharNextLine`](#classRDDLib_1_1pdf_1_1sealed_1a8fffe1b9fae5f20f4ec3198c6fb7ba8c)`(float y,long long pos)` | 
`public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetCharRect`](#classRDDLib_1_1pdf_1_1sealed_1a29f29914cbbe51997216a8a7ced509ff)`(long long pos)` | get relative rect area in Text block
`public inline void `[`CharDelete`](#classRDDLib_1_1pdf_1_1sealed_1ac20b23976b00b2681040fcb41a2800ca)`(long long start,long long end)` | 
`public inline String `[`CharGetString`](#classRDDLib_1_1pdf_1_1sealed_1ab212f1ee74bf1ed1c1cbb34327ba8491)`(long long start,long long end)` | 
`public inline void `[`CharReturn`](#classRDDLib_1_1pdf_1_1sealed_1ae7b461d73b5cc848cf4d92539d854dd6)`(long long pos)` | 
`public inline long long `[`CharInsert`](#classRDDLib_1_1pdf_1_1sealed_1aae74e0dad3de191841136ade71edfd2f)`(long long pos,String^ sval)` | 
`public inline long long `[`CharHome`](#classRDDLib_1_1pdf_1_1sealed_1a74b7a5987ddc634cbbd994cff3a433ba)`(long long pos)` | 
`public inline long long `[`CharEnd`](#classRDDLib_1_1pdf_1_1sealed_1af7de220cc4ee601fc4d358dc6b1672ef)`(long long pos)` | 
`public `[`PDFAnnot`](docs/wiki/PDFAnnot.md#classRDDLib_1_1pdf_1_1sealed_1a4f1c05dab6c0a0b24f7507ffad8b208c)` `[`GetAnnot`](#classRDDLib_1_1pdf_1_1sealed_1a90651aec16b4e8b6af5e64f29b7b481b)`(float x,float y)` | get annotation by PDF point.
`public inline Boolean `[`FlatAnnots`](#classRDDLib_1_1pdf_1_1sealed_1a789442eefb48a588bbfd87b76aecd5c1)`()` | remove all annotations and display it as normal content on page.
`public inline Boolean `[`AddAnnotBitmap`](#classRDDLib_1_1pdf_1_1sealed_1a36840bd5cc05a004dad830815f9715cc)`(`[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` ^ img,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` | add a bitmap object as an annotation to page.
`public inline Boolean `[`AddAnnotBitmap`](#classRDDLib_1_1pdf_1_1sealed_1aa87251bff6d6a5cb4fe61121eb47a537)`(`[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` ^ img,RDMatrix^ mat,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` | 
`public inline Boolean `[`AddAnnotRichMedia`](#classRDDLib_1_1pdf_1_1sealed_1a08367ef96c4f6288427bd74fcc9798ea)`(String ^ path_player,String ^ path_content,int type,`[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` ^ img,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` | add an RichMedia annotation to page.
`public inline Boolean `[`AddAnnotInk`](#classRDDLib_1_1pdf_1_1sealed_1afd37ee69b5e65275ca7190ce4263e9b4)`(RDInk ^ ink)` | add hand-writing to page.
`public inline Boolean `[`AddAnnotPolygon`](#classRDDLib_1_1pdf_1_1sealed_1a34e059fde05e47475cbf3bdfe11e7b06)`(RDPath ^ path,unsigned int color,unsigned int fill_color,float width)` | add polygon to page.
`public inline Boolean `[`AddAnnotPolyline`](#classRDDLib_1_1pdf_1_1sealed_1addecf3b2e43f43a967af570321b0c122)`(RDPath ^ path,unsigned int color,int style1,int style2,unsigned int fill_color,float width)` | add polyline to page.
`public inline Boolean `[`AddAnnotLine`](#classRDDLib_1_1pdf_1_1sealed_1aa5ddd1acc1914fc40e239ca1a1b9f471)`(float x1,float y1,float x2,float y2,int style1,int style2,float width,unsigned int color,unsigned int icolor)` | add line to page.
`public inline Boolean `[`AddAnnotRect`](#classRDDLib_1_1pdf_1_1sealed_1a4a624c584812783ed3481d6ab7985ada)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,float width,unsigned int color,unsigned int icolor)` | add rectangle to page.
`public inline Boolean `[`AddAnnotEllipse`](#classRDDLib_1_1pdf_1_1sealed_1aaa6856a1ad380d8946069e0b0fd6d4ba)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,float width,unsigned int color,unsigned int icolor)` | add ellipse to page.
`public inline Boolean `[`AddAnnotTextNote`](#classRDDLib_1_1pdf_1_1sealed_1a64658b009b678e1f781fcbe76ab1b301)`(float x,float y)` | add a sticky text annotation to page.
`public inline Boolean `[`AddAnnotEditbox`](#classRDDLib_1_1pdf_1_1sealed_1a06753d8dc9bba039879a52d722bc2921)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,unsigned int line_clr,float line_w,unsigned int fill_clr,float tsize,unsigned int text_clr)` | add an edit-box on page.
`public inline Boolean `[`AddAnnotAttachment`](#classRDDLib_1_1pdf_1_1sealed_1a18941de7ce1cc6a8dd833d9490ba9206)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,String ^ path,int icon)` | add a file as an attachment to page.

## Members

#### `public internal `[`__pad0__`](#classRDDLib_1_1pdf_1_1sealed_1a771eaa71af2655b1874bdcfebb4a0286) {#classRDDLib_1_1pdf_1_1sealed_1a771eaa71af2655b1874bdcfebb4a0286}

#### `public property int `[`type`](#classRDDLib_1_1pdf_1_1sealed_1a8cb142a8ee1cf88f0202f7782ee33c7e) {#classRDDLib_1_1pdf_1_1sealed_1a8cb142a8ee1cf88f0202f7782ee33c7e}

#### `public `[`PDF_OBJ`](docs/wiki/PDF_OBJ.md#UWPPDF_8h_1acbe1bfad5df45c608e6356efacf1b425)` `[`m_obj`](#classRDDLib_1_1pdf_1_1sealed_1a445e7b4f66cec19de8294c205a594767) {#classRDDLib_1_1pdf_1_1sealed_1a445e7b4f66cec19de8294c205a594767}

#### `public bool `[`m_ref`](#classRDDLib_1_1pdf_1_1sealed_1a3ec89f1d6e739ab5623fa9befecbea15) {#classRDDLib_1_1pdf_1_1sealed_1a3ec89f1d6e739ab5623fa9befecbea15}

#### `public internal `[`PDF_HTML_EXPORTER`](docs/wiki/PDF_HTML_EXPORTER.md#UWPPDF_8h_1a08508807fd2725f162e8d4b701362a5a)` `[`exp`](#classRDDLib_1_1pdf_1_1sealed_1aec72bc4f715fed8b7d4477ed4e96ea55) {#classRDDLib_1_1pdf_1_1sealed_1aec72bc4f715fed8b7d4477ed4e96ea55}

#### `public  `[`m_exp`](#classRDDLib_1_1pdf_1_1sealed_1a5c3f8ab81b086fe37012fe1c2d71820c) {#classRDDLib_1_1pdf_1_1sealed_1a5c3f8ab81b086fe37012fe1c2d71820c}

#### `public property int `[`LinearizedStatus`](#classRDDLib_1_1pdf_1_1sealed_1aaf74d269d4bbd12eed505f7be5c435f6) {#classRDDLib_1_1pdf_1_1sealed_1aaf74d269d4bbd12eed505f7be5c435f6}

linearizied status.

0: linearized header not loaded or no linearized header.(if setOpenFlag(0); cause always return 0)
 1: there is linearized header, but linearized entry checked as failed.
 2: there is linearized header, linearized entry checked succeeded, but hint table is damaged.* linearized header loaded succeeded.

#### `public property `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` `[`MaxPageSize`](#classRDDLib_1_1pdf_1_1sealed_1ac6aea1a60eaff2f6ccf92403d9cfaf17) {#classRDDLib_1_1pdf_1_1sealed_1ac6aea1a60eaff2f6ccf92403d9cfaf17}

max width and max height of all pages.

#### `public property unsigned long long `[`Handler`](#classRDDLib_1_1pdf_1_1sealed_1ad998d56fd2b223919eb7a5fce3d999ed) {#classRDDLib_1_1pdf_1_1sealed_1ad998d56fd2b223919eb7a5fce3d999ed}

#### `public property String `[`Issue`](#classRDDLib_1_1pdf_1_1sealed_1a9a888b36dfa4d619ef7436c84f641787) {#classRDDLib_1_1pdf_1_1sealed_1a9a888b36dfa4d619ef7436c84f641787}

#### `public friend `[`PDFAnnot`](#classRDDLib_1_1pdf_1_1sealed_1a4f1c05dab6c0a0b24f7507ffad8b208c) {#classRDDLib_1_1pdf_1_1sealed_1a4f1c05dab6c0a0b24f7507ffad8b208c}

#### `public `[`PDF_SIGN`](docs/wiki/PDF_SIGN.md#UWPPDF_8h_1ab5e9c80a714730e9f5e0753271a1bfa7)` `[`m_sign`](#classRDDLib_1_1pdf_1_1sealed_1a2925e780641ab7d2ffa7870f4d221d6c) {#classRDDLib_1_1pdf_1_1sealed_1a2925e780641ab7d2ffa7870f4d221d6c}

#### `public property float `[`Ascent`](#classRDDLib_1_1pdf_1_1sealed_1a59af469969eb5cf9ecdcc89e69016926) {#classRDDLib_1_1pdf_1_1sealed_1a59af469969eb5cf9ecdcc89e69016926}

get ascent ascent based in 1, for example: 0.88f

#### `public friend `[`PDFPageContent`](#classRDDLib_1_1pdf_1_1sealed_1a7ad8445dbdaa67b477d95125be1a7597) {#classRDDLib_1_1pdf_1_1sealed_1a7ad8445dbdaa67b477d95125be1a7597}

#### `public `[`PDF_DOC_FONT`](docs/wiki/PDF_DOC_FONT.md#UWPPDF_8h_1aba9d417895f9cd4ad2373d5c50ed9b3e)` `[`m_font`](#classRDDLib_1_1pdf_1_1sealed_1a1a0c46a0176d944071f5dd35970d1cdc) {#classRDDLib_1_1pdf_1_1sealed_1a1a0c46a0176d944071f5dd35970d1cdc}

#### `public property String `[`label`](#classRDDLib_1_1pdf_1_1sealed_1ac3f51de22a6001ed0ebb43f529c723f7) {#classRDDLib_1_1pdf_1_1sealed_1ac3f51de22a6001ed0ebb43f529c723f7}

label of Outline

#### `public `[`PDF_OUTLINE`](docs/wiki/PDF_OUTLINE.md#UWPPDF_8h_1a85c17d45e9e94d7f03769b000d5bf2ef)` `[`m_outline`](#classRDDLib_1_1pdf_1_1sealed_1ab0e759c4ad80ec535433f62dd199096a) {#classRDDLib_1_1pdf_1_1sealed_1ab0e759c4ad80ec535433f62dd199096a}

#### `public property int `[`Type`](#classRDDLib_1_1pdf_1_1sealed_1a74b95f31de7a8ed66d5c0150951d467c) {#classRDDLib_1_1pdf_1_1sealed_1a74b95f31de7a8ed66d5c0150951d467c}

annotation type.

type as following values:
 0: unknown
 1: text
 2: link
 3: free text
 4: line
 5: square
 6: circle
 7: polygon
 8: polyline
 9: text hilight
 10: text under line
 11: text squiggly
 12: text strikeout
 13: stamp
 14: caret
 15: ink
 16: popup
 17: file attachment
 18: sound
 19: movie
 20: widget
 21: screen
 22: print mark
 23: trap net
 24: water mark
 25: 3d object
 26: rich media

#### `public property `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`CropBox`](#classRDDLib_1_1pdf_1_1sealed_1a850d5af88584e63489e38945c4ab19b1) {#classRDDLib_1_1pdf_1_1sealed_1a850d5af88584e63489e38945c4ab19b1}

rotated CropBox.

#### `public property int `[`AnnotCount`](#classRDDLib_1_1pdf_1_1sealed_1a605a2bd889ca015d39d344cc8d48faa3) {#classRDDLib_1_1pdf_1_1sealed_1a605a2bd889ca015d39d344cc8d48faa3}

get annotations count in this page.

this can be invoked after ObjsStart or Render or RenderToBmp.

#### `public property int `[`PGEditorNodeCount`](#classRDDLib_1_1pdf_1_1sealed_1a1a73675287595fb6eb3885135b624790) {#classRDDLib_1_1pdf_1_1sealed_1a1a73675287595fb6eb3885135b624790}

#### `public `[`PDF_PAGE`](docs/wiki/PDF_PAGE.md#UWPPDF_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`m_page`](#classRDDLib_1_1pdf_1_1sealed_1a9552aaf7fbd7d580f6f5ab3dd3d97427) {#classRDDLib_1_1pdf_1_1sealed_1a9552aaf7fbd7d580f6f5ab3dd3d97427}

#### `public `[`PDFPage`](docs/wiki/PDFPage.md#classRDDLib_1_1pdf_1_1sealed_1a749bea6ab16a8946f259906f2f6a40b9)` `[`m_page`](#classRDDLib_1_1pdf_1_1sealed_1acb51ef4530b11239af3603359ff846e0) {#classRDDLib_1_1pdf_1_1sealed_1acb51ef4530b11239af3603359ff846e0}

#### `public `[`PDF_ANNOT`](docs/wiki/PDF_ANNOT.md#UWPPDF_8h_1a901b01506e8ee6e9efb8e4d6ffce81ae)` `[`m_annot`](#classRDDLib_1_1pdf_1_1sealed_1ae2efc895561b1812f02b004532583430) {#classRDDLib_1_1pdf_1_1sealed_1ae2efc895561b1812f02b004532583430}

#### `public inline  `[`PDFObj`](#classRDDLib_1_1pdf_1_1sealed_1a39ea34b63411487885775cd0204d1650)`()` {#classRDDLib_1_1pdf_1_1sealed_1a39ea34b63411487885775cd0204d1650}

#### `public inline bool `[`ExportPage`](#classRDDLib_1_1pdf_1_1sealed_1aae03b6ef3992906fb22b5a6459d17dc7)`(int pageno)` {#classRDDLib_1_1pdf_1_1sealed_1aae03b6ef3992906fb22b5a6459d17dc7}

export page to destination file.

#### `public inline void `[`ExportEnd`](#classRDDLib_1_1pdf_1_1sealed_1ab9247cbc664018ac3d513d4684ca69a0)`(bool binary)` {#classRDDLib_1_1pdf_1_1sealed_1ab9247cbc664018ac3d513d4684ca69a0}

finish exporting and release all related resources.

#### `public  `[`PDFDoc`](#classRDDLib_1_1pdf_1_1sealed_1a4ca581e01f8e97aa17417f627aec044e)`()` {#classRDDLib_1_1pdf_1_1sealed_1a4ca581e01f8e97aa17417f627aec044e}

#### `public `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`Open`](#classRDDLib_1_1pdf_1_1sealed_1a0867c5b9ae0abb544f402b9bd60a1218)`(IRandomAccessStream ^ stream,String ^ password)` {#classRDDLib_1_1pdf_1_1sealed_1a0867c5b9ae0abb544f402b9bd60a1218}

open document.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `stream` IRandomAccessStream object. 

* `password` password or null. 

#### Returns
error code:
 0:succeeded, and continue
 -1:need input password
 -2:unknown encryption
 -3:damaged or invalid format
 -10:access denied or invalid file path
 others:unknown error

#### `public `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`OpenStream`](#classRDDLib_1_1pdf_1_1sealed_1ac38e77b35e9284bdf56ead9cc385db5d)`(`[`IRDStream`](docs/wiki/RDDLib::comm::IRDStream.md#interfaceRDDLib_1_1comm_1_1IRDStream)`^ stream,String ^ password)` {#classRDDLib_1_1pdf_1_1sealed_1ac38e77b35e9284bdf56ead9cc385db5d}

open document from customer stream.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `stream` [IRDStream](docs/wiki/RDDLib::comm::IRDStream.md#interfaceRDDLib_1_1comm_1_1IRDStream) object. 

* `password` password or null. 

#### Returns
error code:
 0:succeeded, and continue
 -1:need input password
 -2:unknown encryption
 -3:damaged or invalid format
 -10:access denied or invalid file path
 others:unknown error

#### `public `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`OpenPath`](#classRDDLib_1_1pdf_1_1sealed_1a7e24633a70ed02d473260a20c18adaa5)`(String ^ path,String ^ password)` {#classRDDLib_1_1pdf_1_1sealed_1a7e24633a70ed02d473260a20c18adaa5}

open document.

first time, SDK try password as user password, and then try password as owner password. 
#### Parameters
* `path` PDF file to be open. 

* `password` password or null. 

#### Returns
error code:
 0:succeeded, and continue
 -1:need input password
 -2:unknown encryption
 -3:damaged or invalid format
 -10:access denied or invalid file path
 others:unknown error

#### `public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`Create`](#classRDDLib_1_1pdf_1_1sealed_1a9b1647fd65f0c397499b7030d44a7312)`(IRandomAccessStream ^ stream)` {#classRDDLib_1_1pdf_1_1sealed_1a9b1647fd65f0c397499b7030d44a7312}

create a empty PDF document

#### Parameters
* `stream` IRandomAccessStream object that is writable. 

#### Returns
0 or less than 0 means failed, same as Open.

#### `public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`CreateStream`](#classRDDLib_1_1pdf_1_1sealed_1a1990cbb7dcf3b647fa4e97007a0ecc1b)`(`[`IRDStream`](docs/wiki/RDDLib::comm::IRDStream.md#interfaceRDDLib_1_1comm_1_1IRDStream)`^ stream)` {#classRDDLib_1_1pdf_1_1sealed_1a1990cbb7dcf3b647fa4e97007a0ecc1b}

create a empty PDF document

#### Parameters
* `stream` stream to create 

#### Returns
0 or less than 0 means failed, same as Open.

#### `public inline `[`RD_ERROR`](docs/wiki/RD_ERROR.md#namespaceRDDLib_1_1comm_1a0c40e0f52b16aced5fa0516f80fc7c1f)` `[`CreatePath`](#classRDDLib_1_1pdf_1_1sealed_1a62264859f66edfc05f941a9c04eed450)`(String ^ path)` {#classRDDLib_1_1pdf_1_1sealed_1a62264859f66edfc05f941a9c04eed450}

create a empty PDF document

#### Parameters
* `path` path to create 

#### Returns
0 or less than 0 means failed, same as Open.

#### `public inline Boolean `[`SaveAs`](#classRDDLib_1_1pdf_1_1sealed_1a10b3ee6dd975f13056ffa00132b1aea5)`(String ^ path)` {#classRDDLib_1_1pdf_1_1sealed_1a10b3ee6dd975f13056ffa00132b1aea5}

save as the document to another file.

#### Parameters
* `path` path to save. 

#### Returns
true or false.

#### `public inline Boolean `[`SaveAs`](#classRDDLib_1_1pdf_1_1sealed_1a0f379688f6624896121479b8fc1c6b6f)`(String^ path,const Array< unsigned char >^ opts,float img_dpi)` {#classRDDLib_1_1pdf_1_1sealed_1a0f379688f6624896121479b8fc1c6b6f}

save to file using optimize flags

#### Parameters
* `path` dst path to save. 

* `opts` 10 elements set flags, it can pass null, if using default flag.
 opts[0]: 1-convert transparency group to image, this may make poor quality. opts[1]: convert flag for colored images, 0-non, 1-to jpg, 2-to jpx(reserved), 3-to zlib. opts[2]: convert flag for grayed images, 0-non, 1-to zlib compressed opts[3]: convert for mask and mono images, 0-non, 1-to zlib, 2-to jbig2 opts[4]: remove unsed objects?(ignored, set to 0 or 1 has same effect) opts[5]: remove tags?(ignored, set to 0 or 1 has same effect) opts[6]: remove thumbnail for each page? opts[7]: merge little piece of images in same area to an big image?(not support yet) opts[8]: generate linearized header? this mean web optimizing. opts[9]: generate pdfa?(current only pdfa header generated.) 

* `img_dpi` if dpi of image in page is greater than this value, image will be resized. 

#### Returns
true or false

#### `public inline Boolean `[`EncryptAs`](#classRDDLib_1_1pdf_1_1sealed_1a88678b638d395f784e789ddcaf229440)`(String^ dst,String ^ User_pswd,String ^ Owner_pswd,int perm,int method,const Array< BYTE > ^ fid)` {#classRDDLib_1_1pdf_1_1sealed_1a88678b638d395f784e789ddcaf229440}

encrypt document and save as the document to another file.

this method require premium license. 
#### Parameters
* `dst` path to save�� same as path parameter of SaveAs. 

* `User_pswd` user password, can be null. 

* `Owner_pswd` owner password, can be null. 

* `perm` permission to set, same as GetPermission() method.
 bit 1-2 reserved
 bit 3(0x4) print
 bit 4(0x8) modify
 bit 5(0x10) extract text or image
 others: see PDF reference 

* `method` set 3 means using AES 256bits encrypt(Acrobat X), V=5 and R = 6 mode, others AES with V=4 and R=4 mode. 

* `id` must be 32 bytes for file ID. it is divided to 2 array in native library, as each 16 bytes. 

#### Returns
true or false.

#### `public void `[`Close`](#classRDDLib_1_1pdf_1_1sealed_1a9299c0628476413e247438538b4eb3f5)`()` {#classRDDLib_1_1pdf_1_1sealed_1a9299c0628476413e247438538b4eb3f5}

#### `public float `[`GetPageHeight`](#classRDDLib_1_1pdf_1_1sealed_1a72ce2a3e1db4ba30a2af8f5bbb9bab91)`(int pageno)` {#classRDDLib_1_1pdf_1_1sealed_1a72ce2a3e1db4ba30a2af8f5bbb9bab91}

get page height by page NO.

#### Parameters
* `pageno` 0 based page NO. range:[0, GetPageCount()-1] 

#### Returns
height value.

#### `public inline String `[`GetPageLabel`](#classRDDLib_1_1pdf_1_1sealed_1a549cffa6fcb77c9f396453247124c8d5)`(int pageno)` {#classRDDLib_1_1pdf_1_1sealed_1a549cffa6fcb77c9f396453247124c8d5}

get label of page

#### Parameters
* `pageno` 0 based page index number 

#### Returns
json string or pure text. for json: name is style name of number.
 for example:
 {"D":2} is "2"
 {"R":3} is "III"
 {"r":4} is "iv"
 {"A":5} is "E"
 {"a":6} is "f"
 for pure text: the text is the label.

#### `public inline bool `[`SetPageRotate`](#classRDDLib_1_1pdf_1_1sealed_1ad529828fd44fe9b67726fffd7b24c4bd)`(int pageno,int degree)` {#classRDDLib_1_1pdf_1_1sealed_1ad529828fd44fe9b67726fffd7b24c4bd}

set page rotate.

#### Parameters
* `pageno` 0 based page NO. 

* `degree` rotate angle in degree, must be 90 * n. 

#### Returns
true or false

#### `public String `[`GetMeta`](#classRDDLib_1_1pdf_1_1sealed_1a697eea04de62d8faa3fa6488a8d8a534)`(String ^ tag)` {#classRDDLib_1_1pdf_1_1sealed_1a697eea04de62d8faa3fa6488a8d8a534}

get meta data of document.

#### Parameters
* `tag` Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate".
or you can pass any key that self-defined. 

#### Returns
Meta string value, or null.

#### `public bool `[`SetMeta`](#classRDDLib_1_1pdf_1_1sealed_1a7521c20ac0b28d98df25b95c8173dae3)`(String^ tag,String^ val)` {#classRDDLib_1_1pdf_1_1sealed_1a7521c20ac0b28d98df25b95c8173dae3}

set meta data for document.

this method valid only in premium version. 
#### Parameters
* `tag` Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate".
or you can pass any key that self-defined. 

* `val` string value. 

#### Returns
true or false.

#### `public String `[`ExportForm`](#classRDDLib_1_1pdf_1_1sealed_1acc668ade491fe8268d62c13fe7895aa0)`()` {#classRDDLib_1_1pdf_1_1sealed_1acc668ade491fe8268d62c13fe7895aa0}

export form data as xml string.

this method require premium license. 
#### Returns
xml string or null.

#### `public String `[`ExportXFDF`](#classRDDLib_1_1pdf_1_1sealed_1a108714ed0acc406f5915bdcc55658224)`(String^ href)` {#classRDDLib_1_1pdf_1_1sealed_1a108714ed0acc406f5915bdcc55658224}

export XFDF format from PDF document.

#### Parameters
* `href` reference to source PDF file path.

#### Returns
XFDF format string

#### `public bool `[`ImportXFDF`](#classRDDLib_1_1pdf_1_1sealed_1ac299c7dc68d1e911dadb2cc082424e97)`(String^ xfdf)` {#classRDDLib_1_1pdf_1_1sealed_1ac299c7dc68d1e911dadb2cc082424e97}

import XFDF to PDF document.

#### Parameters
* `xfdf` XFDF format string, a xml string include encoding header.

#### Returns
true or false.

#### `public `[`PDFOutline`](docs/wiki/PDFOutline.md#classRDDLib_1_1pdf_1_1sealed_1acfade8def18344f9e1c2899ca1b5c092)` `[`GetRootOutline`](#classRDDLib_1_1pdf_1_1sealed_1a15facbd2e9e6d0dab9a43b160e52bbcc)`()` {#classRDDLib_1_1pdf_1_1sealed_1a15facbd2e9e6d0dab9a43b160e52bbcc}

#### `public Boolean `[`AddRootOutline`](#classRDDLib_1_1pdf_1_1sealed_1a49e2057aa08c2e550e9ef41c310f2089)`(String ^ label,int dest,float y)` {#classRDDLib_1_1pdf_1_1sealed_1a49e2057aa08c2e550e9ef41c310f2089}

#### `public `[`PDFPage`](docs/wiki/PDFPage.md#classRDDLib_1_1pdf_1_1sealed_1a749bea6ab16a8946f259906f2f6a40b9)` `[`GetPage`](#classRDDLib_1_1pdf_1_1sealed_1a92541b1da22eeb313fe59352002fbca9)`(int pageno)` {#classRDDLib_1_1pdf_1_1sealed_1a92541b1da22eeb313fe59352002fbca9}

get a Page object for page NO.

#### Parameters
* `pageno` 0 based page NO. range:[0, GetPageCount()-1] 

#### Returns
Page object or null.

#### `public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImage`](#classRDDLib_1_1pdf_1_1sealed_1a00f6558069a4d991926a102b590149d6)`(WriteableBitmap ^ bitmap,bool has_alpha,bool interpolate)` {#classRDDLib_1_1pdf_1_1sealed_1a00f6558069a4d991926a102b590149d6}

create an image from Bitmap object.

#### Parameters
* `bmp` Bitmap object in ARGB_8888/ARGB_4444/RGB_565 format. 

* `has_alpha` generate alpha channel information? 

#### Returns
DocImage object or null.

#### `public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImage`](#classRDDLib_1_1pdf_1_1sealed_1a3d0ad164651d81917e58053c52d8d70c)`(SoftwareBitmap^ bitmap,bool has_alpha,bool interpolate)` {#classRDDLib_1_1pdf_1_1sealed_1a3d0ad164651d81917e58053c52d8d70c}

#### `public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImage`](#classRDDLib_1_1pdf_1_1sealed_1a0062bd14ae08a83160c4e549daeec39c)`(WriteableBitmap^ bitmap,unsigned int matte,bool interpolate)` {#classRDDLib_1_1pdf_1_1sealed_1a0062bd14ae08a83160c4e549daeec39c}

#### `public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImage`](#classRDDLib_1_1pdf_1_1sealed_1af8349a5b2187c6f1a54f438927f0f9f7)`(SoftwareBitmap^ bitmap,unsigned int matte,bool interpolate)` {#classRDDLib_1_1pdf_1_1sealed_1af8349a5b2187c6f1a54f438927f0f9f7}

#### `public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImageJPEG`](#classRDDLib_1_1pdf_1_1sealed_1a1ba035fb4ea9fc1d1ae1c36b42600a7e)`(String ^ path,bool interpolate)` {#classRDDLib_1_1pdf_1_1sealed_1a1ba035fb4ea9fc1d1ae1c36b42600a7e}

create an image from JPEG/JPG file.

supported image color space:GRAYRGBCMYK
#### Parameters
* `path` path to JPEG file. 

#### Returns
DocImage object or null.

#### `public `[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` `[`NewImageJPX`](#classRDDLib_1_1pdf_1_1sealed_1a7449c00e8a7f494c18df502512b9f06d)`(String ^ path,bool interpolate)` {#classRDDLib_1_1pdf_1_1sealed_1a7449c00e8a7f494c18df502512b9f06d}

create an image from JPX/JPEG 2k file.

#### Parameters
* `path` path to JPX file. 

#### Returns
DocImage object or null.

#### `public `[`PDFDocFont`](docs/wiki/PDFDocFont.md#classRDDLib_1_1pdf_1_1sealed_1ad36f56429248cf41908cdb173d049573)` `[`NewFontCID`](#classRDDLib_1_1pdf_1_1sealed_1a38a5526beb849f3a6a19a50302d6329f)`(String ^ name,int style)` {#classRDDLib_1_1pdf_1_1sealed_1a38a5526beb849f3a6a19a50302d6329f}

create a font object, used to write texts.

#### Parameters
* `name` 
 font name exists in font list.
 using Global.getFaceCount(), Global.getFaceName() to enumerate fonts. 

* `style` 
 (style&1) means bold,
 (style&2) means Italic,
 (style&8) means embed,
 (style&16) means vertical writing, mostly used in Asia fonts. 

#### Returns
DocFont object or null is failed.

#### `public `[`PDFDocGState`](docs/wiki/PDFDocGState.md#classRDDLib_1_1pdf_1_1sealed_1a99a5c93e7718d133371e0dff9a3d52c8)` `[`NewGState`](#classRDDLib_1_1pdf_1_1sealed_1a8a53035ec263d6a40f17980ef2b4aa5f)`()` {#classRDDLib_1_1pdf_1_1sealed_1a8a53035ec263d6a40f17980ef2b4aa5f}

create a ExtGraphicState object, used to set alpha values.

#### Returns
DocGState object or null.

#### `public `[`PDFDocForm`](docs/wiki/PDFDocForm.md#classRDDLib_1_1pdf_1_1sealed_1acf6ded2c51024edfd81dc3bcb3e2eea1)` `[`NewForm`](#classRDDLib_1_1pdf_1_1sealed_1a71780f3edb29ebadba25a6e67b90e828)`()` {#classRDDLib_1_1pdf_1_1sealed_1a71780f3edb29ebadba25a6e67b90e828}

new a form from Document level.

#### Returns
DocForm object or null.

#### `public `[`PDFPage`](docs/wiki/PDFPage.md#classRDDLib_1_1pdf_1_1sealed_1a749bea6ab16a8946f259906f2f6a40b9)` `[`NewPage`](#classRDDLib_1_1pdf_1_1sealed_1a15134d91a739f816839409791cf88164)`(int pageno,float w,float h)` {#classRDDLib_1_1pdf_1_1sealed_1a15134d91a739f816839409791cf88164}

insert a page to Document
 if pagheno >= page_count, it do same as append.

otherwise, insert to pageno.
#### Parameters
* `pageno` 0 based page NO. 

* `w` page width in PDF coordinate 

* `h` page height in PDF coordinate 

#### Returns
Page object or null means failed.

#### `public Boolean `[`RemovePage`](#classRDDLib_1_1pdf_1_1sealed_1ad053e0ca7f07ef79aa4e81b97f20d883)`(int pageno)` {#classRDDLib_1_1pdf_1_1sealed_1ad053e0ca7f07ef79aa4e81b97f20d883}

remove page by page NO.

#### Parameters
* `pageno` 0 based page NO. 

#### Returns
true or false

#### `public Boolean `[`MovePage`](#classRDDLib_1_1pdf_1_1sealed_1aefae7fa698f8e7fc281cb9621f6e7511)`(int srcno,int dstno)` {#classRDDLib_1_1pdf_1_1sealed_1aefae7fa698f8e7fc281cb9621f6e7511}

move the page to other position.

#### Parameters
* `srcno` page NO, move from 

* `dstno` page NO, move to 

#### Returns
true or false

#### `public `[`PDFImportCtx`](docs/wiki/PDFImportCtx.md#classRDDLib_1_1pdf_1_1sealed_1ae0f645284d5a91c1169fb6e4ceac65d2)` `[`ImportStart`](#classRDDLib_1_1pdf_1_1sealed_1a026f59352427803ab68d7729a6738150)`(`[`PDFDoc`](docs/wiki/PDFDoc.md#classRDDLib_1_1pdf_1_1sealed_1aaf4381ad75b6f5e897df0c355a828aa7)` ^ src)` {#classRDDLib_1_1pdf_1_1sealed_1a026f59352427803ab68d7729a6738150}

Start import operations, import page from src
 you shall maintenance the source Document object until all pages are imported and ImportContext.Destroy() invoked.

#### Parameters
* `src` source Document object that opened. 

#### Returns
a context object used in ImportPage.

#### `public inline PDFHtmlExporter `[`HtmlExportStart`](#classRDDLib_1_1pdf_1_1sealed_1a315bdf82748c0cd5053067ed54dd147b)`(String ^ path)` {#classRDDLib_1_1pdf_1_1sealed_1a315bdf82748c0cd5053067ed54dd147b}

#### `public inline void `[`SetFillAlpha`](#classRDDLib_1_1pdf_1_1sealed_1aa3fad3503439208f8e742515bd6400b1)`(int alpha)` {#classRDDLib_1_1pdf_1_1sealed_1aa3fad3503439208f8e742515bd6400b1}

set alpha value for fill and other non-stroke operation

#### Parameters
* `alpha` range: [0, 255] 

#### Returns
true or false

#### `public inline void `[`SetStrokeAlpha`](#classRDDLib_1_1pdf_1_1sealed_1a3bc78d0323be1d93dc7d035c07c5d23a)`(int alpha)` {#classRDDLib_1_1pdf_1_1sealed_1a3bc78d0323be1d93dc7d035c07c5d23a}

set alpha value for stroke operation

#### Parameters
* `alpha` range: [0, 255] 

#### Returns
true or false

#### `public inline void `[`SetStrokeDash`](#classRDDLib_1_1pdf_1_1sealed_1afe5b0e62ff8a19385277c18c2674e639)`(const Array< float > ^ dash,float phase)` {#classRDDLib_1_1pdf_1_1sealed_1afe5b0e62ff8a19385277c18c2674e639}

set dash for stroke operation.

#### Parameters
* `dash` dash arra, if null, means set to solid. 

* `phase` phase value, mostly, it is 0. 

#### Returns
true or false. eaxmple:
 [2, 1], 0 means 2 on, 1 off, 2 on, 1 off, ��
 [2, 1], 0.5 means 1.5 on, 1 off, 2 on 1 off, ��
 for more details, plz see PDF-Reference 1.7 (4.3.2) Line Dash Pattern.

#### `public inline void `[`SetBlendMode`](#classRDDLib_1_1pdf_1_1sealed_1a98ccf05359d88ee780c0feff21999143)`(int bmode)` {#classRDDLib_1_1pdf_1_1sealed_1a98ccf05359d88ee780c0feff21999143}

set blend mode to graphic state.

#### Parameters
* `bmode` 2:Multipy
 3:Screen
 4:Overlay
 5:Darken
 6:Lighten
 7:ColorDodge
 8:ColorBurn
 9:Difference
 10:Exclusion
 11:Hue
 12:Saturation
 13:Color
 14:Luminosity
 others:Normal 

#### Returns
true or false.

#### `public `[`PDFResForm`](docs/wiki/PDFResForm.md#classRDDLib_1_1pdf_1_1sealed_1a32eb9ea92b5adb0078c328a95dc8a223)` `[`AddResForm`](#classRDDLib_1_1pdf_1_1sealed_1aeb4e29d05f7cf3a589aa984e018a5b94)`(`[`PDFDocForm`](docs/wiki/PDFDocForm.md#classRDDLib_1_1pdf_1_1sealed_1acf6ded2c51024edfd81dc3bcb3e2eea1)` ^ sub)` {#classRDDLib_1_1pdf_1_1sealed_1aeb4e29d05f7cf3a589aa984e018a5b94}

add sub-form as resource of form.

#### Parameters
* `dform` returned by PDFDoc.NewForm() 

#### Returns
resource handle

#### `public `[`PDFResFont`](docs/wiki/PDFResFont.md#classRDDLib_1_1pdf_1_1sealed_1a6e5424e4a4e002d04da9e5bbafcbb5eb)` `[`AddResFont`](#classRDDLib_1_1pdf_1_1sealed_1aacec65099a53a1bffcf42cb69b7dc606)`(`[`PDFDocFont`](docs/wiki/PDFDocFont.md#classRDDLib_1_1pdf_1_1sealed_1ad36f56429248cf41908cdb173d049573)` ^ font)` {#classRDDLib_1_1pdf_1_1sealed_1aacec65099a53a1bffcf42cb69b7dc606}

add font as resource of form.

#### Parameters
* `dfont` returned by PDFDoc.NewFontCID() 

#### Returns
resource handle

#### `public `[`PDFResGState`](docs/wiki/PDFResGState.md#classRDDLib_1_1pdf_1_1sealed_1ab40d0ab212fe4d2ff701eb87e6b106ce)` `[`AddResGState`](#classRDDLib_1_1pdf_1_1sealed_1a1e9cc8850d38420b4b053d86dd1b4abd)`(`[`PDFDocGState`](docs/wiki/PDFDocGState.md#classRDDLib_1_1pdf_1_1sealed_1a99a5c93e7718d133371e0dff9a3d52c8)` ^ gs)` {#classRDDLib_1_1pdf_1_1sealed_1a1e9cc8850d38420b4b053d86dd1b4abd}

add Graphic State as resource of form.

#### Parameters
* `dgs` returned by PDFDoc.NewGState() 

#### Returns
resource handle

#### `public `[`PDFResImage`](docs/wiki/PDFResImage.md#classRDDLib_1_1pdf_1_1sealed_1ab107812a340c86e3c1df3c7df1f55730)` `[`AddResImage`](#classRDDLib_1_1pdf_1_1sealed_1a5a170fba129f12bde4304f6f05929fe6)`(`[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` ^ img)` {#classRDDLib_1_1pdf_1_1sealed_1a5a170fba129f12bde4304f6f05929fe6}

add image as resource of form.

#### Parameters
* `dimg` returned by PDFDoc.NewImageXXX() 

#### Returns
resource handle

#### `public void `[`SetContent`](#classRDDLib_1_1pdf_1_1sealed_1a8c1873f76a4dd2c247a39454a5061611)`(`[`PDFPageContent`](docs/wiki/PDFPageContent.md#classRDDLib_1_1pdf_1_1sealed_1a7ad8445dbdaa67b477d95125be1a7597)` ^ content,float x,float y,float w,float h)` {#classRDDLib_1_1pdf_1_1sealed_1a8c1873f76a4dd2c247a39454a5061611}

set content of form, need a box defined in form.

the box define edge of form area, which PDFPageContent object includes. 
#### Parameters
* `content` PDFPageContent object. 

* `x` x of form's box 

* `y` y of form's box 

* `w` width of form's box 

* `h` height of form's box

#### `public inline void `[`SetTransparency`](#classRDDLib_1_1pdf_1_1sealed_1a68d1b1f63aededbf12307ddc202663a7)`(bool isolate,bool knockout)` {#classRDDLib_1_1pdf_1_1sealed_1a68d1b1f63aededbf12307ddc202663a7}

set this form as transparency.

#### Parameters
* `isolate` set to isolate, mostly are false. 

* `knockout` set to knockout, mostly are false.

#### `public inline Boolean `[`ImportPage`](#classRDDLib_1_1pdf_1_1sealed_1a60e738f776bef34d97d8eef3906455ba)`(int srcno,int dstno)` {#classRDDLib_1_1pdf_1_1sealed_1a60e738f776bef34d97d8eef3906455ba}

import a page to the document Do not forget to invoke ImportContext.Destroy() after all pages are imported.

#### Parameters
* `srcno` 0 based page NO.from source Document that passed to ImportStart.

* `dstno` 0 based page NO.to insert in this document object.

#### Returns
True if successed, otherwise false

#### `public inline Boolean `[`ImportPage2Page`](#classRDDLib_1_1pdf_1_1sealed_1afc2c9ee1e8489979ce4dd944ded9c954)`(int srcno,int dstno,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` {#classRDDLib_1_1pdf_1_1sealed_1afc2c9ee1e8489979ce4dd944ded9c954}

import a page to another page.

do not forget to invoke ImportContext.Destroy() after all pages are imported. 
#### Parameters
* `srcno` 0 based page NO. from source Document that passed to ImportStart. 

* `dstno` 0 based page NO. to insert in this document object. @rect rectangle in destno Page object, that srcno Page will display on. 

#### Returns
true or false.

#### `public `[`PDFOutline`](docs/wiki/PDFOutline.md#classRDDLib_1_1pdf_1_1sealed_1acfade8def18344f9e1c2899ca1b5c092)` `[`GetNext`](#classRDDLib_1_1pdf_1_1sealed_1afe8a32b15e973a038d2b5cb3d32cb5e7)`()` {#classRDDLib_1_1pdf_1_1sealed_1afe8a32b15e973a038d2b5cb3d32cb5e7}

get next outline node.

#### `public `[`PDFOutline`](docs/wiki/PDFOutline.md#classRDDLib_1_1pdf_1_1sealed_1acfade8def18344f9e1c2899ca1b5c092)` `[`GetChild`](#classRDDLib_1_1pdf_1_1sealed_1aead45670881bc681b1c7501c57914db7)`()` {#classRDDLib_1_1pdf_1_1sealed_1aead45670881bc681b1c7501c57914db7}

get first child outline node.

#### `public Boolean `[`AddNext`](#classRDDLib_1_1pdf_1_1sealed_1ad0b64a6e1eb2c066d9983ff41e490d05)`(String ^ label,int dest,float y)` {#classRDDLib_1_1pdf_1_1sealed_1ad0b64a6e1eb2c066d9983ff41e490d05}

insert outline after of this Outline.

#### `public Boolean `[`AddChild`](#classRDDLib_1_1pdf_1_1sealed_1a62844db4d5d85bd31b9c9f9b8e2d215a)`(String ^ label,int dest,float y)` {#classRDDLib_1_1pdf_1_1sealed_1a62844db4d5d85bd31b9c9f9b8e2d215a}

insert outline as first child of this Outline.

#### `public Boolean `[`RemoveFromDoc`](#classRDDLib_1_1pdf_1_1sealed_1a75c2e8580573a421e4e712c737c32e8c)`()` {#classRDDLib_1_1pdf_1_1sealed_1a75c2e8580573a421e4e712c737c32e8c}

remove this Outline, and all children of this Outline.

#### `public inline  `[`PDFPageContent`](#classRDDLib_1_1pdf_1_1sealed_1ac7ad91acfe336d377e3967e701ebe7e3)`()` {#classRDDLib_1_1pdf_1_1sealed_1ac7ad91acfe336d377e3967e701ebe7e3}

#### `public inline void `[`GSSave`](#classRDDLib_1_1pdf_1_1sealed_1afe8226eac5630d32611f95af42f03107)`()` {#classRDDLib_1_1pdf_1_1sealed_1afe8226eac5630d32611f95af42f03107}

PDF operator: gs_save, save current GraphicState.

#### `public inline void `[`GSRestore`](#classRDDLib_1_1pdf_1_1sealed_1a8693940ec67ceea8cff7936e0f6e6377)`()` {#classRDDLib_1_1pdf_1_1sealed_1a8693940ec67ceea8cff7936e0f6e6377}

PDF operator: gs_restore, restore GraphicState.

#### `public inline void `[`GSSet`](#classRDDLib_1_1pdf_1_1sealed_1a70641675ae9f8efb73054037294fad4e)`(`[`PDFResGState`](docs/wiki/PDFResGState.md#classRDDLib_1_1pdf_1_1sealed_1ab40d0ab212fe4d2ff701eb87e6b106ce)` ^ gs)` {#classRDDLib_1_1pdf_1_1sealed_1a70641675ae9f8efb73054037294fad4e}

PDF operator: set ExtGraphicState.

#### Parameters
* `gs` PDFResGState object created by PDFPage.AddResGState() or PDFDocForm.AddResGState()

#### `public inline void `[`GSSetMatrix`](#classRDDLib_1_1pdf_1_1sealed_1a87719ef8c0f8bc5a37f0a5ec6d04a3de)`(RDMatrix^ mat)` {#classRDDLib_1_1pdf_1_1sealed_1a87719ef8c0f8bc5a37f0a5ec6d04a3de}

PDF operator: set matrix.

(concat matrix operator) 
#### Parameters
* `mat` Matrix object

#### `public inline void `[`TextBegin`](#classRDDLib_1_1pdf_1_1sealed_1ac4bf4306967c0ea1be10faf7b8a742bf)`()` {#classRDDLib_1_1pdf_1_1sealed_1ac4bf4306967c0ea1be10faf7b8a742bf}

PDF operator: begin text and set text position to (0,0).

#### `public inline void `[`TextEnd`](#classRDDLib_1_1pdf_1_1sealed_1a8c8b2fa0844bdcf91b76a8b48596877a)`()` {#classRDDLib_1_1pdf_1_1sealed_1a8c8b2fa0844bdcf91b76a8b48596877a}

PDF operator: text end.

#### `public inline void `[`DrawImage`](#classRDDLib_1_1pdf_1_1sealed_1ae2749d7ac6d44bbee296cd099e010fae)`(`[`PDFResImage`](docs/wiki/PDFResImage.md#classRDDLib_1_1pdf_1_1sealed_1ab107812a340c86e3c1df3c7df1f55730)` ^ img)` {#classRDDLib_1_1pdf_1_1sealed_1ae2749d7ac6d44bbee296cd099e010fae}

PDF operator: show image.

#### Parameters
* `image` image object created by PDFPage.AddResImage() or PDFDocForm.AddResImage()

#### `public inline void `[`DrawForm`](#classRDDLib_1_1pdf_1_1sealed_1ac49e71eb4871512a95e6e6bd1c0ebafc)`(`[`PDFResForm`](docs/wiki/PDFResForm.md#classRDDLib_1_1pdf_1_1sealed_1a32eb9ea92b5adb0078c328a95dc8a223)` ^ form)` {#classRDDLib_1_1pdf_1_1sealed_1ac49e71eb4871512a95e6e6bd1c0ebafc}

PDF operator: show form.

#### Parameters
* `frm` Form object created by PDFPage.AddResForm() or PDFDocForm.AddResForm()

#### `public inline void `[`DrawText`](#classRDDLib_1_1pdf_1_1sealed_1a79068693f280ac9795ff108b93a1f924)`(String ^ text)` {#classRDDLib_1_1pdf_1_1sealed_1a79068693f280ac9795ff108b93a1f924}

show text

#### Parameters
* `text` text to show, '\r' or '
' in string start a new line.

#### `public inline int `[`DrawText`](#classRDDLib_1_1pdf_1_1sealed_1a2c10aa347f97100425a9e7b6ed0df1f9)`(String^ text,int align,float width)` {#classRDDLib_1_1pdf_1_1sealed_1a2c10aa347f97100425a9e7b6ed0df1f9}

show text with special width

#### Parameters
* `text` text to show. 

* `align` 0:left, 1: middle, 2:right 

* `width` bounding width to draw text 

#### Returns
line count of this text drawing.

#### `public inline `[`PDFTextRet`](docs/wiki/RDDLib::pdf::PDFTextRet.md#structRDDLib_1_1pdf_1_1PDFTextRet)` `[`DrawText`](#classRDDLib_1_1pdf_1_1sealed_1ad920cb6822cdae463384ba513d758f7a)`(String^ text,int align,float width,int max_lines)` {#classRDDLib_1_1pdf_1_1sealed_1ad920cb6822cdae463384ba513d758f7a}

show text with special width

#### Parameters
* `text` text to show. 

* `align` 0:left, 1: middle, 2:right 

* `width` bounding width to draw text 

* `max_lines` max line count will be drawn 

#### Returns
[PDFTextRet](docs/wiki/RDDLib::pdf::PDFTextRet.md#structRDDLib_1_1pdf_1_1PDFTextRet) value struct.

#### `public inline `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` `[`GetTextSize`](#classRDDLib_1_1pdf_1_1sealed_1a5048e0b2878b08be18237b1665b30cf2)`(String ^ text,`[`PDFResFont`](docs/wiki/PDFResFont.md#classRDDLib_1_1pdf_1_1sealed_1a6e5424e4a4e002d04da9e5bbafcbb5eb)` ^ pfont,float width,float height,float char_space,float word_space)` {#classRDDLib_1_1pdf_1_1sealed_1a5048e0b2878b08be18237b1665b30cf2}

#### `public inline void `[`StrokePath`](#classRDDLib_1_1pdf_1_1sealed_1ad1658c1fb735f68d6cb91abb7ab61c08)`(RDPath ^ path)` {#classRDDLib_1_1pdf_1_1sealed_1ad1658c1fb735f68d6cb91abb7ab61c08}

stroke path.

#### Parameters
* `path` RDPath object

#### `public inline void `[`FillPath`](#classRDDLib_1_1pdf_1_1sealed_1a522abbb4c5fbf515bf2d24128e565c3f)`(RDPath ^ path,Boolean winding)` {#classRDDLib_1_1pdf_1_1sealed_1a522abbb4c5fbf515bf2d24128e565c3f}

stroke path.

#### Parameters
* `path` RDPath object 

* `winding` winding fill rules?

#### `public inline void `[`ClipPath`](#classRDDLib_1_1pdf_1_1sealed_1aa4da3fea1285e33d713d41c8cabd5d8b)`(RDPath ^ path,Boolean winding)` {#classRDDLib_1_1pdf_1_1sealed_1aa4da3fea1285e33d713d41c8cabd5d8b}

set the path as clip path.

#### Parameters
* `path` RDPath object 

* `winding` winding fill rule?

#### `public inline void `[`SetFillColor`](#classRDDLib_1_1pdf_1_1sealed_1adeb9917c633d409ff94c989b266720d1)`(unsigned int color)` {#classRDDLib_1_1pdf_1_1sealed_1adeb9917c633d409ff94c989b266720d1}

PDF operator: set fill and other operations color.

#### Parameters
* `color` formatted as 0xRRGGBB, no alpha channel. alpha value shall set by ExtGraphicState(ResGState).

#### `public inline void `[`SetStrokeColor`](#classRDDLib_1_1pdf_1_1sealed_1ae32644f4c08e16f01ffde225fdecf926)`(unsigned int color)` {#classRDDLib_1_1pdf_1_1sealed_1ae32644f4c08e16f01ffde225fdecf926}

PDF operator: set stroke color.

#### Parameters
* `color` formatted as 0xRRGGBB, no alpha channel. alpha value shall set by ExtGraphicState(ResGState).

#### `public inline void `[`SetStrokeCap`](#classRDDLib_1_1pdf_1_1sealed_1a665e77767a0308f9812c77693525642a)`(int cap)` {#classRDDLib_1_1pdf_1_1sealed_1a665e77767a0308f9812c77693525642a}

PDF operator: set line cap.

#### Parameters
* `cap` 0:butt, 1:round: 2:square

#### `public inline void `[`SetStrokeJoin`](#classRDDLib_1_1pdf_1_1sealed_1acb46f2af5bf091d3a5ba51e1730cb829)`(int join)` {#classRDDLib_1_1pdf_1_1sealed_1acb46f2af5bf091d3a5ba51e1730cb829}

PDF operator: set line join.

#### Parameters
* `join` 0:miter, 1:round, 2:bevel

#### `public inline void `[`SetStrokeWidth`](#classRDDLib_1_1pdf_1_1sealed_1a2a7f73c71dcb2eaec9de3bb6b191123b)`(float w)` {#classRDDLib_1_1pdf_1_1sealed_1a2a7f73c71dcb2eaec9de3bb6b191123b}

PDF operator: set line width.

#### Parameters
* `w` line width in PDF coordinate

#### `public inline void `[`SetStrokeMiter`](#classRDDLib_1_1pdf_1_1sealed_1a95408ab35c9f67d115caa05c184e2708)`(float miter)` {#classRDDLib_1_1pdf_1_1sealed_1a95408ab35c9f67d115caa05c184e2708}

PDF operator: set miter limit.

#### Parameters
* `miter` miter limit.

#### `public inline void `[`SetStrokeDash`](#classRDDLib_1_1pdf_1_1sealed_1a84bd75aa37742fd5cb838ce4b3672926)`(const Array< float >^ dash,float phase)` {#classRDDLib_1_1pdf_1_1sealed_1a84bd75aa37742fd5cb838ce4b3672926}

#### `public inline void `[`TextSetCharSpace`](#classRDDLib_1_1pdf_1_1sealed_1a9acdb57abc9a394efabdec2027b5ed22)`(float space)` {#classRDDLib_1_1pdf_1_1sealed_1a9acdb57abc9a394efabdec2027b5ed22}

PDF operator: set char space(extra space between chars).

#### Parameters
* `space` char space

#### `public inline void `[`TextSetWordSpace`](#classRDDLib_1_1pdf_1_1sealed_1ae4398e7a4dbd282130e938748d5b9d97)`(float space)` {#classRDDLib_1_1pdf_1_1sealed_1ae4398e7a4dbd282130e938748d5b9d97}

PDF operator: set word space(extra space between words spit by blank char ' ' ).

#### Parameters
* `space` word space.

#### `public inline void `[`TextSetLeading`](#classRDDLib_1_1pdf_1_1sealed_1aa5976765c59c85baa137d66a75ed8c17)`(float leading)` {#classRDDLib_1_1pdf_1_1sealed_1aa5976765c59c85baa137d66a75ed8c17}

PDF operator: set text leading, height between 2 text lines.

#### Parameters
* `leading` leading in PDF coordinate

#### `public inline void `[`TextSetRise`](#classRDDLib_1_1pdf_1_1sealed_1ab05d3381d236d6ac02193820e81b7554)`(float rise)` {#classRDDLib_1_1pdf_1_1sealed_1ab05d3381d236d6ac02193820e81b7554}

PDF operator: set text rise.

#### Parameters
* `rise`

#### `public inline void `[`TextSetHScale`](#classRDDLib_1_1pdf_1_1sealed_1aa48cf4e60c26ef8c7a1c8b6bd4bef77f)`(int scale)` {#classRDDLib_1_1pdf_1_1sealed_1aa48cf4e60c26ef8c7a1c8b6bd4bef77f}

PDF operator: set horizon scale for chars.

#### Parameters
* `scale` 100 means scale value 1.0f

#### `public inline void `[`TextNextLine`](#classRDDLib_1_1pdf_1_1sealed_1a123e0df8cc1a563de315049e871f49c6)`()` {#classRDDLib_1_1pdf_1_1sealed_1a123e0df8cc1a563de315049e871f49c6}

PDF operator: new a text line.

#### `public inline void `[`TextMove`](#classRDDLib_1_1pdf_1_1sealed_1a3d538c6ebeea56e9821820b00eaa3cac)`(float x,float y)` {#classRDDLib_1_1pdf_1_1sealed_1a3d538c6ebeea56e9821820b00eaa3cac}

PDF operator: move text position relative to previous line.

#### Parameters
* `x` in PDF coordinate add to previous line position 

* `y` in PDF coordinate add to previous line position

#### `public inline void `[`TextSetFont`](#classRDDLib_1_1pdf_1_1sealed_1a5318da6016d64acfd8c6385d3069c311)`(`[`PDFResFont`](docs/wiki/PDFResFont.md#classRDDLib_1_1pdf_1_1sealed_1a6e5424e4a4e002d04da9e5bbafcbb5eb)` ^ font,float size)` {#classRDDLib_1_1pdf_1_1sealed_1a5318da6016d64acfd8c6385d3069c311}

set text font

#### Parameters
* `font` ResFont object created by PDFPage.AddResFont() or PDFDocForm.AddResFont() 

* `size` text size in PDF coordinate.

#### `public inline void `[`TextSetRenderMode`](#classRDDLib_1_1pdf_1_1sealed_1ab65b9287bb24902a4f993ce636e368b8)`(int mode)` {#classRDDLib_1_1pdf_1_1sealed_1ab65b9287bb24902a4f993ce636e368b8}

PDF operator: set text render mode.

#### Parameters
* `mode` 
 0: filling
 1: stroke
 2: fill and stroke
 3: do nothing
 4: fill and set clip path
 5: stroke and set clip path
 6: fill/stroke/clip
 7: set clip path.

#### `public inline void `[`TagStart`](#classRDDLib_1_1pdf_1_1sealed_1a88879aaf975c70b805fad09193de9792)`(PDFPageTag^ tag)` {#classRDDLib_1_1pdf_1_1sealed_1a88879aaf975c70b805fad09193de9792}

start a tag, this function shall pair with [TagEnd()](docs/wiki/TagEnd.md#classRDDLib_1_1pdf_1_1sealed_1aa90cb34f11353921db093ea86148cec3).

#### Parameters
* `blk` block tag return from Page.NewTagBlock();

#### `public inline void `[`TagEnd`](#classRDDLib_1_1pdf_1_1sealed_1aa90cb34f11353921db093ea86148cec3)`()` {#classRDDLib_1_1pdf_1_1sealed_1aa90cb34f11353921db093ea86148cec3}

end a tag, this function shall pair with TagBlockStart();

#### `public inline int `[`GetCount`](#classRDDLib_1_1pdf_1_1sealed_1a3300c0409914ebe31da4c94c5ca6a6bb)`()` {#classRDDLib_1_1pdf_1_1sealed_1a3300c0409914ebe31da4c94c5ca6a6bb}

get matched count in this page.

#### Returns
count or 0 if no found.

#### `public inline int `[`GetFirstChar`](#classRDDLib_1_1pdf_1_1sealed_1afe7f67538dd745cc9c5cbb69e7a3038f)`(int index)` {#classRDDLib_1_1pdf_1_1sealed_1afe7f67538dd745cc9c5cbb69e7a3038f}

get first char index.

#### Parameters
* `index` 0 based index value. range:[0, FindGetCount()-1] 

#### Returns
the first char index of texts, see: ObjsGetString. range:[0, ObjsGetCharCount()-1]

#### `public inline int `[`GetLastChar`](#classRDDLib_1_1pdf_1_1sealed_1affeb9a129b69b6e3ce9c897a507d3630)`(int index)` {#classRDDLib_1_1pdf_1_1sealed_1affeb9a129b69b6e3ce9c897a507d3630}

#### `public inline long long `[`caret_regular_start`](#classRDDLib_1_1pdf_1_1sealed_1a4d0bf916eeb93ac17c3b5d80b92695ca)`(long long pos)` {#classRDDLib_1_1pdf_1_1sealed_1a4d0bf916eeb93ac17c3b5d80b92695ca}

#### `public inline long long `[`GetCharPos`](#classRDDLib_1_1pdf_1_1sealed_1acfade45c12db72f17e41e2dbbfa7fc5e)`(float pdfx,float pdfy)` {#classRDDLib_1_1pdf_1_1sealed_1acfade45c12db72f17e41e2dbbfa7fc5e}

#### `public inline long long `[`GetCharPrev`](#classRDDLib_1_1pdf_1_1sealed_1a8783663e5f1f71244c5c63a1e15de157)`(long long pos)` {#classRDDLib_1_1pdf_1_1sealed_1a8783663e5f1f71244c5c63a1e15de157}

#### `public inline long long `[`GetCharNext`](#classRDDLib_1_1pdf_1_1sealed_1a724993629d02b4f9e90871cbc39ad5bf)`(long long pos)` {#classRDDLib_1_1pdf_1_1sealed_1a724993629d02b4f9e90871cbc39ad5bf}

#### `public inline long long `[`GetCharPrevLine`](#classRDDLib_1_1pdf_1_1sealed_1a61bff7dc67edbb0624ef80ba3827ee51)`(float y,long long pos)` {#classRDDLib_1_1pdf_1_1sealed_1a61bff7dc67edbb0624ef80ba3827ee51}

#### `public inline long long `[`GetCharNextLine`](#classRDDLib_1_1pdf_1_1sealed_1a8fffe1b9fae5f20f4ec3198c6fb7ba8c)`(float y,long long pos)` {#classRDDLib_1_1pdf_1_1sealed_1a8fffe1b9fae5f20f4ec3198c6fb7ba8c}

#### `public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetCharRect`](#classRDDLib_1_1pdf_1_1sealed_1a29f29914cbbe51997216a8a7ced509ff)`(long long pos)` {#classRDDLib_1_1pdf_1_1sealed_1a29f29914cbbe51997216a8a7ced509ff}

get relative rect area in Text block

#### Parameters
* `pos` return from GetCharPos 

#### Returns
relative rect area in Text block

#### `public inline void `[`CharDelete`](#classRDDLib_1_1pdf_1_1sealed_1ac20b23976b00b2681040fcb41a2800ca)`(long long start,long long end)` {#classRDDLib_1_1pdf_1_1sealed_1ac20b23976b00b2681040fcb41a2800ca}

#### `public inline String `[`CharGetString`](#classRDDLib_1_1pdf_1_1sealed_1ab212f1ee74bf1ed1c1cbb34327ba8491)`(long long start,long long end)` {#classRDDLib_1_1pdf_1_1sealed_1ab212f1ee74bf1ed1c1cbb34327ba8491}

#### `public inline void `[`CharReturn`](#classRDDLib_1_1pdf_1_1sealed_1ae7b461d73b5cc848cf4d92539d854dd6)`(long long pos)` {#classRDDLib_1_1pdf_1_1sealed_1ae7b461d73b5cc848cf4d92539d854dd6}

#### `public inline long long `[`CharInsert`](#classRDDLib_1_1pdf_1_1sealed_1aae74e0dad3de191841136ade71edfd2f)`(long long pos,String^ sval)` {#classRDDLib_1_1pdf_1_1sealed_1aae74e0dad3de191841136ade71edfd2f}

#### `public inline long long `[`CharHome`](#classRDDLib_1_1pdf_1_1sealed_1a74b7a5987ddc634cbbd994cff3a433ba)`(long long pos)` {#classRDDLib_1_1pdf_1_1sealed_1a74b7a5987ddc634cbbd994cff3a433ba}

#### `public inline long long `[`CharEnd`](#classRDDLib_1_1pdf_1_1sealed_1af7de220cc4ee601fc4d358dc6b1672ef)`(long long pos)` {#classRDDLib_1_1pdf_1_1sealed_1af7de220cc4ee601fc4d358dc6b1672ef}

#### `public `[`PDFAnnot`](docs/wiki/PDFAnnot.md#classRDDLib_1_1pdf_1_1sealed_1a4f1c05dab6c0a0b24f7507ffad8b208c)` `[`GetAnnot`](#classRDDLib_1_1pdf_1_1sealed_1a90651aec16b4e8b6af5e64f29b7b481b)`(float x,float y)` {#classRDDLib_1_1pdf_1_1sealed_1a90651aec16b4e8b6af5e64f29b7b481b}

get annotation by PDF point.

this can be invoked after ObjsStart or Render or RenderToBmp.
#### Parameters
* `x` x value in PDF coordinate system. 

* `y` y value in PDF coordinate system. 

#### Returns
Annotation object, valid until Page.Close invoked.

#### `public inline Boolean `[`FlatAnnots`](#classRDDLib_1_1pdf_1_1sealed_1a789442eefb48a588bbfd87b76aecd5c1)`()` {#classRDDLib_1_1pdf_1_1sealed_1a789442eefb48a588bbfd87b76aecd5c1}

remove all annotations and display it as normal content on page.

#### Returns
true or false

#### `public inline Boolean `[`AddAnnotBitmap`](#classRDDLib_1_1pdf_1_1sealed_1a36840bd5cc05a004dad830815f9715cc)`(`[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` ^ img,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` {#classRDDLib_1_1pdf_1_1sealed_1a36840bd5cc05a004dad830815f9715cc}

add a bitmap object as an annotation to page.

you should render page again to display modified data in viewer.
 this can be invoked after ObjsStart or Render or RenderToBmp.
 this method require professional or premium license, and Document.SetCache() invoked. 
#### Parameters
* `image` DocImage object return from Document.NewImage*(); 

* `rect` 4 elements: left, top, right, bottom in PDF coordinate system. 

#### Returns
true or false.
 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

#### `public inline Boolean `[`AddAnnotBitmap`](#classRDDLib_1_1pdf_1_1sealed_1aa87251bff6d6a5cb4fe61121eb47a537)`(`[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` ^ img,RDMatrix^ mat,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` {#classRDDLib_1_1pdf_1_1sealed_1aa87251bff6d6a5cb4fe61121eb47a537}

#### `public inline Boolean `[`AddAnnotRichMedia`](#classRDDLib_1_1pdf_1_1sealed_1a08367ef96c4f6288427bd74fcc9798ea)`(String ^ path_player,String ^ path_content,int type,`[`PDFDocImage`](docs/wiki/PDFDocImage.md#classRDDLib_1_1pdf_1_1sealed_1a7f2dcc0360e86856a7ac4762904ce990)` ^ img,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` {#classRDDLib_1_1pdf_1_1sealed_1a08367ef96c4f6288427bd74fcc9798ea}

add an RichMedia annotation to page.

you should render page again to display modified data.
 this can be invoked after ObjsStart or Render or RenderToBmp.
 this method require professional or premium license, and Document.SetCache invoked. 
#### Parameters
* `path_player` path-name to flash player. example: "/sdcard/VideoPlayer.swf", "/sdcard/AudioPlayer.swf" 

* `path_content` path-name to RichMedia content. example: "/sdcard/video.mp4", "/sdcard/audio.mp3" 

* `type` 0: Video, 1: Audio, 2: Flash, 3: 3D
 Video like *.mpg, *.mp4 ...
 Audio like *.mp3 ...

* `image` DocImage object return from Document.NewImage*(); 

* `rect` 4 elements: left, top, right, bottom in PDF coordinate system. 

#### Returns
true or false.

#### `public inline Boolean `[`AddAnnotInk`](#classRDDLib_1_1pdf_1_1sealed_1afd37ee69b5e65275ca7190ce4263e9b4)`(RDInk ^ ink)` {#classRDDLib_1_1pdf_1_1sealed_1afd37ee69b5e65275ca7190ce4263e9b4}

add hand-writing to page.

you should re-render page to display modified data.
 this can be invoked after ObjsStart or Render or RenderToBmp.
 this method require professional or premium license 
#### Parameters
* `ink` Ink object in PDF coordinate. 

#### Returns
true or false.
 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

#### `public inline Boolean `[`AddAnnotPolygon`](#classRDDLib_1_1pdf_1_1sealed_1a34e059fde05e47475cbf3bdfe11e7b06)`(RDPath ^ path,unsigned int color,unsigned int fill_color,float width)` {#classRDDLib_1_1pdf_1_1sealed_1a34e059fde05e47475cbf3bdfe11e7b06}

add polygon to page.

you should render page again to display modified data.
 this can be invoked after ObjsStart or Render or RenderToBmp.
 this method require professional or premium license 
#### Parameters
* `path` must be a closed contour. 

* `color` stroke color formated as 0xAARRGGBB. 

* `fill_color` fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 

* `width` stroke width in PDF coordinate 

#### Returns
true or false.
 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

#### `public inline Boolean `[`AddAnnotPolyline`](#classRDDLib_1_1pdf_1_1sealed_1addecf3b2e43f43a967af570321b0c122)`(RDPath ^ path,unsigned int color,int style1,int style2,unsigned int fill_color,float width)` {#classRDDLib_1_1pdf_1_1sealed_1addecf3b2e43f43a967af570321b0c122}

add polyline to page.

you should re-render page to display modified data.
 this can be invoked after ObjsStart or Render or RenderToBmp.
 this method require professional or premium license 
#### Parameters
* `path` must be a set of unclosed lines. do not container any move-to operation except the first point in the path. 

* `style1` style for start point:
 0: None
 1: Arrow
 2: Closed Arrow
 3: Square
 4: Circle
 5: Butt
 6: Diamond
 7: Reverted Arrow
 8: Reverted Closed Arrow
 9: Slash 

* `style2` style for end point, values are same as style1. 

* `color` stroke color formated as 0xAARRGGBB. 

* `fill_color` fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 

* `width` stroke width in PDF coordinate 

#### Returns
true or false.
 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

#### `public inline Boolean `[`AddAnnotLine`](#classRDDLib_1_1pdf_1_1sealed_1aa5ddd1acc1914fc40e239ca1a1b9f471)`(float x1,float y1,float x2,float y2,int style1,int style2,float width,unsigned int color,unsigned int icolor)` {#classRDDLib_1_1pdf_1_1sealed_1aa5ddd1acc1914fc40e239ca1a1b9f471}

add line to page.

you should render page again to display modified data.
 this can be invoked after ObjsStart or Render or RenderToBmp.
 this method require professional or premium license 
#### Parameters
* `pt1` start point in PDF coordinate, 2 elements for x,y 

* `pt2` end point in PDF coordinate, 2 elements for x,y 

* `style1` style for start point:
 0: None
 1: Arrow
 2: Closed Arrow
 3: Square
 4: Circle
 5: Butt
 6: Diamond
 7: Reverted Arrow
 8: Reverted Closed Arrow
 9: Slash 

* `style2` style for end point, values are same as style1. 

* `width` line width in DIB coordinate 

* `color` line color. same as addAnnotRect. 

* `icolor` fill color, used to fill arrows of the line. 

#### Returns
true or false.
 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

#### `public inline Boolean `[`AddAnnotRect`](#classRDDLib_1_1pdf_1_1sealed_1a4a624c584812783ed3481d6ab7985ada)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,float width,unsigned int color,unsigned int icolor)` {#classRDDLib_1_1pdf_1_1sealed_1a4a624c584812783ed3481d6ab7985ada}

add rectangle to page.

you should render page again to display modified data.
 this can be invoked after ObjsStart or Render or RenderToBmp.
 this method require professional or premium license 
#### Parameters
* `rect` 4 elements for left, top, right, bottom in PDF coordinate system 

* `width` line width in PDF coordinate. 

* `color` rectangle color, formated as 0xAARRGGBB 

* `icolor` fill color in rectangle, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 

#### Returns
true or false.
 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

#### `public inline Boolean `[`AddAnnotEllipse`](#classRDDLib_1_1pdf_1_1sealed_1aaa6856a1ad380d8946069e0b0fd6d4ba)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,float width,unsigned int color,unsigned int icolor)` {#classRDDLib_1_1pdf_1_1sealed_1aaa6856a1ad380d8946069e0b0fd6d4ba}

add ellipse to page.

you should render page again to display modified data.
 this can be invoked after ObjsStart or Render or RenderToBmp.
 this method require professional or premium license 
#### Parameters
* `rect` 4 elements for left, top, right, bottom in PDF coordinate system 

* `width` line width in PDF coordinate 

* `color` ellipse color, formated as 0xAARRGGBB 

* `icolor` fill color in ellipse, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 

#### Returns
true or false
 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

#### `public inline Boolean `[`AddAnnotTextNote`](#classRDDLib_1_1pdf_1_1sealed_1a64658b009b678e1f781fcbe76ab1b301)`(float x,float y)` {#classRDDLib_1_1pdf_1_1sealed_1a64658b009b678e1f781fcbe76ab1b301}

add a sticky text annotation to page.

you should render page again to display modified data.
 this can be invoked after ObjsStart or Render or RenderToBmp.
 this method require professional or premium license 
#### Parameters
* `pt` 2 elements: x, y in PDF coordinate system. 

#### Returns
true or false.
 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

#### `public inline Boolean `[`AddAnnotEditbox`](#classRDDLib_1_1pdf_1_1sealed_1a06753d8dc9bba039879a52d722bc2921)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,unsigned int line_clr,float line_w,unsigned int fill_clr,float tsize,unsigned int text_clr)` {#classRDDLib_1_1pdf_1_1sealed_1a06753d8dc9bba039879a52d722bc2921}

add an edit-box on page.

the font of edit box is set by Global.setTextFont in Global.Init().
 this can be invoked after ObjsStart or Render or RenderToBmp.
 this method require premium license. 
#### Parameters
* `mat` Matrix object that passed to Render or RenderToBmp function. 

* `rect` 4 elements: left, top, right, bottom in PDF coordinate system. 

* `line_clr` color of border line, formated as 0xAARRGGBB. 

* `line_w` width of border line. 

* `fill_clr` color of background, formated as 0xAARRGGBB. AA must same to line_clr AA, or 0 means no fill color. 

* `tsize` text size in DIB coordinate system. 

* `text_clr` text color, formated as 0xAARRGGBB. AA must same to line_clr AA 

#### Returns
true or false.
 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

#### `public inline Boolean `[`AddAnnotAttachment`](#classRDDLib_1_1pdf_1_1sealed_1a18941de7ce1cc6a8dd833d9490ba9206)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,String ^ path,int icon)` {#classRDDLib_1_1pdf_1_1sealed_1a18941de7ce1cc6a8dd833d9490ba9206}

add a file as an attachment to page.

you should render page again to display modified data in viewer.
 this can be invoked after ObjsStart or Render or RenderToBmp.
 this method require professional or premium license, and Document.SetCache invoked. 
#### Parameters
* `path` absolute path name to the file. 

* `icon` icon display to the page. values as:
 0: PushPin
 1: Graph
 2: Paperclip
 3: Tag

* `rect` 4 elements: left, top, right, bottom in PDF coordinate system. 

#### Returns
true or false.
 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true.

