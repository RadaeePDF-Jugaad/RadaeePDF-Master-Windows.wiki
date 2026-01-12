---
title: RDDLib.reader.PDFVCanvas

---

# RDDLib::reader::PDFVCanvas






`#include <PDFViewer.h>`

Inherits from Canvas

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFVCanvas](RDDLib.reader.PDFVCanvas#function-pdfvcanvas)**() |
| virtual | **[~PDFVCanvas](RDDLib.reader.PDFVCanvas#function-~pdfvcanvas)**() |
| void | **[fill_rect](RDDLib.reader.PDFVCanvas#function-fill-rect)**([RDRect](RDDLib.comm.RDRect) rect, Windows::UI::Color clr)<br>Fill a PDFRect object with specified color.  |
| void | **[draw_rect](RDDLib.reader.PDFVCanvas#function-draw-rect)**([RDRect](RDDLib.comm.RDRect) rect, float width, unsigned int color)<br>Draw a PDFRect to view.  |
| int | **[draw_ink](RDDLib.reader.PDFVCanvas#function-draw-ink)**([RDInk](RDDLib.comm.RDInk)^ ink, Path^ path, int pos, float offsetx, float offsety)<br>Draw a PDFInk object to the view.  |
| int | **[draw_polygon](RDDLib.reader.PDFVCanvas#function-draw-polygon)**([RDPath](RDDLib.comm.RDPath)^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polygon to the view.  |
| int | **[draw_polyline](RDDLib.reader.PDFVCanvas#function-draw-polyline)**([RDPath](RDDLib.comm.RDPath)^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polyline to the view.  |
| void | **[draw_stamps](RDDLib.reader.PDFVCanvas#function-draw-stamps)**(const Array< [RDPoint](RDDLib.comm.RDPoint) >^ pts, int cnt, WriteableBitmap ^ bmp, float offsetx, float offsety)<br>Draw a stamp to the view.  |
| void | **[draw_rects](RDDLib.reader.PDFVCanvas#function-draw-rects)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a Rectangle to the view.  |
| void | **[draw_ovals](RDDLib.reader.PDFVCanvas#function-draw-ovals)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a ellipse to the view.  |
| void | **[draw_lines](RDDLib.reader.PDFVCanvas#function-draw-lines)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw lines to the view.  |
| void | **[draw_lines_and_blks](RDDLib.reader.PDFVCanvas#function-draw-lines-and-blks)**(const Array< [RDPoint](RDDLib.comm.RDPoint) >^ pts, int cnt, float width, int gap, unsigned int color)<br>Draw lines and blocks to the view.  |
| void | **[clear](RDDLib.reader.PDFVCanvas#function-clear)**() |

## Public Functions Documentation

### function PDFVCanvas

```cpp
inline PDFVCanvas()
```


### function ~PDFVCanvas

```cpp
inline virtual ~PDFVCanvas()
```


### function fill_rect

```cpp
inline void fill_rect(
    RDRect rect,
    Windows::UI::Color clr
)
```

Fill a PDFRect object with specified color. 

**Parameters**: 

  * **rect** PDFRect object to fill
  * **clr** Color to fill the rectangle


### function draw_rect

```cpp
inline void draw_rect(
    RDRect rect,
    float width,
    unsigned int color
)
```

Draw a PDFRect to view. 

**Parameters**: 

  * **rect** PDFRect object to draw
  * **width** Line width of the rectangle
  * **color** Line color of the rectangle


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

Draw a PDFInk object to the view. 

**Parameters**: 

  * **ink** PDFInk object to draw
  * **path** Path data of the PDFInk object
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

  * **polygon** A PDFPath which contains drawing operations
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

  * **polygon** A PDFPath which contains drawing operations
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

  * **pts** An array of points describes the position and size of the rectangle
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

  * **pts** An array of points describes the position and size of the ellipse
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

  * **pts** An array of PDFPoint describes the lines
  * **cnt** Count the points
  * **width** Line width
  * **color** Line color
  * **offsetx** Offset on x coordinate
  * **offsety** Offset on y coordinate


### function draw_lines_and_blks

```cpp
inline void draw_lines_and_blks(
    const Array< RDPoint >^ pts,
    int cnt,
    float width,
    int gap,
    unsigned int color
)
```

Draw lines and blocks to the view. 

**Parameters**: 

  * **pts** An array of PDFPoint describes the position and size of lines and blocks
  * **cnt** Count of the points
  * **width** Line/Border width
  * **gap** Gap and size of the blocks
  * **color** Color for the lines and filling the blocks


### function clear

```cpp
inline void clear()
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100