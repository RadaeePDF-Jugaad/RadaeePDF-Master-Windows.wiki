---
title: RDDLib.pdf.PDFAnnot

---

# RDDLib::pdf::PDFAnnot






`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| String ^ | **[GetFieldJS](RDDLib.pdf.PDFAnnot#function-getfieldjs)**(int idx)<br>get jsvascript action of fields.  |
| Boolean | **[MoveToPage](RDDLib.pdf.PDFAnnot#function-movetopage)**(PDFPage ^ page, [RDRect](RDDLib.comm.RDRect) rect)<br>move annotation to another page.  |
| Boolean | **[RemoveFromPage](RDDLib.pdf.PDFAnnot#function-removefrompage)**()<br>remove annotation.  |
| Boolean | **[FlateFromPage](RDDLib.pdf.PDFAnnot#function-flatefrompage)**()<br>remove this annotation, and display as normal content in page.  |
| Boolean | **[RenderToBmp](RDDLib.pdf.PDFAnnot#function-rendertobmp)**([RDBmp](RDDLib.comm.RDBmp) ^ bmp)<br>render page to Bitmap object directly.  |
| String ^ | **[GetMovieName](RDDLib.pdf.PDFAnnot#function-getmoviename)**()<br>Get annotation's movie name.  |
| Boolean | **[GetMovieData](RDDLib.pdf.PDFAnnot#function-getmoviedata)**(String ^ save_path)<br>Get annotation's movie data, and save to file.  |
| String ^ | **[Get3DName](RDDLib.pdf.PDFAnnot#function-get3dname)**()<br>Get annotation's 3D component name.  |
| Boolean | **[Get3DData](RDDLib.pdf.PDFAnnot#function-get3ddata)**(String ^ save_path)<br>Get annotation's 3D component data, and save to file.  |
| String ^ | **[GetAttachmentName](RDDLib.pdf.PDFAnnot#function-getattachmentname)**()<br>Get annotation's attachment name.  |
| Boolean | **[GetAttachmentData](RDDLib.pdf.PDFAnnot#function-getattachmentdata)**(String ^ save_path)<br>Get annotation's attachment data, and save to file.  |
| String ^ | **[GetRenditionName](RDDLib.pdf.PDFAnnot#function-getrenditionname)**()<br>Get annotation's rendition name.  |
| Boolean | **[GetRenditionData](RDDLib.pdf.PDFAnnot#function-getrenditiondata)**(String^ save_path)<br>Get annotation's rendition data, and save to file.  |
| String ^ | **[GetSoundName](RDDLib.pdf.PDFAnnot#function-getsoundname)**()<br>Get annotation's sound name.  |
| Array< int > ^ | **[GetSoundData](RDDLib.pdf.PDFAnnot#function-getsounddata)**(String ^ save_path)<br>Get annotation's sound data, and save to file.  |
| int | **[GetRichMediaItemType](RDDLib.pdf.PDFAnnot#function-getrichmediaitemtype)**(int idx)<br>get content type of an item of RichMedia annotation.  |
| String ^ | **[GetRichMediaItemAsset](RDDLib.pdf.PDFAnnot#function-getrichmediaitemasset)**(int idx)<br>get asset name of content of an item of RichMedia annotation.  |
| String ^ | **[GetRichMediaItemPara](RDDLib.pdf.PDFAnnot#function-getrichmediaitempara)**(int idx)<br>get parameters of an item of RichMedia annotation.  |
| String ^ | **[GetRichMediaItemSource](RDDLib.pdf.PDFAnnot#function-getrichmediaitemsource)**(int idx)<br>get source of an item of RichMedia annotation.  |
| Boolean | **[GetRichMediaItemSourceData](RDDLib.pdf.PDFAnnot#function-getrichmediaitemsourcedata)**(int idx, String ^ save_path)<br>save source of an item of RichMedia annotation to a file.  |
| Boolean | **[GetRichMediaData](RDDLib.pdf.PDFAnnot#function-getrichmediadata)**(String ^ name, String ^ save_path)<br>save an asset to a file.  |
| PDFAnnot ^ | **[GetReply](RDDLib.pdf.PDFAnnot#function-getreply)**(int idx) |
| bool | **[SetEditFont](RDDLib.pdf.PDFAnnot#function-seteditfont)**([PDFDocFont](RDDLib.pdf.PDFDocFont) ^ font)<br>set font of edittext.  |
| int | **[SignField](RDDLib.pdf.PDFAnnot#function-signfield)**([PDFDocForm](RDDLib.pdf.PDFDocForm) ^ form, String ^ cert_file, String ^ pswd, String ^ name, String ^ reason, String ^ location, String ^ contact)<br>sign the empty field and save the PDF file.  |
| String ^ | **[GetComboItem](RDDLib.pdf.PDFAnnot#function-getcomboitem)**(int item)<br>Get export value of combo-box item.  |
| String ^ | **[GetListItem](RDDLib.pdf.PDFAnnot#function-getlistitem)**(int item)<br>Get an item of list-box.  |
| int | **[GetCheckStatus](RDDLib.pdf.PDFAnnot#function-getcheckstatus)**()<br>status of check-box and radio-box.  |
| Boolean | **[SetCheckValue](RDDLib.pdf.PDFAnnot#function-setcheckvalue)**(Boolean check)<br>set value to check-box.  |
| Boolean | **[SetRadio](RDDLib.pdf.PDFAnnot#function-setradio)**()<br>check the radio-box and clear others in radio group.  |
| Boolean | **[IsResetButton](RDDLib.pdf.PDFAnnot#function-isresetbutton)**()<br>Check if the annotation is a reset button.  |
| Boolean | **[DoReset](RDDLib.pdf.PDFAnnot#function-doreset)**()<br>Do annotation reset.  |
| [PDFRef](RDDLib.pdf.PDFRef) | **[Advance_GetRef](RDDLib.pdf.PDFAnnot#function-advance-getref)**()<br>Get advanced annotation reference.  |
| void | **[Advance_Reload](RDDLib.pdf.PDFAnnot#function-advance-reload)**()<br>Advanced function to reload page object, after advanced methods update Page object data.  |
| Array< BYTE > ^ | **[Export](RDDLib.pdf.PDFAnnot#function-export)**()<br>export data from annotation.  |
| [RDPoint](RDDLib.comm.RDPoint) | **[GetLinePoint](RDDLib.pdf.PDFAnnot#function-getlinepoint)**(int index)<br>Get point from line annotation.  |
| bool | **[SetLinePoint](RDDLib.pdf.PDFAnnot#function-setlinepoint)**(float x1, float y1, float x2, float y2)<br>Set the start and end point of a line annotation.  |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| int | **[Type](RDDLib.pdf.PDFAnnot#property-type)** <br>annotation type.  |
| int | **[FieldType](RDDLib.pdf.PDFAnnot#property-fieldtype)** <br>get annotation field type in acroForm.  |
| String^ | **[FieldName](RDDLib.pdf.PDFAnnot#property-fieldname)** <br>get name of the annotation without NO.  |
| String^ | **[FieldNameWithNO](RDDLib.pdf.PDFAnnot#property-fieldnamewithno)** <br>get name of the annotation.  |
| String^ | **[FieldFullName](RDDLib.pdf.PDFAnnot#property-fieldfullname)** <br>get name of the annotation.  |
| String^ | **[FieldFullName2](RDDLib.pdf.PDFAnnot#property-fieldfullname2)** <br>get full name of the annotation with more details.  |
| Boolean | **[Locked](RDDLib.pdf.PDFAnnot#property-locked)** <br>is position and size of the annotation locked? |
| Boolean | **[LockedContent](RDDLib.pdf.PDFAnnot#property-lockedcontent)** <br>is texts of the annotation locked? |
| Boolean | **[Hide](RDDLib.pdf.PDFAnnot#property-hide)** <br>is the annotation hide.  |
| Boolean | **[ReadOnly](RDDLib.pdf.PDFAnnot#property-readonly)** <br>is the annotation readonly.  |
| [RDRect](RDDLib.comm.RDRect) | **[Rect](RDDLib.pdf.PDFAnnot#property-rect)** <br>annotation's box rectangle.  |
| int | **[FillColor](RDDLib.pdf.PDFAnnot#property-fillcolor)** <br>fill color of square/circle/highlight/line/ploygon/polyline/sticky text/free text/text field annotation.  |
| int | **[StrokeColor](RDDLib.pdf.PDFAnnot#property-strokecolor)** <br>stroke color of square/circle/ink/line/underline/Squiggly/strikeout/ploygon/polyline/free text/text field annotation.  |
| float | **[StrokeWidth](RDDLib.pdf.PDFAnnot#property-strokewidth)** <br>stroke width of square/circle/ink/line/ploygon/polyline/free text/text field annotation.  |
| [RDPath](RDDLib.comm.RDPath)^ | **[InkPath](RDDLib.pdf.PDFAnnot#property-inkpath)** <br>[RDPath]() object from Ink annotation.  |
| [RDPath](RDDLib.comm.RDPath)^ | **[PolygonPath](RDDLib.pdf.PDFAnnot#property-polygonpath)** <br>[RDPath]() object from Polygon annotation.  |
| [RDPath](RDDLib.comm.RDPath)^ | **[PolylinePath](RDDLib.pdf.PDFAnnot#property-polylinepath)** <br>[RDPath]() object from Polyline annotation.  |
| int | **[LineStyle](RDDLib.pdf.PDFAnnot#property-linestyle)** <br>get line style of line or polyline annotation.  |
| int | **[Icon](RDDLib.pdf.PDFAnnot#property-icon)** <br>icon for sticky text note/file attachment/Rubber Stamp annotation.  |
| int | **[Dest](RDDLib.pdf.PDFAnnot#property-dest)** <br>annotation's destination.  |
| String^ | **[JS](RDDLib.pdf.PDFAnnot#property-js)** <br>annotation's java-script string.  |
| bool | **[IsURI](RDDLib.pdf.PDFAnnot#property-isuri)** <br>is this annotation URI link?  |
| String^ | **[URI](RDDLib.pdf.PDFAnnot#property-uri)** <br>URI string.  |
| bool | **[IsFileLink](RDDLib.pdf.PDFAnnot#property-isfilelink)** <br>is this annotation File link?  |
| String^ | **[FileLink](RDDLib.pdf.PDFAnnot#property-filelink)** <br>Get annotation's file link string.  |
| bool | **[IsRemoteDest](RDDLib.pdf.PDFAnnot#property-isremotedest)** <br>Check if the annotation remote link annotation.  |
| String^ | **[RemoteDest](RDDLib.pdf.PDFAnnot#property-remotedest)** <br>Get annotation's remote link string.  |
| int | **[IndexInPage](RDDLib.pdf.PDFAnnot#property-indexinpage)** <br>Get index of this annotation in page.  |
| bool | **[IsMovie](RDDLib.pdf.PDFAnnot#property-ismovie)** <br>Check if this annotation is a movie annotation.  |
| bool | **[Is3D](RDDLib.pdf.PDFAnnot#property-is3d)** <br>Check if this annotation is a 3D annotation.  |
| bool | **[IsAttachment](RDDLib.pdf.PDFAnnot#property-isattachment)** <br>Check if this annotation is an attachment annotation.  |
| bool | **[IsSound](RDDLib.pdf.PDFAnnot#property-issound)** <br>Check if the annotation is a sound annotation.  |
| int | **[RichMediaItemCount](RDDLib.pdf.PDFAnnot#property-richmediaitemcount)** <br>item count of RichMedia annotation.  |
| int | **[RichMediaItemActived](RDDLib.pdf.PDFAnnot#property-richmediaitemactived)** <br>actived item of RichMedia annotation.  |
| bool | **[IsPopup](RDDLib.pdf.PDFAnnot#property-ispopup)** <br>Check if the annotation is a popup annotation.  |
| PDFAnnot^ | **[Popup](RDDLib.pdf.PDFAnnot#property-popup)** <br>Get popup Annotation associate to this annotation.  |
| Boolean | **[PopupOpen](RDDLib.pdf.PDFAnnot#property-popupopen)** <br>Check if a popup annotaion is opened.  |
| int | **[ReplyCount](RDDLib.pdf.PDFAnnot#property-replycount)**  |
| String^ | **[PopupSubject](RDDLib.pdf.PDFAnnot#property-popupsubject)** <br>Get/Set subject to a popup annotation.  |
| String^ | **[PopupText](RDDLib.pdf.PDFAnnot#property-popuptext)** <br>Get/Set content to a popup annotation.  |
| String^ | **[PopupLabel](RDDLib.pdf.PDFAnnot#property-popuplabel)** <br>/// Get/Set label to a popup annotation  |
| String^ | **[EditText](RDDLib.pdf.PDFAnnot#property-edittext)** <br>contents of edit-box.  |
| int | **[EditType](RDDLib.pdf.PDFAnnot#property-edittype)** <br>type of edit-box.  |
| [RDRect](RDDLib.comm.RDRect) | **[EditTextRect](RDDLib.pdf.PDFAnnot#property-edittextrect)** <br>position and size of edit-box.  |
| float | **[EditTextSize](RDDLib.pdf.PDFAnnot#property-edittextsize)** <br>text size of edit-box and edit field.  |
| int | **[EditTextAlign](RDDLib.pdf.PDFAnnot#property-edittextalign)** <br>text align of edit-box and edit field.  |
| unsigned int | **[EditTextColor](RDDLib.pdf.PDFAnnot#property-edittextcolor)** <br>text color of edit-box and edit field.  |
| int | **[ComboItemCount](RDDLib.pdf.PDFAnnot#property-comboitemcount)** <br>Get item count of combo-box.  |
| int | **[ComboItemSel](RDDLib.pdf.PDFAnnot#property-comboitemsel)** <br>Get/Set current selected item index of combo-box.  |
| int | **[ListItemCount](RDDLib.pdf.PDFAnnot#property-listitemcount)** <br>Get item count of list-box.  |
| Array< int >^ | **[ListItemSel](RDDLib.pdf.PDFAnnot#property-listitemsel)** <br>Get/Set the index of selected list item This method require premium license.  |
| Array< float >^ | **[StrokeDash](RDDLib.pdf.PDFAnnot#property-strokedash)** <br>stroke dash of square/circle/ink/line/ploygon/polyline/free text/text field annotation.  |
| String^ | **[SubmitTarget](RDDLib.pdf.PDFAnnot#property-submittarget)** <br>Get annotation submit target on a submit button.  |
| String^ | **[SubmitPara](RDDLib.pdf.PDFAnnot#property-submitpara)** <br>Get annotation submit parameters on a submit button.  |
| int | **[SignStatus](RDDLib.pdf.PDFAnnot#property-signstatus)** <br>Get status of signature field.  |
| [PDFSign](RDDLib.pdf.PDFSign)^ | **[Sign](RDDLib.pdf.PDFAnnot#property-sign)** <br>Get [PDFSign](RDDLib.pdf.PDFSign) object embedded.  |
| [PDFObj](RDDLib.pdf.PDFObj)^ | **[SignLock](RDDLib.pdf.PDFAnnot#property-signlock)** <br>Get/Set a [PDFObj](RDDLib.pdf.PDFObj) object which is used to lock the [PDFSign](RDDLib.pdf.PDFSign) object.  |
| [PDFRef](RDDLib.pdf.PDFRef) | **[Ref](RDDLib.pdf.PDFAnnot#property-ref)** <br>Get annotation reference.  |

## Public Functions Documentation

### function GetFieldJS

```cpp
inline String ^ GetFieldJS(
    int idx
)
```

get jsvascript action of fields. 

**Parameters**: 

  * **idx** action index:

 0:'K' performed when the user types a keystroke

 1:'F' to be performed before the field is formatted to display its current value.

 2:'V' to be performed when the fields value is changed

 3:'C' to be performed to recalculate the value of this field when that of another field changes.


**Return**: javsscript of field's action



 this method require premium license. 


### function MoveToPage

```cpp
inline Boolean MoveToPage(
    PDFPage ^ page,
    RDRect rect
)
```

move annotation to another page. 

**Parameters**: 

  * **dst_page** page to move. 
  * **rect** [left, top, right, bottom] in PDF coordinate in dst_page. 


**Return**: true or false. 



 this method require professional or premium license.

 this method just like invoke Page.CopyAnnot() and Annotation.RemoveFromPage(), but, faster and less memory allocateed.

 Notice: ObjsStart or RenderXXX shall be invoked for dst_page. 


### function RemoveFromPage

```cpp
inline Boolean RemoveFromPage()
```

remove annotation. 

**Return**: true or false 



 you should render page again to display modified data in viewer.

 this method require professional or premium license 


### function FlateFromPage

```cpp
inline Boolean FlateFromPage()
```

remove this annotation, and display as normal content in page. 

**Return**: true of false. 

### function RenderToBmp

```cpp
inline Boolean RenderToBmp(
    RDBmp ^ bmp
)
```

render page to Bitmap object directly. 

**Parameters**: 

  * **bitmap** Bitmap object to render. 
  * **mat** Matrix object define scale, rotate, translate operations. 


**Return**: true or false. 

this function returned for cancelled or finished.

 before render, you need erase Bitmap object. 


### function GetMovieName

```cpp
inline String ^ GetMovieName()
```

Get annotation's movie name. 

**Return**: Name of the movie, or null

This method require professional or premium license


### function GetMovieData

```cpp
inline Boolean GetMovieData(
    String ^ save_path
)
```

Get annotation's movie data, and save to file. 

**Parameters**: 

  * **save_path** Full path name to save data.


**Return**: True if save_file created, or false.

This method require professional or premium license


### function Get3DName

```cpp
inline String ^ Get3DName()
```

Get annotation's 3D component name. 

**Return**: Name of the 3D component, or null

This method require professional or premium license


### function Get3DData

```cpp
inline Boolean Get3DData(
    String ^ save_path
)
```

Get annotation's 3D component data, and save to file. 

**Parameters**: 

  * **save_path** Full path name to save data.


**Return**: True if save_file created, or false.

This method require professional or premium license


### function GetAttachmentName

```cpp
inline String ^ GetAttachmentName()
```

Get annotation's attachment name. 

**Return**: Name of the attachment

This method require professional or premium license


### function GetAttachmentData

```cpp
inline Boolean GetAttachmentData(
    String ^ save_path
)
```

Get annotation's attachment data, and save to file. 

**Parameters**: 

  * **save_path** Full path name to save data.


**Return**: True if save_file created, or false.

This method require professional or premium license


### function GetRenditionName

```cpp
inline String ^ GetRenditionName()
```

Get annotation's rendition name. 

**Return**: Name of the rendition

This method require professional or premium license


### function GetRenditionData

```cpp
inline Boolean GetRenditionData(
    String^ save_path
)
```

Get annotation's rendition data, and save to file. 

**Parameters**: 

  * **save_path** Full path name to save data.


**Return**: True if save_file created, or false.

This method require professional or premium license


### function GetSoundName

```cpp
inline String ^ GetSoundName()
```

Get annotation's sound name. 

**Return**: Name of the sound

This method require professional or premium license


### function GetSoundData

```cpp
inline Array< int > ^ GetSoundData(
    String ^ save_path
)
```

Get annotation's sound data, and save to file. 

**Parameters**: 

  * **save_path** Full path name to save data.


**Return**: True if save_file created, or false.

This method require professional or premium license


### function GetRichMediaItemType

```cpp
inline int GetRichMediaItemType(
    int idx
)
```

get content type of an item of RichMedia annotation. 

**Parameters**: 

  * **idx** range in [0, Annot.GetRichMediaItemCount()) 


**Return**: type of item:

 -1: unknown or error.

 0: Video.

 1Sound.

 2:Flash file object.

 3:3D file object.

### function GetRichMediaItemAsset

```cpp
inline String ^ GetRichMediaItemAsset(
    int idx
)
```

get asset name of content of an item of RichMedia annotation. 

**Parameters**: 

  * **idx** range in [0, Annot.GetRichMediaItemCount()) 


**Return**: asset name, or null. example: "VideoPlayer.swf" 

### function GetRichMediaItemPara

```cpp
inline String ^ GetRichMediaItemPara(
    int idx
)
```

get parameters of an item of RichMedia annotation. 

**Parameters**: 

  * **idx** range in [0, Annot.GetRichMediaItemCount()) 


**Return**: parameter string, or null.

 example: "source=myvideo.mp4&skin=SkinOverAllNoFullNoCaption.swf&skinAutoHide=true&skinBackgroundColor=0x5F5F5F&skinBackgroundAlpha=0.75&volume=1.00" 

### function GetRichMediaItemSource

```cpp
inline String ^ GetRichMediaItemSource(
    int idx
)
```

get source of an item of RichMedia annotation. 

**Parameters**: 

  * **idx** range in [0, Annot.GetRichMediaItemCount()) 


**Return**: parameter string, or null.

 example: "source=myvideo.mp4&skin=SkinOverAllNoFullNoCaption.swf&skinAutoHide=true&skinBackgroundColor=0x5F5F5F&skinBackgroundAlpha=0.75&volume=1.00"

 the source is "source=myvideo.mp4", return string is "myvideo.mp4" 

### function GetRichMediaItemSourceData

```cpp
inline Boolean GetRichMediaItemSourceData(
    int idx,
    String ^ save_path
)
```

save source of an item of RichMedia annotation to a file. 

**Parameters**: 

  * **idx** range in [0, Annot.GetRichMediaItemCount()) 
  * **save_path** absolute path to save file, like "/sdcard/app_data/myvideo.mp4" 


**Return**: true or false. 

### function GetRichMediaData

```cpp
inline Boolean GetRichMediaData(
    String ^ name,
    String ^ save_path
)
```

save an asset to a file. 

**Parameters**: 

  * **asset** asset name in RichMedia assets list.

 example:

 GetRichMediaItemAsset(0) return player window named as "VideoPlayer.swf"

 GetRichMediaItemPara(0) return "source=myvideo.mp4&skin=SkinOverAllNoFullNoCaption.swf&skinAutoHide=true&skinBackgroundColor=0x5F5F5F&skinBackgroundAlpha=0.75&volume=1.00".

 so we has 3 assets in item[0]:

 1."VideoPlayer.swf"

 2."myvideo.mp4"

 3."SkinOverAllNoFullNoCaption.swf" 
  * **save_path** absolute path to save file, like "/sdcard/app_data/myvideo.mp4" 


**Return**: true or false. 

### function GetReply

```cpp
inline PDFAnnot ^ GetReply(
    int idx
)
```


### function SetEditFont

```cpp
inline bool SetEditFont(
    PDFDocFont ^ font
)
```

set font of edittext. 

**Parameters**: 

  * **font** DocFont object from Document.NewFontCID(). 


**Return**: true or false. 



 you should re-render page to display modified data.

 this method require premium license.


### function SignField

```cpp
inline int SignField(
    PDFDocForm ^ form,
    String ^ cert_file,
    String ^ pswd,
    String ^ name,
    String ^ reason,
    String ^ location,
    String ^ contact
)
```

sign the empty field and save the PDF file. 

**Parameters**: 

  * **form** appearance icon for signature 
  * **cert_file** a cert file like .p12 or .pfx file, DER encoded cert file. 
  * **pswd** password to open cert file. 
  * **name** signer name. 
  * **reason** sign reason will write to signature. 
  * **location** signature location will write to signature. 
  * **contact** contact info will write to signature. 


**Return**: 0 mean OK

 -1: generate parameters error.

 -2: it is not signature field, or field has already signed.

 -3: invalid annotation data.

 -4: save PDF file failed.

 -5: cert file open failed. 



 if the signature field is not empty(signed), it will return failed.

 this method require premium license. 


### function GetComboItem

```cpp
inline String ^ GetComboItem(
    int item
)
```

Get export value of combo-box item. 

**Parameters**: 

  * **item** 0 based item index. range:[0, GetAnnotComboItemCount()-1]


**Return**: null if this is not combo-box or no item with specified index, otherwise the value of the item.

This method require premium license


### function GetListItem

```cpp
inline String ^ GetListItem(
    int item
)
```

Get an item of list-box. 

**Parameters**: 

  * **item** 


**Return**: 

This method require premium license 0 based item index. range:[0, GetListItemCount()-1] 


### function GetCheckStatus

```cpp
inline int GetCheckStatus()
```

status of check-box and radio-box. 

-1 if annotation is not valid control. 0 if check-box is not checked. 1 if check-box checked. 2 if radio-box is not checked. 3 if radio-box checked. 


### function SetCheckValue

```cpp
inline Boolean SetCheckValue(
    Boolean check
)
```

set value to check-box. 

**Parameters**: 

  * **check** true or false. 


**Return**: true or false. 



 you should render page again to display modified data.

 this method require premium license 


### function SetRadio

```cpp
inline Boolean SetRadio()
```

check the radio-box and clear others in radio group. 

**Return**: true or false. 



 you should render page again to display modified data.

 this method require premium license 


### function IsResetButton

```cpp
inline Boolean IsResetButton()
```

Check if the annotation is a reset button. 

**Return**: True if it is a reset button, otherwise false

### function DoReset

```cpp
inline Boolean DoReset()
```

Do annotation reset. 

**Return**: True is successed, otherwise false

### function Advance_GetRef

```cpp
inline PDFRef Advance_GetRef()
```

Get advanced annotation reference. 

**Return**: 

### function Advance_Reload

```cpp
inline void Advance_Reload()
```

Advanced function to reload page object, after advanced methods update Page object data. 

All annotations return from Page.GetAnnot() or Page.GetAnnotFromPoint() shall not available.after this method invoked. This method require premium license. 


### function Export

```cpp
inline Array< BYTE > ^ Export()
```

export data from annotation. 

**Return**: a byte array saved annotation data. 

### function GetLinePoint

```cpp
inline RDPoint GetLinePoint(
    int index
)
```

Get point from line annotation. 

**Parameters**: 

  * **index** 0: start point, others: end point.


**Return**: The target point

This method require professional or premium license


### function SetLinePoint

```cpp
inline bool SetLinePoint(
    float x1,
    float y1,
    float x2,
    float y2
)
```

Set the start and end point of a line annotation. 

**Parameters**: 

  * **x1** x coordinate of start point
  * **y1** y coordinate of end point
  * **x2** x coordinate of start point
  * **y2** y coordinate of end point


**Return**: 

## Public Property Documentation

### property Type

```cpp
int Type;
```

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


### property FieldType

```cpp
int FieldType;
```

get annotation field type in acroForm. 

type as these values:

 0: unknown

 1: button field

 2: text field

 3: choice field

 4: signature field


### property FieldName

```cpp
String^ FieldName;
```

get name of the annotation without NO. 

a fields group with same name "field#0","field#1"got to "field". example: "EditBox1[0]". 


### property FieldNameWithNO

```cpp
String^ FieldNameWithNO;
```

get name of the annotation. 

example: "EditBox1[0]". 


### property FieldFullName

```cpp
String^ FieldFullName;
```

get name of the annotation. 

example: "Form1.EditBox1". 


### property FieldFullName2

```cpp
String^ FieldFullName2;
```

get full name of the annotation with more details. 



 example: "Form1[0].EditBox1[0]". 


### property Locked

```cpp
Boolean Locked;
```

is position and size of the annotation locked?

### property LockedContent

```cpp
Boolean LockedContent;
```

is texts of the annotation locked?

### property Hide

```cpp
Boolean Hide;
```

is the annotation hide. 

### property ReadOnly

```cpp
Boolean ReadOnly;
```

is the annotation readonly. 

### property Rect

```cpp
RDRect Rect;
```

annotation's box rectangle. 

### property FillColor

```cpp
int FillColor;
```

fill color of square/circle/highlight/line/ploygon/polyline/sticky text/free text/text field annotation. 



 color value formatted as 0xAARRGGBB, if 0 returned, means false. 


### property StrokeColor

```cpp
int StrokeColor;
```

stroke color of square/circle/ink/line/underline/Squiggly/strikeout/ploygon/polyline/free text/text field annotation. 



 color value formatted as 0xAARRGGBB, if 0 returned, means false. 


### property StrokeWidth

```cpp
float StrokeWidth;
```

stroke width of square/circle/ink/line/ploygon/polyline/free text/text field annotation. 



 for free text annotation: width of edit-box border


### property InkPath

```cpp
RDPath^ InkPath;
```

[RDPath]() object from Ink annotation. 

### property PolygonPath

```cpp
RDPath^ PolygonPath;
```

[RDPath]() object from Polygon annotation. 

### property PolylinePath

```cpp
RDPath^ PolylinePath;
```

[RDPath]() object from Polyline annotation. 

### property LineStyle

```cpp
int LineStyle;
```

get line style of line or polyline annotation. 



 (LineStyle >> 16) is style of end point, (LineStyle & 0xffff) is style of start point. both start or end style has following values:

 1:OpenArrow

 2:ClosedArrow

 3:Square

 4:Circle

 5:Butt

 6:Diamond

 7:ROpenArrow

 8:RClosedArrow

 9:Slash 


### property Icon

```cpp
int Icon;
```

icon for sticky text note/file attachment/Rubber Stamp annotation. 

**Return**: true or false. 

the value depends on annotation type. **For sticky text note:**

 0: Note

 1: Comment

 2: Key

 3: Help

 4: NewParagraph

 5: Paragraph

 6: Insert

 7: Check

 8: Circle

 9: Cross
**For file attachment:**

 0: PushPin

 1: Graph

 2: Paperclip

 3: Tag
**For Rubber Stamp:**

 0: "Draft"(default icon)

 1: "Approved"

 2: "Experimental"

 3: "NotApproved"

 4: "AsIs"

 5: "Expired"

 6: "NotForPublicRelease"

 7: "Confidential"

 8: "Final"

 9: "Sold"

 10: "Departmental"

 11: "ForComment"

 12: "TopSecret"

 13: "ForPublicRelease"

 14: "Accepted"

 15: "Rejected"

 16: "Witness"

 17: "InitialHere"

 18: "SignHere"

 19: "Void"

 20: "Completed"

 21: "PreliminaryResults"

 22: "InformationOnly"

 23: "End"


### property Dest

```cpp
int Dest;
```

annotation's destination. 

0 based page NO, or -1 if failed. 


### property JS

```cpp
String^ JS;
```

annotation's java-script string. 

### property IsURI

```cpp
bool IsURI;
```

is this annotation URI link? 

### property URI

```cpp
String^ URI;
```

URI string. 

### property IsFileLink

```cpp
bool IsFileLink;
```

is this annotation File link? 

### property FileLink

```cpp
String^ FileLink;
```

Get annotation's file link string. 

This method require professional or premium license return string of URL, or null 


### property IsRemoteDest

```cpp
bool IsRemoteDest;
```

Check if the annotation remote link annotation. 

### property RemoteDest

```cpp
String^ RemoteDest;
```

Get annotation's remote link string. 

This method require professional or premium license return string of URL, or null 


### property IndexInPage

```cpp
int IndexInPage;
```

Get index of this annotation in page. 

return 0 based index value or -1; 


### property IsMovie

```cpp
bool IsMovie;
```

Check if this annotation is a movie annotation. 

### property Is3D

```cpp
bool Is3D;
```

Check if this annotation is a 3D annotation. 

### property IsAttachment

```cpp
bool IsAttachment;
```

Check if this annotation is an attachment annotation. 

### property IsSound

```cpp
bool IsSound;
```

Check if the annotation is a sound annotation. 

### property RichMediaItemCount

```cpp
int RichMediaItemCount;
```

item count of RichMedia annotation. 



 count of items, or -1 if not RichMedia annotation, and no premium license actived. 


### property RichMediaItemActived

```cpp
int RichMediaItemActived;
```

actived item of RichMedia annotation. 



 index of actived item, or -1 if not RichMedia annotation, and no premium license actived. 


### property IsPopup

```cpp
bool IsPopup;
```

Check if the annotation is a popup annotation. 

### property Popup

```cpp
PDFAnnot^ Popup;
```

Get popup Annotation associate to this annotation. 

### property PopupOpen

```cpp
Boolean PopupOpen;
```

Check if a popup annotaion is opened. 

### property ReplyCount

```cpp
int ReplyCount;
```


### property PopupSubject

```cpp
String^ PopupSubject;
```

Get/Set subject to a popup annotation. 

### property PopupText

```cpp
String^ PopupText;
```

Get/Set content to a popup annotation. 

### property PopupLabel

```cpp
String^ PopupLabel;
```

/// Get/Set label to a popup annotation 

### property EditText

```cpp
String^ EditText;
```

contents of edit-box. 

### property EditType

```cpp
int EditType;
```

type of edit-box. 

-1: this annotation is not text-box. 1: normal single line. 2: password. 3: MultiLine edit area. 


### property EditTextRect

```cpp
RDRect EditTextRect;
```

position and size of edit-box. 



 for FreeText annotation, position of edit-box is not the position of annotation.


### property EditTextSize

```cpp
float EditTextSize;
```

text size of edit-box and edit field. 

### property EditTextAlign

```cpp
int EditTextAlign;
```

text align of edit-box and edit field. 



 0: left, 1: center, 2: right. 


### property EditTextColor

```cpp
unsigned int EditTextColor;
```

text color of edit-box and edit field. 

### property ComboItemCount

```cpp
int ComboItemCount;
```

Get item count of combo-box. 

Returns -1 if the annotation is not a combo-box. This method require premium license 


### property ComboItemSel

```cpp
int ComboItemSel;
```

Get/Set current selected item index of combo-box. 

Get() returns -1 if this is not combo-box or no item selected, otherwise the item index that selected. This method require premium license 


### property ListItemCount

```cpp
int ListItemCount;
```

Get item count of list-box. 

This method require premium license 


### property ListItemSel

```cpp
Array< int >^ ListItemSel;
```

Get/Set the index of selected list item This method require premium license. 

### property StrokeDash

```cpp
Array< float >^ StrokeDash;
```

stroke dash of square/circle/ink/line/ploygon/polyline/free text/text field annotation. 

**Parameters**: 

  * **dash** stroke dash units. 


**Return**: true or false 



 for free text or text field annotation: dash of edit-box border

 you need render page again to show modified annotation.


### property SubmitTarget

```cpp
String^ SubmitTarget;
```

Get annotation submit target on a submit button. 

This method require premium license 


### property SubmitPara

```cpp
String^ SubmitPara;
```

Get annotation submit parameters on a submit button. 

Mail mode : return whole XML string for form data. Other mode : url data likes : "para1=xxx&para2=xxx". This method require premium license 


### property SignStatus

```cpp
int SignStatus;
```

Get status of signature field. 

Returns: -1 if this is not signature field 0 if not signed. 1 if signed. This method require premium license 


### property Sign

```cpp
PDFSign^ Sign;
```

Get [PDFSign](RDDLib.pdf.PDFSign) object embedded. 

### property SignLock

```cpp
PDFObj^ SignLock;
```

Get/Set a [PDFObj](RDDLib.pdf.PDFObj) object which is used to lock the [PDFSign](RDDLib.pdf.PDFSign) object. 

### property Ref

```cpp
PDFRef Ref;
```

Get annotation reference. 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100