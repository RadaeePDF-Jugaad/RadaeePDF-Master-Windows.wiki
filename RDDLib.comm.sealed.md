---
title: RDDLib.comm.sealed

---

# RDDLib::comm::sealed






`#include <RDCom.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[SetCMapsPath](classRDDLib.comm.sealed#function-setcmapspath)**(String^ cpath, String^ upath)<br>Set paths of cmap and umap resources.  |
| Boolean | **[SetCMYKICC](classRDDLib.comm.sealed#function-setcmykicc)**(String^ path)<br>Set CMYK resource path and load it.  |
| void | **[FontFileListStart](classRDDLib.comm.sealed#function-fontfileliststart)**()<br>Start to load font files.  |
| void | **[FontFileListAdd](classRDDLib.comm.sealed#function-fontfilelistadd)**(String^ path)<br>Add specified font file into font list.  |
| void | **[FontFileListEnd](classRDDLib.comm.sealed#function-fontfilelistend)**()<br>End adding font files to font list.  |
| bool | **[FontFileMapping](classRDDLib.comm.sealed#function-fontfilemapping)**(String^ map_name, String^ name)<br>Map a font with a different font name.  |
| int | **[GetFaceCount](classRDDLib.comm.sealed#function-getfacecount)**()<br>Get available font count.  |
| String | **[GetFaceName](classRDDLib.comm.sealed#function-getfacename)**(int index)<br>Get font face name at specified index position.  |
| Boolean | **[SetDefaultFont](classRDDLib.comm.sealed#function-setdefaultfont)**(String^ collection, String^ name, Boolean fixed)<br>Set a font as default font for specified character set.  |
| void | **[LoadStdFont](classRDDLib.comm.sealed#function-loadstdfont)**(int index, String^ path)<br>Load standard font.  |
| Boolean | **[SetAnnotFont](classRDDLib.comm.sealed#function-setannotfont)**(String^ name)<br>Set font for annotations.  |
| void | **[SetAnnotTransparence](classRDDLib.comm.sealed#function-setannottransparence)**(unsigned int color)<br>Set the transparence property of annotations.  |
| String | **[GetVersion](classRDDLib.comm.sealed#function-getversion)**()<br>Get Radaee core lib version.  |
| int | **[ActiveLicense](classRDDLib.comm.sealed#function-activelicense)**(String^ serial)<br>Activate Radaee lib with specified serial.  |
| | **[RDDIB](classRDDLib.comm.sealed#function-rddib)**(int w, int h) |
| void | **[Resize](classRDDLib.comm.sealed#function-resize)**(int w, int h)<br>Resize current RDDIB object.  |
| Boolean | **[SaveJPG](classRDDLib.comm.sealed#function-savejpg)**(String^ path, int quality)<br>Save RDDIB object to a local JPEG file.  |
| void | **[Reset](classRDDLib.comm.sealed#function-reset)**(unsigned int color)<br>Reset the RDDIB content with specified color.  |
| void | **[DrawDIB](classRDDLib.comm.sealed#function-drawdib)**([RDDIB](classRDDLib.comm.sealed#function-rddib)^ src, int x, int y)<br>Draw content from another RDDIB object.  |
| | **[RDBmp](classRDDLib.comm.sealed#function-rdbmp)**(int w, int h) |
| | **[RDSoftBmp](classRDDLib.comm.sealed#function-rdsoftbmp)**(int w, int h) |
| | **[RDPath](classRDDLib.comm.sealed#function-rdpath)**() |
| void | **[MoveTo](classRDDLib.comm.sealed#function-moveto)**(float x, float y)<br>Perform a move to operation, update current postion.  |
| void | **[LineTo](classRDDLib.comm.sealed#function-lineto)**(float x, float y)<br>Perform a line to operation from current postiion to specified postion.  |
| void | **[CurveTo](classRDDLib.comm.sealed#function-curveto)**(float x1, float y1, float x2, float y2, float x3, float y3)<br>Draw a curve from start postiion to specified postion.  |
| void | **[Close](classRDDLib.comm.sealed#function-close)**()<br>Perform a line to operation from current position to the start position of the path to close it.  |
| | **[~RDPath](classRDDLib.comm.sealed#function-~rdpath)**() |
| | **[RDInk](classRDDLib.comm.sealed#function-rdink)**(float width, unsigned int color) |
| void | **[Down](classRDDLib.comm.sealed#function-down)**(float x, float y)<br>Trigger a down event for ink.  |
| void | **[Move](classRDDLib.comm.sealed#function-move)**(float x, float y)<br>Trigger a move event for ink.  |
| void | **[Up](classRDDLib.comm.sealed#function-up)**(float x, float y)<br>Trigger a up event for ink.  |
| | **[~RDInk](classRDDLib.comm.sealed#function-~rdink)**() |
| | **[RDMatrix](classRDDLib.comm.sealed#function-rdmatrix)**(float scalex, float scaley, float x0, float y0) |
| | **[RDMatrix](classRDDLib.comm.sealed#function-rdmatrix)**(float xx, float yx, float xy, float yy, float x0, float y0) |
| void | **[Invert](classRDDLib.comm.sealed#function-invert)**() |
| void | **[TransformPath](classRDDLib.comm.sealed#function-transformpath)**([RDPath](classRDDLib.comm.sealed#function-rdpath)^ path)<br>Transform a PDFPath object.  |
| void | **[TransformInk](classRDDLib.comm.sealed#function-transformink)**([RDInk](classRDDLib.comm.sealed#function-rdink)^ ink)<br>Transform a PDFInk object.  |
| [RDRect](RDDLib.comm.RDRect) rect)<br>Transform a rectangle.  |
| [RDPoint](RDDLib.comm.RDPoint) point)<br>Transform a point.  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| property float | **[ZoomLevel](classRDDLib.comm.sealed#variable-zoomlevel)** <br>Get current zoom level.  |
| property int | **[Width](classRDDLib.comm.sealed#variable-width)** <br>Get width of the RDDIB.  |
| [PDF_DIB](UWPCom.h#typedef-pdf-dib) | **[m_dib](classRDDLib.comm.sealed#variable-m-dib)**  |
| WriteableBitmap | **[m_dib](classRDDLib.comm.sealed#variable-m-dib)**  |
| [PDF_BMP](UWPCom.h#typedef-pdf-bmp) | **[m_bmp](classRDDLib.comm.sealed#variable-m-bmp)**  |
| int | **[m_w](classRDDLib.comm.sealed#variable-m-w)**  |
| int | **[m_h](classRDDLib.comm.sealed#variable-m-h)**  |
| SoftwareBitmap | **[m_dib](classRDDLib.comm.sealed#variable-m-dib)**  |
| property int | **[NodesCnt](classRDDLib.comm.sealed#variable-nodescnt)** <br>Get node count of the path.  |
| [PDF_PATH](UWPCom.h#typedef-pdf-path) | **[m_path](classRDDLib.comm.sealed#variable-m-path)**  |
| [PDF_INK](UWPCom.h#typedef-pdf-ink) | **[m_ink](classRDDLib.comm.sealed#variable-m-ink)**  |

## Public Functions Documentation

### function SetCMapsPath

```cpp
static inline void SetCMapsPath(
    String^ cpath,
    String^ upath
)
```

Set paths of cmap and umap resources. 

**Parameters**: 

  * **cpath** Path of cmap
  * **upath** Path of umap


### function SetCMYKICC

```cpp
static inline Boolean SetCMYKICC(
    String^ path
)
```

Set CMYK resource path and load it. 

**Parameters**: 

  * **path** Path of CMYK resource


**Return**: True if successed otherwise false

### function FontFileListStart

```cpp
static inline void FontFileListStart()
```

Start to load font files. 

All font files will be loaded into a font list. 


### function FontFileListAdd

```cpp
static inline void FontFileListAdd(
    String^ path
)
```

Add specified font file into font list. 

**Parameters**: 

  * **path** Path of the font file


### function FontFileListEnd

```cpp
static inline void FontFileListEnd()
```

End adding font files to font list. 

### function FontFileMapping

```cpp
static inline bool FontFileMapping(
    String^ map_name,
    String^ name
)
```

Map a font with a different font name. 

**Parameters**: 

  * **map_name** A different font name
  * **name** The name of the font which will be mapped


**Return**: True if successed, otherwise false

If the original font resource with that font name is missing the mapped font will be used as a substitute


### function GetFaceCount

```cpp
static inline int GetFaceCount()
```

Get available font count. 

**Return**: Available font count

### function GetFaceName

```cpp
static inline String GetFaceName(
    int index
)
```

Get font face name at specified index position. 

**Parameters**: 

  * **index** The index position of the font


**Return**: Name of the font face if found

### function SetDefaultFont

```cpp
static inline Boolean SetDefaultFont(
    String^ collection,
    String^ name,
    Boolean fixed
)
```

Set a font as default font for specified character set. 

**Parameters**: 

  * **collection** Collection name of the character set, e.g. GB1, Japan1, Korea1, etc.
  * **name** Name of the font which will be set as default font
  * **fixed** If the font will be used as fixed default font


**Return**: True if successed, otherwise false

### function LoadStdFont

```cpp
static inline void LoadStdFont(
    int index,
    String^ path
)
```

Load standard font. 

**Parameters**: 

  * **index** Index of the font
  * **path** Path of the font file


### function SetAnnotFont

```cpp
static inline Boolean SetAnnotFont(
    String^ name
)
```

Set font for annotations. 

**Parameters**: 

  * **name** Name of the font


**Return**: True if successed, otherwise false

### function SetAnnotTransparence

```cpp
static inline void SetAnnotTransparence(
    unsigned int color
)
```

Set the transparence property of annotations. 

**Parameters**: 

  * **color** A color containing the transparence information


### function GetVersion

```cpp
static inline String GetVersion()
```

Get Radaee core lib version. 

**Return**: 

### function ActiveLicense

```cpp
static inline int ActiveLicense(
    String^ serial
)
```

Activate Radaee lib with specified serial. 

**Parameters**: 

  * **serial** 


**Return**: License type activated, possible values are: <0: failed to activate Radaee lib 1: standard license actived. 2: professional license actived.

1. premium license actived.

### function RDDIB

```cpp
inline RDDIB(
    int w,
    int h
)
```


### function Resize

```cpp
inline void Resize(
    int w,
    int h
)
```

Resize current RDDIB object. 

**Parameters**: 

  * **w** New width of the RDDIB
  * **h** New height of the RDDIB


### function SaveJPG

```cpp
inline Boolean SaveJPG(
    String^ path,
    int quality
)
```

Save RDDIB object to a local JPEG file. 

**Parameters**: 

  * **path** Path of output file
  * **quality** Render quality of output file


**Return**: True if sccessed, otherwise false

### function Reset

```cpp
inline void Reset(
    unsigned int color
)
```

Reset the RDDIB content with specified color. 

**Parameters**: 

  * **color** Color to reset the RDDIB


### function DrawDIB

```cpp
inline void DrawDIB(
    RDDIB^ src,
    int x,
    int y
)
```

Draw content from another RDDIB object. 

**Parameters**: 

  * **src** The RDDIB object holding the content
  * **x** x coordinate of the position to draw
  * **y** y coordinate of the position to draw


### function RDBmp

```cpp
inline RDBmp(
    int w,
    int h
)
```


### function RDSoftBmp

```cpp
inline RDSoftBmp(
    int w,
    int h
)
```


### function RDPath

```cpp
inline RDPath()
```


### function MoveTo

```cpp
inline void MoveTo(
    float x,
    float y
)
```

Perform a move to operation, update current postion. 

**Parameters**: 

  * **x** x coordinate of the postion to move to
  * **y** y coordinate of the postion to move to


### function LineTo

```cpp
inline void LineTo(
    float x,
    float y
)
```

Perform a line to operation from current postiion to specified postion. 

**Parameters**: 

  * **x** x coordinate of the end postion of the line
  * **y** y coordinate of the end postion of the line


### function CurveTo

```cpp
inline void CurveTo(
    float x1,
    float y1,
    float x2,
    float y2,
    float x3,
    float y3
)
```

Draw a curve from start postiion to specified postion. 

**Parameters**: 

  * **x1** x coordinate of the start postion of the curve
  * **y1** y coordinate of the start postion of the curve
  * **x2** x coordinate of the end postion of the curve
  * **y2** y coordinate of the end postion of the curve
  * **x3** x coordinate of the peak postion of the curve
  * **y4** y coordinate of the peak postion of the curve


### function Close

```cpp
inline void Close()
```

Perform a line to operation from current position to the start position of the path to close it. 

### function ~RDPath

```cpp
inline ~RDPath()
```


### function RDInk

```cpp
inline RDInk(
    float width,
    unsigned int color
)
```


### function Down

```cpp
inline void Down(
    float x,
    float y
)
```

Trigger a down event for ink. 

**Parameters**: 

  * **x** x coordinate of the postion of down event
  * **y** y coordinate of the postion of down event


### function Move

```cpp
inline void Move(
    float x,
    float y
)
```

Trigger a move event for ink. 

**Parameters**: 

  * **x** x coordinate of the postion of move event
  * **y** y coordinate of the postion of move event


### function Up

```cpp
inline void Up(
    float x,
    float y
)
```

Trigger a up event for ink. 

**Parameters**: 

  * **x** x coordinate of the postion of up event
  * **y** y coordinate of the postion of up event


### function ~RDInk

```cpp
inline ~RDInk()
```


### function RDMatrix

```cpp
inline RDMatrix(
    float scalex,
    float scaley,
    float x0,
    float y0
)
```


### function RDMatrix

```cpp
inline RDMatrix(
    float xx,
    float yx,
    float xy,
    float yy,
    float x0,
    float y0
)
```


### function Invert

```cpp
inline void Invert()
```


### function TransformPath

```cpp
inline void TransformPath(
    RDPath^ path
)
```

Transform a PDFPath object. 

**Parameters**: 

  * **path** The PDFPath object to transform


### function TransformInk

```cpp
inline void TransformInk(
    RDInk^ ink
)
```

Transform a PDFInk object. 

**Parameters**: 

  * **path** The PDFInk object to transform


### function TransformRect

```cpp
inline RDRect TransformRect(
    RDRect rect
)
```

Transform a rectangle. 

**Parameters**: 

  * **path** The PDFRect object to transform


### function TransformPoint

```cpp
inline RDPoint TransformPoint(
    RDPoint point
)
```

Transform a point. 

**Parameters**: 

  * **path** The PDFPoint object to transform


## Public Attributes Documentation

### variable ZoomLevel

```cpp
static property float ZoomLevel {
                float get() { return zoom_level; }
                void set(float level) { zoom_level = level; }
            }
            
            static bool drawAnnotIcon(int atype, int icon, WriteableBitmap^ bmp)
            {
                return Global_drawAnnotIcon(atype, icon, bmp);
            }
            
            static void drawDashLine(const Array<float>^ dash, WriteableBitmap^ bmp)
            {
                if (dash && dash->Length > 0)
                    Global_drawDashLine(dash->Data, dash->Length, bmp);
                else
                    Global_drawDashLine(NULL, 0, bmp);
            }
            
            static void drawLineHead(int head, WriteableBitmap^ bmp)
            {
                Global_drawLineHead(head, bmp);
            }
        private:
            static float zoom_level;
