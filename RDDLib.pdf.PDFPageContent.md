---
title: RDDLib.pdf.PDFPageContent

---

# RDDLib::pdf::PDFPageContent






`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFPageContent](RDDLib.pdf.PDFPageContent#function-pdfpagecontent)**() |
| void | **[GSSave](RDDLib.pdf.PDFPageContent#function-gssave)**()<br>PDF operator: gs_save, save current GraphicState.  |
| void | **[GSRestore](RDDLib.pdf.PDFPageContent#function-gsrestore)**()<br>PDF operator: gs_restore, restore GraphicState.  |
| void | **[GSSet](RDDLib.pdf.PDFPageContent#function-gsset)**([PDFResGState](RDDLib.pdf.PDFResGState) ^ gs)<br>PDF operator: set ExtGraphicState.  |
| void | **[GSSetMatrix](RDDLib.pdf.PDFPageContent#function-gssetmatrix)**([RDMatrix](RDDLib.comm.RDMatrix)^ mat)<br>PDF operator: set matrix.  |
| void | **[TextBegin](RDDLib.pdf.PDFPageContent#function-textbegin)**()<br>PDF operator: begin text and set text position to (0,0).  |
| void | **[TextEnd](RDDLib.pdf.PDFPageContent#function-textend)**()<br>PDF operator: text end.  |
| void | **[DrawImage](RDDLib.pdf.PDFPageContent#function-drawimage)**([PDFResImage](RDDLib.pdf.PDFResImage) ^ img)<br>PDF operator: show image.  |
| void | **[DrawForm](RDDLib.pdf.PDFPageContent#function-drawform)**([PDFResForm](RDDLib.pdf.PDFResForm) ^ form)<br>PDF operator: show form.  |
| void | **[DrawText](RDDLib.pdf.PDFPageContent#function-drawtext)**(String ^ text)<br>show text  |
| int | **[DrawText](RDDLib.pdf.PDFPageContent#function-drawtext)**(String^ text, int align, float width)<br>show text with special width  |
| [PDFTextRet](RDDLib.pdf.PDFTextRet) | **[DrawText](RDDLib.pdf.PDFPageContent#function-drawtext)**(String^ text, int align, float width, int max_lines)<br>show text with special width  |
| [RDPoint](RDDLib.comm.RDPoint) | **[GetTextSize](RDDLib.pdf.PDFPageContent#function-gettextsize)**(String ^ text, [PDFResFont](RDDLib.pdf.PDFResFont) ^ pfont, float width, float height, float char_space, float word_space) |
| void | **[StrokePath](RDDLib.pdf.PDFPageContent#function-strokepath)**([RDPath](RDDLib.comm.RDPath) ^ path)<br>stroke path.  |
| void | **[FillPath](RDDLib.pdf.PDFPageContent#function-fillpath)**([RDPath](RDDLib.comm.RDPath) ^ path, Boolean winding)<br>stroke path.  |
| void | **[ClipPath](RDDLib.pdf.PDFPageContent#function-clippath)**([RDPath](RDDLib.comm.RDPath) ^ path, Boolean winding)<br>set the path as clip path.  |
| void | **[SetFillColor](RDDLib.pdf.PDFPageContent#function-setfillcolor)**(unsigned int color)<br>PDF operator: set fill and other operations color.  |
| void | **[SetStrokeColor](RDDLib.pdf.PDFPageContent#function-setstrokecolor)**(unsigned int color)<br>PDF operator: set stroke color.  |
| void | **[SetStrokeCap](RDDLib.pdf.PDFPageContent#function-setstrokecap)**(int cap)<br>PDF operator: set line cap.  |
| void | **[SetStrokeJoin](RDDLib.pdf.PDFPageContent#function-setstrokejoin)**(int join)<br>PDF operator: set line join.  |
| void | **[SetStrokeWidth](RDDLib.pdf.PDFPageContent#function-setstrokewidth)**(float w)<br>PDF operator: set line width.  |
| void | **[SetStrokeMiter](RDDLib.pdf.PDFPageContent#function-setstrokemiter)**(float miter)<br>PDF operator: set miter limit.  |
| void | **[SetStrokeDash](RDDLib.pdf.PDFPageContent#function-setstrokedash)**(const Array< float >^ dash, float phase) |
| void | **[TextSetCharSpace](RDDLib.pdf.PDFPageContent#function-textsetcharspace)**(float space)<br>PDF operator: set char space(extra space between chars).  |
| void | **[TextSetWordSpace](RDDLib.pdf.PDFPageContent#function-textsetwordspace)**(float space)<br>PDF operator: set word space(extra space between words spit by blank char ' ' ).  |
| void | **[TextSetLeading](RDDLib.pdf.PDFPageContent#function-textsetleading)**(float leading)<br>PDF operator: set text leading, height between 2 text lines.  |
| void | **[TextSetRise](RDDLib.pdf.PDFPageContent#function-textsetrise)**(float rise)<br>PDF operator: set text rise.  |
| void | **[TextSetHScale](RDDLib.pdf.PDFPageContent#function-textsethscale)**(int scale)<br>PDF operator: set horizon scale for chars.  |
| void | **[TextNextLine](RDDLib.pdf.PDFPageContent#function-textnextline)**()<br>PDF operator: new a text line.  |
| void | **[TextMove](RDDLib.pdf.PDFPageContent#function-textmove)**(float x, float y)<br>PDF operator: move text position relative to previous line.  |
| void | **[TextSetFont](RDDLib.pdf.PDFPageContent#function-textsetfont)**([PDFResFont](RDDLib.pdf.PDFResFont) ^ font, float size)<br>set text font  |
| void | **[TextSetRenderMode](RDDLib.pdf.PDFPageContent#function-textsetrendermode)**(int mode)<br>PDF operator: set text render mode.  |
| void | **[TagStart](RDDLib.pdf.PDFPageContent#function-tagstart)**([PDFPageTag](RDDLib.pdf.PDFPageTag)^ tag)<br>start a tag, this function shall pair with [TagEnd()]().  |
| void | **[TagEnd](RDDLib.pdf.PDFPageContent#function-tagend)**()<br>end a tag, this function shall pair with TagBlockStart();  |

## Public Functions Documentation

### function PDFPageContent

```cpp
inline PDFPageContent()
```


### function GSSave

```cpp
inline void GSSave()
```

PDF operator: gs_save, save current GraphicState. 

### function GSRestore

```cpp
inline void GSRestore()
```

PDF operator: gs_restore, restore GraphicState. 

### function GSSet

```cpp
inline void GSSet(
    PDFResGState ^ gs
)
```

PDF operator: set ExtGraphicState. 

**Parameters**: 

  * **gs** [PDFResGState](RDDLib.pdf.PDFResGState) object created by [PDFPage.AddResGState()](RDDLib.pdf.PDFPage#function-addresgstate) or [PDFDocForm.AddResGState()](RDDLib.pdf.PDFDocForm#function-addresgstate)


### function GSSetMatrix

```cpp
inline void GSSetMatrix(
    RDMatrix^ mat
)
```

PDF operator: set matrix. 

**Parameters**: 

  * **mat** Matrix object 


(concat matrix operator) 


### function TextBegin

```cpp
inline void TextBegin()
```

PDF operator: begin text and set text position to (0,0). 

### function TextEnd

```cpp
inline void TextEnd()
```

PDF operator: text end. 

### function DrawImage

```cpp
inline void DrawImage(
    PDFResImage ^ img
)
```

PDF operator: show image. 

**Parameters**: 

  * **image** image object created by [PDFPage.AddResImage()](RDDLib.pdf.PDFPage#function-addresimage) or [PDFDocForm.AddResImage()](RDDLib.pdf.PDFDocForm#function-addresimage)


### function DrawForm

```cpp
inline void DrawForm(
    PDFResForm ^ form
)
```

PDF operator: show form. 

**Parameters**: 

  * **frm** Form object created by [PDFPage.AddResForm()](RDDLib.pdf.PDFPage#function-addresform) or [PDFDocForm.AddResForm()](RDDLib.pdf.PDFDocForm#function-addresform)


### function DrawText

```cpp
inline void DrawText(
    String ^ text
)
```

show text 

**Parameters**: 

  * **text** text to show, '\r' or '

' in string start a new line. 


### function DrawText

```cpp
inline int DrawText(
    String^ text,
    int align,
    float width
)
```

show text with special width 

**Parameters**: 

  * **text** text to show. 
  * **align** 0:left, 1: middle, 2:right 
  * **width** bounding width to draw text 


**Return**: line count of this text drawing. 

### function DrawText

```cpp
inline PDFTextRet DrawText(
    String^ text,
    int align,
    float width,
    int max_lines
)
```

show text with special width 

**Parameters**: 

  * **text** text to show. 
  * **align** 0:left, 1: middle, 2:right 
  * **width** bounding width to draw text 
  * **max_lines** max line count will be drawn 


**Return**: [PDFTextRet](RDDLib.pdf.PDFTextRet) value struct. 

### function GetTextSize

```cpp
inline RDPoint GetTextSize(
    String ^ text,
    PDFResFont ^ pfont,
    float width,
    float height,
    float char_space,
    float word_space
)
```


### function StrokePath

```cpp
inline void StrokePath(
    RDPath ^ path
)
```

stroke path. 

**Parameters**: 

  * **path** [RDPath](RDDLib.comm.RDPath) object 


### function FillPath

```cpp
inline void FillPath(
    RDPath ^ path,
    Boolean winding
)
```

stroke path. 

**Parameters**: 

  * **path** [RDPath](RDDLib.comm.RDPath) object 
  * **winding** winding fill rules? 


### function ClipPath

```cpp
inline void ClipPath(
    RDPath ^ path,
    Boolean winding
)
```

set the path as clip path. 

**Parameters**: 

  * **path** [RDPath](RDDLib.comm.RDPath) object 
  * **winding** winding fill rule? 


### function SetFillColor

```cpp
inline void SetFillColor(
    unsigned int color
)
```

PDF operator: set fill and other operations color. 

**Parameters**: 

  * **color** formatted as 0xRRGGBB, no alpha channel. alpha value shall set by ExtGraphicState(ResGState). 


### function SetStrokeColor

```cpp
inline void SetStrokeColor(
    unsigned int color
)
```

PDF operator: set stroke color. 

**Parameters**: 

  * **color** formatted as 0xRRGGBB, no alpha channel. alpha value shall set by ExtGraphicState(ResGState). 


### function SetStrokeCap

```cpp
inline void SetStrokeCap(
    int cap
)
```

PDF operator: set line cap. 

**Parameters**: 

  * **cap** 0:butt, 1:round: 2:square 


### function SetStrokeJoin

```cpp
inline void SetStrokeJoin(
    int join
)
```

PDF operator: set line join. 

**Parameters**: 

  * **join** 0:miter, 1:round, 2:bevel 


### function SetStrokeWidth

```cpp
inline void SetStrokeWidth(
    float w
)
```

PDF operator: set line width. 

**Parameters**: 

  * **w** line width in PDF coordinate 


### function SetStrokeMiter

```cpp
inline void SetStrokeMiter(
    float miter
)
```

PDF operator: set miter limit. 

**Parameters**: 

  * **miter** miter limit. 


### function SetStrokeDash

```cpp
inline void SetStrokeDash(
    const Array< float >^ dash,
    float phase
)
```


### function TextSetCharSpace

```cpp
inline void TextSetCharSpace(
    float space
)
```

PDF operator: set char space(extra space between chars). 

**Parameters**: 

  * **space** char space 


### function TextSetWordSpace

```cpp
inline void TextSetWordSpace(
    float space
)
```

PDF operator: set word space(extra space between words spit by blank char ' ' ). 

**Parameters**: 

  * **space** word space. 


### function TextSetLeading

```cpp
inline void TextSetLeading(
    float leading
)
```

PDF operator: set text leading, height between 2 text lines. 

**Parameters**: 

  * **leading** leading in PDF coordinate 


### function TextSetRise

```cpp
inline void TextSetRise(
    float rise
)
```

PDF operator: set text rise. 

**Parameters**: 

  * **rise** 


### function TextSetHScale

```cpp
inline void TextSetHScale(
    int scale
)
```

PDF operator: set horizon scale for chars. 

**Parameters**: 

  * **scale** 100 means scale value 1.0f 


### function TextNextLine

```cpp
inline void TextNextLine()
```

PDF operator: new a text line. 

### function TextMove

```cpp
inline void TextMove(
    float x,
    float y
)
```

PDF operator: move text position relative to previous line. 

**Parameters**: 

  * **x** in PDF coordinate add to previous line position 
  * **y** in PDF coordinate add to previous line position 


### function TextSetFont

```cpp
inline void TextSetFont(
    PDFResFont ^ font,
    float size
)
```

set text font 

**Parameters**: 

  * **font** ResFont object created by [PDFPage.AddResFont()](RDDLib.pdf.PDFPage#function-addresfont) or [PDFDocForm.AddResFont()](RDDLib.pdf.PDFDocForm#function-addresfont)
  * **size** text size in PDF coordinate. 


### function TextSetRenderMode

```cpp
inline void TextSetRenderMode(
    int mode
)
```

PDF operator: set text render mode. 

**Parameters**: 

  * **mode** 

 0: filling

 1: stroke

 2: fill and stroke

 3: do nothing

 4: fill and set clip path

 5: stroke and set clip path

 6: fill/stroke/clip

 7: set clip path. 


### function TagStart

```cpp
inline void TagStart(
    PDFPageTag^ tag
)
```

start a tag, this function shall pair with [TagEnd()](). 

**Parameters**: 

  * **blk** block tag return from Page.NewTagBlock(); 


### function TagEnd

```cpp
inline void TagEnd()
```

end a tag, this function shall pair with TagBlockStart(); 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100