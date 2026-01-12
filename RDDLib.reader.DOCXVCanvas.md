---
title: RDDLib.reader.DOCXVCanvas

---

# RDDLib::reader::DOCXVCanvas






`#include <DOCXViewer.h>`

Inherits from Canvas

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DOCXVCanvas](RDDLib.reader.DOCXVCanvas#function-docxvcanvas)**() |
| virtual | **[~DOCXVCanvas](RDDLib.reader.DOCXVCanvas#function-~docxvcanvas)**() |
| void | **[fill_rect](RDDLib.reader.DOCXVCanvas#function-fill-rect)**([RDRect](RDDLib.comm.RDRect) rect, Windows::UI::Color clr)<br>Draw a rectangle onto the canvas and fill it with specified color.  |
| void | **[draw_rect](RDDLib.reader.DOCXVCanvas#function-draw-rect)**([RDRect](RDDLib.comm.RDRect) rect, float width, unsigned int color)<br>Draw a rectangle onto the canvas.  |
| int | **[draw_ink](RDDLib.reader.DOCXVCanvas#function-draw-ink)**([RDInk](RDDLib.comm.RDInk)^ ink, Path^ path, int pos, float offsetx, float offsety)<br>Draw a ink (doodle) onto the canvas.  |
| int | **[draw_polygon](RDDLib.reader.DOCXVCanvas#function-draw-polygon)**([RDPath](RDDLib.comm.RDPath)^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polygon to the view.  |
| int | **[draw_polyline](RDDLib.reader.DOCXVCanvas#function-draw-polyline)**([RDPath](RDDLib.comm.RDPath)^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polyline to the view.  |
| void | **[draw_stamps](RDDLib.reader.DOCXVCanvas#function-draw-stamps)**(const Array< [RDPoint](RDDLib.comm.RDPoint) >^ pts, int cnt, WriteableBitmap ^ bmp, float offsetx, float offsety)<br>Draw a stamp to the view.  |
| void | **[draw_rects](RDDLib.reader.DOCXVCanvas#function-draw-rects)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a Rectangle to the view.  |
| void | **[draw_ovals](RDDLib.reader.DOCXVCanvas#function-draw-ovals)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a ellipse to the view.  |
| void | **[draw_lines](RDDLib.reader.DOCXVCanvas#function-draw-lines)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw lines to the view.  |
| void | **[clear](RDDLib.reader.DOCXVCanvas#function-clear)**() |

## Public Functions Documentation

### function DOCXVCanvas

```cpp
inline DOCXVCanvas()
```


### function ~DOCXVCanvas

```cpp
inline virtual ~DOCXVCanvas()
```


### function fill_rect

```cpp
inline void fill_rect(
    RDRect rect,
    Windows::UI::Color clr
)
```

Draw a rectangle onto the canvas and fill it with specified color. 

**Parameters**: 

  * **rect** The rectangle to draw
  * **clr** The color will be used to fill the rectangle


### function draw_rect

```cpp
inline void draw_rect(
    RDRect rect,
    float width,
    unsigned int color
)
```

Draw a rectangle onto the canvas. 

**Parameters**: 

  * **rect** The rectangle to draw
  * **width** The border width of the rectangle
  * **color** The color of the border


### function draw_ink

```cpp
inline int draw_ink(
    RDInk^ ink,
    Path^ path,
    int pos,
    float offsetx,
    float offsety
)
```

Draw a ink (doodle) onto the canvas. 

**Parameters**: 

  * **ink** The ink(doodle) data to draw
  * **path** The path data of the ink object
  * **pos** 
  * **offsetx** 
  * **offsety** 


**Return**: 

### function draw_polygon

```cpp
inline int draw_polygon(
    RDPath^ polygon,
    Path^ path,
    int pos,
    float offsetx,
    float offsety
)
```

Draw a polygon to the view. 

**Parameters**: 

  * **polygon** A [RDPath](RDDLib.comm.RDPath) which contains drawing operations
  * **path** A Path object which is used stores the polygon data
  * **pos** Index of operation which should be started from
  * **offsetx** Offset on x coordinate
  * **offsety** Offset on y coordinate


**Return**: Node count of the ploygon

### function draw_polyline

```cpp
inline int draw_polyline(
    RDPath^ polygon,
    Path^ path,
    int pos,
    float offsetx,
    float offsety
)
```

Draw a polyline to the view. 

**Parameters**: 

  * **polygon** A [RDPath](RDDLib.comm.RDPath) which contains drawing operations
  * **path** A Path object which is used stores the polyline data
  * **pos** Index of operation which should be started from
  * **offsetx** Offset on x coordinate
  * **offsety** Offset on y coordinate


**Return**: Node count of the ploygon

### function draw_stamps

```cpp
inline void draw_stamps(
    const Array< RDPoint >^ pts,
    int cnt,
    WriteableBitmap ^ bmp,
    float offsetx,
    float offsety
)
```

Draw a stamp to the view. 

**Parameters**: 

  * **pts** An array of points describes the position and size of the stamp
  * **cnt** Count of points
  * **bmp** A WriteableBitmap of the stamp image
  * **offsetx** Offset on x coordinate
  * **offsety** Offset on y coordinate


### function draw_rects

```cpp
inline void draw_rects(
    const Array< RDPoint > ^ pts,
    int cnt,
    float width,
    unsigned int color,
    float offsetx,
    float offsety
)
```

Draw a Rectangle to the view. 

**Parameters**: 

  * **pts** An array of [RDPoint](RDDLib.comm.RDPoint) objects describes the position and size of the rectangle
  * **cnt** Count of points
  * **width** Line width of the rectangle
  * **color** Color of the line
  * **offsetx** Offset on x coordinate
  * **offsety** Offset on y coordinate


### function draw_ovals

```cpp
inline void draw_ovals(
    const Array< RDPoint > ^ pts,
    int cnt,
    float width,
    unsigned int color,
    float offsetx,
    float offsety
)
```

Draw a ellipse to the view. 

**Parameters**: 

  * **pts** An array of [RDPoint](RDDLib.comm.RDPoint) objects describes the position and size of the ellipse
  * **cnt** Count of points
  * **width** Line width of the rectangle
  * **color** Color of the line
  * **offsetx** Offset on x coordinate
  * **offsety** Offset on y coordinate


### function draw_lines

```cpp
inline void draw_lines(
    const Array< RDPoint > ^ pts,
    int cnt,
    float width,
    unsigned int color,
    float offsetx,
    float offsety
)
```

Draw lines to the view. 

**Parameters**: 

  * **pts** An array of [RDPoint](RDDLib.comm.RDPoint) describes the lines
  * **cnt** Count the points
  * **width** Line width
  * **color** Line color
  * **offsetx** Offset on x coordinate
  * **offsety** Offset on y coordinate


### function clear

```cpp
inline void clear()
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100