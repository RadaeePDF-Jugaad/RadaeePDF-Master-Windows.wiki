---
title: RDDLib.comm.RDGlobal

---

# RDDLib::comm::RDGlobal






`#include <RDCom.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[SetCMapsPath](RDDLib.comm.RDGlobal#function-setcmapspath)**(String^ cpath, String^ upath)<br>Set paths of cmap and umap resources.  |
| Boolean | **[SetCMYKICC](RDDLib.comm.RDGlobal#function-setcmykicc)**(String^ path)<br>Set CMYK resource path and load it.  |
| void | **[FontFileListStart](RDDLib.comm.RDGlobal#function-fontfileliststart)**()<br>Start to load font files.  |
| void | **[FontFileListAdd](RDDLib.comm.RDGlobal#function-fontfilelistadd)**(String^ path)<br>Add specified font file into font list.  |
| void | **[FontFileListEnd](RDDLib.comm.RDGlobal#function-fontfilelistend)**()<br>End adding font files to font list.  |
| bool | **[FontFileMapping](RDDLib.comm.RDGlobal#function-fontfilemapping)**(String^ map_name, String^ name)<br>Map a font with a different font name.  |
| int | **[GetFaceCount](RDDLib.comm.RDGlobal#function-getfacecount)**()<br>Get available font count.  |
| String ^ | **[GetFaceName](RDDLib.comm.RDGlobal#function-getfacename)**(int index)<br>Get font face name at specified index position.  |
| Boolean | **[SetDefaultFont](RDDLib.comm.RDGlobal#function-setdefaultfont)**(String^ collection, String^ name, Boolean fixed)<br>Set a font as default font for specified character set.  |
| void | **[LoadStdFont](RDDLib.comm.RDGlobal#function-loadstdfont)**(int index, String^ path)<br>Load standard font.  |
| Boolean | **[SetAnnotFont](RDDLib.comm.RDGlobal#function-setannotfont)**(String^ name)<br>Set font for annotations.  |
| void | **[SetAnnotTransparence](RDDLib.comm.RDGlobal#function-setannottransparence)**(unsigned int color)<br>Set the transparence property of annotations.  |
| String ^ | **[GetVersion](RDDLib.comm.RDGlobal#function-getversion)**()<br>Get Radaee core lib version.  |
| int | **[ActiveLicense](RDDLib.comm.RDGlobal#function-activelicense)**(String^ serial)<br>Activate Radaee lib with specified serial.  |
| bool | **[drawAnnotIcon](RDDLib.comm.RDGlobal#function-drawannoticon)**(int atype, int icon, WriteableBitmap^ bmp)<br>Draw icon to a Bitmap object.  |
| void | **[drawDashLine](RDDLib.comm.RDGlobal#function-drawdashline)**(const Array< float >^ dash, WriteableBitmap^ bmp)<br>Draw a dash line with specified image resource.  |
| void | **[drawLineHead](RDDLib.comm.RDGlobal#function-drawlinehead)**(int head, WriteableBitmap^ bmp)<br>Draw a bitmap image as start/end point of line annotations.  |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| float | **[ZoomLevel](RDDLib.comm.RDGlobal#property-zoomlevel)** <br>Get current zoom level.  |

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
static inline String ^ GetFaceName(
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
static inline String ^ GetVersion()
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

### function drawAnnotIcon

```cpp
static inline bool drawAnnotIcon(
    int atype,
    int icon,
    WriteableBitmap^ bmp
)
```

Draw icon to a Bitmap object. 

**Parameters**: 

  * **atype** 1(text note) or 17(file attachment)
  * **icon** Index of the icon in icon type list
  * **bmp** Image resource of the icon


**Return**: True if success, otherwise false

### function drawDashLine

```cpp
static inline void drawDashLine(
    const Array< float >^ dash,
    WriteableBitmap^ bmp
)
```

Draw a dash line with specified image resource. 

**Parameters**: 

  * **dash** Dash line data
  * **bmp** Image resource which will be used to draw the dash line


### function drawLineHead

```cpp
static inline void drawLineHead(
    int head,
    WriteableBitmap^ bmp
)
```

Draw a bitmap image as start/end point of line annotations. 

**Parameters**: 

  * **head** 
  * **bmp** 


## Public Property Documentation

### property ZoomLevel

```cpp
static float ZoomLevel;
```

Get current zoom level. 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100