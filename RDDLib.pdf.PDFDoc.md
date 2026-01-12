---
title: RDDLib.pdf.PDFDoc

---

# RDDLib::pdf::PDFDoc






`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFDoc](RDDLib.pdf.PDFDoc#function-pdfdoc)**() |
| [RD_ERROR](RDDLib.comm#enum-rd-error) | **[Open](RDDLib.pdf.PDFDoc#function-open)**(IRandomAccessStream ^ stream, String ^ password)<br>open document.  |
| [RD_ERROR](RDDLib.comm#enum-rd-error) | **[OpenStream](RDDLib.pdf.PDFDoc#function-openstream)**([IRDStream](RDDLib.comm.IRDStream)^ stream, String ^ password)<br>open document from customer stream.  |
| [RD_ERROR](RDDLib.comm#enum-rd-error) | **[OpenPath](RDDLib.pdf.PDFDoc#function-openpath)**(String ^ path, String ^ password)<br>open document.  |
| [RD_ERROR](RDDLib.comm#enum-rd-error) | **[Create](RDDLib.pdf.PDFDoc#function-create)**(IRandomAccessStream ^ stream)<br>create a empty PDF document  |
| [RD_ERROR](RDDLib.comm#enum-rd-error) | **[CreateStream](RDDLib.pdf.PDFDoc#function-createstream)**([IRDStream](RDDLib.comm.IRDStream)^ stream)<br>create a empty PDF document  |
| [RD_ERROR](RDDLib.comm#enum-rd-error) | **[CreatePath](RDDLib.pdf.PDFDoc#function-createpath)**(String ^ path)<br>create a empty PDF document  |
| void | **[SetCahce](RDDLib.pdf.PDFDoc#function-setcahce)**(String ^ path)<br>set cache file to PDF.  |
| bool | **[RunJS](RDDLib.pdf.PDFDoc#function-runjs)**(String ^ js, [PDFJSDelegate](RDDLib.pdf.PDFJSDelegate) ^ del)<br>run javascript, NOTICE:considering some complex js, this method is not thread-safe.  |
| Boolean | **[Save](RDDLib.pdf.PDFDoc#function-save)**()<br>save the document.  |
| Boolean | **[SaveAs](RDDLib.pdf.PDFDoc#function-saveas)**(String ^ path)<br>save as the document to another file.  |
| Boolean | **[SaveAs](RDDLib.pdf.PDFDoc#function-saveas)**(String^ path, const Array< unsigned char >^ opts, float img_dpi)<br>save to file using optimize flags  |
| Boolean | **[EncryptAs](RDDLib.pdf.PDFDoc#function-encryptas)**(String^ dst, String ^ User_pswd, String ^ Owner_pswd, int perm, int method, const Array< BYTE > ^ fid)<br>encrypt document and save as the document to another file.  |
| void | **[Close](RDDLib.pdf.PDFDoc#function-close)**()<br>Close opened document.  |
| float | **[GetPageWidth](RDDLib.pdf.PDFDoc#function-getpagewidth)**(int pageno)<br>get page width by page NO.  |
| float | **[GetPageHeight](RDDLib.pdf.PDFDoc#function-getpageheight)**(int pageno)<br>get page height by page NO.  |
| String ^ | **[GetPageLabel](RDDLib.pdf.PDFDoc#function-getpagelabel)**(int pageno)<br>get label of page  |
| bool | **[SetPageRotate](RDDLib.pdf.PDFDoc#function-setpagerotate)**(int pageno, int degree)<br>set page rotate.  |
| String ^ | **[GetMeta](RDDLib.pdf.PDFDoc#function-getmeta)**(String ^ tag)<br>get meta data of document.  |
| bool | **[SetMeta](RDDLib.pdf.PDFDoc#function-setmeta)**(String^ tag, String^ val)<br>set meta data for document.  |
| String ^ | **[ExportForm](RDDLib.pdf.PDFDoc#function-exportform)**()<br>export form data as xml string.  |
| String ^ | **[ExportXFDF](RDDLib.pdf.PDFDoc#function-exportxfdf)**(String^ href)<br>export XFDF format from PDF document.  |
| bool | **[ImportXFDF](RDDLib.pdf.PDFDoc#function-importxfdf)**(String^ xfdf)<br>import XFDF to PDF document.  |
| PDFOutline ^ | **[GetRootOutline](RDDLib.pdf.PDFDoc#function-getrootoutline)**()<br>Get the root node of embedded PDF outline.  |
| Boolean | **[AddRootOutline](RDDLib.pdf.PDFDoc#function-addrootoutline)**(String ^ label, int dest, float y)<br>Add a root node to embedded PDF outline.  |
| [PDFPage](RDDLib.pdf.PDFPage) ^ | **[GetPage](RDDLib.pdf.PDFDoc#function-getpage)**(int pageno)<br>get a Page object for page NO.  |
| [PDFDocImage](RDDLib.pdf.PDFDocImage) ^ | **[NewImage](RDDLib.pdf.PDFDoc#function-newimage)**(WriteableBitmap ^ bitmap, bool has_alpha, bool interpolate)<br>create an image from Bitmap object.  |
| [PDFDocImage](RDDLib.pdf.PDFDocImage) ^ | **[NewImage](RDDLib.pdf.PDFDoc#function-newimage)**(SoftwareBitmap^ bitmap, bool has_alpha, bool interpolate)<br>Create a new [PDFDocImage]() resource with provided SoftwareBitmap.  |
| [PDFDocImage](RDDLib.pdf.PDFDocImage) ^ | **[NewImage](RDDLib.pdf.PDFDoc#function-newimage)**(WriteableBitmap^ bitmap, unsigned int matte, bool interpolate)<br>Create a new [PDFDocImage]() resource with provided WriteableBitmap.  |
| [PDFDocImage](RDDLib.pdf.PDFDocImage) ^ | **[NewImage](RDDLib.pdf.PDFDoc#function-newimage)**(SoftwareBitmap^ bitmap, unsigned int matte, bool interpolate)<br>Create a new [PDFDocImage]() resource with provided SoftwareBitmap.  |
| [PDFDocImage](RDDLib.pdf.PDFDocImage) ^ | **[NewImageJPEG](RDDLib.pdf.PDFDoc#function-newimagejpeg)**(String ^ path, bool interpolate)<br>create an image from JPEG/JPG file.  |
| [PDFDocImage](RDDLib.pdf.PDFDocImage) ^ | **[NewImageJPX](RDDLib.pdf.PDFDoc#function-newimagejpx)**(String ^ path, bool interpolate)<br>create an image from JPX/JPEG 2k file.  |
| PDFDocFont ^ | **[NewFontCID](RDDLib.pdf.PDFDoc#function-newfontcid)**(String ^ name, int style)<br>create a font object, used to write texts.  |
| PDFDocGState ^ | **[NewGState](RDDLib.pdf.PDFDoc#function-newgstate)**()<br>create a ExtGraphicState object, used to set alpha values.  |
| PDFDocForm ^ | **[NewForm](RDDLib.pdf.PDFDoc#function-newform)**()<br>new a form from Document level.  |
| [PDFPage](RDDLib.pdf.PDFPage) ^ | **[NewPage](RDDLib.pdf.PDFDoc#function-newpage)**(int pageno, float w, float h)<br>insert a page to Document   if pagheno >= page_count, it do same as append.  |
| Boolean | **[RemovePage](RDDLib.pdf.PDFDoc#function-removepage)**(int pageno)<br>remove page by page NO.  |
| Boolean | **[MovePage](RDDLib.pdf.PDFDoc#function-movepage)**(int srcno, int dstno)<br>move the page to other position.  |
| PDFImportCtx ^ | **[ImportStart](RDDLib.pdf.PDFDoc#function-importstart)**([PDFDoc](RDDLib.pdf.PDFDoc#function-pdfdoc) ^ src)<br>Start import operations, import page from src   you shall maintenance the source Document object until all pages are imported and ImportContext.Destroy() invoked.  |
| String ^ | **[GetEFDesc](RDDLib.pdf.PDFDoc#function-getefdesc)**(int index)<br>get Description of embed file.  |
| String ^ | **[GetEFName](RDDLib.pdf.PDFDoc#function-getefname)**(int index)<br>get name of embed file.  |
| bool | **[GetEFData](RDDLib.pdf.PDFDoc#function-getefdata)**(int index, String ^ path)<br>get embed file data, and save to save_path  |
| bool | **[DelEFData](RDDLib.pdf.PDFDoc#function-delefdata)**(int index)<br>delete embed file.  |
| bool | **[NewEF](RDDLib.pdf.PDFDoc#function-newef)**(String ^ path)<br>new embed file.  |
| String ^ | **[GetJS](RDDLib.pdf.PDFDoc#function-getjs)**(int index)<br>get javascript.  |
| String ^ | **[GetJSName](RDDLib.pdf.PDFDoc#function-getjsname)**(int index)<br>get name of javascript.  |
| [PDFDocTag](RDDLib.pdf.PDFDocTag) ^ | **[NewTagGroup](RDDLib.pdf.PDFDoc#function-newtaggroup)**([PDFDocTag](RDDLib.pdf.PDFDocTag)^ parent, String^ stag)<br>create group tag.  |
| [PDFObj](RDDLib.pdf.PDFObj) ^ | **[Advance_GetObj](RDDLib.pdf.PDFDoc#function-advance-getobj)**([PDFRef](RDDLib.pdf.PDFRef) ref)<br>Get [PDFObj](RDDLib.pdf.PDFObj) with reference.  |
| [PDFRef](RDDLib.pdf.PDFRef) | **[Advance_GetRef](RDDLib.pdf.PDFDoc#function-advance-getref)**()<br>Get reference of current [PDFObj](RDDLib.pdf.PDFObj).  |
| [PDFRef](RDDLib.pdf.PDFRef) | **[Advance_NewIndirect](RDDLib.pdf.PDFDoc#function-advance-newindirect)**()<br>Advanced function to create an empty indirect object to edit.  |
| [PDFRef](RDDLib.pdf.PDFRef) | **[Advance_NewIndirectAndCopy](RDDLib.pdf.PDFDoc#function-advance-newindirectandcopy)**([PDFObj](RDDLib.pdf.PDFObj) ^ obj)<br>Advanced function to create an indirect object, and then copy source object to this indirect object.  |
| void | **[Advance_Reload](RDDLib.pdf.PDFDoc#function-advance-reload)**()<br>Advanced function to reload document objects.  |
| [PDFRef](RDDLib.pdf.PDFRef) | **[Advance_NewFlateStream](RDDLib.pdf.PDFDoc#function-advance-newflatestream)**(const Array< BYTE > ^ src)<br>Advanced function to create a stream using zflate compression(zlib).  |
| [PDFRef](RDDLib.pdf.PDFRef) | **[Advance_NewRawStream](RDDLib.pdf.PDFDoc#function-advance-newrawstream)**(const Array< BYTE > ^ src) |
| int | **[VerifySign](RDDLib.pdf.PDFDoc#function-verifysign)**([PDFSign](RDDLib.pdf.PDFSign) ^ sign)<br>verify the signature |
| [PDFHtmlExporter](RDDLib.pdf.PDFHtmlExporter) ^ | **[HtmlExportStart](RDDLib.pdf.PDFDoc#function-htmlexportstart)**(String ^ path) |
| void | **[SetOpenFlag](RDDLib.pdf.PDFDoc#function-setopenflag)**(int flag) |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| int | **[LinearizedStatus](RDDLib.pdf.PDFDoc#property-linearizedstatus)** <br>linearizied status.  |
| [RDPoint](RDDLib.comm.RDPoint) | **[MaxPageSize](RDDLib.pdf.PDFDoc#property-maxpagesize)** <br>max width and max height of all pages.  |
| unsigned long long | **[Handler](RDDLib.pdf.PDFDoc#property-handler)**  |
| int | **[PageCount](RDDLib.pdf.PDFDoc#property-pagecount)** <br>pages count.  |
| int | **[Permission](RDDLib.pdf.PDFDoc#property-permission)** <br>permission of PDF, this value defined in PDF reference 1.7   mostly, it means the permission from encryption.  |
| String^ | **[XMP](RDDLib.pdf.PDFDoc#property-xmp)**  |
| int | **[Perm](RDDLib.pdf.PDFDoc#property-perm)** <br>permission of PDF, this value defined in "Perm" entry in Catalog object.  |
| int | **[EFCount](RDDLib.pdf.PDFDoc#property-efcount)** <br>embed files count, for document level.  |
| int | **[JSCount](RDDLib.pdf.PDFDoc#property-jscount)** <br>java script count, for document level.  |
| Boolean | **[CanSave](RDDLib.pdf.PDFDoc#property-cansave)** <br>check if document can be modified or saved.  |
| Boolean | **[IsEncrypted](RDDLib.pdf.PDFDoc#property-isencrypted)** <br>check if document is encrypted.  |
| Boolean | **[IsOpened](RDDLib.pdf.PDFDoc#property-isopened)** <br>check if opened.  |

## Public Functions Documentation

### function PDFDoc

```cpp
PDFDoc()
```


### function Open

```cpp
RD_ERROR Open(
    IRandomAccessStream ^ stream,
    String ^ password
)
```

open document. 

**Parameters**: 

  * **stream** IRandomAccessStream object. 
  * **password** password or null. 
  * **stream** A random access stream which is returned by opening a local file
  * **password** Password if the document is a password protected document


**Return**: 

  * error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error
  * A PDF_ERROR which indicate the result of opening the document. Please refer to definition of PDF_ERROR class for more details


Open a PDF document.



 first time, SDK try password as user password, and then try password as owner password. 


### function OpenStream

```cpp
RD_ERROR OpenStream(
    IRDStream^ stream,
    String ^ password
)
```

open document from customer stream. 

**Parameters**: 

  * **stream** [IRDStream](RDDLib.comm.IRDStream) object. 
  * **password** password or null. 
  * **stream** A PDFStream which provides the PDF document content
  * **password** Password if the document is a password protected document


**Return**: 

  * error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error
  * A PDF_ERROR which indicate the result of opening the document. Please refer to definition of PDF_ERROR class for more details


Open a PDF document in stream mode.

first time, SDK try password as user password, and then try password as owner password. 


### function OpenPath

```cpp
RD_ERROR OpenPath(
    String ^ path,
    String ^ password
)
```

open document. 

**Parameters**: 

  * **path** PDF file to be open. 
  * **password** password or null. 
  * **path** The file path
  * **password** Password if the document is a password protected document


**Return**: 

  * error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error
  * A PDF_ERROR which indicate the result of opening the document. Please refer to definition of PDF_ERROR class for more details


Open a PDF document from specified path.



 first time, SDK try password as user password, and then try password as owner password. 


### function Create

```cpp
inline RD_ERROR Create(
    IRandomAccessStream ^ stream
)
```

create a empty PDF document 

**Parameters**: 

  * **stream** IRandomAccessStream object that is writable. 


**Return**: 0 or less than 0 means failed, same as Open. 

### function CreateStream

```cpp
inline RD_ERROR CreateStream(
    IRDStream^ stream
)
```

create a empty PDF document 

**Parameters**: 

  * **stream** stream to create 


**Return**: 0 or less than 0 means failed, same as Open. 

### function CreatePath

```cpp
inline RD_ERROR CreatePath(
    String ^ path
)
```

create a empty PDF document 

**Parameters**: 

  * **path** path to create 


**Return**: 0 or less than 0 means failed, same as Open. 

### function SetCahce

```cpp
inline void SetCahce(
    String ^ path
)
```

set cache file to PDF. 

**Parameters**: 

  * **path** a path to save some temporary data, compressed images and so on 


**Return**: true or false 



 a professional or premium license is required for this method. 


### function RunJS

```cpp
inline bool RunJS(
    String ^ js,
    PDFJSDelegate ^ del
)
```

run javascript, NOTICE:considering some complex js, this method is not thread-safe. 

**Parameters**: 

  * **js** javascript string, can't be null. 
  * **del** delegate for javascript running, can't be null. 


**Return**: if js or del is null, or no premium license actived, return false.

 if success running, return true.

 otherwise, an exception shall throw to java. 



 this method require premium license, it always return false if using other license type. 


### function Save

```cpp
Boolean Save()
```

save the document. 

**Return**: true or false

True if successed, otherwise false

Save changes to the document.



 this always return false, if no license actived. 


### function SaveAs

```cpp
inline Boolean SaveAs(
    String ^ path
)
```

save as the document to another file. 

**Parameters**: 

  * **path** path to save. 


**Return**: true or false. 

### function SaveAs

```cpp
inline Boolean SaveAs(
    String^ path,
    const Array< unsigned char >^ opts,
    float img_dpi
)
```

save to file using optimize flags 

**Parameters**: 

  * **path** dst path to save. 
  * **opts** 10 elements set flags, it can pass null, if using default flag.

 opts[0]: 1-convert transparency group to image, this may make poor quality. opts[1]: convert flag for colored images, 0-non, 1-to jpg, 2-to jpx(reserved), 3-to zlib. opts[2]: convert flag for grayed images, 0-non, 1-to zlib compressed opts[3]: convert for mask and mono images, 0-non, 1-to zlib, 2-to jbig2 opts[4]: remove unsed objects?(ignored, set to 0 or 1 has same effect) opts[5]: remove tags?(ignored, set to 0 or 1 has same effect) opts[6]: remove thumbnail for each page? opts[7]: merge little piece of images in same area to an big image?(not support yet) opts[8]: generate linearized header? this mean web optimizing. opts[9]: generate pdfa?(current only pdfa header generated.) 
  * **img_dpi** if dpi of image in page is greater than this value, image will be resized. 


**Return**: true or false 

### function EncryptAs

```cpp
inline Boolean EncryptAs(
    String^ dst,
    String ^ User_pswd,
    String ^ Owner_pswd,
    int perm,
    int method,
    const Array< BYTE > ^ fid
)
```

encrypt document and save as the document to another file. 

**Parameters**: 

  * **dst** path to save same as path parameter of SaveAs. 
  * **User_pswd** user password, can be null. 
  * **Owner_pswd** owner password, can be null. 
  * **perm** permission to set, same as GetPermission() method.

 bit 1-2 reserved

 bit 3(0x4) print

 bit 4(0x8) modify

 bit 5(0x10) extract text or image

 others: see PDF reference 
  * **method** set 3 means using AES 256bits encrypt(Acrobat X), V=5 and R = 6 mode, others AES with V=4 and R=4 mode. 
  * **id** must be 32 bytes for file ID. it is divided to 2 array in native library, as each 16 bytes. 


**Return**: true or false. 



 this method require premium license. 


### function Close

```cpp
void Close()
```

Close opened document. 

### function GetPageWidth

```cpp
float GetPageWidth(
    int pageno
)
```

get page width by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, GetPageCount()-1] 
  * **pageno** The page number of target page


**Return**: 

  * width value.
  * The width of the PDF page.


Get specified page width.


### function GetPageHeight

```cpp
float GetPageHeight(
    int pageno
)
```

get page height by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, GetPageCount()-1] 
  * **pageno** The page number of target page


**Return**: 

  * height value.
  * The height of the PDF page.


Get specified page height.


### function GetPageLabel

```cpp
inline String ^ GetPageLabel(
    int pageno
)
```

get label of page 

**Parameters**: 

  * **pageno** 0 based page index number 


**Return**: json string or pure text. for json: name is style name of number.

 for example:

 {"D":2} is "2"

 {"R":3} is "III"

 {"r":4} is "iv"

 {"A":5} is "E"

 {"a":6} is "f"

 for pure text: the text is the label. 

### function SetPageRotate

```cpp
inline bool SetPageRotate(
    int pageno,
    int degree
)
```

set page rotate. 

**Parameters**: 

  * **pageno** 0 based page NO. 
  * **degree** rotate angle in degree, must be 90 * n. 


**Return**: true or false 

### function GetMeta

```cpp
String ^ GetMeta(
    String ^ tag
)
```

get meta data of document. 

**Parameters**: 

  * **tag** Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate".

or you can pass any key that self-defined. 
  * **tag** Tag of target meta data


**Return**: 

  * Meta string value, or null.
  * The content of the meta data. Empty string if corresponding meta data is not found


Get document embedded meta data with specified tag.


### function SetMeta

```cpp
bool SetMeta(
    String^ tag,
    String^ val
)
```

set meta data for document. 

**Parameters**: 

  * **tag** Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate".

or you can pass any key that self-defined. 
  * **val** string value. 
  * **tag** Tag of the meta data
  * **val** Value of the meta data


**Return**: 

  * true or false.
  * True if succssed, otherwise false


Set content to meta data with specified tag.



 this method valid only in premium version. 


### function ExportForm

```cpp
String ^ ExportForm()
```

export form data as xml string. 

**Return**: xml string or null.

Generated string

Export PDF form as string.



 this method require premium license. 


### function ExportXFDF

```cpp
String ^ ExportXFDF(
    String^ href
)
```

export XFDF format from PDF document. 

**Parameters**: 

  * **href** reference to source PDF file path.
  * **href** 


**Return**: 

  * XFDF format string
  * 


### function ImportXFDF

```cpp
bool ImportXFDF(
    String^ xfdf
)
```

import XFDF to PDF document. 

**Parameters**: 

  * **xfdf** XFDF format string, a xml string include encoding header.


**Return**: true or false.

### function GetRootOutline

```cpp
PDFOutline ^ GetRootOutline()
```

Get the root node of embedded PDF outline. 

**Return**: A [PDFOutline](RDDLib.pdf.PDFOutline) object represents the root of the outline

### function AddRootOutline

```cpp
Boolean AddRootOutline(
    String ^ label,
    int dest,
    float y
)
```

Add a root node to embedded PDF outline. 

**Parameters**: 

  * **label** Label of the node
  * **dest** The destination which the node points at
  * **y** 


**Return**: 

### function GetPage

```cpp
PDFPage ^ GetPage(
    int pageno
)
```

get a Page object for page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, GetPageCount()-1] 
  * **pageno** Page number of target page


**Return**: 

  * Page object or null.
  * [PDFPage](RDDLib.pdf.PDFPage) object of the PDF page


Get a [PDFPage](RDDLib.pdf.PDFPage) object with specified page number.


### function NewImage

```cpp
PDFDocImage ^ NewImage(
    WriteableBitmap ^ bitmap,
    bool has_alpha,
    bool interpolate
)
```

create an image from Bitmap object. 

**Parameters**: 

  * **bmp** Bitmap object in ARGB_8888/ARGB_4444/RGB_565 format. 
  * **has_alpha** generate alpha channel information? 


**Return**: DocImage object or null. 

### function NewImage

```cpp
PDFDocImage ^ NewImage(
    SoftwareBitmap^ bitmap,
    bool has_alpha,
    bool interpolate
)
```

Create a new [PDFDocImage]() resource with provided SoftwareBitmap. 

**Parameters**: 

  * **bitmap** The SoftwareBitmap object which will be used to create the [PDFDocImage](RDDLib.pdf.PDFDocImage) resource
  * **has_alpha** True if the [PDFDocImage](RDDLib.pdf.PDFDocImage) should has alpha value, only available the SoftwareBitmap resource has alpha property.


**Return**: The generated [PDFDocImage](RDDLib.pdf.PDFDocImage)

### function NewImage

```cpp
PDFDocImage ^ NewImage(
    WriteableBitmap^ bitmap,
    unsigned int matte,
    bool interpolate
)
```

Create a new [PDFDocImage]() resource with provided WriteableBitmap. 

**Parameters**: 

  * **bitmap** The WriteableBitmap object which will be used to create the [PDFDocImage](RDDLib.pdf.PDFDocImage) resource
  * **matte** A color which will be used to calculate the background color with alpha value


**Return**: The generated [PDFDocImage](RDDLib.pdf.PDFDocImage)

### function NewImage

```cpp
PDFDocImage ^ NewImage(
    SoftwareBitmap^ bitmap,
    unsigned int matte,
    bool interpolate
)
```

Create a new [PDFDocImage]() resource with provided SoftwareBitmap. 

**Parameters**: 

  * **bitmap** The SoftwareBitmap object which will be used to create the [PDFDocImage](RDDLib.pdf.PDFDocImage) resource
  * **matte** A color which will be used to calculate the background color with alpha value


**Return**: The generated [PDFDocImage](RDDLib.pdf.PDFDocImage)

### function NewImageJPEG

```cpp
PDFDocImage ^ NewImageJPEG(
    String ^ path,
    bool interpolate
)
```

create an image from JPEG/JPG file. 

**Parameters**: 

  * **path** path to JPEG file. 
  * **path** The path of JEPG image file


**Return**: 

  * DocImage object or null.
  * The generated [PDFDocImage](RDDLib.pdf.PDFDocImage)


Create a [PDFDocImage](RDDLib.pdf.PDFDocImage) with JEPG image file at specified path.



 supported image color space:
&ndash;GRAY
&ndash;RGB
&ndash;CMYK


### function NewImageJPX

```cpp
PDFDocImage ^ NewImageJPX(
    String ^ path,
    bool interpolate
)
```

create an image from JPX/JPEG 2k file. 

**Parameters**: 

  * **path** path to JPX file. 
  * **path** The path of JPX image file


**Return**: 

  * DocImage object or null.
  * The generated [PDFDocImage](RDDLib.pdf.PDFDocImage)


Create a [PDFDocImage](RDDLib.pdf.PDFDocImage) with JPX image file at specified path.


### function NewFontCID

```cpp
PDFDocFont ^ NewFontCID(
    String ^ name,
    int style
)
```

create a font object, used to write texts. 

**Parameters**: 

  * **name** 

 font name exists in font list.

 using Global.getFaceCount(), Global.getFaceName() to enumerate fonts. 
  * **style** 

 (style&1) means bold,

 (style&2) means Italic,

 (style&8) means embed,

 (style&16) means vertical writing, mostly used in Asia fonts. 
  * **name** The name of the font
  * **style** The font style, bold, italic, etc..


**Return**: 

  * DocFont object or null is failed.
  * Generated [PDFDocFont](RDDLib.pdf.PDFDocFont) resource


Create a [PDFDocFont](RDDLib.pdf.PDFDocFont) resource with specified font name and style.


### function NewGState

```cpp
PDFDocGState ^ NewGState()
```

create a ExtGraphicState object, used to set alpha values. 

**Return**: DocGState object or null.

Create a new PDF graphic state.


### function NewForm

```cpp
PDFDocForm ^ NewForm()
```

new a form from Document level. 

**Return**: DocForm object or null.

Create a new PDF form.


### function NewPage

```cpp
PDFPage ^ NewPage(
    int pageno,
    float w,
    float h
)
```

insert a page to Document   if pagheno >= page_count, it do same as append. 

**Parameters**: 

  * **pageno** 0 based page NO. 
  * **w** page width in PDF coordinate 
  * **h** page height in PDF coordinate 
  * **pageno** The index position of the new page
  * **w** Width of the new page
  * **h** Height of the new page


**Return**: 

  * Page object or null means failed.
  * The created [PDFPage](RDDLib.pdf.PDFPage) object


Create a new PDF page.



 otherwise, insert to pageno.


### function RemovePage

```cpp
Boolean RemovePage(
    int pageno
)
```

remove page by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. 
  * **pageno** Page number of the page which should be removed


**Return**: 

  * true or false
  * True if successed, otherwise false


Remove a page from PDF document.


### function MovePage

```cpp
Boolean MovePage(
    int srcno,
    int dstno
)
```

move the page to other position. 

**Parameters**: 

  * **srcno** page NO, move from 
  * **dstno** page NO, move to 
  * **srcno** Page number of the page which should be moved
  * **dstno** new index position which the page will be moved to


**Return**: 

  * true or false
  * True if successed, otherwise false


Mode a page to a new index position.


### function ImportStart

```cpp
PDFImportCtx ^ ImportStart(
    PDFDoc ^ src
)
```

Start import operations, import page from src   you shall maintenance the source Document object until all pages are imported and ImportContext.Destroy() invoked. 

**Parameters**: 

  * **src** source Document object that opened. 
  * **src** PDF document which is source to import


**Return**: 

  * a context object used in ImportPage.
  * A PDF import context which is responsible for executing the importing operation


Start importing from another PDF document.


### function GetEFDesc

```cpp
inline String ^ GetEFDesc(
    int index
)
```

get Description of embed file. 

**Parameters**: 

  * **index** range in [0, GetEmbedFilesCount()) 


**Return**: Description of embed file 

### function GetEFName

```cpp
inline String ^ GetEFName(
    int index
)
```

get name of embed file. 

**Parameters**: 

  * **index** range in [0, GetEmbedFilesCount()) 


**Return**: name of embed file 

### function GetEFData

```cpp
inline bool GetEFData(
    int index,
    String ^ path
)
```

get embed file data, and save to save_path 

**Parameters**: 

  * **index** range in [0, GetEmbedFilesCount()) 
  * **path** absolute path to save embed file. 


**Return**: true or false. 

### function DelEFData

```cpp
inline bool DelEFData(
    int index
)
```

delete embed file. 

**Parameters**: 

  * **index** range in [0, GetEmbedFilesCount()) 


**Return**: true or false. 

### function NewEF

```cpp
inline bool NewEF(
    String ^ path
)
```

new embed file. 

**Parameters**: 

  * **path** absolute path to the file to be embed. 


**Return**: true or false. 

### function GetJS

```cpp
inline String ^ GetJS(
    int index
)
```

get javascript. 

**Parameters**: 

  * **index** range in [0, GetJSCount()) 


**Return**: javascript string 

### function GetJSName

```cpp
inline String ^ GetJSName(
    int index
)
```

get name of javascript. 

**Parameters**: 

  * **index** range in [0, GetJSCount())g 


**Return**: name of javascript 

### function NewTagGroup

```cpp
inline PDFDocTag ^ NewTagGroup(
    PDFDocTag^ parent,
    String^ stag
)
```

create group tag. 

**Parameters**: 

  * **parent** parent group. if it is null, the created tag is top level tag. 
  * **tag** predefined tag name, defined in PDF-Reference-1.7, chapter 10.7.3, TABLE 10.20, except "Document" tag. 


**Return**: group tag object relate to Document object, and the block tag relate to page object. 



 NOTICE:"Document" is auto created by native library. 


### function Advance_GetObj

```cpp
inline PDFObj ^ Advance_GetObj(
    PDFRef ref
)
```

Get [PDFObj](RDDLib.pdf.PDFObj) with reference. 

**Parameters**: 

  * **ref** Reference to target [PDFObj](RDDLib.pdf.PDFObj)


**Return**: A [PDFObj](RDDLib.pdf.PDFObj) object if found

### function Advance_GetRef

```cpp
inline PDFRef Advance_GetRef()
```

Get reference of current [PDFObj](RDDLib.pdf.PDFObj). 

**Return**: Reference of current [PDFObj](RDDLib.pdf.PDFObj)

### function Advance_NewIndirect

```cpp
inline PDFRef Advance_NewIndirect()
```

Advanced function to create an empty indirect object to edit. 

**Return**: Reference to created object

This method require premium license.


### function Advance_NewIndirectAndCopy

```cpp
inline PDFRef Advance_NewIndirectAndCopy(
    PDFObj ^ obj
)
```

Advanced function to create an indirect object, and then copy source object to this indirect object. 

**Parameters**: 

  * **obj** Source object to be copied


**Return**: Reference to created object

This method require premium license.


### function Advance_Reload

```cpp
inline void Advance_Reload()
```

Advanced function to reload document objects. 

### function Advance_NewFlateStream

```cpp
inline PDFRef Advance_NewFlateStream(
    const Array< BYTE > ^ src
)
```

Advanced function to create a stream using zflate compression(zlib). 

**Parameters**: 

  * **src** The source data to create the stream


**Return**: Reference to created object

Stream byte contents can't modified, once created. The byte contents shall auto compress and encrypt by native library. This method must be invoked after invoking Document.SetCache().


### function Advance_NewRawStream

```cpp
inline PDFRef Advance_NewRawStream(
    const Array< BYTE > ^ src
)
```


### function VerifySign

```cpp
int VerifySign(
    PDFSign ^ sign
)
```

verify the signature

**Parameters**: 

  * **sign** signature object from PDFAnnot.GetSign() 
  * **sign** PDF signature which will be verified


**Return**: 

  * 0 if verify OK, others are error.
  * 0 if the signature is correct.


Verify if a PDF signature is correct.


### function HtmlExportStart

```cpp
inline PDFHtmlExporter ^ HtmlExportStart(
    String ^ path
)
```


### function SetOpenFlag

```cpp
static inline void SetOpenFlag(
    int flag
)
```


## Public Property Documentation

### property LinearizedStatus

```cpp
int LinearizedStatus;
```

linearizied status. 

0: linearized header not loaded or no linearized header.(if setOpenFlag(0); cause always return 0)

 1: there is linearized header, but linearized entry checked as failed.

 2: there is linearized header, linearized entry checked succeeded, but hint table is damaged.


1. linearized header loaded succeeded. 


### property MaxPageSize

```cpp
RDPoint MaxPageSize;
```

max width and max height of all pages. 

### property Handler

```cpp
unsigned long long Handler;
```


### property PageCount

```cpp
int PageCount;
```

pages count. 

### property Permission

```cpp
int Permission;
```

permission of PDF, this value defined in PDF reference 1.7   mostly, it means the permission from encryption. 



 bit 1-2 reserved

 bit 3(0x4) print

 bit 4(0x8) modify

 bit 5(0x10) extract text or image

 others: see PDF reference 


### property XMP

```cpp
String^ XMP;
```


### property Perm

```cpp
int Perm;
```

permission of PDF, this value defined in "Perm" entry in Catalog object. 



 mostly, it means the permission from signature.

 0 means not defined

 1 means can't modify

 2 means can modify some form fields

 3 means can do any modify


### property EFCount

```cpp
int EFCount;
```

embed files count, for document level. 

### property JSCount

```cpp
int JSCount;
```

java script count, for document level. 

### property CanSave

```cpp
Boolean CanSave;
```

check if document can be modified or saved. 

### property IsEncrypted

```cpp
Boolean IsEncrypted;
```

check if document is encrypted. 

### property IsOpened

```cpp
Boolean IsOpened;
```

check if opened. 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100