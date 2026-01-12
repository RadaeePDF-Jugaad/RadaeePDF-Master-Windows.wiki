---
title: RDDLib.pdf.PDFPage

---

# RDDLib::pdf::PDFPage






`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[ImportAnnot](RDDLib.pdf.PDFPage#function-importannot)**([RDRect](RDDLib.comm.RDRect) rect, const Array< BYTE > ^ buf, int buf_len)<br>import annotation from memory(byte array) |
| float | **[ReflowStart](RDDLib.pdf.PDFPage#function-reflowstart)**(float width, float ratio, bool reflow_images)<br>Start Reflow.  |
| Boolean | **[Reflow](RDDLib.pdf.PDFPage#function-reflow)**([RDDIB](RDDLib.comm.RDDIB) ^ dib, float orgx, float orgy)<br>Reflow to dib.  |
| Boolean | **[ReflowToBmp](RDDLib.pdf.PDFPage#function-reflowtobmp)**([RDBmp](RDDLib.comm.RDBmp) ^ bmp, float orgx, float orgy)<br>Reflow to Bitmap object.  |
| void | **[RenderPrepare](RDDLib.pdf.PDFPage#function-renderprepare)**([RDDIB](RDDLib.comm.RDDIB) ^ dib)<br>prepare to render.  |
| void | **[RenderPrepare](RDDLib.pdf.PDFPage#function-renderprepare)**()<br>prepare to render, and reset page status.  |
| Boolean | **[Render](RDDLib.pdf.PDFPage#function-render)**([RDDIB](RDDLib.comm.RDDIB) ^ dib, [RDMatrix](RDDLib.comm.RDMatrix)^ mat, Boolean show_annot, [RD_RENDER_MODE](RDDLib.comm#enum-rd-render-mode) mode)<br>render page to dib object.  |
| Boolean | **[RenderToBmp](RDDLib.pdf.PDFPage#function-rendertobmp)**([RDBmp](RDDLib.comm.RDBmp) ^ bmp, [RDMatrix](RDDLib.comm.RDMatrix)^ mat, Boolean show_annot, [RD_RENDER_MODE](RDDLib.comm#enum-rd-render-mode) mode)<br>render page to bmp object.  |
| Boolean | **[RenderToSoftBmp](RDDLib.pdf.PDFPage#function-rendertosoftbmp)**([RDSoftBmp](RDDLib.comm.RDSoftBmp)^ bmp, [RDMatrix](RDDLib.comm.RDMatrix)^ mat, Boolean show_annot, [RD_RENDER_MODE](RDDLib.comm#enum-rd-render-mode) mode) |
| void | **[RenderCancel](RDDLib.pdf.PDFPage#function-rendercancel)**()<br>set page status to cancelled and cancel render function.  |
| Boolean | **[RenderIsFinished](RDDLib.pdf.PDFPage#function-renderisfinished)**()<br>check if page rendering is finished.  |
| [PDFResFont](RDDLib.pdf.PDFResFont) ^ | **[AddResFont](RDDLib.pdf.PDFPage#function-addresfont)**([PDFDocFont](RDDLib.pdf.PDFDocFont) ^ font)<br>add a font as resource of this page.  |
| [PDFResImage](RDDLib.pdf.PDFResImage) ^ | **[AddResImage](RDDLib.pdf.PDFPage#function-addresimage)**([PDFDocImage](RDDLib.pdf.PDFDocImage) ^ image)<br>add an image as resource of this page.  |
| [PDFResGState](RDDLib.pdf.PDFResGState) ^ | **[AddResGState](RDDLib.pdf.PDFPage#function-addresgstate)**([PDFDocGState](RDDLib.pdf.PDFDocGState) ^ gs)<br>add GraphicState as resource of this page.  |
| [PDFResForm](RDDLib.pdf.PDFResForm) ^ | **[AddResForm](RDDLib.pdf.PDFPage#function-addresform)**([PDFDocForm](RDDLib.pdf.PDFDocForm) ^ form)<br>add Form as resource of this page.  |
| Boolean | **[AddContent](RDDLib.pdf.PDFPage#function-addcontent)**([PDFPageContent](RDDLib.pdf.PDFPageContent) ^ content, Boolean flush) |
| void | **[ObjsStart](RDDLib.pdf.PDFPage#function-objsstart)**()<br>get text and image objects to memory.  |
| int | **[ObjsGetCharCount](RDDLib.pdf.PDFPage#function-objsgetcharcount)**()<br>get chars count in this page.  |
| [RDRect](RDDLib.comm.RDRect) | **[ObjsGetCharRect](RDDLib.pdf.PDFPage#function-objsgetcharrect)**(int index)<br>get char's box in PDF coordinate system, this can be invoked after ObjsStart  |
| int | **[ObjsGetCharIndex](RDDLib.pdf.PDFPage#function-objsgetcharindex)**(float x, float y)<br>get char index nearest to point  |
| int | **[ObjsAlignWord](RDDLib.pdf.PDFPage#function-objsalignword)**(int index, int dir)<br>get index aligned by word.  |
| String ^ | **[ObjsGetCharFontName](RDDLib.pdf.PDFPage#function-objsgetcharfontname)**(int index)<br>get font name by char index.  |
| String ^ | **[ObjsGetString](RDDLib.pdf.PDFPage#function-objsgetstring)**(int from, int to)<br>get string int range[from to].  |
| bool | **[ObjsRemove](RDDLib.pdf.PDFPage#function-objsremove)**(const Array< int >^ ranges, bool reload)<br>remove chars from PDF page.  |
| Array< int > ^ | **[ObjsGetImageInfo](RDDLib.pdf.PDFPage#function-objsgetimageinfo)**(int index)<br>get image information  |
| bool | **[ObjsSetImageJPEG](RDDLib.pdf.PDFPage#function-objssetimagejpeg)**(int index, String^ path, bool interpolate)<br>set image from jpeg file.  |
| bool | **[ObjsSetImageJPEGByMem](RDDLib.pdf.PDFPage#function-objssetimagejpegbymem)**(int index, const Array< BYTE > ^ buf, bool interpolate)<br>set image from jpeg byte array.  |
| bool | **[ObjsSetImageJPX](RDDLib.pdf.PDFPage#function-objssetimagejpx)**(int index, String^ path, bool interpolate)<br>set image from jpx file.  |
| [PDFFinder](RDDLib.pdf.PDFFinder) ^ | **[GetFinder](RDDLib.pdf.PDFPage#function-getfinder)**(String ^ key, Boolean match_case, Boolean whole_word)<br>create a find session.  |
| [PDFFinder](RDDLib.pdf.PDFFinder) ^ | **[GetFinder](RDDLib.pdf.PDFPage#function-getfinder)**(String^ key, Boolean match_case, Boolean whole_word, Boolean skip_blanks)<br>create a find session.  |
| PDFAnnot ^ | **[GetAnnot](RDDLib.pdf.PDFPage#function-getannot)**(int index)<br>get annotations by index.  |
| PDFAnnot ^ | **[GetAnnot](RDDLib.pdf.PDFPage#function-getannot)**(float x, float y)<br>get annotation by PDF point.  |
| Boolean | **[FlatAnnots](RDDLib.pdf.PDFPage#function-flatannots)**()<br>remove all annotations and display it as normal content on page.  |
| Boolean | **[AddAnnot](RDDLib.pdf.PDFPage#function-addannot)**([PDFRef](RDDLib.pdf.PDFRef) ref, int index) |
| Boolean | **[AddAnnotMarkup](RDDLib.pdf.PDFPage#function-addannotmarkup)**(int ci1, int ci2, unsigned int color, int type)<br>add a text-markup annotation to page.  |
| Boolean | **[AddAnnotGoto](RDDLib.pdf.PDFPage#function-addannotgoto)**([RDRect](RDDLib.comm.RDRect) rect, int dest, float y)<br>add page jumping link to page.  |
| Boolean | **[AddAnnotURI](RDDLib.pdf.PDFPage#function-addannoturi)**([RDRect](RDDLib.comm.RDRect) rect, String ^ uri)<br>add URL link to page.  |
| Boolean | **[AddAnnotPopup](RDDLib.pdf.PDFPage#function-addannotpopup)**(PDFAnnot ^ parent, [RDRect](RDDLib.comm.RDRect) rect, bool open)<br>Add a popup annotation to PDF page.  |
| Boolean | **[AddAnnotBitmap](RDDLib.pdf.PDFPage#function-addannotbitmap)**([PDFDocImage](RDDLib.pdf.PDFDocImage) ^ img, [RDRect](RDDLib.comm.RDRect) rect)<br>add a bitmap object as an annotation to page.  |
| Boolean | **[AddAnnotBitmap](RDDLib.pdf.PDFPage#function-addannotbitmap)**([PDFDocImage](RDDLib.pdf.PDFDocImage) ^ img, [RDMatrix](RDDLib.comm.RDMatrix)^ mat, [RDRect](RDDLib.comm.RDRect) rect) |
| Boolean | **[AddAnnotRichMedia](RDDLib.pdf.PDFPage#function-addannotrichmedia)**(String ^ path_player, String ^ path_content, int type, [PDFDocImage](RDDLib.pdf.PDFDocImage) ^ img, [RDRect](RDDLib.comm.RDRect) rect)<br>add an RichMedia annotation to page.  |
| Boolean | **[AddAnnotInk](RDDLib.pdf.PDFPage#function-addannotink)**([RDInk](RDDLib.comm.RDInk) ^ ink)<br>add hand-writing to page.  |
| Boolean | **[AddAnnotPolygon](RDDLib.pdf.PDFPage#function-addannotpolygon)**([RDPath](RDDLib.comm.RDPath) ^ path, unsigned int color, unsigned int fill_color, float width)<br>add polygon to page.  |
| Boolean | **[AddAnnotPolyline](RDDLib.pdf.PDFPage#function-addannotpolyline)**([RDPath](RDDLib.comm.RDPath) ^ path, unsigned int color, int style1, int style2, unsigned int fill_color, float width)<br>add polyline to page.  |
| Boolean | **[AddAnnotLine](RDDLib.pdf.PDFPage#function-addannotline)**(float x1, float y1, float x2, float y2, int style1, int style2, float width, unsigned int color, unsigned int icolor)<br>add line to page.  |
| Boolean | **[AddAnnotRect](RDDLib.pdf.PDFPage#function-addannotrect)**([RDRect](RDDLib.comm.RDRect) rect, float width, unsigned int color, unsigned int icolor)<br>add rectangle to page.  |
| Boolean | **[AddAnnotEllipse](RDDLib.pdf.PDFPage#function-addannotellipse)**([RDRect](RDDLib.comm.RDRect) rect, float width, unsigned int color, unsigned int icolor)<br>add ellipse to page.  |
| Boolean | **[AddAnnotTextNote](RDDLib.pdf.PDFPage#function-addannottextnote)**(float x, float y)<br>add a sticky text annotation to page.  |
| Boolean | **[AddAnnotEditbox](RDDLib.pdf.PDFPage#function-addannoteditbox)**([RDRect](RDDLib.comm.RDRect) rect, unsigned int line_clr, float line_w, unsigned int fill_clr, float tsize, unsigned int text_clr)<br>add an edit-box on page.  |
| Boolean | **[AddAnnotAttachment](RDDLib.pdf.PDFPage#function-addannotattachment)**([RDRect](RDDLib.comm.RDRect) rect, String ^ path, int icon)<br>add a file as an attachment to page.  |
| void | **[SetPGEditorModified](RDDLib.pdf.PDFPage#function-setpgeditormodified)**(bool modified)<br>Set if page editor has been modified.  |
| [PDFEditNode](RDDLib.pdf.PDFEditNode) ^ | **[GetPGEditorNode](RDDLib.pdf.PDFPage#function-getpgeditornode)**(int index)<br>Get specified page editor node.  |
| [PDFEditNode](RDDLib.pdf.PDFEditNode) ^ | **[GetPGEditorNode](RDDLib.pdf.PDFPage#function-getpgeditornode)**(float pdfx, float pdfy)<br>Get page editor node at specified position.  |
| bool | **[RenderWithPGEditor](RDDLib.pdf.PDFPage#function-renderwithpgeditor)**([RDDIB](RDDLib.comm.RDDIB)^ dib, [RDMatrix](RDDLib.comm.RDMatrix)^ mat, int quality)<br>Render page with page editor.  |
| bool | **[UpdateWithPGEditor](RDDLib.pdf.PDFPage#function-updatewithpgeditor)**()<br>Update page with page editor.  |
| bool | **[CancelWithPGEditor](RDDLib.pdf.PDFPage#function-cancelwithpgeditor)**()<br>Cancel rendering with page editor.  |
| Boolean | **[AddFieldCheck](RDDLib.pdf.PDFPage#function-addfieldcheck)**([RDRect](RDDLib.comm.RDRect) rect, String^ name, String^ val, [PDFDocForm](RDDLib.pdf.PDFDocForm) ^ app_on, [PDFDocForm](RDDLib.pdf.PDFDocForm) ^ app_off)<br>add a checkbox field.  |
| Boolean | **[AddFieldRadio](RDDLib.pdf.PDFPage#function-addfieldradio)**([RDRect](RDDLib.comm.RDRect) rect, String^ name, String^ val, [PDFDocForm](RDDLib.pdf.PDFDocForm)^ app_on, [PDFDocForm](RDDLib.pdf.PDFDocForm)^ app_off)<br>add an radiobox field.  |
| Boolean | **[AddFieldCombo](RDDLib.pdf.PDFPage#function-addfieldcombo)**([RDRect](RDDLib.comm.RDRect) rect, String^ name, const Array< String ^> ^ opts)<br>add a Combo field.  |
| Boolean | **[AddFieldList](RDDLib.pdf.PDFPage#function-addfieldlist)**([RDRect](RDDLib.comm.RDRect) rect, String^ name, const Array< String^>^ opts, bool multi_sel)<br>add a list field.  |
| Boolean | **[AddFieldEditbox](RDDLib.pdf.PDFPage#function-addfieldeditbox)**([RDRect](RDDLib.comm.RDRect) rect, String^ name, bool multi_line, bool password)<br>add an editbox field.  |
| Boolean | **[AddFieldSign](RDDLib.pdf.PDFPage#function-addfieldsign)**([RDRect](RDDLib.comm.RDRect) rect, String^ name)<br>add an empty signature field.  |
| [PDFPageTag](RDDLib.pdf.PDFPageTag) ^ | **[NewTagBlock](RDDLib.pdf.PDFPage#function-newtagblock)**([PDFDocTag](RDDLib.pdf.PDFDocTag)^ parent, String^ stag)<br>new a tag with predefined name.  |
| void | **[Close](RDDLib.pdf.PDFPage#function-close)**()<br>Close current page.  |
| [PDFRef](RDDLib.pdf.PDFRef) | **[Advance_GetRef](RDDLib.pdf.PDFPage#function-advance-getref)**()<br>Advanced function to get reference of annotation object.  |
| void | **[Advance_Reload](RDDLib.pdf.PDFPage#function-advance-reload)**()<br>Advanced function to reload annotation object, after advanced methods update annotation object data.  |
| int | **[Sign](RDDLib.pdf.PDFPage#function-sign)**([PDFDocForm](RDDLib.pdf.PDFDocForm) ^ form, [RDRect](RDDLib.comm.RDRect) rect, String ^ cert_file, String ^ pswd, String ^ name, String ^ reason, String ^ location, String ^ contact)<br>Sign and save the PDF file.  |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| [RDRect](RDDLib.comm.RDRect) | **[CropBox](RDDLib.pdf.PDFPage#property-cropbox)** <br>rotated CropBox.  |
| [RDRect](RDDLib.comm.RDRect) | **[MediaBox](RDDLib.pdf.PDFPage#property-mediabox)** <br>rotated MediaBox.  |
| int | **[AnnotCount](RDDLib.pdf.PDFPage#property-annotcount)** <br>get annotations count in this page.  |
| int | **[Rotate](RDDLib.pdf.PDFPage#property-rotate)** <br>get rotate degree for page, example: 0 or 90  |
| int | **[PGEditorNodeCount](RDDLib.pdf.PDFPage#property-pgeditornodecount)**  |

## Public Functions Documentation

### function ImportAnnot

```cpp
inline bool ImportAnnot(
    RDRect rect,
    const Array< BYTE > ^ buf,
    int buf_len
)
```

import annotation from memory(byte array)

**Parameters**: 

  * **rect** [left, top, right, bottom] in PDF coordinate. which is the import annotation's position. 
  * **data** data returned from Annotation.Export() 


**Return**: true or false. 

### function ReflowStart

```cpp
inline float ReflowStart(
    float width,
    float ratio,
    bool reflow_images
)
```

Start Reflow. 

**Parameters**: 

  * **width** input width, function calculate height. 
  * **ratio** scale base to 72 DPI, 2.0 means 144 DPI. the reflowed text will displayed in scale 
  * **reflow_images** enable reflow images. 


**Return**: the height that reflow needed. 

### function Reflow

```cpp
inline Boolean Reflow(
    RDDIB ^ dib,
    float orgx,
    float orgy
)
```

Reflow to dib. 

**Parameters**: 

  * **dib** dib to render 
  * **orgx** origin x coordinate 
  * **orgy** origin y coordinate 


**Return**: true or false 

### function ReflowToBmp

```cpp
inline Boolean ReflowToBmp(
    RDBmp ^ bmp,
    float orgx,
    float orgy
)
```

Reflow to Bitmap object. 

**Parameters**: 

  * **bitmap** bitmap to reflow 
  * **orgx** origin x coordinate 
  * **orgy** origin y coordinate 


**Return**: true or false 

### function RenderPrepare

```cpp
inline void RenderPrepare(
    RDDIB ^ dib
)
```

prepare to render. 

**Parameters**: 

  * **dib** DIB object to render. get from Global.dibGet() or null. 


it reset dib pixels to white value, and reset page status.

 if dib is null, only to reset page status. 


### function RenderPrepare

```cpp
inline void RenderPrepare()
```

prepare to render, and reset page status. 

### function Render

```cpp
inline Boolean Render(
    RDDIB ^ dib,
    RDMatrix^ mat,
    Boolean show_annot,
    RD_RENDER_MODE mode
)
```

render page to dib object. 

**Parameters**: 

  * **dib** DIB object to render. 
  * **mat** Matrix object define scale, rotate, translate operations. 
  * **mode** poor/normal/best. 


**Return**: true or false. 

this function returned for cancelled or finished.

before render, you need invoke RenderPrepare. 


### function RenderToBmp

```cpp
inline Boolean RenderToBmp(
    RDBmp ^ bmp,
    RDMatrix^ mat,
    Boolean show_annot,
    RD_RENDER_MODE mode
)
```

render page to bmp object. 

**Parameters**: 

  * **bmp** [RDBmp](RDDLib.comm.RDBmp) object to render. 
  * **mat** Matrix object define scale, rotate, translate operations. 
  * **mode** poor/normal/best. 


**Return**: true or false. 

this function returned for cancelled or finished.

before render, you need invoke RenderPrepare. 


### function RenderToSoftBmp

```cpp
inline Boolean RenderToSoftBmp(
    RDSoftBmp^ bmp,
    RDMatrix^ mat,
    Boolean show_annot,
    RD_RENDER_MODE mode
)
```


### function RenderCancel

```cpp
inline void RenderCancel()
```

set page status to cancelled and cancel render function. 

### function RenderIsFinished

```cpp
inline Boolean RenderIsFinished()
```

check if page rendering is finished. 

**Return**: true or false 

### function AddResFont

```cpp
inline PDFResFont ^ AddResFont(
    PDFDocFont ^ font
)
```

add a font as resource of this page. 

**Parameters**: 

  * **font** font object created by [PDFDoc.NewFontCID()](RDDLib.pdf.PDFDoc#function-newfontcid)


**Return**: ResFont object or null. 

### function AddResImage

```cpp
inline PDFResImage ^ AddResImage(
    PDFDocImage ^ image
)
```

add an image as resource of this page. 

**Parameters**: 

  * **image** image object created by [PDFDoc.NewImage()](RDDLib.pdf.PDFDoc#function-newimage) or [PDFDoc.NewImageJPEG()](RDDLib.pdf.PDFDoc#function-newimagejpeg)


**Return**: [PDFResImage](RDDLib.pdf.PDFResImage) object or null. 

### function AddResGState

```cpp
inline PDFResGState ^ AddResGState(
    PDFDocGState ^ gs
)
```

add GraphicState as resource of this page. 

**Parameters**: 

  * **gstate** ExtGraphicState created by [PDFDoc.NewGState()](RDDLib.pdf.PDFDoc#function-newgstate); 


**Return**: [PDFResGState](RDDLib.pdf.PDFResGState) object or null. 

### function AddResForm

```cpp
inline PDFResForm ^ AddResForm(
    PDFDocForm ^ form
)
```

add Form as resource of this page. 

**Parameters**: 

  * **form** Form created by [PDFDoc.NewForm()](RDDLib.pdf.PDFDoc#function-newform); 


**Return**: [PDFResForm](RDDLib.pdf.PDFResForm) object, or null if failed. 

### function AddContent

```cpp
inline Boolean AddContent(
    PDFPageContent ^ content,
    Boolean flush
)
```


### function ObjsStart

```cpp
inline void ObjsStart()
```

get text and image objects to memory. 

### function ObjsGetCharCount

```cpp
inline int ObjsGetCharCount()
```

get chars count in this page. 

**Return**: count or 0 if ObjsStart not invoked. 

this can be invoked after ObjsStart


### function ObjsGetCharRect

```cpp
inline RDRect ObjsGetCharRect(
    int index
)
```

get char's box in PDF coordinate system, this can be invoked after ObjsStart 

**Parameters**: 

  * **index** 0 based unicode index. 
  * **vals** return 4 elements for PDF rectangle. 


### function ObjsGetCharIndex

```cpp
inline int ObjsGetCharIndex(
    float x,
    float y
)
```

get char index nearest to point 

**Parameters**: 

  * **pt** point as [x,y] in PDF coordinate. 


**Return**: char index or -1 failed. 

### function ObjsAlignWord

```cpp
inline int ObjsAlignWord(
    int index,
    int dir
)
```

get index aligned by word. 

**Parameters**: 

  * **from** 0 based unicode index. 
  * **dir** if dir < 0, get start index of the word. otherwise get last index of the word. 


**Return**: aligned char index 

this can be invoked after ObjsStart 


### function ObjsGetCharFontName

```cpp
inline String ^ ObjsGetCharFontName(
    int index
)
```

get font name by char index. 

**Parameters**: 

  * **index** 0 based unicode index. 


**Return**: font name, may be null. 

this can be invoked after ObjsStart 


### function ObjsGetString

```cpp
inline String ^ ObjsGetString(
    int from,
    int to
)
```

get string int range[from to]. 

**Parameters**: 

  * **from** 0 based unicode index. 
  * **to** 0 based unicode index. 


**Return**: string or null. 

this can be invoked after ObjsStart. 


### function ObjsRemove

```cpp
inline bool ObjsRemove(
    const Array< int >^ ranges,
    bool reload
)
```

remove chars from PDF page. 

**Parameters**: 

  * **ranges** array of char index pair.

 example: a string "hello_world." pass [0, 2, 6, 8] the result will be "__llo___rld.", where '_' mean the blank char. 
  * **reload** is flush cache data after this invoking? flush not effect saved data, only effect page operator cache.

 if you close this page after this call, pass false to flush shall has better performance. 


**Return**: true or false. 

### function ObjsGetImageInfo

```cpp
inline Array< int > ^ ObjsGetImageInfo(
    int index
)
```

get image information 

**Parameters**: 

  * **index** range:[0, [ObjsGetCharCount()](RDDLib.pdf.PDFPage#function-objsgetcharcount)-1] 


**Return**: null if char is not image, others: [bits of image, flags, width, height]

 bits of image: bits of image.

 flags: flags&1: mask, flags&2: has palette, flags&4: need interpolate.

 width is image width.

 height is image height.

### function ObjsSetImageJPEG

```cpp
inline bool ObjsSetImageJPEG(
    int index,
    String^ path,
    bool interpolate
)
```

set image from jpeg file. 

**Parameters**: 

  * **index** char index, range:[0, [ObjsGetCharCount()](RDDLib.pdf.PDFPage#function-objsgetcharcount)-1] 
  * **path** same as Document.NewImageJPEG() 
  * **interpolate** interpolate pixels when rendering image scale large than origin image size. 


**Return**: true or false, mask image always return false. 

### function ObjsSetImageJPEGByMem

```cpp
inline bool ObjsSetImageJPEGByMem(
    int index,
    const Array< BYTE > ^ buf,
    bool interpolate
)
```

set image from jpeg byte array. 

**Parameters**: 

  * **index** char index, range:[0, [ObjsGetCharCount()](RDDLib.pdf.PDFPage#function-objsgetcharcount)-1] 
  * **data** same as Document.NewImageJPEGByMem() 
  * **len** same as Document.NewImageJPEGByMem() 
  * **interpolate** interpolate pixels when rendering image scale large than origin image size. 


**Return**: true or false, mask image always return false. 

### function ObjsSetImageJPX

```cpp
inline bool ObjsSetImageJPX(
    int index,
    String^ path,
    bool interpolate
)
```

set image from jpx file. 

**Parameters**: 

  * **index** char index, range:[0, [ObjsGetCharCount()](RDDLib.pdf.PDFPage#function-objsgetcharcount)-1] 
  * **path** same as Document.NewImageJPX() 
  * **interpolate** interpolate pixels when rendering image scale large than origin image size. 


**Return**: true or false, mask image always return false. 

### function GetFinder

```cpp
inline PDFFinder ^ GetFinder(
    String ^ key,
    Boolean match_case,
    Boolean whole_word
)
```

create a find session. 

**Parameters**: 

  * **str** key string to find. 
  * **match_case** match case? 
  * **whole_word** match whole word? 


**Return**: handle of find session, or 0 if no found. 

this can be invoked after ObjsStart 


### function GetFinder

```cpp
inline PDFFinder ^ GetFinder(
    String^ key,
    Boolean match_case,
    Boolean whole_word,
    Boolean skip_blanks
)
```

create a find session. 

**Parameters**: 

  * **str** key string to find. 
  * **match_case** match case? 
  * **whole_word** match whole word? 
  * **skip_blank** skip blank? 


**Return**: handle of find session, or 0 if no found. 

this can be invoked after ObjsStart

 this function treats line break as blank char. 


### function GetAnnot

```cpp
PDFAnnot ^ GetAnnot(
    int index
)
```

get annotations by index. 

**Parameters**: 

  * **index** 0 based index value. range:[0, GetAnnotCount()-1] 
  * **index** 0 based index of the page contents


**Return**: 

  * handle of annotation, valid until Close invoked.
  * The [PDFAnnot](RDDLib.pdf.PDFAnnot) object if found, otherwise nullptr


Get annotation at specified index.



 this can be invoked after ObjsStart or Render or RenderToBmp.


### function GetAnnot

```cpp
PDFAnnot ^ GetAnnot(
    float x,
    float y
)
```

get annotation by PDF point. 

**Parameters**: 

  * **x** x value in PDF coordinate system. 
  * **y** y value in PDF coordinate system. 
  * **x** x coordinate of the postion in PDF page
  * **y** y coordinate of the postion in PDF page


**Return**: 

  * Annotation object, valid until Page.Close invoked.
  * The [PDFAnnot](RDDLib.pdf.PDFAnnot) object if found, otherwise nullptr


Get annotation at specified position.



 this can be invoked after ObjsStart or Render or RenderToBmp.


### function FlatAnnots

```cpp
inline Boolean FlatAnnots()
```

remove all annotations and display it as normal content on page. 

**Return**: true or false 

### function AddAnnot

```cpp
inline Boolean AddAnnot(
    PDFRef ref,
    int index
)
```


### function AddAnnotMarkup

```cpp
inline Boolean AddAnnotMarkup(
    int ci1,
    int ci2,
    unsigned int color,
    int type
)
```

add a text-markup annotation to page. 

**Parameters**: 

  * **mat** Matrix for Render function. 
  * **rects** 4 * n rectangles, each 4 elements: left, top, right, bottom in DIB coordinate system. n is decided by length of array. 
  * **type** 0: Highlight, 1: Underline, 2: StrikeOut, 3: Highlight without round corner. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.


### function AddAnnotGoto

```cpp
inline Boolean AddAnnotGoto(
    RDRect rect,
    int dest,
    float y
)
```

add page jumping link to page. 

**Parameters**: 

  * **rect** link area rect [left, top, right, bottom] in PDF coordinate. 
  * **pageno** 0 based pageno to jump. 
  * **top** y coordinate in PDF coordinate, page.height is top of page. and 0 is bottom of page. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data in viewer.

 this can be invoked after ObjsStart or Render or RenderToBmp.


### function AddAnnotURI

```cpp
inline Boolean AddAnnotURI(
    RDRect rect,
    String ^ uri
)
```

add URL link to page. 

**Parameters**: 

  * **rect** link area rect [left, top, right, bottom] in PDF coordinate. 
  * **uri** url address, example: "http://www.radaee.com/en" 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data in viewer.

 this can be invoked after ObjsStart or Render or RenderToBmp.


### function AddAnnotPopup

```cpp
Boolean AddAnnotPopup(
    PDFAnnot ^ parent,
    RDRect rect,
    bool open
)
```

Add a popup annotation to PDF page. 

**Parameters**: 

  * **parent** The parent annotation which holds the popup
  * **rect** A rectangle which specifies the location and size of the popup
  * **open** If the popup is opened by default or not


**Return**: True if successed, otherwise false

### function AddAnnotBitmap

```cpp
inline Boolean AddAnnotBitmap(
    PDFDocImage ^ img,
    RDRect rect
)
```

add a bitmap object as an annotation to page. 

**Parameters**: 

  * **image** DocImage object return from Document.NewImage*(); 
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data in viewer.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license, and Document.SetCache() invoked. 


### function AddAnnotBitmap

```cpp
inline Boolean AddAnnotBitmap(
    PDFDocImage ^ img,
    RDMatrix^ mat,
    RDRect rect
)
```


### function AddAnnotRichMedia

```cpp
inline Boolean AddAnnotRichMedia(
    String ^ path_player,
    String ^ path_content,
    int type,
    PDFDocImage ^ img,
    RDRect rect
)
```

add an RichMedia annotation to page. 

**Parameters**: 

  * **path_player** path-name to flash player. example: "/sdcard/VideoPlayer.swf", "/sdcard/AudioPlayer.swf" 
  * **path_content** path-name to RichMedia content. example: "/sdcard/video.mp4", "/sdcard/audio.mp3" 
  * **type** 0: Video, 1: Audio, 2: Flash, 3: 3D

 Video like *.mpg, *.mp4 ...

 Audio like *.mp3 ...
  * **image** DocImage object return from Document.NewImage*(); 
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 


**Return**: true or false. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license, and Document.SetCache invoked. 


### function AddAnnotInk

```cpp
inline Boolean AddAnnotInk(
    RDInk ^ ink
)
```

add hand-writing to page. 

**Parameters**: 

  * **ink** Ink object in PDF coordinate. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotPolygon

```cpp
inline Boolean AddAnnotPolygon(
    RDPath ^ path,
    unsigned int color,
    unsigned int fill_color,
    float width
)
```

add polygon to page. 

**Parameters**: 

  * **path** must be a closed contour. 
  * **color** stroke color formated as 0xAARRGGBB. 
  * **fill_color** fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 
  * **width** stroke width in PDF coordinate 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotPolyline

```cpp
inline Boolean AddAnnotPolyline(
    RDPath ^ path,
    unsigned int color,
    int style1,
    int style2,
    unsigned int fill_color,
    float width
)
```

add polyline to page. 

**Parameters**: 

  * **path** must be a set of unclosed lines. do not container any move-to operation except the first point in the path. 
  * **style1** style for start point:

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
  * **style2** style for end point, values are same as style1. 
  * **color** stroke color formated as 0xAARRGGBB. 
  * **fill_color** fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 
  * **width** stroke width in PDF coordinate 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotLine

```cpp
inline Boolean AddAnnotLine(
    float x1,
    float y1,
    float x2,
    float y2,
    int style1,
    int style2,
    float width,
    unsigned int color,
    unsigned int icolor
)
```

add line to page. 

**Parameters**: 

  * **pt1** start point in PDF coordinate, 2 elements for x,y 
  * **pt2** end point in PDF coordinate, 2 elements for x,y 
  * **style1** style for start point:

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
  * **style2** style for end point, values are same as style1. 
  * **width** line width in DIB coordinate 
  * **color** line color. same as addAnnotRect. 
  * **icolor** fill color, used to fill arrows of the line. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotRect

```cpp
inline Boolean AddAnnotRect(
    RDRect rect,
    float width,
    unsigned int color,
    unsigned int icolor
)
```

add rectangle to page. 

**Parameters**: 

  * **rect** 4 elements for left, top, right, bottom in PDF coordinate system 
  * **width** line width in PDF coordinate. 
  * **color** rectangle color, formated as 0xAARRGGBB 
  * **icolor** fill color in rectangle, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotEllipse

```cpp
inline Boolean AddAnnotEllipse(
    RDRect rect,
    float width,
    unsigned int color,
    unsigned int icolor
)
```

add ellipse to page. 

**Parameters**: 

  * **rect** 4 elements for left, top, right, bottom in PDF coordinate system 
  * **width** line width in PDF coordinate 
  * **color** ellipse color, formated as 0xAARRGGBB 
  * **icolor** fill color in ellipse, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 


**Return**: true or false

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotTextNote

```cpp
inline Boolean AddAnnotTextNote(
    float x,
    float y
)
```

add a sticky text annotation to page. 

**Parameters**: 

  * **pt** 2 elements: x, y in PDF coordinate system. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotEditbox

```cpp
inline Boolean AddAnnotEditbox(
    RDRect rect,
    unsigned int line_clr,
    float line_w,
    unsigned int fill_clr,
    float tsize,
    unsigned int text_clr
)
```

add an edit-box on page. 

**Parameters**: 

  * **mat** Matrix object that passed to Render or RenderToBmp function. 
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 
  * **line_clr** color of border line, formated as 0xAARRGGBB. 
  * **line_w** width of border line. 
  * **fill_clr** color of background, formated as 0xAARRGGBB. AA must same to line_clr AA, or 0 means no fill color. 
  * **tsize** text size in DIB coordinate system. 
  * **text_clr** text color, formated as 0xAARRGGBB. AA must same to line_clr AA 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 the font of edit box is set by Global.setTextFont in Global.Init().

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require premium license. 


### function AddAnnotAttachment

```cpp
inline Boolean AddAnnotAttachment(
    RDRect rect,
    String ^ path,
    int icon
)
```

add a file as an attachment to page. 

**Parameters**: 

  * **path** absolute path name to the file. 
  * **icon** icon display to the page. values as:

 0: PushPin

 1: Graph

 2: Paperclip

 3: Tag
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data in viewer.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license, and Document.SetCache invoked. 


### function SetPGEditorModified

```cpp
inline void SetPGEditorModified(
    bool modified
)
```

Set if page editor has been modified. 

**Parameters**: 

  * **modified** True or false


### function GetPGEditorNode

```cpp
inline PDFEditNode ^ GetPGEditorNode(
    int index
)
```

Get specified page editor node. 

**Parameters**: 

  * **index** 0 based index of target node


**Return**: A [PDFEditNode](RDDLib.pdf.PDFEditNode) object if found

### function GetPGEditorNode

```cpp
inline PDFEditNode ^ GetPGEditorNode(
    float pdfx,
    float pdfy
)
```

Get page editor node at specified position. 

**Parameters**: 

  * **pdfx** x pdf coordinate of the position
  * **pdfy** y pdf coordinate of the position


**Return**: A [PDFEditNode](RDDLib.pdf.PDFEditNode) object if found

### function RenderWithPGEditor

```cpp
inline bool RenderWithPGEditor(
    RDDIB^ dib,
    RDMatrix^ mat,
    int quality
)
```

Render page with page editor. 

**Parameters**: 

  * **dib** A [RDDIB](RDDLib.comm.RDDIB) which the page will be rendered to
  * **mat** A [RDMatrix](RDDLib.comm.RDMatrix) which will be used for coordinates transform and scale
  * **quality** Render quality


**Return**: True if successed, otherwise false

### function UpdateWithPGEditor

```cpp
inline bool UpdateWithPGEditor()
```

Update page with page editor. 

**Return**: True if successed, otherwise false

### function CancelWithPGEditor

```cpp
inline bool CancelWithPGEditor()
```

Cancel rendering with page editor. 

**Return**: True if successed, otherwise false

### function AddFieldCheck

```cpp
inline Boolean AddFieldCheck(
    RDRect rect,
    String^ name,
    String^ val,
    PDFDocForm ^ app_on,
    PDFDocForm ^ app_off
)
```

add a checkbox field. 

**Parameters**: 

  * **rect** [left, top, right, bottom] in PDF coordinate system. 
  * **name** part field name, example "fld1" 
  * **val** the value to export when the checkbox is selected. 
  * **app_on** appearence for on status. if it is null, a default appearence will be generated by native. 
  * **app_off** appearence fof off status. if it is null, a default appearence will be generated by native. 


**Return**: 



 this method require premium license. 


### function AddFieldRadio

```cpp
inline Boolean AddFieldRadio(
    RDRect rect,
    String^ name,
    String^ val,
    PDFDocForm^ app_on,
    PDFDocForm^ app_off
)
```

add an radiobox field. 

**Parameters**: 

  * **rect** [left, top, right, bottom] in PDF coordinate system. 
  * **name** part field name, example "fld1", if the name already exists, then the field is a group, and this new radio add to this radio group. 
  * **val** the value to export when the checkbox is selected. 
  * **app_on** appearence for on status. if it is null, a default appearence will be generated by native. 
  * **app_off** appearence fof off status. if it is null, a default appearence will be generated by native. 


**Return**: 



 this method require premium license. 


### function AddFieldCombo

```cpp
inline Boolean AddFieldCombo(
    RDRect rect,
    String^ name,
    const Array< String ^> ^ opts
)
```

add a Combo field. 

**Parameters**: 

  * **rect** [left, top, right, bottom] in PDF coordinate system. 
  * **name** part field name, example "fld1" 
  * **opts** option items to select. 


**Return**: 

this method require premium license. 


### function AddFieldList

```cpp
inline Boolean AddFieldList(
    RDRect rect,
    String^ name,
    const Array< String^>^ opts,
    bool multi_sel
)
```

add a list field. 

**Parameters**: 

  * **rect** [left, top, right, bottom] in PDF coordinate system. 
  * **name** part field name, example "fld1" 
  * **opts** option items to select. 
  * **multi_sel** is the list can selected more than 1 item? 


**Return**: 

this method require premium license. 


### function AddFieldEditbox

```cpp
inline Boolean AddFieldEditbox(
    RDRect rect,
    String^ name,
    bool multi_line,
    bool password
)
```

add an editbox field. 

**Parameters**: 

  * **rect** [left, top, right, bottom] in PDF coordinate system. 
  * **name** part field name, example "fld1" 
  * **multi_line** is the editbox multi-line? 
  * **password** is the editbox password? 


**Return**: true or false. 



 this method require premium license. 


### function AddFieldSign

```cpp
inline Boolean AddFieldSign(
    RDRect rect,
    String^ name
)
```

add an empty signature field. 

**Parameters**: 

  * **rect** [left, top, right, bottom] in PDF coordinate system. 
  * **name** part field name, example "fld1" 


**Return**: 

### function NewTagBlock

```cpp
inline PDFPageTag ^ NewTagBlock(
    PDFDocTag^ parent,
    String^ stag
)
```

new a tag with predefined name. 

**Parameters**: 

  * **parent** group tag return from Document.NewTagGroup(); 
  * **tag** predefined block tag name, defined in PDF-Reference-1.7, chapter 10.7.3, TABLE 10.21. 


**Return**: the return value can used in PageContent object.and the object is related to page object. 

### function Close

```cpp
inline void Close()
```

Close current page. 

### function Advance_GetRef

```cpp
inline PDFRef Advance_GetRef()
```

Advanced function to get reference of annotation object. 

**Return**: Reference of the page object

This method require premium license.


### function Advance_Reload

```cpp
inline void Advance_Reload()
```

Advanced function to reload annotation object, after advanced methods update annotation object data. 

This method require premium license. 


### function Sign

```cpp
inline int Sign(
    PDFDocForm ^ form,
    RDRect rect,
    String ^ cert_file,
    String ^ pswd,
    String ^ name,
    String ^ reason,
    String ^ location,
    String ^ contact
)
```

Sign and save the PDF file. 

**Parameters**: 

  * **form** appearance for sign field. 
  * **rect** rectangle for sign field 
  * **cert_file** a cert file like .p12 or .pfx file, DER encoded cert file. 
  * **pswd** password to open cert file. 
  * **name** signer name. 
  * **reason** sign reason will write to signature. 
  * **location** signature location will write to signature. 
  * **contact** contact info will write to signature. 


**Return**: 0 mean OK, others are failed. 



 this method required premium license, and signed feature native libs, which has bigger size. 


## Public Property Documentation

### property CropBox

```cpp
RDRect CropBox;
```

rotated CropBox. 

### property MediaBox

```cpp
RDRect MediaBox;
```

rotated MediaBox. 

### property AnnotCount

```cpp
int AnnotCount;
```

get annotations count in this page. 



 this can be invoked after ObjsStart or Render or RenderToBmp.


### property Rotate

```cpp
int Rotate;
```

get rotate degree for page, example: 0 or 90 

### property PGEditorNodeCount

```cpp
int PGEditorNodeCount;
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100