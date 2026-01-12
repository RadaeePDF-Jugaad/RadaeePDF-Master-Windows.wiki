---
title: RDDLib.comm.RDMatrix

---

# RDDLib::comm::RDMatrix






`#include <RDCom.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDMatrix](RDDLib.comm.RDMatrix#function-rdmatrix)**(float scalex, float scaley, float x0, float y0) |
| | **[RDMatrix](RDDLib.comm.RDMatrix#function-rdmatrix)**(float xx, float yx, float xy, float yy, float x0, float y0) |
| void | **[Invert](RDDLib.comm.RDMatrix#function-invert)**() |
| void | **[TransformPath](RDDLib.comm.RDMatrix#function-transformpath)**([RDPath](RDDLib.comm.RDPath)^ path)<br>Transform a PDFPath object.  |
| void | **[TransformInk](RDDLib.comm.RDMatrix#function-transformink)**([RDInk](RDDLib.comm.RDInk)^ ink)<br>Transform a PDFInk object.  |
| [RDRect](RDDLib.comm.RDRect) | **[TransformRect](RDDLib.comm.RDMatrix#function-transformrect)**([RDRect](RDDLib.comm.RDRect) rect)<br>Transform a rectangle.  |
| [RDPoint](RDDLib.comm.RDPoint) | **[TransformPoint](RDDLib.comm.RDMatrix#function-transformpoint)**([RDPoint](RDDLib.comm.RDPoint) point)<br>Transform a point.  |

## Public Functions Documentation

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


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100