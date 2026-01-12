---
title: RDDLib.comm.RDPath

---

# RDDLib::comm::RDPath






`#include <RDCom.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDPath](RDDLib.comm.RDPath#function-rdpath)**() |
| void | **[MoveTo](RDDLib.comm.RDPath#function-moveto)**(float x, float y)<br>Perform a move to operation, update current postion.  |
| void | **[LineTo](RDDLib.comm.RDPath#function-lineto)**(float x, float y)<br>Perform a line to operation from current postiion to specified postion.  |
| void | **[CurveTo](RDDLib.comm.RDPath#function-curveto)**(float x1, float y1, float x2, float y2, float x3, float y3)<br>Draw a curve from start postiion to specified postion.  |
| void | **[Close](RDDLib.comm.RDPath#function-close)**()<br>Perform a line to operation from current position to the start position of the path to close it.  |
| int | **[GetOP](RDDLib.comm.RDPath#function-getop)**(int index)<br>Get the operation on specified node.  |
| [RDPoint](RDDLib.comm.RDPoint) | **[GetPoint](RDDLib.comm.RDPath#function-getpoint)**(int index)<br>Get specified point.  |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| int | **[NodesCnt](RDDLib.comm.RDPath#property-nodescnt)** <br>Get node count of the path.  |

## Public Functions Documentation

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

### function GetOP

```cpp
inline int GetOP(
    int index
)
```

Get the operation on specified node. 

**Parameters**: 

  * **index** Index of node


**Return**: Operation on the node

### function GetPoint

```cpp
inline RDPoint GetPoint(
    int index
)
```

Get specified point. 

**Parameters**: 

  * **index** Index of the point


**Return**: A PDFPoint object

## Public Property Documentation

### property NodesCnt

```cpp
int NodesCnt;
```

Get node count of the path. 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100