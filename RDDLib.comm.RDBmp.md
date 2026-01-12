---
title: RDDLib.comm.RDBmp

---

# RDDLib::comm::RDBmp






`#include <RDCom.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDBmp](RDDLib.comm.RDBmp#function-rdbmp)**(int w, int h) |
| void | **[Reset](RDDLib.comm.RDBmp#function-reset)**(unsigned int color)<br>Reset the [RDBmp](RDDLib.comm.RDBmp) content with specified color.  |
| Boolean | **[SaveJPG](RDDLib.comm.RDBmp#function-savejpg)**(String^ path, int quality)<br>Save [RDBmp](RDDLib.comm.RDBmp) object to a local JPEG file.  |
| WriteableBitmap ^ | **[Detach](RDDLib.comm.RDBmp#function-detach)**()<br>Detach the content to a WriteableBitmap object.  |
| void | **[DrawDIB](RDDLib.comm.RDBmp#function-drawdib)**([RDDIB](RDDLib.comm.RDDIB)^ src, int x, int y)<br>Draw content from a [RDDIB](RDDLib.comm.RDDIB) object to PDFBmp.  |
| virtual | **[~RDBmp](RDDLib.comm.RDBmp#function-~rdbmp)**() |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| int | **[Width](RDDLib.comm.RDBmp#property-width)** <br>Get width of the [RDBmp](RDDLib.comm.RDBmp).  |
| int | **[Height](RDDLib.comm.RDBmp#property-height)** <br>Get height of the [RDBmp](RDDLib.comm.RDBmp).  |
| WriteableBitmap^ | **[Data](RDDLib.comm.RDBmp#property-data)** <br>Get the content data of the [RDBmp](RDDLib.comm.RDBmp) as WriteableBitmap.  |

## Public Functions Documentation

### function RDBmp

```cpp
inline RDBmp(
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

Reset the [RDBmp](RDDLib.comm.RDBmp) content with specified color. 

**Parameters**: 

  * **color** Color to reset the [RDBmp](RDDLib.comm.RDBmp)


### function SaveJPG

```cpp
inline Boolean SaveJPG(
    String^ path,
    int quality
)
```

Save [RDBmp](RDDLib.comm.RDBmp) object to a local JPEG file. 

**Parameters**: 

  * **path** Path of output file
  * **quality** Render quality of output file


**Return**: True if sccessed, otherwise false

### function Detach

```cpp
inline WriteableBitmap ^ Detach()
```

Detach the content to a WriteableBitmap object. 

**Return**: The WriteableBitmap object

### function DrawDIB

```cpp
inline void DrawDIB(
    RDDIB^ src,
    int x,
    int y
)
```

Draw content from a [RDDIB](RDDLib.comm.RDDIB) object to PDFBmp. 

**Parameters**: 

  * **src** [RDDIB](RDDLib.comm.RDDIB) holding the content
  * **x** x coordinate of the position to draw
  * **y** y coordinate of the position to draw


### function ~RDBmp

```cpp
inline virtual ~RDBmp()
```


## Public Property Documentation

### property Width

```cpp
int Width;
```

Get width of the [RDBmp](RDDLib.comm.RDBmp). 

### property Height

```cpp
int Height;
```

Get height of the [RDBmp](RDDLib.comm.RDBmp). 

### property Data

```cpp
WriteableBitmap^ Data;
```

Get the content data of the [RDBmp](RDDLib.comm.RDBmp) as WriteableBitmap. 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100