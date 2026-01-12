---
title: UWPCom.h

---

# RDDLIb/UWPCom.h



## Namespaces

| Name           |
| -------------- |
| **[Windows::Storage](Windows.Storage)**  |
| **[Windows::Storage::Streams](Windows.Storage.Streams)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[PDF_POINT](Classes/structPDF__POINT.md)**  |
| struct | **[PDF_RECT](Classes/structPDF__RECT.md)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum| **[PDF_ERR](Files/UWPCom_8h.md#enum-pdf-err)** { err_ok, err_invalid_para, err_open, err_password, err_encrypt, err_bad_file} |
| enum| **[PDF_RENDER_MODE](Files/UWPCom_8h.md#enum-pdf-render-mode)** { mode_poor = 0, mode_normal = 1, mode_best = 2} |
| typedef struct _PDFDIB * | **[PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib)**  |
| typedef struct _PDF_BMP * | **[PDF_BMP](Files/UWPCom_8h.md#typedef-pdf-bmp)**  |
| typedef struct _PDF_MATRIX * | **[PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix)**  |
| typedef struct _PDF_PATH * | **[PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path)**  |
| typedef struct _PDF_INK * | **[PDF_INK](Files/UWPCom_8h.md#typedef-pdf-ink)**  |
| typedef struct _PDF_DOC * | **[PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| String | **[Global_getVersion](Files/UWPCom_8h.md#function-global-getversion)**() |
| int | **[Global_active](Files/UWPCom_8h.md#function-global-active)**(String^ serial) |
| void | **[Global_loadStdFont](Files/UWPCom_8h.md#function-global-loadstdfont)**(int index, const char * path) |
| bool | **[Global_SaveFont](Files/UWPCom_8h.md#function-global-savefont)**(const char * fname, const char * save_file) |
| void | **[Global_unloadStdFont](Files/UWPCom_8h.md#function-global-unloadstdfont)**(int index) |
| void | **[Global_setCMapsPath](Files/UWPCom_8h.md#function-global-setcmapspath)**(const char * cmaps, const char * umaps) |
| bool | **[Global_setCMYKICC](Files/UWPCom_8h.md#function-global-setcmykicc)**(const char * path) |
| void | **[Global_fontfileListStart](Files/UWPCom_8h.md#function-global-fontfileliststart)**() |
| void | **[Global_fontfileListAdd](Files/UWPCom_8h.md#function-global-fontfilelistadd)**(const char * font_file) |
| void | **[Global_fontfileListEnd](Files/UWPCom_8h.md#function-global-fontfilelistend)**() |
| bool | **[Global_fontfileMapping](Files/UWPCom_8h.md#function-global-fontfilemapping)**(const char * map_name, const char * name) |
| bool | **[Global_setDefaultFont](Files/UWPCom_8h.md#function-global-setdefaultfont)**(const char * collection, const char * font_name, bool fixed) |
| bool | **[Global_setAnnotFont](Files/UWPCom_8h.md#function-global-setannotfont)**(const char * font_name) |
| int | **[Global_getFaceCount](Files/UWPCom_8h.md#function-global-getfacecount)**() |
| const char * | **[Global_getFaceName](Files/UWPCom_8h.md#function-global-getfacename)**(int index) |
| [PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) | **[Global_dibGet](Files/UWPCom_8h.md#function-global-dibget)**([PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib, int width, int height) |
| void | **[Global_dibFree](Files/UWPCom_8h.md#function-global-dibfree)**([PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib) |
| void | **[Global_toDIBPoint](Files/UWPCom_8h.md#function-global-todibpoint)**([PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, const [PDF_POINT](Classes/structPDF__POINT.md) * ppoint, [PDF_POINT](Classes/structPDF__POINT.md) * dpoint) |
| void | **[Global_toPDFPoint](Files/UWPCom_8h.md#function-global-topdfpoint)**([PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, const [PDF_POINT](Classes/structPDF__POINT.md) * dpoint, [PDF_POINT](Classes/structPDF__POINT.md) * ppoint) |
| void | **[Global_toDIBRect](Files/UWPCom_8h.md#function-global-todibrect)**([PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, const [PDF_RECT](Classes/structPDF__RECT.md) * prect, [PDF_RECT](Classes/structPDF__RECT.md) * drect) |
| void | **[Global_toPDFRect](Files/UWPCom_8h.md#function-global-topdfrect)**([PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, const [PDF_RECT](Classes/structPDF__RECT.md) * drect, [PDF_RECT](Classes/structPDF__RECT.md) * prect) |
| void * | **[Global_dibGetData](Files/UWPCom_8h.md#function-global-dibgetdata)**([PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib) |
| int | **[Global_dibGetWidth](Files/UWPCom_8h.md#function-global-dibgetwidth)**([PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib) |
| int | **[Global_dibGetHeight](Files/UWPCom_8h.md#function-global-dibgetheight)**([PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib) |
| bool | **[Global_dibSaveJPG](Files/UWPCom_8h.md#function-global-dibsavejpg)**([PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib, const char * path, int quality) |
| void | **[Global_drawScroll](Files/UWPCom_8h.md#function-global-drawscroll)**(WriteableBitmap^ dst, [PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib1, [PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib2, int x, int y, int style, unsigned int back_side_clr) |
| bool | **[Global_drawAnnotIcon](Files/UWPCom_8h.md#function-global-drawannoticon)**(int annot_type, int icon, WriteableBitmap^ dib) |
| bool | **[Global_drawDashLine](Files/UWPCom_8h.md#function-global-drawdashline)**(const float * dash, int dash_cnt, WriteableBitmap^ dib) |
| bool | **[Global_drawLineHead](Files/UWPCom_8h.md#function-global-drawlinehead)**(int head, WriteableBitmap^ dib) |
| [PDF_BMP](Files/UWPCom_8h.md#typedef-pdf-bmp) | **[Global_lockBitmap](Files/UWPCom_8h.md#function-global-lockbitmap)**(WriteableBitmap^ dst) |
| [PDF_BMP](Files/UWPCom_8h.md#typedef-pdf-bmp) | **[Global_lockSoftBitmap](Files/UWPCom_8h.md#function-global-locksoftbitmap)**(SoftwareBitmap^ dst) |
| bool | **[Global_saveBitmapJPG](Files/UWPCom_8h.md#function-global-savebitmapjpg)**([PDF_BMP](Files/UWPCom_8h.md#typedef-pdf-bmp) data, const char * path, int quality) |
| void | **[Global_unlockBitmap](Files/UWPCom_8h.md#function-global-unlockbitmap)**([PDF_BMP](Files/UWPCom_8h.md#typedef-pdf-bmp) data) |
| void | **[Global_scaleDIB](Files/UWPCom_8h.md#function-global-scaledib)**([PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dst, [PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib) |
| void | **[Global_drawDIB](Files/UWPCom_8h.md#function-global-drawdib)**([PDF_BMP](Files/UWPCom_8h.md#typedef-pdf-bmp) dst, [PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib, int x, int y) |
| void | **[Global_drawRect](Files/UWPCom_8h.md#function-global-drawrect)**([PDF_BMP](Files/UWPCom_8h.md#typedef-pdf-bmp) dst, int color, int x, int y, int w, int h, int mode) |
| void | **[Global_eraseColor](Files/UWPCom_8h.md#function-global-erasecolor)**([PDF_BMP](Files/UWPCom_8h.md#typedef-pdf-bmp) dst, int color) |
| void | **[Global_setAnnotTransparency](Files/UWPCom_8h.md#function-global-setannottransparency)**(int color) |
| [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) | **[Matrix_create](Files/UWPCom_8h.md#function-matrix-create)**(float xx, float yx, float xy, float yy, float x0, float y0) |
| [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) | **[Matrix_createScale](Files/UWPCom_8h.md#function-matrix-createscale)**(float scalex, float scaley, float x0, float y0) |
| void | **[Matrix_invert](Files/UWPCom_8h.md#function-matrix-invert)**([PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix) |
| void | **[Matrix_transformPath](Files/UWPCom_8h.md#function-matrix-transformpath)**([PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path) |
| void | **[Matrix_transformInk](Files/UWPCom_8h.md#function-matrix-transformink)**([PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, [PDF_INK](Files/UWPCom_8h.md#typedef-pdf-ink) ink) |
| void | **[Matrix_transformRect](Files/UWPCom_8h.md#function-matrix-transformrect)**([PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| void | **[Matrix_transformPoint](Files/UWPCom_8h.md#function-matrix-transformpoint)**([PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, [PDF_POINT](Classes/structPDF__POINT.md) * point) |
| void | **[Matrix_destroy](Files/UWPCom_8h.md#function-matrix-destroy)**([PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix) |
| [PDF_INK](Files/UWPCom_8h.md#typedef-pdf-ink) | **[Ink_create](Files/UWPCom_8h.md#function-ink-create)**(float line_w, int color) |
| void | **[Ink_destroy](Files/UWPCom_8h.md#function-ink-destroy)**([PDF_INK](Files/UWPCom_8h.md#typedef-pdf-ink) ink) |
| void | **[Ink_onDown](Files/UWPCom_8h.md#function-ink-ondown)**([PDF_INK](Files/UWPCom_8h.md#typedef-pdf-ink) ink, float x, float y) |
| void | **[Ink_onMove](Files/UWPCom_8h.md#function-ink-onmove)**([PDF_INK](Files/UWPCom_8h.md#typedef-pdf-ink) ink, float x, float y) |
| void | **[Ink_onUp](Files/UWPCom_8h.md#function-ink-onup)**([PDF_INK](Files/UWPCom_8h.md#typedef-pdf-ink) ink, float x, float y) |
| int | **[Ink_getNodeCount](Files/UWPCom_8h.md#function-ink-getnodecount)**([PDF_INK](Files/UWPCom_8h.md#typedef-pdf-ink) ink) |
| int | **[Ink_getNode](Files/UWPCom_8h.md#function-ink-getnode)**([PDF_INK](Files/UWPCom_8h.md#typedef-pdf-ink) hand, int index, [PDF_POINT](Classes/structPDF__POINT.md) * pt) |
| [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) | **[Path_create](Files/UWPCom_8h.md#function-path-create)**() |
| void | **[Path_moveTo](Files/UWPCom_8h.md#function-path-moveto)**([PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path, float x, float y) |
| void | **[Path_lineTo](Files/UWPCom_8h.md#function-path-lineto)**([PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path, float x, float y) |
| void | **[Path_curveTo](Files/UWPCom_8h.md#function-path-curveto)**([PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path, float x1, float y1, float x2, float y2, float x3, float y3) |
| void | **[Path_closePath](Files/UWPCom_8h.md#function-path-closepath)**([PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path) |
| void | **[Path_destroy](Files/UWPCom_8h.md#function-path-destroy)**([PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path) |
| int | **[Path_getNodeCount](Files/UWPCom_8h.md#function-path-getnodecount)**([PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path) |
| int | **[Path_getNode](Files/UWPCom_8h.md#function-path-getnode)**([PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path, int index, [PDF_POINT](Classes/structPDF__POINT.md) * pt) |

## Types Documentation

### enum PDF_ERR

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| err_ok | |   |
| err_invalid_para | |   |
| err_open | |   |
| err_password | |   |
| err_encrypt | |   |
| err_bad_file | |   |




### enum PDF_RENDER_MODE

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| mode_poor | 0|   |
| mode_normal | 1|   |
| mode_best | 2|   |




### typedef PDF_DIB

```cpp
typedef struct _PDFDIB* PDF_DIB;
```


### typedef PDF_BMP

```cpp
typedef struct _PDF_BMP* PDF_BMP;
```


### typedef PDF_MATRIX

```cpp
typedef struct _PDF_MATRIX* PDF_MATRIX;
```


### typedef PDF_PATH

```cpp
typedef struct _PDF_PATH* PDF_PATH;
```


### typedef PDF_INK

```cpp
typedef struct _PDF_INK* PDF_INK;
```


### typedef PDF_DOC

```cpp
typedef struct _PDF_DOC* PDF_DOC;
```



## Functions Documentation

### function Global_getVersion

```cpp
String Global_getVersion()
```


### function Global_active

```cpp
int Global_active(
    String^ serial
)
```


### function Global_loadStdFont

```cpp
void Global_loadStdFont(
    int index,
    const char * path
)
```


### function Global_SaveFont

```cpp
bool Global_SaveFont(
    const char * fname,
    const char * save_file
)
```


### function Global_unloadStdFont

```cpp
void Global_unloadStdFont(
    int index
)
```


### function Global_setCMapsPath

```cpp
void Global_setCMapsPath(
    const char * cmaps,
    const char * umaps
)
```


### function Global_setCMYKICC

```cpp
bool Global_setCMYKICC(
    const char * path
)
```


### function Global_fontfileListStart

```cpp
void Global_fontfileListStart()
```


### function Global_fontfileListAdd

```cpp
void Global_fontfileListAdd(
    const char * font_file
)
```


### function Global_fontfileListEnd

```cpp
void Global_fontfileListEnd()
```


### function Global_fontfileMapping

```cpp
bool Global_fontfileMapping(
    const char * map_name,
    const char * name
)
```


### function Global_setDefaultFont

```cpp
bool Global_setDefaultFont(
    const char * collection,
    const char * font_name,
    bool fixed
)
```


### function Global_setAnnotFont

```cpp
bool Global_setAnnotFont(
    const char * font_name
)
```


### function Global_getFaceCount

```cpp
int Global_getFaceCount()
```


### function Global_getFaceName

```cpp
const char * Global_getFaceName(
    int index
)
```


### function Global_dibGet

```cpp
PDF_DIB Global_dibGet(
    PDF_DIB dib,
    int width,
    int height
)
```


### function Global_dibFree

```cpp
void Global_dibFree(
    PDF_DIB dib
)
```


### function Global_toDIBPoint

```cpp
void Global_toDIBPoint(
    PDF_MATRIX matrix,
    const PDF_POINT * ppoint,
    PDF_POINT * dpoint
)
```


### function Global_toPDFPoint

```cpp
void Global_toPDFPoint(
    PDF_MATRIX matrix,
    const PDF_POINT * dpoint,
    PDF_POINT * ppoint
)
```


### function Global_toDIBRect

```cpp
void Global_toDIBRect(
    PDF_MATRIX matrix,
    const PDF_RECT * prect,
    PDF_RECT * drect
)
```


### function Global_toPDFRect

```cpp
void Global_toPDFRect(
    PDF_MATRIX matrix,
    const PDF_RECT * drect,
    PDF_RECT * prect
)
```


### function Global_dibGetData

```cpp
void * Global_dibGetData(
    PDF_DIB dib
)
```


### function Global_dibGetWidth

```cpp
int Global_dibGetWidth(
    PDF_DIB dib
)
```


### function Global_dibGetHeight

```cpp
int Global_dibGetHeight(
    PDF_DIB dib
)
```


### function Global_dibSaveJPG

```cpp
bool Global_dibSaveJPG(
    PDF_DIB dib,
    const char * path,
    int quality
)
```


### function Global_drawScroll

```cpp
void Global_drawScroll(
    WriteableBitmap^ dst,
    PDF_DIB dib1,
    PDF_DIB dib2,
    int x,
    int y,
    int style,
    unsigned int back_side_clr
)
```


### function Global_drawAnnotIcon

```cpp
bool Global_drawAnnotIcon(
    int annot_type,
    int icon,
    WriteableBitmap^ dib
)
```


### function Global_drawDashLine

```cpp
bool Global_drawDashLine(
    const float * dash,
    int dash_cnt,
    WriteableBitmap^ dib
)
```


### function Global_drawLineHead

```cpp
bool Global_drawLineHead(
    int head,
    WriteableBitmap^ dib
)
```


### function Global_lockBitmap

```cpp
PDF_BMP Global_lockBitmap(
    WriteableBitmap^ dst
)
```


### function Global_lockSoftBitmap

```cpp
PDF_BMP Global_lockSoftBitmap(
    SoftwareBitmap^ dst
)
```


### function Global_saveBitmapJPG

```cpp
bool Global_saveBitmapJPG(
    PDF_BMP data,
    const char * path,
    int quality
)
```


### function Global_unlockBitmap

```cpp
void Global_unlockBitmap(
    PDF_BMP data
)
```


### function Global_scaleDIB

```cpp
void Global_scaleDIB(
    PDF_DIB dst,
    PDF_DIB dib
)
```


### function Global_drawDIB

```cpp
void Global_drawDIB(
    PDF_BMP dst,
    PDF_DIB dib,
    int x,
    int y
)
```


### function Global_drawRect

```cpp
void Global_drawRect(
    PDF_BMP dst,
    int color,
    int x,
    int y,
    int w,
    int h,
    int mode
)
```


### function Global_eraseColor

```cpp
void Global_eraseColor(
    PDF_BMP dst,
    int color
)
```


### function Global_setAnnotTransparency

```cpp
void Global_setAnnotTransparency(
    int color
)
```


### function Matrix_create

```cpp
PDF_MATRIX Matrix_create(
    float xx,
    float yx,
    float xy,
    float yy,
    float x0,
    float y0
)
```


### function Matrix_createScale

```cpp
PDF_MATRIX Matrix_createScale(
    float scalex,
    float scaley,
    float x0,
    float y0
)
```


### function Matrix_invert

```cpp
void Matrix_invert(
    PDF_MATRIX matrix
)
```


### function Matrix_transformPath

```cpp
void Matrix_transformPath(
    PDF_MATRIX matrix,
    PDF_PATH path
)
```


### function Matrix_transformInk

```cpp
void Matrix_transformInk(
    PDF_MATRIX matrix,
    PDF_INK ink
)
```


### function Matrix_transformRect

```cpp
void Matrix_transformRect(
    PDF_MATRIX matrix,
    PDF_RECT * rect
)
```


### function Matrix_transformPoint

```cpp
void Matrix_transformPoint(
    PDF_MATRIX matrix,
    PDF_POINT * point
)
```


### function Matrix_destroy

```cpp
void Matrix_destroy(
    PDF_MATRIX matrix
)
```


### function Ink_create

```cpp
PDF_INK Ink_create(
    float line_w,
    int color
)
```


### function Ink_destroy

```cpp
void Ink_destroy(
    PDF_INK ink
)
```


### function Ink_onDown

```cpp
void Ink_onDown(
    PDF_INK ink,
    float x,
    float y
)
```


### function Ink_onMove

```cpp
void Ink_onMove(
    PDF_INK ink,
    float x,
    float y
)
```


### function Ink_onUp

```cpp
void Ink_onUp(
    PDF_INK ink,
    float x,
    float y
)
```


### function Ink_getNodeCount

```cpp
int Ink_getNodeCount(
    PDF_INK ink
)
```


### function Ink_getNode

```cpp
int Ink_getNode(
    PDF_INK hand,
    int index,
    PDF_POINT * pt
)
```


### function Path_create

```cpp
PDF_PATH Path_create()
```


### function Path_moveTo

```cpp
void Path_moveTo(
    PDF_PATH path,
    float x,
    float y
)
```


### function Path_lineTo

```cpp
void Path_lineTo(
    PDF_PATH path,
    float x,
    float y
)
```


### function Path_curveTo

```cpp
void Path_curveTo(
    PDF_PATH path,
    float x1,
    float y1,
    float x2,
    float y2,
    float x3,
    float y3
)
```


### function Path_closePath

```cpp
void Path_closePath(
    PDF_PATH path
)
```


### function Path_destroy

```cpp
void Path_destroy(
    PDF_PATH path
)
```


### function Path_getNodeCount

```cpp
int Path_getNodeCount(
    PDF_PATH path
)
```


### function Path_getNode

```cpp
int Path_getNode(
    PDF_PATH path,
    int index,
    PDF_POINT * pt
)
```




## Source code

```cpp
#pragma once
#include <windows.h>
#include <collection.h>
#include <ppltasks.h>
using namespace Platform;
using namespace Windows::Storage;
using namespace Windows::Storage::Streams;
using namespace Windows::UI::Xaml::Media::Imaging;
using namespace Windows::Graphics::Imaging;

#ifdef __cplusplus
class IPDFStream
{
public:
    virtual bool Writeable() const = 0;
    virtual unsigned long long GetLen() const = 0;
    virtual unsigned long long GetPos() const = 0;
    virtual bool SetPos( unsigned long long off ) = 0;
    virtual unsigned int Read( void *pBuf, unsigned int dwBuf ) = 0;
    virtual unsigned int Write( const void *pBuf, unsigned int dwBuf ) = 0;
    virtual void Close() = 0;
    virtual void Flush() = 0;
};

class IPDFJSDelegate
{
public:
    virtual void OnConsole(int cmd, const char *para) = 0;
    virtual int OnAlert(int btn, const char *msg, const char *title) = 0;
    virtual bool OnDocClose() = 0;
    virtual char *OnTmpFile() = 0;
    virtual void OnUncaughtException(int code, const char *msg) = 0;
};

extern "C" {
#endif
typedef enum
{
    err_ok,
    err_invalid_para,
    err_open,
    err_password,
    err_encrypt,
    err_bad_file,
}PDF_ERR;
typedef enum
{
    mode_poor = 0,
    mode_normal = 1,
    mode_best = 2,
}PDF_RENDER_MODE;
typedef struct
{
    float x;
    float y;
}PDF_POINT;
typedef struct
{
    float left;
    float top;
    float right;
    float bottom;
}PDF_RECT;

typedef struct _PDFDIB* PDF_DIB;
typedef struct _PDF_BMP* PDF_BMP;
typedef struct _PDF_MATRIX* PDF_MATRIX;
typedef struct _PDF_PATH* PDF_PATH;
typedef struct _PDF_INK* PDF_INK;
typedef struct _PDF_DOC* PDF_DOC;

String^ Global_getVersion();
int Global_active(String^ serial);
//load starnard font from path
void Global_loadStdFont(int index, const char* path);
//reserved
bool Global_SaveFont(const char* fname, const char* save_file);
//unload standard font
void Global_unloadStdFont(int index);
//set cmaps path
void Global_setCMapsPath(const char* cmaps, const char* umaps);
bool Global_setCMYKICC(const char* path);
//create font list
void Global_fontfileListStart();
//add a true type font file to font list
void Global_fontfileListAdd(const char* font_file);
//end font list
void Global_fontfileListEnd();
bool Global_fontfileMapping(const char* map_name, const char* name);
//set default font
bool Global_setDefaultFont(const char* collection, const char* font_name, bool fixed);
//set annotation font for editing mostly for edit-box/combo-box
bool Global_setAnnotFont(const char* font_name);
int Global_getFaceCount();
const char* Global_getFaceName(int index);
//create a DIB object
PDF_DIB Global_dibGet(PDF_DIB dib, int width, int height);
//free DIB object.
void Global_dibFree(PDF_DIB dib);
void Global_toDIBPoint(PDF_MATRIX matrix, const PDF_POINT* ppoint, PDF_POINT* dpoint);
void Global_toPDFPoint(PDF_MATRIX matrix, const PDF_POINT* dpoint, PDF_POINT* ppoint);
void Global_toDIBRect(PDF_MATRIX matrix, const PDF_RECT* prect, PDF_RECT* drect);
void Global_toPDFRect(PDF_MATRIX matrix, const PDF_RECT* drect, PDF_RECT* prect);
//get pixels data from DIB object
void* Global_dibGetData(PDF_DIB dib);
int Global_dibGetWidth(PDF_DIB dib);
int Global_dibGetHeight(PDF_DIB dib);
bool Global_dibSaveJPG(PDF_DIB dib, const char* path, int quality);
void Global_drawScroll(WriteableBitmap^ dst, PDF_DIB dib1, PDF_DIB dib2, int x, int y, int style, unsigned int back_side_clr);
bool Global_drawAnnotIcon(int annot_type, int icon, WriteableBitmap^ dib);
bool Global_drawDashLine(const float* dash, int dash_cnt, WriteableBitmap^ dib);
bool Global_drawLineHead(int head, WriteableBitmap^ dib);
PDF_BMP Global_lockBitmap(WriteableBitmap^ dst);
PDF_BMP Global_lockSoftBitmap(SoftwareBitmap^ dst);
bool Global_saveBitmapJPG(PDF_BMP data, const char* path, int quality);
void Global_unlockBitmap(PDF_BMP data);
void Global_scaleDIB(PDF_DIB dst, PDF_DIB dib);
void Global_drawDIB(PDF_BMP dst, PDF_DIB dib, int x, int y);
void Global_drawRect(PDF_BMP dst, int color, int x, int y, int w, int h, int mode);
void Global_eraseColor(PDF_BMP dst, int color);
void Global_setAnnotTransparency(int color);

//create a matrix object
PDF_MATRIX Matrix_create(float xx, float yx, float xy, float yy, float x0, float y0);
PDF_MATRIX Matrix_createScale(float scalex, float scaley, float x0, float y0);
void Matrix_invert(PDF_MATRIX matrix);
void Matrix_transformPath(PDF_MATRIX matrix, PDF_PATH path);
void Matrix_transformInk(PDF_MATRIX matrix, PDF_INK ink);
void Matrix_transformRect(PDF_MATRIX matrix, PDF_RECT* rect);
void Matrix_transformPoint(PDF_MATRIX matrix, PDF_POINT* point);
void Matrix_destroy(PDF_MATRIX matrix);

//create a Ink object
PDF_INK Ink_create(float line_w, int color);
void Ink_destroy(PDF_INK ink);
void Ink_onDown(PDF_INK ink, float x, float y);
void Ink_onMove(PDF_INK ink, float x, float y);
void Ink_onUp(PDF_INK ink, float x, float y);
int Ink_getNodeCount(PDF_INK ink);
int Ink_getNode(PDF_INK hand, int index, PDF_POINT* pt);

PDF_PATH Path_create();
void Path_moveTo(PDF_PATH path, float x, float y);
void Path_lineTo(PDF_PATH path, float x, float y);
void Path_curveTo(PDF_PATH path, float x1, float y1, float x2, float y2, float x3, float y3);
void Path_closePath(PDF_PATH path);
void Path_destroy(PDF_PATH path);
int Path_getNodeCount(PDF_PATH path);
int Path_getNode(PDF_PATH path, int index, PDF_POINT* pt);

#ifdef __cplusplus
}
#endif
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
