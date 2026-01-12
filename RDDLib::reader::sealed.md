# class `RDDLib::reader::sealed` {#classRDDLib_1_1reader_1_1sealed}

```
class RDDLib::reader::sealed
  : public Canvas
  : public Canvas
  : private RDDLib::pdfv::IVCallback
  : public Canvas
  : public Canvas
  : private RDDLib::pdfv::IVCallback
  : public RDDLib::reader::PDFOPItem
  : public RDDLib::reader::PDFOPItem
  : public RDDLib::reader::PDFOPItem
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`PDFOPItem`](docs/wiki/RDDLib::reader::PDFOPItem.md#classRDDLib_1_1reader_1_1PDFOPItem)` `[`m_head`](#classRDDLib_1_1reader_1_1sealed_1ab8d1fdc588f76c87233ca288919229f5) | 
`public `[`PDFOPItem`](docs/wiki/RDDLib::reader::PDFOPItem.md#classRDDLib_1_1reader_1_1PDFOPItem)` `[`m_tail`](#classRDDLib_1_1reader_1_1sealed_1a4d4fbf0135278921b42e8fe3d658d9c1) | 
`public inline  `[`DOCXVCanvas`](#classRDDLib_1_1reader_1_1sealed_1ade9435f8ea2ef47090f9b9cf95f84653)`()` | 
`public inline virtual  `[`~DOCXVCanvas`](#classRDDLib_1_1reader_1_1sealed_1a2f98d7581bd03c30904f2be840606b26)`()` | 
`public inline  `[`DOCXVContent`](#classRDDLib_1_1reader_1_1sealed_1a5803f039e1498e53115e12c0684dbb78)`()` | 
`public inline virtual  `[`~DOCXVContent`](#classRDDLib_1_1reader_1_1sealed_1adee9f5cf56195f05d9ca09e344fe3e31)`()` | 
`public inline `[`DOCXPos`](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos)` `[`vGetPos`](#classRDDLib_1_1reader_1_1sealed_1a00b53d6bce803a4b7bf78d8acc53ba0f)`(double vx,double vy)` | Get [DOCXPos](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos) base on specified x and y coordinates on view element.
`public inline void `[`vSetPos`](#classRDDLib_1_1reader_1_1sealed_1a61e0a0bc269ce0a6b034cd9162a02cd3)`(double vx,double vy,const `[`DOCXPos`](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos)` & pos)` | Set and jump to specified position.
`public inline bool `[`vOpen`](#classRDDLib_1_1reader_1_1sealed_1a77c4a24856509539ea0f82d13e2e10ac)`(DOCXDoc^ doc,`[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` lmode,`[`IContentListener`](docs/wiki/RDDLib::reader::IContentListener.md#interfaceRDDLib_1_1reader_1_1IContentListener)` ^ callback)` | Open and display a opened PDFDoc.
`public inline  `[`PDFVCanvas`](#classRDDLib_1_1reader_1_1sealed_1ac8a902cd6ab03540087d0458c1a13017)`()` | 
`public inline virtual  `[`~PDFVCanvas`](#classRDDLib_1_1reader_1_1sealed_1a77866ea386bc10982c3979abcb1097ce)`()` | 
`public inline void `[`fill_rect`](#classRDDLib_1_1reader_1_1sealed_1a04f4ca3b1f7b707e5956062ee150016e)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,Windows::UI::Color clr)` | Fill a PDFRect object with specified color.
`public inline void `[`draw_rect`](#classRDDLib_1_1reader_1_1sealed_1a3dbaa3d9e9e4d395b9a2bd8a584f37a1)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,float width,unsigned int color)` | Draw a PDFRect to view.
`public inline int `[`draw_ink`](#classRDDLib_1_1reader_1_1sealed_1ad0f7c8af2538b1cf9ac3f082a1be061b)`(RDInk^ ink,Path^ path,int pos,float offsetx,float offsety)` | Draw a PDFInk object to the view.
`public inline int `[`draw_polygon`](#classRDDLib_1_1reader_1_1sealed_1ab61987622650bd9e5294f4edaee23fc1)`(RDPath^ polygon,Path^ path,int pos,float offsetx,float offsety)` | Draw a polygon to the view.
`public inline int `[`draw_polyline`](#classRDDLib_1_1reader_1_1sealed_1a8c1a886826dd8cb140723de754ec65e7)`(RDPath^ polygon,Path^ path,int pos,float offsetx,float offsety)` | Draw a polyline to the view.
`public inline void `[`draw_stamps`](#classRDDLib_1_1reader_1_1sealed_1aba67e1bf91954777f76a365238353819)`(const Array< `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` >^ pts,int cnt,WriteableBitmap ^ bmp,float offsetx,float offsety)` | Draw a stamp to the view.
`public inline void `[`draw_rects`](#classRDDLib_1_1reader_1_1sealed_1a791d757b67e3d76669561f0dfa7a16d6)`(const Array< `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` > ^ pts,int cnt,float width,unsigned int color,float offsetx,float offsety)` | Draw a Rectangle to the view.
`public inline void `[`draw_ovals`](#classRDDLib_1_1reader_1_1sealed_1a1c8fb5b6b3ed57188846517ccda6e431)`(const Array< `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` > ^ pts,int cnt,float width,unsigned int color,float offsetx,float offsety)` | Draw a ellipse to the view.
`public inline void `[`draw_lines`](#classRDDLib_1_1reader_1_1sealed_1a7087150fe25a75b2bfc0c1efb16750e1)`(const Array< `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` > ^ pts,int cnt,float width,unsigned int color,float offsetx,float offsety)` | Draw lines to the view.
`public inline void `[`draw_lines_and_blks`](#classRDDLib_1_1reader_1_1sealed_1a887a1543d2940eb3480282ed16797a97)`(const Array< `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` >^ pts,int cnt,float width,int gap,unsigned int color)` | Draw lines and blocks to the view.
`public inline void `[`clear`](#classRDDLib_1_1reader_1_1sealed_1af85c23d3eaaceb7fa2e67ad638979551)`()` | 
`public inline  `[`PDFVContent`](#classRDDLib_1_1reader_1_1sealed_1afde62a02bbc8bd7d3beafa39d4bada02)`()` | 
`public inline virtual  `[`~PDFVContent`](#classRDDLib_1_1reader_1_1sealed_1a669c586831ddab1fb7188d682ad5798c)`()` | 
`public inline double `[`vGetScale`](#classRDDLib_1_1reader_1_1sealed_1a244a1e9cfd014f0009a85e8458461c28)`()` | Get scale of the content.
`public inline `[`PDFPos`](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos)` `[`vGetPos`](#classRDDLib_1_1reader_1_1sealed_1a1d0e32eadcec4fc917eef80454e3892d)`(double vx,double vy)` | Get [PDFPos](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos) base on specified x and y coordinates on view element.
`public inline bool `[`vCanSetPos`](#classRDDLib_1_1reader_1_1sealed_1ada2e31aef897c5d78d29884ea4891938)`()` | Check if it is possible to set position of the content.
`public inline void `[`vSetPos`](#classRDDLib_1_1reader_1_1sealed_1a8379c691aff1e4f8bdf5fe7287cde061)`(double vx,double vy,const `[`PDFPos`](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos)` & pos)` | Set and jump to specified position.
`public inline double `[`vGetX`](#classRDDLib_1_1reader_1_1sealed_1a239f07ea6d233f6780b1fbc1209956e2)`()` | Get view x of the content.
`public inline double `[`vGetY`](#classRDDLib_1_1reader_1_1sealed_1a34d979602ed988c81f0ccb6fce3df941)`()` | Get view y of the content.
`public inline void `[`vSetPageSel`](#classRDDLib_1_1reader_1_1sealed_1a13838ef32815c3079cbcc30175cef497)`(int pageno)` | Set selected page.
`public inline int `[`vGetPageSel`](#classRDDLib_1_1reader_1_1sealed_1aa735b400798364e55e73fbfafefb35c2)`()` | Get index of selected page.
`public inline long long `[`vGetPage`](#classRDDLib_1_1reader_1_1sealed_1a14e33603ebee25a230a7e72141e7d379)`(int pgno)` | Get a reference of a PDF view page.
`public inline int `[`vGetPage`](#classRDDLib_1_1reader_1_1sealed_1a06a8facb608cdc226e8189ce1604f21e)`(double vx,double vy)` | Get a reference of a PDF view page with specified coordinate.
`public inline bool `[`vOpen`](#classRDDLib_1_1reader_1_1sealed_1ada6e460204d1e956397ac6c2deb0363b)`(PDFDoc^ doc,`[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` lmode,`[`IContentListener`](docs/wiki/RDDLib::reader::IContentListener.md#interfaceRDDLib_1_1reader_1_1IContentListener)` ^ callback)` | Open and display a opened PDFDoc.
`public inline void `[`vSetView`](#classRDDLib_1_1reader_1_1sealed_1a584a5c9220fe6f07b5cb0d1720815cf0)`(`[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` vmode)` | Set and update view mode.
`public inline void `[`vSetAutoFit`](#classRDDLib_1_1reader_1_1sealed_1a16e994bb3e7d30bd26d4de76e3dcb497)`(bool autofit)` | Set if auto resize the PDF pages to fit view size.
`public inline bool `[`vGetAutoFit`](#classRDDLib_1_1reader_1_1sealed_1a8f45db5f5c00157df8c9a84f9d30521d)`()` | Check if auto fit view size is set.
`public inline void `[`vResize`](#classRDDLib_1_1reader_1_1sealed_1abf33b06870e8eb655f18b8caf729869b)`(double vw,double vh,double scale)` | Resize the view.
`public inline void `[`vDraw`](#classRDDLib_1_1reader_1_1sealed_1aad01ef194b40c27cf31bd1c1024da094)`(double vx,double vy)` | Draw on view.
`public inline void `[`vDrawFind`](#classRDDLib_1_1reader_1_1sealed_1a7aef656a14617fdcbfdaf709425474b0)`(double vx,double vy)` | Draw highlight background mark the text found during search.
`public inline void `[`vFindStart`](#classRDDLib_1_1reader_1_1sealed_1ab0d2ba1fb9d863ad11a4704f6113f370)`(String^ pat,bool match_case,bool whole_word)` | Activate text search mode.
`public inline void `[`vFind`](#classRDDLib_1_1reader_1_1sealed_1ad58db2d8e34570a23c07099d7d65ac39)`(int dir)` | Find next match to texts set in vFindStart.
`public inline void `[`vFindEnd`](#classRDDLib_1_1reader_1_1sealed_1a96c09914a3509ac589b8a7329ead723f)`()` | Deactivate text search mode.
`public inline void `[`vClose`](#classRDDLib_1_1reader_1_1sealed_1a445321eb22799192cd593b4a608c072f)`()` | Close view and release holding resources.
`public inline void `[`vZoomStart`](#classRDDLib_1_1reader_1_1sealed_1af5679110410c12a8c0b8357ce7de64ad)`()` | Activate zoom mode.
`public inline void `[`vZoomConfirm`](#classRDDLib_1_1reader_1_1sealed_1a297552e47f53d50db60f37fbd651dc74)`()` | Deactivate zoom mode.
`public inline void `[`vZoomSet`](#classRDDLib_1_1reader_1_1sealed_1aa5b58f3a22631dfdb6a6c514e38fb0b5)`(double scale)` | Set scale and zoom in/out current displaying content.
`public inline void `[`vRenderPage`](#classRDDLib_1_1reader_1_1sealed_1a7f26e45d9248c71256a65d84bc651b76)`(long long page)` | Render a PDF page on view.
`public inline virtual void `[`vpDrawSelRect`](#classRDDLib_1_1reader_1_1sealed_1a1d2da53f9057bd19f93fa683c095dfde)`(double left,double top,double right,double bottom)` | Draw text selecting rectangle to mark selected texts.
`public inline virtual void `[`vpDrawMarkRect`](#classRDDLib_1_1reader_1_1sealed_1a3a7d58b68e0b6bb64de66f709727b041)`(double left,double top,double right,double bottom)` | Draw a mark up rectangle.
`public virtual void `[`vpShowBlock`](#classRDDLib_1_1reader_1_1sealed_1a5ecb7350b620b85bda72d8591a0b23d5)`(Image^ img,double x,double y,double w,double h)` | 
`public virtual void `[`vpRemoveBlock`](#classRDDLib_1_1reader_1_1sealed_1af7f245c40c8f172acae8afc6e676f11c)`(Image^ img)` | 
`public virtual void `[`vpShowPNO`](#classRDDLib_1_1reader_1_1sealed_1abda3eddb369b61f52724353fbf2cd180)`(TextBlock^ txt,double left,double top,double right,double bottom)` | 
`public virtual void `[`vpRemovePNO`](#classRDDLib_1_1reader_1_1sealed_1aa4ae407025e2af38313c08dae106c3de)`(TextBlock^ txt)` | 
`public inline virtual void `[`vpOnFound`](#classRDDLib_1_1reader_1_1sealed_1a3a0e9b24814a180c71a099a1d8e2b8de)`(bool found)` | callback for text search mode.
`public inline virtual void `[`vpDetachBmp`](#classRDDLib_1_1reader_1_1sealed_1a1936e9bb7bc1f34ae4ec74db9db9d748)`(WriteableBitmap^ bmp)` | Detach specified image.
`public inline virtual void `[`vpAttachBmp`](#classRDDLib_1_1reader_1_1sealed_1abc3cff398a622b5cbc395bad951a4bc5)`(WriteableBitmap^ bmp,const Array< byte >^ arr)` | Attach data to an image.
`public inline virtual CoreDispatcher `[`vpGetDisp`](#classRDDLib_1_1reader_1_1sealed_1a7e474404ff0c90e21812446debdd0c70)`()` | 
`public inline  `[`PDFOPAdd`](#classRDDLib_1_1reader_1_1sealed_1ae4d1317a074afa1f21830988957fa790)`(int pageno,PDFPage^ page,int idx)` | 
`public inline  `[`PDFOPDel`](#classRDDLib_1_1reader_1_1sealed_1a30e2adddca7d32ec0f0838d8c431a05f)`(int pageno,PDFPage^ page,int idx)` | 
`public inline  `[`PDFOPMove`](#classRDDLib_1_1reader_1_1sealed_1a8bfc0d1e56213dbe383c4f5be2b9852f)`(int src_pageno,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` src_rect,int dst_pageno,int dst_idx,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` dst_rect)` | 
`public inline virtual void `[`undo`](#classRDDLib_1_1reader_1_1sealed_1abc7eb6e59d258187e47434eb0b8d81c4)`(PDFDoc^ doc)` | Perform an undo to last operation.
`public inline virtual void `[`redo`](#classRDDLib_1_1reader_1_1sealed_1a4c05913f4b5c420479b80960e4475cb3)`(PDFDoc^ doc)` | Perform an redo to last operation.
`public inline virtual int `[`get_pgno`](#classRDDLib_1_1reader_1_1sealed_1a00cacb36d55279260545ed0ff124f852)`(int idx)` | Get 0 based page index of specified operation.
`public inline  `[`PDFOPStack`](#classRDDLib_1_1reader_1_1sealed_1a4d97bee5b80b10186f895db9b16be6a4)`()` | 
`public inline void `[`push`](#classRDDLib_1_1reader_1_1sealed_1ac32a32869e5dd79fd310891404fd1c83)`(`[`IPDFOPItem`](docs/wiki/RDDLib::reader::IPDFOPItem.md#interfaceRDDLib_1_1reader_1_1IPDFOPItem)`^ item)` | 
`public inline `[`IPDFOPItem`](docs/wiki/RDDLib::reader::IPDFOPItem.md#interfaceRDDLib_1_1reader_1_1IPDFOPItem)` `[`undo`](#classRDDLib_1_1reader_1_1sealed_1a4fbda0db3291f486ae6a9ef794c0466c)`()` | 
`public inline `[`IPDFOPItem`](docs/wiki/RDDLib::reader::IPDFOPItem.md#interfaceRDDLib_1_1reader_1_1IPDFOPItem)` `[`redo`](#classRDDLib_1_1reader_1_1sealed_1a9d30f42bd14871fbe7f46042c5d9d711)`()` | 
`public inline bool `[`has_undo`](#classRDDLib_1_1reader_1_1sealed_1aad6a74909ed2f53e909ef1967184af57)`()` | 
`public inline bool `[`has_redo`](#classRDDLib_1_1reader_1_1sealed_1a19c313ebe6eb2133b32804c43e3bb896)`()` | 
`protected inline Windows::Foundation::Size `[`MeasureOverride`](#classRDDLib_1_1reader_1_1sealed_1ab120012997547bbc35a57ede2fc79f24)`(Windows::Foundation::Size size)` | 
`protected inline Windows::Foundation::Size `[`ArrangeOverride`](#classRDDLib_1_1reader_1_1sealed_1a37ca76fc4c6d1230c2ce435de0faaa49)`(Windows::Foundation::Size finalSize)` | 

## Members

#### `public `[`PDFOPItem`](docs/wiki/RDDLib::reader::PDFOPItem.md#classRDDLib_1_1reader_1_1PDFOPItem)` `[`m_head`](#classRDDLib_1_1reader_1_1sealed_1ab8d1fdc588f76c87233ca288919229f5) {#classRDDLib_1_1reader_1_1sealed_1ab8d1fdc588f76c87233ca288919229f5}

#### `public `[`PDFOPItem`](docs/wiki/RDDLib::reader::PDFOPItem.md#classRDDLib_1_1reader_1_1PDFOPItem)` `[`m_tail`](#classRDDLib_1_1reader_1_1sealed_1a4d4fbf0135278921b42e8fe3d658d9c1) {#classRDDLib_1_1reader_1_1sealed_1a4d4fbf0135278921b42e8fe3d658d9c1}

#### `public inline  `[`DOCXVCanvas`](#classRDDLib_1_1reader_1_1sealed_1ade9435f8ea2ef47090f9b9cf95f84653)`()` {#classRDDLib_1_1reader_1_1sealed_1ade9435f8ea2ef47090f9b9cf95f84653}

#### `public inline virtual  `[`~DOCXVCanvas`](#classRDDLib_1_1reader_1_1sealed_1a2f98d7581bd03c30904f2be840606b26)`()` {#classRDDLib_1_1reader_1_1sealed_1a2f98d7581bd03c30904f2be840606b26}

#### `public inline  `[`DOCXVContent`](#classRDDLib_1_1reader_1_1sealed_1a5803f039e1498e53115e12c0684dbb78)`()` {#classRDDLib_1_1reader_1_1sealed_1a5803f039e1498e53115e12c0684dbb78}

#### `public inline virtual  `[`~DOCXVContent`](#classRDDLib_1_1reader_1_1sealed_1adee9f5cf56195f05d9ca09e344fe3e31)`()` {#classRDDLib_1_1reader_1_1sealed_1adee9f5cf56195f05d9ca09e344fe3e31}

#### `public inline `[`DOCXPos`](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos)` `[`vGetPos`](#classRDDLib_1_1reader_1_1sealed_1a00b53d6bce803a4b7bf78d8acc53ba0f)`(double vx,double vy)` {#classRDDLib_1_1reader_1_1sealed_1a00b53d6bce803a4b7bf78d8acc53ba0f}

Get [DOCXPos](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos) base on specified x and y coordinates on view element.

#### Parameters
* `vx` x coordinate on view element

* `vy` y coordinate on view element

#### Returns

#### `public inline void `[`vSetPos`](#classRDDLib_1_1reader_1_1sealed_1a61e0a0bc269ce0a6b034cd9162a02cd3)`(double vx,double vy,const `[`DOCXPos`](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos)` & pos)` {#classRDDLib_1_1reader_1_1sealed_1a61e0a0bc269ce0a6b034cd9162a02cd3}

Set and jump to specified position.

#### Parameters
* `vx` offset on x coordinate on view component

* `vy` offset on y coordinate on view component

* `pos` A PDFPos object to specify where the content should be placed on the PDF document

#### `public inline bool `[`vOpen`](#classRDDLib_1_1reader_1_1sealed_1a77c4a24856509539ea0f82d13e2e10ac)`(DOCXDoc^ doc,`[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` lmode,`[`IContentListener`](docs/wiki/RDDLib::reader::IContentListener.md#interfaceRDDLib_1_1reader_1_1IContentListener)` ^ callback)` {#classRDDLib_1_1reader_1_1sealed_1a77c4a24856509539ea0f82d13e2e10ac}

Open and display a opened PDFDoc.

#### Parameters
* `doc` Opened PDFDoc to display on the view

* `lmode` View mode for displaying, please refer to definition of PDF_LAYOUT_MODE

* `callback` Callcall to deal with graphic tasks. Please refer to definition of IPDFContentListener

#### Returns
True if successed, otherwise false

#### `public inline  `[`PDFVCanvas`](#classRDDLib_1_1reader_1_1sealed_1ac8a902cd6ab03540087d0458c1a13017)`()` {#classRDDLib_1_1reader_1_1sealed_1ac8a902cd6ab03540087d0458c1a13017}

#### `public inline virtual  `[`~PDFVCanvas`](#classRDDLib_1_1reader_1_1sealed_1a77866ea386bc10982c3979abcb1097ce)`()` {#classRDDLib_1_1reader_1_1sealed_1a77866ea386bc10982c3979abcb1097ce}

#### `public inline void `[`fill_rect`](#classRDDLib_1_1reader_1_1sealed_1a04f4ca3b1f7b707e5956062ee150016e)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,Windows::UI::Color clr)` {#classRDDLib_1_1reader_1_1sealed_1a04f4ca3b1f7b707e5956062ee150016e}

Fill a PDFRect object with specified color.

#### Parameters
* `rect` PDFRect object to fill

* `clr` Color to fill the rectangle

#### `public inline void `[`draw_rect`](#classRDDLib_1_1reader_1_1sealed_1a3dbaa3d9e9e4d395b9a2bd8a584f37a1)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,float width,unsigned int color)` {#classRDDLib_1_1reader_1_1sealed_1a3dbaa3d9e9e4d395b9a2bd8a584f37a1}

Draw a PDFRect to view.

#### Parameters
* `rect` PDFRect object to draw

* `width` Line width of the rectangle

* `color` Line color of the rectangle

#### `public inline int `[`draw_ink`](#classRDDLib_1_1reader_1_1sealed_1ad0f7c8af2538b1cf9ac3f082a1be061b)`(RDInk^ ink,Path^ path,int pos,float offsetx,float offsety)` {#classRDDLib_1_1reader_1_1sealed_1ad0f7c8af2538b1cf9ac3f082a1be061b}

Draw a PDFInk object to the view.

#### Parameters
* `ink` PDFInk object to draw

* `path` Path data of the PDFInk object

* `pos` 
* `offsetx` 
* `offsety` 

#### Returns

#### `public inline int `[`draw_polygon`](#classRDDLib_1_1reader_1_1sealed_1ab61987622650bd9e5294f4edaee23fc1)`(RDPath^ polygon,Path^ path,int pos,float offsetx,float offsety)` {#classRDDLib_1_1reader_1_1sealed_1ab61987622650bd9e5294f4edaee23fc1}

Draw a polygon to the view.

#### Parameters
* `polygon` A PDFPath which contains drawing operations

* `path` A Path object which is used stores the polygon data

* `pos` Index of operation which should be started from

* `offsetx` Offset on x coordinate

* `offsety` Offset on y coordinate

#### Returns
Node count of the ploygon

#### `public inline int `[`draw_polyline`](#classRDDLib_1_1reader_1_1sealed_1a8c1a886826dd8cb140723de754ec65e7)`(RDPath^ polygon,Path^ path,int pos,float offsetx,float offsety)` {#classRDDLib_1_1reader_1_1sealed_1a8c1a886826dd8cb140723de754ec65e7}

Draw a polyline to the view.

#### Parameters
* `polygon` A PDFPath which contains drawing operations

* `path` A Path object which is used stores the polyline data

* `pos` Index of operation which should be started from

* `offsetx` Offset on x coordinate

* `offsety` Offset on y coordinate

#### Returns
Node count of the ploygon

#### `public inline void `[`draw_stamps`](#classRDDLib_1_1reader_1_1sealed_1aba67e1bf91954777f76a365238353819)`(const Array< `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` >^ pts,int cnt,WriteableBitmap ^ bmp,float offsetx,float offsety)` {#classRDDLib_1_1reader_1_1sealed_1aba67e1bf91954777f76a365238353819}

Draw a stamp to the view.

#### Parameters
* `pts` An array of points describes the position and size of the stamp

* `cnt` Count of points

* `bmp` A WriteableBitmap of the stamp image

* `offsetx` Offset on x coordinate

* `offsety` Offset on y coordinate

#### `public inline void `[`draw_rects`](#classRDDLib_1_1reader_1_1sealed_1a791d757b67e3d76669561f0dfa7a16d6)`(const Array< `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` > ^ pts,int cnt,float width,unsigned int color,float offsetx,float offsety)` {#classRDDLib_1_1reader_1_1sealed_1a791d757b67e3d76669561f0dfa7a16d6}

Draw a Rectangle to the view.

#### Parameters
* `pts` An array of points describes the position and size of the rectangle

* `cnt` Count of points

* `width` Line width of the rectangle

* `color` Color of the line

* `offsetx` Offset on x coordinate

* `offsety` Offset on y coordinate

#### `public inline void `[`draw_ovals`](#classRDDLib_1_1reader_1_1sealed_1a1c8fb5b6b3ed57188846517ccda6e431)`(const Array< `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` > ^ pts,int cnt,float width,unsigned int color,float offsetx,float offsety)` {#classRDDLib_1_1reader_1_1sealed_1a1c8fb5b6b3ed57188846517ccda6e431}

Draw a ellipse to the view.

#### Parameters
* `pts` An array of points describes the position and size of the ellipse

* `cnt` Count of points

* `width` Line width of the rectangle

* `color` Color of the line

* `offsetx` Offset on x coordinate

* `offsety` Offset on y coordinate

#### `public inline void `[`draw_lines`](#classRDDLib_1_1reader_1_1sealed_1a7087150fe25a75b2bfc0c1efb16750e1)`(const Array< `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` > ^ pts,int cnt,float width,unsigned int color,float offsetx,float offsety)` {#classRDDLib_1_1reader_1_1sealed_1a7087150fe25a75b2bfc0c1efb16750e1}

Draw lines to the view.

#### Parameters
* `pts` An array of PDFPoint describes the lines

* `cnt` Count the points

* `width` Line width

* `color` Line color

* `offsetx` Offset on x coordinate

* `offsety` Offset on y coordinate

#### `public inline void `[`draw_lines_and_blks`](#classRDDLib_1_1reader_1_1sealed_1a887a1543d2940eb3480282ed16797a97)`(const Array< `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` >^ pts,int cnt,float width,int gap,unsigned int color)` {#classRDDLib_1_1reader_1_1sealed_1a887a1543d2940eb3480282ed16797a97}

Draw lines and blocks to the view.

#### Parameters
* `pts` An array of PDFPoint describes the position and size of lines and blocks

* `cnt` Count of the points

* `width` Line/Border width

* `gap` Gap and size of the blocks

* `color` Color for the lines and filling the blocks

#### `public inline void `[`clear`](#classRDDLib_1_1reader_1_1sealed_1af85c23d3eaaceb7fa2e67ad638979551)`()` {#classRDDLib_1_1reader_1_1sealed_1af85c23d3eaaceb7fa2e67ad638979551}

#### `public inline  `[`PDFVContent`](#classRDDLib_1_1reader_1_1sealed_1afde62a02bbc8bd7d3beafa39d4bada02)`()` {#classRDDLib_1_1reader_1_1sealed_1afde62a02bbc8bd7d3beafa39d4bada02}

#### `public inline virtual  `[`~PDFVContent`](#classRDDLib_1_1reader_1_1sealed_1a669c586831ddab1fb7188d682ad5798c)`()` {#classRDDLib_1_1reader_1_1sealed_1a669c586831ddab1fb7188d682ad5798c}

#### `public inline double `[`vGetScale`](#classRDDLib_1_1reader_1_1sealed_1a244a1e9cfd014f0009a85e8458461c28)`()` {#classRDDLib_1_1reader_1_1sealed_1a244a1e9cfd014f0009a85e8458461c28}

Get scale of the content.

#### Returns
The scale

#### `public inline `[`PDFPos`](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos)` `[`vGetPos`](#classRDDLib_1_1reader_1_1sealed_1a1d0e32eadcec4fc917eef80454e3892d)`(double vx,double vy)` {#classRDDLib_1_1reader_1_1sealed_1a1d0e32eadcec4fc917eef80454e3892d}

Get [PDFPos](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos) base on specified x and y coordinates on view element.

#### Parameters
* `vx` x coordinate on view element

* `vy` y coordinate on view element

#### Returns

#### `public inline bool `[`vCanSetPos`](#classRDDLib_1_1reader_1_1sealed_1ada2e31aef897c5d78d29884ea4891938)`()` {#classRDDLib_1_1reader_1_1sealed_1ada2e31aef897c5d78d29884ea4891938}

Check if it is possible to set position of the content.

#### Returns
True or false

#### `public inline void `[`vSetPos`](#classRDDLib_1_1reader_1_1sealed_1a8379c691aff1e4f8bdf5fe7287cde061)`(double vx,double vy,const `[`PDFPos`](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos)` & pos)` {#classRDDLib_1_1reader_1_1sealed_1a8379c691aff1e4f8bdf5fe7287cde061}

Set and jump to specified position.

#### Parameters
* `vx` offset on x coordinate on view component

* `vy` offset on y coordinate on view component

* `pos` A [PDFPos](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos) object to specify where the content should be placed on the PDF document

#### `public inline double `[`vGetX`](#classRDDLib_1_1reader_1_1sealed_1a239f07ea6d233f6780b1fbc1209956e2)`()` {#classRDDLib_1_1reader_1_1sealed_1a239f07ea6d233f6780b1fbc1209956e2}

Get view x of the content.

#### Returns
x coordinate on view content

#### `public inline double `[`vGetY`](#classRDDLib_1_1reader_1_1sealed_1a34d979602ed988c81f0ccb6fce3df941)`()` {#classRDDLib_1_1reader_1_1sealed_1a34d979602ed988c81f0ccb6fce3df941}

Get view y of the content.

#### Returns
y coordinate on view content

#### `public inline void `[`vSetPageSel`](#classRDDLib_1_1reader_1_1sealed_1a13838ef32815c3079cbcc30175cef497)`(int pageno)` {#classRDDLib_1_1reader_1_1sealed_1a13838ef32815c3079cbcc30175cef497}

Set selected page.

#### Parameters
* `pageno` 0 base page index

#### `public inline int `[`vGetPageSel`](#classRDDLib_1_1reader_1_1sealed_1aa735b400798364e55e73fbfafefb35c2)`()` {#classRDDLib_1_1reader_1_1sealed_1aa735b400798364e55e73fbfafefb35c2}

Get index of selected page.

#### Returns
Index of selected page

#### `public inline long long `[`vGetPage`](#classRDDLib_1_1reader_1_1sealed_1a14e33603ebee25a230a7e72141e7d379)`(int pgno)` {#classRDDLib_1_1reader_1_1sealed_1a14e33603ebee25a230a7e72141e7d379}

Get a reference of a PDF view page.

#### Parameters
* `pgno` 

#### Returns
Reference of page

#### `public inline int `[`vGetPage`](#classRDDLib_1_1reader_1_1sealed_1a06a8facb608cdc226e8189ce1604f21e)`(double vx,double vy)` {#classRDDLib_1_1reader_1_1sealed_1a06a8facb608cdc226e8189ce1604f21e}

Get a reference of a PDF view page with specified coordinate.

#### Parameters
* `vx` x coordinate on view component

* `vy` y coordinate on view component

#### Returns
Reference of page

#### `public inline bool `[`vOpen`](#classRDDLib_1_1reader_1_1sealed_1ada6e460204d1e956397ac6c2deb0363b)`(PDFDoc^ doc,`[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` lmode,`[`IContentListener`](docs/wiki/RDDLib::reader::IContentListener.md#interfaceRDDLib_1_1reader_1_1IContentListener)` ^ callback)` {#classRDDLib_1_1reader_1_1sealed_1ada6e460204d1e956397ac6c2deb0363b}

Open and display a opened PDFDoc.

#### Parameters
* `doc` Opened PDFDoc to display on the view

* `lmode` View mode for displaying, please refer to definition of PDF_LAYOUT_MODE

* `callback` Callcall to deal with graphic tasks. Please refer to definition of IPDFContentListener

#### Returns
True if successed, otherwise false

#### `public inline void `[`vSetView`](#classRDDLib_1_1reader_1_1sealed_1a584a5c9220fe6f07b5cb0d1720815cf0)`(`[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` vmode)` {#classRDDLib_1_1reader_1_1sealed_1a584a5c9220fe6f07b5cb0d1720815cf0}

Set and update view mode.

#### Parameters
* `vmode` New view mode, please refer to definition of PDF_LAYOUT_MODE

#### `public inline void `[`vSetAutoFit`](#classRDDLib_1_1reader_1_1sealed_1a16e994bb3e7d30bd26d4de76e3dcb497)`(bool autofit)` {#classRDDLib_1_1reader_1_1sealed_1a16e994bb3e7d30bd26d4de76e3dcb497}

Set if auto resize the PDF pages to fit view size.

#### Parameters
* `autofit`

#### `public inline bool `[`vGetAutoFit`](#classRDDLib_1_1reader_1_1sealed_1a8f45db5f5c00157df8c9a84f9d30521d)`()` {#classRDDLib_1_1reader_1_1sealed_1a8f45db5f5c00157df8c9a84f9d30521d}

Check if auto fit view size is set.

#### Returns
True or false

#### `public inline void `[`vResize`](#classRDDLib_1_1reader_1_1sealed_1abf33b06870e8eb655f18b8caf729869b)`(double vw,double vh,double scale)` {#classRDDLib_1_1reader_1_1sealed_1abf33b06870e8eb655f18b8caf729869b}

Resize the view.

#### Parameters
* `vw` New view width

* `vh` New view height

* `scale` PDF page scale

#### `public inline void `[`vDraw`](#classRDDLib_1_1reader_1_1sealed_1aad01ef194b40c27cf31bd1c1024da094)`(double vx,double vy)` {#classRDDLib_1_1reader_1_1sealed_1aad01ef194b40c27cf31bd1c1024da094}

Draw on view.

#### Parameters
* `vx` x coordinate to draw on view

* `vy` y coordinate to draw on view

#### `public inline void `[`vDrawFind`](#classRDDLib_1_1reader_1_1sealed_1a7aef656a14617fdcbfdaf709425474b0)`(double vx,double vy)` {#classRDDLib_1_1reader_1_1sealed_1a7aef656a14617fdcbfdaf709425474b0}

Draw highlight background mark the text found during search.

#### Parameters
* `vx` x coordinate of the top left point of highlight area

* `vy` y coordinate of the top left point of highlight area

#### `public inline void `[`vFindStart`](#classRDDLib_1_1reader_1_1sealed_1ab0d2ba1fb9d863ad11a4704f6113f370)`(String^ pat,bool match_case,bool whole_word)` {#classRDDLib_1_1reader_1_1sealed_1ab0d2ba1fb9d863ad11a4704f6113f370}

Activate text search mode.

#### Parameters
* `pat` Texts to search

* `match_case` True if search with case sensitive, otherwise false

* `whole_word` True if search with whole word match, otherwise false

#### `public inline void `[`vFind`](#classRDDLib_1_1reader_1_1sealed_1ad58db2d8e34570a23c07099d7d65ac39)`(int dir)` {#classRDDLib_1_1reader_1_1sealed_1ad58db2d8e34570a23c07099d7d65ac39}

Find next match to texts set in vFindStart.

#### Parameters
* `dir` Direction to search. if dir < 0, search backward, otherwise search forward

#### `public inline void `[`vFindEnd`](#classRDDLib_1_1reader_1_1sealed_1a96c09914a3509ac589b8a7329ead723f)`()` {#classRDDLib_1_1reader_1_1sealed_1a96c09914a3509ac589b8a7329ead723f}

Deactivate text search mode.

#### `public inline void `[`vClose`](#classRDDLib_1_1reader_1_1sealed_1a445321eb22799192cd593b4a608c072f)`()` {#classRDDLib_1_1reader_1_1sealed_1a445321eb22799192cd593b4a608c072f}

Close view and release holding resources.

#### `public inline void `[`vZoomStart`](#classRDDLib_1_1reader_1_1sealed_1af5679110410c12a8c0b8357ce7de64ad)`()` {#classRDDLib_1_1reader_1_1sealed_1af5679110410c12a8c0b8357ce7de64ad}

Activate zoom mode.

#### `public inline void `[`vZoomConfirm`](#classRDDLib_1_1reader_1_1sealed_1a297552e47f53d50db60f37fbd651dc74)`()` {#classRDDLib_1_1reader_1_1sealed_1a297552e47f53d50db60f37fbd651dc74}

Deactivate zoom mode.

#### `public inline void `[`vZoomSet`](#classRDDLib_1_1reader_1_1sealed_1aa5b58f3a22631dfdb6a6c514e38fb0b5)`(double scale)` {#classRDDLib_1_1reader_1_1sealed_1aa5b58f3a22631dfdb6a6c514e38fb0b5}

Set scale and zoom in/out current displaying content.

#### Parameters
* `scale` zoom scale

#### `public inline void `[`vRenderPage`](#classRDDLib_1_1reader_1_1sealed_1a7f26e45d9248c71256a65d84bc651b76)`(long long page)` {#classRDDLib_1_1reader_1_1sealed_1a7f26e45d9248c71256a65d84bc651b76}

Render a PDF page on view.

#### Parameters
* `page` Reference of a PDF page to render

#### `public inline virtual void `[`vpDrawSelRect`](#classRDDLib_1_1reader_1_1sealed_1a1d2da53f9057bd19f93fa683c095dfde)`(double left,double top,double right,double bottom)` {#classRDDLib_1_1reader_1_1sealed_1a1d2da53f9057bd19f93fa683c095dfde}

Draw text selecting rectangle to mark selected texts.

#### Parameters
* `left` x coordinate of the top left point of the rectangle

* `top` y coordinate of the top left point of the rectangle

* `right` x coordinate of the bottom right point of the rectangle

* `bottom` y coordinate of the bottom right point of the rectangle

#### `public inline virtual void `[`vpDrawMarkRect`](#classRDDLib_1_1reader_1_1sealed_1a3a7d58b68e0b6bb64de66f709727b041)`(double left,double top,double right,double bottom)` {#classRDDLib_1_1reader_1_1sealed_1a3a7d58b68e0b6bb64de66f709727b041}

Draw a mark up rectangle.

#### Parameters
* `left` x coordinate of the top left point of the rectangle

* `top` y coordinate of the top left point of the rectangle

* `right` x coordinate of the bottom right point of the rectangle

* `bottom` y coordinate of the bottom right point of the rectangle

#### `public virtual void `[`vpShowBlock`](#classRDDLib_1_1reader_1_1sealed_1a5ecb7350b620b85bda72d8591a0b23d5)`(Image^ img,double x,double y,double w,double h)` {#classRDDLib_1_1reader_1_1sealed_1a5ecb7350b620b85bda72d8591a0b23d5}

#### `public virtual void `[`vpRemoveBlock`](#classRDDLib_1_1reader_1_1sealed_1af7f245c40c8f172acae8afc6e676f11c)`(Image^ img)` {#classRDDLib_1_1reader_1_1sealed_1af7f245c40c8f172acae8afc6e676f11c}

#### `public virtual void `[`vpShowPNO`](#classRDDLib_1_1reader_1_1sealed_1abda3eddb369b61f52724353fbf2cd180)`(TextBlock^ txt,double left,double top,double right,double bottom)` {#classRDDLib_1_1reader_1_1sealed_1abda3eddb369b61f52724353fbf2cd180}

#### `public virtual void `[`vpRemovePNO`](#classRDDLib_1_1reader_1_1sealed_1aa4ae407025e2af38313c08dae106c3de)`(TextBlock^ txt)` {#classRDDLib_1_1reader_1_1sealed_1aa4ae407025e2af38313c08dae106c3de}

#### `public inline virtual void `[`vpOnFound`](#classRDDLib_1_1reader_1_1sealed_1a3a0e9b24814a180c71a099a1d8e2b8de)`(bool found)` {#classRDDLib_1_1reader_1_1sealed_1a3a0e9b24814a180c71a099a1d8e2b8de}

callback for text search mode.

Invoked on text found or search reaches the end of page

#### Parameters
* `found`

#### `public inline virtual void `[`vpDetachBmp`](#classRDDLib_1_1reader_1_1sealed_1a1936e9bb7bc1f34ae4ec74db9db9d748)`(WriteableBitmap^ bmp)` {#classRDDLib_1_1reader_1_1sealed_1a1936e9bb7bc1f34ae4ec74db9db9d748}

Detach specified image.

#### Parameters
* `bmp` Image to detach from the view

#### `public inline virtual void `[`vpAttachBmp`](#classRDDLib_1_1reader_1_1sealed_1abc3cff398a622b5cbc395bad951a4bc5)`(WriteableBitmap^ bmp,const Array< byte >^ arr)` {#classRDDLib_1_1reader_1_1sealed_1abc3cff398a622b5cbc395bad951a4bc5}

Attach data to an image.

#### Parameters
* `bmp` Image to receive the data

* `arr` Data will be written to image

#### `public inline virtual CoreDispatcher `[`vpGetDisp`](#classRDDLib_1_1reader_1_1sealed_1a7e474404ff0c90e21812446debdd0c70)`()` {#classRDDLib_1_1reader_1_1sealed_1a7e474404ff0c90e21812446debdd0c70}

#### `public inline  `[`PDFOPAdd`](#classRDDLib_1_1reader_1_1sealed_1ae4d1317a074afa1f21830988957fa790)`(int pageno,PDFPage^ page,int idx)` {#classRDDLib_1_1reader_1_1sealed_1ae4d1317a074afa1f21830988957fa790}

#### `public inline  `[`PDFOPDel`](#classRDDLib_1_1reader_1_1sealed_1a30e2adddca7d32ec0f0838d8c431a05f)`(int pageno,PDFPage^ page,int idx)` {#classRDDLib_1_1reader_1_1sealed_1a30e2adddca7d32ec0f0838d8c431a05f}

#### `public inline  `[`PDFOPMove`](#classRDDLib_1_1reader_1_1sealed_1a8bfc0d1e56213dbe383c4f5be2b9852f)`(int src_pageno,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` src_rect,int dst_pageno,int dst_idx,`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` dst_rect)` {#classRDDLib_1_1reader_1_1sealed_1a8bfc0d1e56213dbe383c4f5be2b9852f}

#### `public inline virtual void `[`undo`](#classRDDLib_1_1reader_1_1sealed_1abc7eb6e59d258187e47434eb0b8d81c4)`(PDFDoc^ doc)` {#classRDDLib_1_1reader_1_1sealed_1abc7eb6e59d258187e47434eb0b8d81c4}

Perform an undo to last operation.

#### Parameters
* `doc` PDFDoc object to perform the undo operation

#### `public inline virtual void `[`redo`](#classRDDLib_1_1reader_1_1sealed_1a4c05913f4b5c420479b80960e4475cb3)`(PDFDoc^ doc)` {#classRDDLib_1_1reader_1_1sealed_1a4c05913f4b5c420479b80960e4475cb3}

Perform an redo to last operation.

#### Parameters
* `doc` PDFDoc object to perform the redo operation

#### `public inline virtual int `[`get_pgno`](#classRDDLib_1_1reader_1_1sealed_1a00cacb36d55279260545ed0ff124f852)`(int idx)` {#classRDDLib_1_1reader_1_1sealed_1a00cacb36d55279260545ed0ff124f852}

Get 0 based page index of specified operation.

#### Parameters
* `idx` Index of operation

#### Returns

#### `public inline  `[`PDFOPStack`](#classRDDLib_1_1reader_1_1sealed_1a4d97bee5b80b10186f895db9b16be6a4)`()` {#classRDDLib_1_1reader_1_1sealed_1a4d97bee5b80b10186f895db9b16be6a4}

#### `public inline void `[`push`](#classRDDLib_1_1reader_1_1sealed_1ac32a32869e5dd79fd310891404fd1c83)`(`[`IPDFOPItem`](docs/wiki/RDDLib::reader::IPDFOPItem.md#interfaceRDDLib_1_1reader_1_1IPDFOPItem)`^ item)` {#classRDDLib_1_1reader_1_1sealed_1ac32a32869e5dd79fd310891404fd1c83}

#### `public inline `[`IPDFOPItem`](docs/wiki/RDDLib::reader::IPDFOPItem.md#interfaceRDDLib_1_1reader_1_1IPDFOPItem)` `[`undo`](#classRDDLib_1_1reader_1_1sealed_1a4fbda0db3291f486ae6a9ef794c0466c)`()` {#classRDDLib_1_1reader_1_1sealed_1a4fbda0db3291f486ae6a9ef794c0466c}

#### `public inline `[`IPDFOPItem`](docs/wiki/RDDLib::reader::IPDFOPItem.md#interfaceRDDLib_1_1reader_1_1IPDFOPItem)` `[`redo`](#classRDDLib_1_1reader_1_1sealed_1a9d30f42bd14871fbe7f46042c5d9d711)`()` {#classRDDLib_1_1reader_1_1sealed_1a9d30f42bd14871fbe7f46042c5d9d711}

#### `public inline bool `[`has_undo`](#classRDDLib_1_1reader_1_1sealed_1aad6a74909ed2f53e909ef1967184af57)`()` {#classRDDLib_1_1reader_1_1sealed_1aad6a74909ed2f53e909ef1967184af57}

#### `public inline bool `[`has_redo`](#classRDDLib_1_1reader_1_1sealed_1a19c313ebe6eb2133b32804c43e3bb896)`()` {#classRDDLib_1_1reader_1_1sealed_1a19c313ebe6eb2133b32804c43e3bb896}

#### `protected inline Windows::Foundation::Size `[`MeasureOverride`](#classRDDLib_1_1reader_1_1sealed_1ab120012997547bbc35a57ede2fc79f24)`(Windows::Foundation::Size size)` {#classRDDLib_1_1reader_1_1sealed_1ab120012997547bbc35a57ede2fc79f24}

#### `protected inline Windows::Foundation::Size `[`ArrangeOverride`](#classRDDLib_1_1reader_1_1sealed_1a37ca76fc4c6d1230c2ce435de0faaa49)`(Windows::Foundation::Size finalSize)` {#classRDDLib_1_1reader_1_1sealed_1a37ca76fc4c6d1230c2ce435de0faaa49}