```

Get current zoom level. 

### variable Width

```cpp
property int Width;
```

Get width of the RDDIB. 

Get width of the bitmap.

Get width of the RDBmp. 


### variable m_dib

```cpp
PDF_DIB m_dib;
```


### variable m_dib

```cpp
WriteableBitmap m_dib;
```


### variable m_bmp

```cpp
PDF_BMP m_bmp;
```


### variable m_w

```cpp
int m_w;
```


### variable m_h

```cpp
int m_h;
```


### variable m_dib

```cpp
SoftwareBitmap m_dib;
```


### variable NodesCnt

```cpp
property int NodesCnt {
                int get() { return Path_getNodeCount(m_path); }
            }
            
            int GetOP(int index)
            {
                PDF_POINT pt;
                return Path_getNode(m_path, index, &pt);
            }
            
            RDPoint GetPoint(int index)
            {
                PDF_POINT pt;
                Path_getNode(m_path, index, &pt);
                return *(RDPoint*)&pt;
            }
        private:
            RDPath(PDF_PATH path)
            {
                m_path = path;
            }
            friend ref class RDMatrix;
```

Get node count of the path. 

Get node count in the ink. 


### variable m_path

```cpp
PDF_PATH m_path;
```


### variable m_ink

```cpp
PDF_INK m_ink;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100