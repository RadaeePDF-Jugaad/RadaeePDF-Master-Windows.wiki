---
title: RDDLib.pdf.PDFDocGState
summary: class to record handle value of graphic status object. 

---

# RDDLib::pdf::PDFDocGState



class to record handle value of graphic status object. 


`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[SetFillAlpha](RDDLib.pdf.PDFDocGState#function-setfillalpha)**(int alpha)<br>set alpha value for fill and other non-stroke operation  |
| void | **[SetStrokeAlpha](RDDLib.pdf.PDFDocGState#function-setstrokealpha)**(int alpha)<br>set alpha value for stroke operation  |
| void | **[SetStrokeDash](RDDLib.pdf.PDFDocGState#function-setstrokedash)**(const Array< float > ^ dash, float phase)<br>set dash for stroke operation.  |
| void | **[SetBlendMode](RDDLib.pdf.PDFDocGState#function-setblendmode)**(int bmode)<br>set blend mode to graphic state.  |

## Public Functions Documentation

### function SetFillAlpha

```cpp
inline void SetFillAlpha(
    int alpha
)
```

set alpha value for fill and other non-stroke operation 

**Parameters**: 

  * **alpha** range: [0, 255] 


**Return**: true or false 

### function SetStrokeAlpha

```cpp
inline void SetStrokeAlpha(
    int alpha
)
```

set alpha value for stroke operation 

**Parameters**: 

  * **alpha** range: [0, 255] 


**Return**: true or false 

### function SetStrokeDash

```cpp
inline void SetStrokeDash(
    const Array< float > ^ dash,
    float phase
)
```

set dash for stroke operation. 

**Parameters**: 

  * **dash** dash arra, if null, means set to solid. 
  * **phase** phase value, mostly, it is 0. 


**Return**: true or false. eaxmple:

 [2, 1], 0 means 2 on, 1 off, 2 on, 1 off, 

 [2, 1], 0.5 means 1.5 on, 1 off, 2 on 1 off, 

 for more details, plz see PDF-Reference 1.7 (4.3.2) Line Dash Pattern.

### function SetBlendMode

```cpp
inline void SetBlendMode(
    int bmode
)
```

set blend mode to graphic state. 

**Parameters**: 

  * **bmode** 2:Multipy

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


**Return**: true or false. 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100