---
title: RDDLib.pdf.PDFDocForm

---

# RDDLib::pdf::PDFDocForm






`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [PDFResForm](RDDLib.pdf.PDFResForm) ^ | **[AddResForm](RDDLib.pdf.PDFDocForm#function-addresform)**(PDFDocForm ^ sub)<br>add sub-form as resource of form.  |
| [PDFResFont](RDDLib.pdf.PDFResFont) ^ | **[AddResFont](RDDLib.pdf.PDFDocForm#function-addresfont)**([PDFDocFont](RDDLib.pdf.PDFDocFont) ^ font)<br>add font as resource of form.  |
| [PDFResGState](RDDLib.pdf.PDFResGState) ^ | **[AddResGState](RDDLib.pdf.PDFDocForm#function-addresgstate)**([PDFDocGState](RDDLib.pdf.PDFDocGState) ^ gs)<br>add Graphic State as resource of form.  |
| [PDFResImage](RDDLib.pdf.PDFResImage) ^ | **[AddResImage](RDDLib.pdf.PDFDocForm#function-addresimage)**([PDFDocImage](RDDLib.pdf.PDFDocImage) ^ img)<br>add image as resource of form.  |
| void | **[SetContent](RDDLib.pdf.PDFDocForm#function-setcontent)**([PDFPageContent](RDDLib.pdf.PDFPageContent) ^ content, float x, float y, float w, float h)<br>set content of form, need a box defined in form.  |
| void | **[SetTransparency](RDDLib.pdf.PDFDocForm#function-settransparency)**(bool isolate, bool knockout)<br>set this form as transparency.  |

## Public Functions Documentation

### function AddResForm

```cpp
PDFResForm ^ AddResForm(
    PDFDocForm ^ sub
)
```

add sub-form as resource of form. 

**Parameters**: 

  * **dform** returned by [PDFDoc.NewForm()](RDDLib.pdf.PDFDoc#function-newform)
  * **sub** The [PDFDocForm](RDDLib.pdf.PDFDocForm) to add


**Return**: 

  * resource handle
  * Generated PDFPageForm object


Add a [PDFDocForm](RDDLib.pdf.PDFDocForm) resource to document form, and generate a PDFPageForm base on it.


### function AddResFont

```cpp
PDFResFont ^ AddResFont(
    PDFDocFont ^ font
)
```

add font as resource of form. 

**Parameters**: 

  * **dfont** returned by [PDFDoc.NewFontCID()](RDDLib.pdf.PDFDoc#function-newfontcid)
  * **font** The font resource to add


**Return**: 

  * resource handle
  * Generated PDFPageFont object


Add a font resource to document form, and generate a PDFPageFont base on it.


### function AddResGState

```cpp
PDFResGState ^ AddResGState(
    PDFDocGState ^ gs
)
```

add Graphic State as resource of form. 

**Parameters**: 

  * **dgs** returned by [PDFDoc.NewGState()](RDDLib.pdf.PDFDoc#function-newgstate)
  * **font** The graphic state to add


**Return**: 

  * resource handle
  * Generated PDFPageGState object


Add a graphic state to document form, and generate a PDFPageGState base on it.


### function AddResImage

```cpp
PDFResImage ^ AddResImage(
    PDFDocImage ^ img
)
```

add image as resource of form. 

**Parameters**: 

  * **dimg** returned by PDFDoc.NewImageXXX() 
  * **font** The image resource to add


**Return**: 

  * resource handle
  * Generated PDFPageImage object


Add a image resource to document form, and generate a PDFPageImage base on it.


### function SetContent

```cpp
void SetContent(
    PDFPageContent ^ content,
    float x,
    float y,
    float w,
    float h
)
```

set content of form, need a box defined in form. 

**Parameters**: 

  * **content** [PDFPageContent](RDDLib.pdf.PDFPageContent) object. 
  * **x** x of form's box 
  * **y** y of form's box 
  * **w** width of form's box 
  * **h** height of form's box
  * **content** The [PDFPageContent](RDDLib.pdf.PDFPageContent) to add
  * **x** The x coordinate ofthe top left point to add the content
  * **y** The y coordinate ofthe top left point to add the content
  * **w** The width of the content
  * **h** The height of the content


Add a [PDFPageContent](RDDLib.pdf.PDFPageContent) to document form.



 the box define edge of form area, which [PDFPageContent](RDDLib.pdf.PDFPageContent) object includes. 


### function SetTransparency

```cpp
inline void SetTransparency(
    bool isolate,
    bool knockout
)
```

set this form as transparency. 

**Parameters**: 

  * **isolate** set to isolate, mostly are false. 
  * **knockout** set to knockout, mostly are false. 


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100