---
title: RDDLib.comm.RDSoftBmp

---

# RDDLib::comm::RDSoftBmp






`#include <RDCom.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDSoftBmp](RDDLib.comm.RDSoftBmp#function-rdsoftbmp)**(int w, int h) |
| void | **[Reset](RDDLib.comm.RDSoftBmp#function-reset)**(unsigned int color)<br>Reset the PDFSoftBmp content with specified color.  |
| Boolean | **[SaveJPG](RDDLib.comm.RDSoftBmp#function-savejpg)**(String^ path, int quality)<br>Save PDFSoftBmp object to a local JPEG file.  |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| int | **[Width](RDDLib.comm.RDSoftBmp#property-width)** <br>Get width of the bitmap.  |
| int | **[Height](RDDLib.comm.RDSoftBmp#property-height)** <br>Get height of the bitmap.  |
| SoftwareBitmap^ | **[Data](RDDLib.comm.RDSoftBmp#property-data)** <br>Get bitmap of the bitmap as SoftwareBitmap.  |

## Public Functions Documentation

### function RDSoftBmp

```cpp
inline RDSoftBmp(
    int w,
    int h
)
```


### function Reset

```cpp
inline void Reset(
    unsigned int color
)
```

Reset the PDFSoftBmp content with specified color. 

**Parameters**: 

  * **color** Color to reset the PDFSoftBmp


### function SaveJPG

```cpp
inline Boolean SaveJPG(
    String^ path,
    int quality
)
```

Save PDFSoftBmp object to a local JPEG file. 

**Parameters**: 

  * **path** Path of output file
  * **quality** Render quality of output file


**Return**: True if sccessed, otherwise false

## Public Property Documentation

### property Width

```cpp
int Width;
```

Get width of the bitmap. 

### property Height

```cpp
int Height;
```

Get height of the bitmap. 

### property Data

```cpp
SoftwareBitmap^ Data;
```

Get bitmap of the bitmap as SoftwareBitmap. 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100