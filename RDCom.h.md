---
title: RDCom.h

---

# RDDLIb/RDCom.h



## Namespaces

| Name           |
| -------------- |
| **[RDDLib](RDDLib)**  |
| **[RDDLib::pdf](RDDLib.pdf)**  |
| **[RDDLib::docx](RDDLib.docx)**  |
| **[RDDLib::comm](RDDLib.comm)**  |
| **[Platform](Platform)**  |
| **[Windows::Graphics::Imaging](Windows.Graphics.Imaging)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[RDDLib::comm::RDPoint](RDDLib.comm.RDPoint)**  |
| struct | **[RDDLib::comm::RDRect](RDDLib.comm.RDRect)**  |
| class | **[RDDLib::comm::sealed](RDDLib.comm.sealed)**  |
| interface | **[RDDLib::comm::IRDStream](RDDLib.comm.IRDStream)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| char * | **[cvt_str_cstr](RDCom.h#function-cvt-str-cstr)**(String^ str) |
| String | **[cvt_cstr_str](RDCom.h#function-cvt-cstr-str)**(const char * str) |


## Functions Documentation

### function cvt_str_cstr

```cpp
char * cvt_str_cstr(
    String^ str
)
```


### function cvt_cstr_str

```cpp
String cvt_cstr_str(
    const char * str
)
```




## Source code

```cpp
#pragma once
#include "UWPCom.h"
#include <stdlib.h>
#include <windows.h>

using namespace Platform;
using namespace Windows::Graphics::Imaging;
char* cvt_str_cstr(String^ str);
String^ cvt_cstr_str(const char* str);

namespace RDDLib
{
    namespace pdf
    {
        ref class PDFPage;
        ref class PDFAnnot;
        ref class PDFPageContent;
    }
    namespace docx
    {
        ref class DOCXPage;
        ref class DOCXDoc;
    }
    namespace comm
    {
        ref class RDBmp;
        public enum class RD_RENDER_MODE
        {
            mode_poor = 0,
            mode_normal = 1,
            mode_best = 2,
        };
        public enum class RD_ERROR
        {
            err_ok,
            err_invalid_para,
            err_open,
            err_password,
            err_encrypt,
            err_bad_file,
        };
        public value struct RDPoint
        {
            float x;
            float y;
        };
        public value struct RDRect
        {
            float left;
            float top;
            float right;
            float bottom;
        };
        public ref class RDGlobal sealed
        {
        public:
            static void SetCMapsPath(String^ cpath, String^ upath)
            {
                char* cp = cvt_str_cstr(cpath);
                char* up = cvt_str_cstr(upath);
                Global_setCMapsPath(cp, up);
                free(cp);
                free(up);
            }
            static Boolean SetCMYKICC(String^ path)
            {
                char* cp = cvt_str_cstr(path);
                bool ret = Global_setCMYKICC(cp);
                free(cp);
                return ret;
            }
            static void FontFileListStart()
            {
                Global_fontfileListStart();
            }
            static void FontFileListAdd(String^ path)
            {
                char* cp = cvt_str_cstr(path);
                Global_fontfileListAdd(cp);
                free(cp);
            }
            static void FontFileListEnd()
            {
                Global_fontfileListEnd();
            }
            static bool FontFileMapping(String^ map_name, String^ name)
            {
                char* mname = cvt_str_cstr(map_name);
                char* dname = cvt_str_cstr(name);
                bool ret = Global_fontfileMapping(mname, dname);
                free(mname);
                free(dname);
                return ret;
            }
            static int GetFaceCount()
            {
                return Global_getFaceCount();
            }
            static String^ GetFaceName(int index)
            {
                return cvt_cstr_str(Global_getFaceName(index));
            }
            static Boolean SetDefaultFont(String^ collection, String^ name, Boolean fixed)
            {
                char* cc = cvt_str_cstr(collection);
                char* cn = cvt_str_cstr(name);
                bool ret = Global_setDefaultFont(cc, cn, fixed);
                free(cc);
                free(cn);
                return ret;
            }
            static void LoadStdFont(int index, String^ path)
            {
                char* cp = cvt_str_cstr(path);
                Global_loadStdFont(index, cp);
                free(cp);
            }
            static Boolean SetAnnotFont(String^ name)
            {
                char* cn = cvt_str_cstr(name);
                bool ret = Global_setAnnotFont(cn);
                free(cn);
                return ret;
            }
            static void SetAnnotTransparence(unsigned int color)
            {
                Global_setAnnotTransparency(color);
            }
            static String^ GetVersion()
            {
                return Global_getVersion();
            }
            static int ActiveLicense(String^ serial)
            {
                return Global_active(serial);
            }
            static property float ZoomLevel
            {
                float get() { return zoom_level; }
                void set(float level) { zoom_level = level; }
            }
            static bool drawAnnotIcon(int atype, int icon, WriteableBitmap^ bmp)
            {
                return Global_drawAnnotIcon(atype, icon, bmp);
            }
            static void drawDashLine(const Array<float>^ dash, WriteableBitmap^ bmp)
            {
                if (dash && dash->Length > 0)
                    Global_drawDashLine(dash->Data, dash->Length, bmp);
                else
                    Global_drawDashLine(NULL, 0, bmp);
            }
            static void drawLineHead(int head, WriteableBitmap^ bmp)
            {
                Global_drawLineHead(head, bmp);
            }
        private:
            static float zoom_level;
        };

        public ref class RDDIB sealed
        {
        public:
            RDDIB(int w, int h)
            {
                m_dib = Global_dibGet(NULL, w, h);
                //SoftwareBitmapSource^ source = ref new SoftwareBitmapSource();
                //source->SetBitmapAsync(m_bmp);
            }
            void Resize(int w, int h)
            {
                m_dib = Global_dibGet(m_dib, w, h);
            }
            Boolean SaveJPG(String^ path, int quality)
            {
                const wchar_t* wtxt = path->Data();
                char tmp[512];
                ::WideCharToMultiByte(CP_ACP, 0, wtxt, -1, tmp, 512, NULL, NULL);
                return Global_dibSaveJPG(m_dib, tmp, quality);
            }
            void Reset(unsigned int color)
            {
                int w = Global_dibGetWidth(m_dib);
                int h = Global_dibGetHeight(m_dib);
                unsigned int* dat_cur = (unsigned int*)Global_dibGetData(m_dib);
                unsigned int* dat_end = dat_cur + (w * h);
                while (dat_cur < dat_end) *dat_cur++ = color;
            }
            void DrawDIB(RDDIB^ src, int x, int y)
            {
                int sx = 0;
                int sy = 0;
                int dx = x;
                int dy = y;
                int dw = Global_dibGetWidth(m_dib);
                int dh = Global_dibGetHeight(m_dib);
                int sw = Global_dibGetWidth(src->m_dib);
                int sh = Global_dibGetHeight(src->m_dib);
                if (dx < 0)
                {
                    sx -= dx;
                    dx = 0;
                }
                if (dy < 0)
                {
                    sy -= dy;
                    dy = 0;
                }
                int w = dw - dx;
                int h = dh - dy;
                int w1 = sw - sx;
                int h1 = sh - sy;
                if (w < w1) w = w1;
                if (h < h1) h = h1;

                BYTE* psrc = (BYTE*)Global_dibGetData(src->m_dib) + ((sy * sw + sx) << 2);
                BYTE* pdst = (BYTE*)Global_dibGetData(m_dib) + ((dy * dw + dx) << 2);
                while (h > 0)
                {
                    cpy_clr((unsigned int*)pdst, (const unsigned int*)psrc, w);
                    pdst += (dw << 2);
                    psrc += (sw << 2);
                    h--;
                }
            }
            property int Width
            {
                int get() { return Global_dibGetWidth(m_dib); }
            }
            property int Height
            {
                int get() { return Global_dibGetHeight(m_dib); }
            }
            property Array<BYTE>^ Data
            {
                Array<BYTE>^ get()
                {
                    int w = Global_dibGetWidth(m_dib);
                    int h = Global_dibGetHeight(m_dib);
                    BYTE* dat = (BYTE*)Global_dibGetData(m_dib);
                    return ArrayReference<BYTE>(dat, w * h * 4);
                }
            }
        private:
            ~RDDIB()
            {
                Global_dibFree(m_dib);
                m_dib = NULL;
            }
            ID2D1Bitmap1* genDXBmp(ID2D1DeviceContext* ctx)
            {
                D2D1_SIZE_U size;
                size.width = Global_dibGetWidth(m_dib);
                size.height = Global_dibGetHeight(m_dib);
                BYTE* dat = (BYTE*)Global_dibGetData(m_dib);
                D2D1_BITMAP_PROPERTIES1 bitmapProperties = D2D1::BitmapProperties1(D2D1_BITMAP_OPTIONS_NONE,
                    D2D1::PixelFormat(DXGI_FORMAT_B8G8R8A8_UNORM, D2D1_ALPHA_MODE_PREMULTIPLIED),
                    96, 96);
                ID2D1Bitmap1* bmp = NULL;
                ctx->CreateBitmap(size, dat, size.width << 2, &bitmapProperties, &bmp);
                return bmp;
            }
            static inline void cpy_clr(unsigned int* dst, const unsigned int* src, int count)
            {
                unsigned int* dst_end = dst + count;
                while (dst < dst_end) *dst++ = *src++;
            }
            friend RDBmp;
            friend RDDLib::pdf::PDFPage;
            friend RDDLib::pdf::PDFAnnot;
            friend RDDLib::docx::DOCXPage;
            //friend class RDPDFLib::view::DXBlock;
            PDF_DIB m_dib;
        };

        //extern byte g_tiny_bmp[];
        public ref class RDBmp sealed
        {
        public:
            RDBmp(int w, int h)
            {
                m_w = w;
                m_h = h;
                m_dib = ref new WriteableBitmap(w, h);
                m_bmp = Global_lockBitmap(m_dib);
            }
            property int Width
            {
                int get() { return m_w; }
            }
            property int Height
            {
                int get() { return m_h; }
            }
            property WriteableBitmap^ Data
            {
                WriteableBitmap^ get()
                {
                    return m_dib;
                }
            }
            void Reset(unsigned int color)
            {
                Global_eraseColor(m_bmp, color);
            }
            Boolean SaveJPG(String^ path, int quality)
            {
                const wchar_t* wtxt = path->Data();
                char tmp[512];
                ::WideCharToMultiByte(CP_ACP, 0, wtxt, -1, tmp, 512, NULL, NULL);
                return Global_saveBitmapJPG(m_bmp, tmp, quality);
            }
            WriteableBitmap^ Detach()
            {
                if (m_bmp)
                {
                    Global_unlockBitmap(m_bmp);
                    m_bmp = NULL;
                    WriteableBitmap^ ret = m_dib;
                    m_dib = nullptr;
                    return ret;
                }
                else return nullptr;
            }
            void DrawDIB(RDDIB^ src, int x, int y)
            {
                if (src) Global_drawDIB(m_bmp, src->m_dib, x, y);
            }
            virtual ~RDBmp()
            {
                if (m_bmp)
                {
                    Global_unlockBitmap(m_bmp);
                    m_bmp = NULL;
                    m_dib = nullptr;
                }
            }
        internal:
            friend RDDLib::pdf::PDFPage;
            friend RDDLib::pdf::PDFAnnot;
            WriteableBitmap^ m_dib;
            PDF_BMP m_bmp;
            int m_w;
            int m_h;
        };
        public interface class IRDStream
        {
        public:
            bool Writeable();
            long long GetLength();
            long long GetPosition();
            bool SetPosition(long long pos);
            int Read(WriteOnlyArray<BYTE>^ buf);
            int Write(const Array<BYTE>^ buf);
            void Close();
            void Flush();
        };
        public ref class RDSoftBmp sealed
        {
        public:
            RDSoftBmp(int w, int h)
            {
                m_w = w;
                m_h = h;
                m_dib = ref new SoftwareBitmap(BitmapPixelFormat::Bgra8, w, h, BitmapAlphaMode::Premultiplied);
                m_bmp = Global_lockSoftBitmap(m_dib);
            }
            property int Width
            {
                int get() { return m_w; }
            }
            property int Height
            {
                int get() { return m_h; }
            }
            property SoftwareBitmap^ Data
            {
                SoftwareBitmap^ get()
                {
                    return m_dib;
                }
            }
            void Reset(unsigned int color)
            {
                Global_eraseColor(m_bmp, color);
            }
            Boolean SaveJPG(String^ path, int quality)
            {
                const wchar_t* wtxt = path->Data();
                char tmp[512];
                ::WideCharToMultiByte(CP_ACP, 0, wtxt, -1, tmp, 512, NULL, NULL);
                return Global_saveBitmapJPG(m_bmp, tmp, quality);
            }
        private:
            ~RDSoftBmp()
            {
                Global_unlockBitmap(m_bmp);
                m_dib = nullptr;
            }
            friend RDDLib::pdf::PDFPage;
            friend RDDLib::pdf::PDFAnnot;
            SoftwareBitmap^ m_dib;
            PDF_BMP m_bmp;
            int m_w;
            int m_h;
        };
        public ref class RDPath sealed
        {
        public:
            RDPath()
            {
                m_path = Path_create();
            }
            void MoveTo(float x, float y)
            {
                Path_moveTo(m_path, x, y);
            }
            void LineTo(float x, float y)
            {
                Path_lineTo(m_path, x, y);
            }
            void CurveTo(float x1, float y1, float x2, float y2, float x3, float y3)
            {
                Path_curveTo(m_path, x1, y1, x2, y2, x3, y3);
            }
            void Close()
            {
                Path_closePath(m_path);
            }
            property int NodesCnt
            {
                int get() { return Path_getNodeCount(m_path); }
            }
            int GetOP(int index)
            {
                PDF_POINT pt;
                return Path_getNode(m_path, index, &pt);
            }
            RDPoint GetPoint(int index)
            {
                PDF_POINT pt;
                Path_getNode(m_path, index, &pt);
                return *(RDPoint*)&pt;
            }
        private:
            RDPath(PDF_PATH path)
            {
                m_path = path;
            }
            friend ref class RDMatrix;
            friend pdf::PDFPageContent;
            friend pdf::PDFPage;
            friend pdf::PDFAnnot;
            ~RDPath()
            {
                Path_destroy(m_path);
            }
            PDF_PATH m_path;
        };
        public ref class RDInk sealed
        {
        public:
            RDInk(float width, unsigned int color)
            {
                m_ink = Ink_create(width, color);
            }
            void Down(float x, float y)
            {
                Ink_onDown(m_ink, x, y);
            }
            void Move(float x, float y)
            {
                Ink_onMove(m_ink, x, y);
            }
            void Up(float x, float y)
            {
                Ink_onUp(m_ink, x, y);
            }
            property int NodesCnt
            {
                int get() { return Ink_getNodeCount(m_ink); }
            }
            int GetOP(int index)
            {
                PDF_POINT pt;
                return Ink_getNode(m_ink, index, &pt);
            }
            RDPoint GetPoint(int index)
            {
                PDF_POINT pt;
                Ink_getNode(m_ink, index, &pt);
                return *(RDPoint*)&pt;
            }
        private:
            friend ref class RDMatrix;
            friend pdf::PDFPage;
            ~RDInk()
            {
                Ink_destroy(m_ink);
            }
            PDF_INK m_ink;
        };
        public ref class RDMatrix sealed
        {
        public:
            RDMatrix(float scalex, float scaley, float x0, float y0)
            {
                m_mat = Matrix_createScale(scalex, scaley, x0, y0);
            }
            RDMatrix(float xx, float yx, float xy, float yy, float x0, float y0)
            {
                m_mat = Matrix_create(xx, yx, xy, yy, x0, y0);
            }
            void Invert()
            {
                Matrix_invert(m_mat);
            }
            void TransformPath(RDPath^ path)
            {
                Matrix_transformPath(m_mat, path->m_path);
            }
            void TransformInk(RDInk^ ink)
            {
                Matrix_transformInk(m_mat, ink->m_ink);
            }
            RDRect TransformRect(RDRect rect)
            {
                Matrix_transformRect(m_mat, (PDF_RECT*)&rect);
                return rect;
            }
            RDPoint TransformPoint(RDPoint point)
            {
                Matrix_transformPoint(m_mat, (PDF_POINT*)&point);
                return point;
            }
        private:
            RDMatrix()
            {
                m_mat = NULL;
            }
            friend pdf::PDFPage;
            friend pdf::PDFPageContent;
            ~RDMatrix()
            {
                Matrix_destroy(m_mat);
            }
            PDF_MATRIX m_mat;
        };
    }
}
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
