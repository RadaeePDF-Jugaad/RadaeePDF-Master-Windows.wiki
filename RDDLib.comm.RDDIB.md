---
title: RDDLib.comm.RDDIB

---

# RDDLib::comm::RDDIB






`#include <RDCom.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDDIB](RDDLib.comm.RDDIB#function-rddib)**(int w, int h) |
| void | **[Resize](RDDLib.comm.RDDIB#function-resize)**(int w, int h)<br>Resize current [RDDIB](RDDLib.comm.RDDIB) object.  |
| Boolean | **[SaveJPG](RDDLib.comm.RDDIB#function-savejpg)**(String^ path, int quality)<br>Save [RDDIB](RDDLib.comm.RDDIB) object to a local JPEG file.  |
| void | **[Reset](RDDLib.comm.RDDIB#function-reset)**(unsigned int color)<br>Reset the [RDDIB](RDDLib.comm.RDDIB) content with specified color.  |
| void | **[DrawDIB](RDDLib.comm.RDDIB#function-drawdib)**([RDDIB](RDDLib.comm.RDDIB#function-rddib)^ src, int x, int y)<br>Draw content from another [RDDIB](RDDLib.comm.RDDIB) object.  |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| int | **[Width](RDDLib.comm.RDDIB#property-width)** <br>Get width of the [RDDIB](RDDLib.comm.RDDIB).  |
| int | **[Height](RDDLib.comm.RDDIB#property-height)** <br>Get height of the [RDDIB](RDDLib.comm.RDDIB).  |
| Array< BYTE >^ | **[Data](RDDLib.comm.RDDIB#property-data)** <br>Get content data of the [RDDIB](RDDLib.comm.RDDIB).  |

## Public Functions Documentation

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

Resize current [RDDIB](RDDLib.comm.RDDIB) object. 

**Parameters**: 

  * **w** New width of the [RDDIB](RDDLib.comm.RDDIB)
  * **h** New height of the [RDDIB](RDDLib.comm.RDDIB)


### function SaveJPG

```cpp
inline Boolean SaveJPG(
    String^ path,
    int quality
)
```

Save [RDDIB](RDDLib.comm.RDDIB) object to a local JPEG file. 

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

Reset the [RDDIB](RDDLib.comm.RDDIB) content with specified color. 

**Parameters**: 

  * **color** Color to reset the [RDDIB](RDDLib.comm.RDDIB)


### function DrawDIB

```cpp
inline void DrawDIB(
    RDDIB^ src,
    int x,
    int y
)
```

Draw content from another [RDDIB](RDDLib.comm.RDDIB) object. 

**Parameters**: 

  * **src** The [RDDIB](RDDLib.comm.RDDIB) object holding the content
  * **x** x coordinate of the position to draw
  * **y** y coordinate of the position to draw


## Public Property Documentation

### property Width

```cpp
int Width;
```

Get width of the [RDDIB](RDDLib.comm.RDDIB). 

### property Height

```cpp
int Height;
```

Get height of the [RDDIB](RDDLib.comm.RDDIB). 

### property Data

```cpp
Array< BYTE >^ Data;
```

Get content data of the [RDDIB](RDDLib.comm.RDDIB). 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100