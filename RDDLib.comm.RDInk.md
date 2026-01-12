---
title: RDDLib.comm.RDInk

---

# RDDLib::comm::RDInk






`#include <RDCom.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RDInk](RDDLib.comm.RDInk#function-rdink)**(float width, unsigned int color) |
| void | **[Down](RDDLib.comm.RDInk#function-down)**(float x, float y)<br>Trigger a down event for ink.  |
| void | **[Move](RDDLib.comm.RDInk#function-move)**(float x, float y)<br>Trigger a move event for ink.  |
| void | **[Up](RDDLib.comm.RDInk#function-up)**(float x, float y)<br>Trigger a up event for ink.  |
| int | **[GetOP](RDDLib.comm.RDInk#function-getop)**(int index)<br>Get operation on specified node.  |
| [RDPoint](RDDLib.comm.RDPoint) | **[GetPoint](RDDLib.comm.RDInk#function-getpoint)**(int index)<br>Get point object at with index.  |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| int | **[NodesCnt](RDDLib.comm.RDInk#property-nodescnt)** <br>Get node count in the ink.  |

## Public Functions Documentation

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


### function GetOP

```cpp
inline int GetOP(
    int index
)
```

Get operation on specified node. 

**Parameters**: 

  * **index** Index of node


**Return**: The operation

### function GetPoint

```cpp
inline RDPoint GetPoint(
    int index
)
```

Get point object at with index. 

**Parameters**: 

  * **index** Index of the point


**Return**: A PDFPoint object

## Public Property Documentation

### property NodesCnt

```cpp
int NodesCnt;
```

Get node count in the ink. 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100