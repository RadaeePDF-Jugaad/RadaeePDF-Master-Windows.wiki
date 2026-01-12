---
title: DOCXViewer.h

---

# RDDLIb/DOCXViewer.h



## Namespaces

| Name           |
| -------------- |
| **[RDDLib](RDDLib)**  |
| **[RDDLib::reader](RDDLib.reader)**  |
| **[Windows::Foundation](Windows.Foundation)**  |
| **[Windows::UI::Xaml](Windows.UI.Xaml)**  |
| **[Windows::UI::Xaml::Controls](Windows.UI.Xaml.Controls)**  |
| **[Windows::UI::Xaml::Input](Windows.UI.Xaml.Input)**  |
| **[Windows::UI::Input](Windows.UI.Input)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[RDDLib::reader::sealed](RDDLib.reader.sealed)**  |
| interface | **[RDDLib::reader::IDOCXViewListener](RDDLib.reader.IDOCXViewListener)**  |




## Source code

```cpp
#pragma once
#include "RDDOCX.h"
#include "RDDOCXVLayout.h"
#include "RDDOCXVSel.h"
#include "RDDOCXVCallback.h"
#include "RDViewer.h"
#include <Windows.h>
using namespace RDDLib::docx;
using namespace RDDLib::docxv;
using namespace Windows::Foundation;
using namespace Windows::UI::Xaml;
using namespace Windows::UI::Xaml::Media;
using namespace Windows::UI::Xaml::Controls;
using namespace Windows::UI::Xaml::Input;
using namespace Windows::UI::Xaml::Shapes;
using namespace Windows::UI::Input;

namespace RDDLib
{
    namespace reader
    {
        public ref class DOCXVCanvas sealed: public Canvas
        {
        public:
            DOCXVCanvas() : Canvas()
            {
                IsHitTestVisible = false;
                Visibility = Windows::UI::Xaml::Visibility::Visible;
            }
            virtual ~DOCXVCanvas()
            {
                clear();
            }
            void fill_rect(RDRect rect, Windows::UI::Color clr)
            {
                Rectangle^ rect1 = ref new Rectangle();
                rect1->SetValue(Canvas::LeftProperty, rect.left);
                rect1->SetValue(Canvas::TopProperty, rect.top);
                rect1->Width = (rect.right - rect.left);
                rect1->Height = (rect.bottom - rect.top);
                rect1->Fill = ref new SolidColorBrush(clr);
                Children->Append(rect1);
            }
            void draw_rect(RDRect rect, float width, unsigned int color)
            {
                Rectangle^ rect1 = ref new Rectangle();
                Windows::UI::Color clr;
                clr.A = (byte)(color >> 24);
                clr.R = (byte)(color >> 16);
                clr.G = (byte)(color >> 8);
                clr.B = (byte)(color);
                rect1->Stroke = ref new SolidColorBrush(clr);
                rect1->StrokeThickness = width;
                rect1->SetValue(Canvas::LeftProperty, rect.left);
                rect1->SetValue(Canvas::TopProperty, rect.top);
                rect1->Width = rect.right - rect.left;
                rect1->Height = rect.bottom - rect.top;
                Children->Append(rect1);
            }
            int draw_ink(RDInk^ ink, Path^ path, int pos, float offsetx, float offsety)
            {
                int cur = 0;
                int cnt = ink->NodesCnt;
                RDPoint pt;
                PathGeometry^ inkg = (PathGeometry^)path->Data;
                PathFigure^ inkf = inkg->Figures->GetAt(inkg->Figures->Size - 1);
                LineSegment^ line;
                Windows::UI::Xaml::Media::BezierSegment^ bezier;
                Point ppt;
                for (cur = pos; cur < cnt; cur++)
                {
                    switch (ink->GetOP(cur))
                    {
                    case 0:
                        pt = ink->GetPoint(cur);
                        ppt.X = pt.x + offsetx;
                        ppt.Y = pt.y + offsety;
                        inkf->StartPoint = ppt;
                        break;
                    case 1:
                        pt = ink->GetPoint(cur);
                        line = ref new LineSegment();
                        ppt.X = pt.x + offsetx;
                        ppt.Y = pt.y + offsety;
                        line->Point = ppt;
                        inkf->Segments->Append(line);
                        break;
                    case 2:
                        pt = ink->GetPoint(cur);
                        bezier = ref new Windows::UI::Xaml::Media::BezierSegment();
                        ppt.X = pt.x + offsetx;
                        ppt.Y = pt.y + offsety;
                        bezier->Point1 = ppt;
                        bezier->Point2 = ppt;
                        pt = ink->GetPoint(cur + 1);
                        ppt.X = pt.x + offsetx;
                        ppt.Y = pt.y + offsety;
                        bezier->Point3 = ppt;
                        cur++;
                        inkf->Segments->Append(bezier);
                        break;
                    }
                }
                Children->Append(path);
                return cnt;
            }
            int draw_polygon(RDPath^ polygon, Path^ path, int pos, float offsetx, float offsety)
            {
                int cur = 0;
                int cnt = polygon->NodesCnt;
                RDPoint pt;
                PathGeometry^ inkg = (PathGeometry^)path->Data;
                PathFigure^ inkf = inkg->Figures->GetAt(0);
                LineSegment^ line;
                Point ppt;
                Point ppts;
                Windows::Foundation::Size dotsz;
                dotsz.Width = 10;
                dotsz.Height = 10;
                for (cur = pos; cur < cnt; cur++)
                {
                    switch (polygon->GetOP(cur))
                    {
                    case 0:
                        pt = polygon->GetPoint(cur);
                        ppt.X = pt.x + offsetx;
                        ppt.Y = pt.y + offsety;
                        inkf->StartPoint = ppt;
                        break;
                    case 1:
                        pt = polygon->GetPoint(cur);
                        line = ref new LineSegment();
                        ppt.X = pt.x + offsetx;
                        ppt.Y = pt.y + offsety;
                        line->Point = ppt;
                        inkf->Segments->Append(line);
                        break;
                    }
                    PathFigure^ dotc = ref new PathFigure();
                    ppts = ppt;
                    ppts.X += 10;
                    dotc->StartPoint = ppts;
                    Windows::UI::Xaml::Media::ArcSegment^ dot = ref new Windows::UI::Xaml::Media::ArcSegment();
                    dot->IsLargeArc = true;
                    ppts.Y += 0.01;
                    dot->Point = ppts;
                    dot->Size = dotsz;
                    //dot->SweepDirection = SweepDirection::Clockwise;
                    dotc->Segments->Append(dot);
                    dotc->IsClosed = true;
                    inkg->Figures->Append(dotc);
                }
                Children->Append(path);
                return cnt;
            }
            int draw_polyline(RDPath^ polygon, Path^ path, int pos, float offsetx, float offsety)
            {
                int cur = 0;
                int cnt = polygon->NodesCnt;
                RDPoint pt;
                PathGeometry^ inkg = (PathGeometry^)path->Data;
                PathFigure^ inkf = inkg->Figures->GetAt(0);
                LineSegment^ line;
                Point ppt;
                Point ppts;
                Windows::Foundation::Size dotsz;
                dotsz.Width = 10;
                dotsz.Height = 10;
                for (cur = pos; cur < cnt; cur++)
                {
                    switch (polygon->GetOP(cur))
                    {
                    case 0:
                        pt = polygon->GetPoint(cur);
                        ppt.X = pt.x + offsetx;
                        ppt.Y = pt.y + offsety;
                        inkf->StartPoint = ppt;
                        break;
                    case 1:
                        pt = polygon->GetPoint(cur);
                        line = ref new LineSegment();
                        ppt.X = pt.x + offsetx;
                        ppt.Y = pt.y + offsety;
                        line->Point = ppt;
                        inkf->Segments->Append(line);
                        break;
                    }
                    PathFigure^ dotc = ref new PathFigure();
                    ppts = ppt;
                    ppts.X += 10;
                    dotc->StartPoint = ppts;
                    Windows::UI::Xaml::Media::ArcSegment^ dot = ref new Windows::UI::Xaml::Media::ArcSegment();
                    dot->IsLargeArc = true;
                    ppts.Y += 0.01;
                    dot->Point = ppts;
                    dot->Size = dotsz;
                    dotc->Segments->Append(dot);
                    dotc->IsClosed = true;
                    inkg->Figures->Append(dotc);
                }
                Children->Append(path);
                return cnt;
            }
            void draw_stamps(const Array <RDPoint>^ pts, int cnt, WriteableBitmap ^bmp, float offsetx, float offsety)
            {
                int cur = 0;
                cnt <<= 1;
                for (cur = 0; cur < cnt; cur += 2)
                {
                    RDPoint pt0 = pts[cur];
                    RDPoint pt1 = pts[cur + 1];
                    Image^ rect = ref new Image();
                    if (pt0.x > pt1.x)
                    {
                        rect->SetValue(Canvas::LeftProperty, pt1.x + offsetx);
                        rect->Width = pt0.x - pt1.x;
                    }
                    else
                    {
                        rect->SetValue(Canvas::LeftProperty, pt0.x + offsetx);
                        rect->Width = pt1.x - pt0.x;
                    }
                    if (pt0.y > pt1.y)
                    {
                        rect->SetValue(Canvas::TopProperty, pt1.y + offsety);
                        rect->Height = pt0.y - pt1.y;
                    }
                    else
                    {
                        rect->SetValue(Canvas::TopProperty, pt0.y + offsety);
                        rect->Height = pt1.y - pt0.y;
                    }
                    rect->Stretch = Stretch::Fill;
                    rect->Source = bmp;
                    Children->Append(rect);
                }
            }
            void draw_rects(const Array <RDPoint> ^pts, int cnt, float width, unsigned int color, float offsetx, float offsety)
            {
                Windows::UI::Color clr;
                clr.A = (byte)(color >> 24);
                clr.R = (byte)(color >> 16);
                clr.G = (byte)(color >> 8);
                clr.B = (byte)(color);
                SolidColorBrush^ br = ref new SolidColorBrush(clr);
                int cur = 0;
                cnt <<= 1;
                for (cur = 0; cur < cnt; cur += 2)
                {
                    RDPoint pt0 = pts[cur];
                    RDPoint pt1 = pts[cur + 1];
                    Rectangle^ rect = ref new Rectangle();
                    rect->StrokeThickness = width;
                    rect->Stroke = br;
                    if (pt0.x > pt1.x)
                    {
                        rect->SetValue(Canvas::LeftProperty, pt1.x + offsetx);
                        rect->Width = pt0.x - pt1.x;
                    }
                    else
                    {
                        rect->SetValue(Canvas::LeftProperty, pt0.x + offsetx);
                        rect->Width = pt1.x - pt0.x;
                    }
                    if (pt0.y > pt1.y)
                    {
                        rect->SetValue(Canvas::TopProperty, pt1.y + offsety);
                        rect->Height = pt0.y - pt1.y;
                    }
                    else
                    {
                        rect->SetValue(Canvas::TopProperty, pt0.y + offsety);
                        rect->Height = pt1.y - pt0.y;
                    }
                    Children->Append(rect);
                }
            }
            void draw_ovals(const Array <RDPoint> ^pts, int cnt, float width, unsigned int color, float offsetx, float offsety)
            {
                Windows::UI::Color clr;
                clr.A = (byte)(color >> 24);
                clr.R = (byte)(color >> 16);
                clr.G = (byte)(color >> 8);
                clr.B = (byte)(color);
                SolidColorBrush^ br = ref new SolidColorBrush(clr);
                int cur = 0;
                cnt <<= 1;
                float w = width * 0.5f;
                for (cur = 0; cur < cnt; cur += 2)
                {
                    RDPoint pt0 = pts[cur];
                    RDPoint pt1 = pts[cur + 1];
                    Windows::UI::Xaml::Shapes::Ellipse^ rect = ref new Windows::UI::Xaml::Shapes::Ellipse();
                    rect->StrokeThickness = width;
                    rect->Stroke = br;
                    if (pt0.x > pt1.x)
                    {
                        rect->SetValue(Canvas::LeftProperty, pt1.x - w + offsetx);
                        rect->Width = pt0.x - pt1.x + width;
                    }
                    else
                    {
                        rect->SetValue(Canvas::LeftProperty, pt0.x - w + offsetx);
                        rect->Width = pt1.x - pt0.x + width;
                    }
                    if (pt0.y > pt1.y)
                    {
                        rect->SetValue(Canvas::TopProperty, pt1.y - w + offsety);
                        rect->Height = pt0.y - pt1.y + width;
                    }
                    else
                    {
                        rect->SetValue(Canvas::TopProperty, pt0.y - w + offsety);
                        rect->Height = pt1.y - pt0.y + width;
                    }
                    Children->Append(rect);
                }
            }
            void draw_lines(const Array<RDPoint> ^pts, int cnt, float width, unsigned int color, float offsetx, float offsety)
            {
                Windows::UI::Color clr;
                clr.A = (byte)(color >> 24);
                clr.R = (byte)(color >> 16);
                clr.G = (byte)(color >> 8);
                clr.B = (byte)(color);
                SolidColorBrush^ br = ref new SolidColorBrush(clr);
                int cur = 0;
                cnt <<= 1;
                float w = width * 0.5f;
                for (cur = 0; cur < cnt; cur += 2)
                {
                    RDPoint pt0 = pts[cur];
                    RDPoint pt1 = pts[cur + 1];
                    Line^ line = ref new Line();
                    line->StrokeThickness = width;
                    line->Stroke = br;
                    line->SetValue(Line::X1Property, pt0.x + offsetx);
                    line->SetValue(Line::X2Property, pt1.x + offsetx);
                    line->SetValue(Line::Y1Property, pt0.y + offsety);
                    line->SetValue(Line::Y2Property, pt1.y + offsety);
                    Children->Append(line);
                }
            }
            void clear()
            {
                Children->Clear();
            }
        private:
        internal:
            void draw_rects(RDPoint* pts, int cnt, float width, unsigned int color, float offsetx, float offsety)
            {
                Windows::UI::Color clr;
                clr.A = (byte)(color >> 24);
                clr.R = (byte)(color >> 16);
                clr.G = (byte)(color >> 8);
                clr.B = (byte)(color);
                SolidColorBrush^ br = ref new SolidColorBrush(clr);
                int cur = 0;
                cnt <<= 1;
                for (cur = 0; cur < cnt; cur += 2)
                {
                    RDPoint pt0 = pts[cur];
                    RDPoint pt1 = pts[cur + 1];
                    Rectangle^ rect = ref new Rectangle();
                    rect->StrokeThickness = width;
                    rect->Stroke = br;
                    if (pt0.x > pt1.x)
                    {
                        rect->SetValue(Canvas::LeftProperty, pt1.x + offsetx);
                        rect->Width = pt0.x - pt1.x;
                    }
                    else
                    {
                        rect->SetValue(Canvas::LeftProperty, pt0.x + offsetx);
                        rect->Width = pt1.x - pt0.x;
                    }
                    if (pt0.y > pt1.y)
                    {
                        rect->SetValue(Canvas::TopProperty, pt1.y + offsety);
                        rect->Height = pt0.y - pt1.y;
                    }
                    else
                    {
                        rect->SetValue(Canvas::TopProperty, pt0.y + offsety);
                        rect->Height = pt1.y - pt0.y;
                    }
                    Children->Append(rect);
                }
            }
            void draw_ovals(RDPoint* pts, int cnt, float width, unsigned int color, float offsetx, float offsety)
            {
                Windows::UI::Color clr;
                clr.A = (byte)(color >> 24);
                clr.R = (byte)(color >> 16);
                clr.G = (byte)(color >> 8);
                clr.B = (byte)(color);
                SolidColorBrush^ br = ref new SolidColorBrush(clr);
                int cur = 0;
                cnt <<= 1;
                float w = width * 0.5f;
                for (cur = 0; cur < cnt; cur += 2)
                {
                    RDPoint pt0 = pts[cur];
                    RDPoint pt1 = pts[cur + 1];
                    Windows::UI::Xaml::Shapes::Ellipse^ rect = ref new Windows::UI::Xaml::Shapes::Ellipse();
                    rect->StrokeThickness = width;
                    rect->Stroke = br;
                    if (pt0.x > pt1.x)
                    {
                        rect->SetValue(Canvas::LeftProperty, pt1.x - w + offsetx);
                        rect->Width = pt0.x - pt1.x + width;
                    }
                    else
                    {
                        rect->SetValue(Canvas::LeftProperty, pt0.x - w + offsetx);
                        rect->Width = pt1.x - pt0.x + width;
                    }
                    if (pt0.y > pt1.y)
                    {
                        rect->SetValue(Canvas::TopProperty, pt1.y - w + offsety);
                        rect->Height = pt0.y - pt1.y + width;
                    }
                    else
                    {
                        rect->SetValue(Canvas::TopProperty, pt0.y - w + offsety);
                        rect->Height = pt1.y - pt0.y + width;
                    }
                    Children->Append(rect);
                }
            }
            void draw_lines(RDPoint* pts, int cnt, float width, unsigned int color, float offsetx, float offsety)
            {
                Windows::UI::Color clr;
                clr.A = (byte)(color >> 24);
                clr.R = (byte)(color >> 16);
                clr.G = (byte)(color >> 8);
                clr.B = (byte)(color);
                SolidColorBrush^ br = ref new SolidColorBrush(clr);
                int cur = 0;
                cnt <<= 1;
                float w = width * 0.5f;
                for (cur = 0; cur < cnt; cur += 2)
                {
                    RDPoint pt0 = pts[cur];
                    RDPoint pt1 = pts[cur + 1];
                    Line^ line = ref new Line();
                    line->StrokeThickness = width;
                    line->Stroke = br;
                    line->SetValue(Line::X1Property, pt0.x + offsetx);
                    line->SetValue(Line::X2Property, pt1.x + offsetx);
                    line->SetValue(Line::Y1Property, pt0.y + offsety);
                    line->SetValue(Line::Y2Property, pt1.y + offsety);
                    Children->Append(line);
                }
            }
        };

        public interface class IDOCXViewListener
        {
            void OnDOCXScaleChanged(double scale);
            void OnDOCXPageChanged(int pageno);
            void OnDOCXSingleTapped(float x, float y);
            void OnDOCXPageTapped(int pageno);
            void OnDOCXLongPressed(float x, float y);
            void OnDOCXFound(Boolean found);
            void OnDOCXSelecting(Canvas^ canvas, RDRect rect1, RDRect rect2);
            void OnDOCXSelected();
            void OnDOCXURI(String^ uri);
        };
        //all coordinate transform done in this class.
        public ref class DOCXVContent sealed : public Canvas, IVCallback
        {
        public:
            DOCXVContent() :Canvas()
            {
                Windows::Graphics::Display::DisplayInformation^ disp = Windows::Graphics::Display::DisplayInformation::GetForCurrentView();
                m_doc = nullptr;
                m_layout = NULL;
                m_zoom = 1;
                m_bound = nullptr;
                m_page_sel = -1;
            }
            virtual ~DOCXVContent()
            {
                vClose();
            }
            inline double vGetScale()
            {
                if (m_layout) return m_layout->vGetScale();
                else return -1;
            }
            inline DOCXPos vGetPos(double vx, double vy)
            {
                if (m_layout) return m_layout->vGetPos(vx, vy);
                DOCXPos pos;
                pos.pageno = -1;
                pos.x = 0;
                pos.y = 0;
                return pos;
            }
            inline bool vCanSetPos()
            {
                return (m_layout->vGetLayW() > 0 && m_layout->vGetLayH() > 0);
            }
            inline void vSetPos(double vx, double vy, const DOCXPos& pos)
            {
                if (m_layout)
                {
                    m_layout->vSetPos(vx, vy, pos);
                    m_callback->cSetPos(m_layout->vGetX(), m_layout->vGetY());
                }
            }
            inline double vGetX()
            {
                if (m_layout) return m_layout->vGetX();
                return 0;
            }
            inline double vGetY()
            {
                if (m_layout) return m_layout->vGetY();
                return 0;
            }
            inline void vSetPageSel(int pageno)
            {
                if (!m_layout || !m_doc || m_page_sel == pageno || pageno < 0)
                    return;
                m_page_sel = pageno;
                CRDVPage* vpage = m_layout->vGetPage(pageno);
                DOCXPos pos;
                pos.pageno = m_page_sel;
                pos.x = 0.5 * m_doc->GetPageWidth(m_page_sel);
                pos.y = 0.5 * m_doc->GetPageHeight(m_page_sel);
                m_layout->vSetPos(m_layout->vGetVW() * 0.5, m_layout->vGetVH() * 0.5, pos);
                if (m_callback)
                {
                    m_callback->cSetPos(m_layout->vGetX(), m_layout->vGetY());
                    RDRect rect;
                    rect.left = vpage->GetLeft();
                    rect.top = vpage->GetTop();
                    rect.right = vpage->GetRight();
                    rect.bottom = vpage->GetBottom();
                    Windows::UI::Color clr;
                    clr.A = 64;
                    clr.B = 224;
                    clr.G = 0;
                    clr.R = 0;
                    m_callback->cFillRect(rect, clr);
                }
            }
            inline int vGetPageSel()
            {
                return m_page_sel;
            }
            inline long long vGetPage(int pgno)
            {
                if (m_layout) return (long long)m_layout->vGetPage(pgno);
                return NULL;
            }
            inline int vGetPage(double vx, double vy)
            {
                if (m_layout) return m_layout->vGetPage(vx, vy);
                return -1;
            }
            inline bool vOpen(DOCXDoc^ doc, RDLAYOUT_MODE lmode, IContentListener ^callback)
            {
                if (!doc) return false;
                m_doc = doc;
                m_callback = callback;
                vSetView(lmode);
                m_page_sel = -1;
                return true;
            }
            inline void vSetView(RDLAYOUT_MODE vmode)
            {
                if (!m_doc) return;
                if (m_layout)
                {
                    m_layout->vClose();
                    m_layout = NULL;
                }
                switch (vmode)
                {
                case RDLAYOUT_MODE::layout_vert:
                    m_layout = new CRDVLayoutVert(CRDVLayoutVert::ALIGN_CENTER, false);
                    break;
                case RDLAYOUT_MODE::layout_horz:
                    m_layout = new CRDVLayoutHorz(CRDVLayoutHorz::ALIGN_CENTER, false);
                    break;
                case RDLAYOUT_MODE::layout_dual:
                    m_layout = new CRDVLayoutDual(CRDVLayoutDual::SCALE_NONE, false, false);
                    break;
                case RDLAYOUT_MODE::layout_dual_cover:
                    m_layout = new CRDVLayoutDual(CRDVLayoutDual::SCALE_NONE, false, true);
                    break;
                case RDLAYOUT_MODE::layout_hsingle:
                    m_layout = new CRDVLayoutDualH(CRDVLayoutDualH::SCALE_NONE, CRDVLayoutDualH::ALIGN_CENTER, false, NULL, 0, NULL, 0);
                    break;
                case RDLAYOUT_MODE::layout_hdual:
                {
                    bool* bhorz = (bool *)malloc(sizeof(bool) * m_doc->PageCount);
                    memset(bhorz, 1, sizeof(bool) * m_doc->PageCount);
                    m_layout = new CRDVLayoutDualH(CRDVLayoutDualH::SCALE_NONE, CRDVLayoutDualH::ALIGN_CENTER, false, NULL, 0, bhorz, m_doc->PageCount);
                    free(bhorz);
                }
                    break;
                case (RDLAYOUT_MODE)100:
                    m_layout = new CRDVLayoutThumb(CRDVLayoutThumb::ALIGN_CENTER, false);
                    break;
                default:
                    m_layout = new CRDVLayoutVert(CRDVLayoutVert::ALIGN_CENTER, true);
                    break;
                }
                m_layout->vOpen(m_doc, this, 4);
                InvalidateMeasure();
            }
            inline void vSetAutoFit(bool autofit)
            {
                if (!m_layout) return;
                m_layout->vSetAutoFit(autofit);
            }
            inline bool vGetAutoFit()
            {
                if (!m_layout) return false;
                return m_layout->vGetAutoFit();
            }
            inline void vResize(double vw, double vh, double scale)
            {
                m_zoom = scale;
                if (m_layout)
                {
                    m_layout->vResize(vw, vh);
                    if(m_layout->vGetAutoFit())
                        m_zoom = m_layout->vGetScale();//update zoom value to autofit value.
                    if (m_page_sel >= 0)
                    {
                        int pgno = m_page_sel;
                        m_page_sel = -1;
                        vSetPageSel(pgno);
                    }
                    InvalidateMeasure();
                }
            }
            inline void vDraw(double vx, double vy)
            {
                if (m_layout)
                {
                    m_layout->vSetX(vx);
                    m_layout->vSetY(vy);
                    m_layout->vDraw();
                }
            }
            inline void vDrawFind(double vx, double vy)
            {
                if (m_layout)
                    m_layout->vDrawFind(vx, vy);
            }
            inline void vFindStart(String^ pat, bool match_case, bool whole_word)
            {
                if (m_layout)
                    m_layout->vFindStart(pat, match_case, whole_word);
            }
            inline void vFind(int dir)
            {
                if (m_layout)
                    m_layout->vFind(dir);
            }
            inline void vFindEnd()
            {
                if (m_layout)
                    m_layout->vFindEnd();
            }
            inline void vClose()
            {
                if (!m_doc) return;
                m_bound = nullptr;
                if (m_layout)
                {
                    m_layout->vClose();
                    //delete in delegate callback
                    m_layout = NULL;
                }
                m_callback = nullptr;
                Children->Clear();
                m_doc = nullptr;
                m_page_sel = -1;
            }
            inline void vZoomStart()
            {
                if (!m_layout) return;
                m_layout->vZoomStart();
            }
            inline void vZoomConfirm()
            {
                if (!m_layout) return;
                m_layout->vZoomConfirm();
            }
            inline void vZoomSet(double scale)
            {
                if (!m_layout) return;
                m_zoom = scale;
                m_layout->vZoomSet(scale);
            }
            inline void vRenderPage(long long page)
            {
                if (!page) return;
                ((CRDVPage *)page)->ui_set_dirty();
            }
            static inline int pgGetPageNo(long long vpage) { return ((CRDVPage*)vpage)->GetPageNo(); }
            static inline int pgGetLeft(long long vpage) { return ((CRDVPage*)vpage)->GetLeft(); }
            static inline int pgGetTop(long long vpage) { return ((CRDVPage*)vpage)->GetTop(); }
            static inline int pgGetRight(long long vpage) { return ((CRDVPage*)vpage)->GetRight(); }
            static inline int pgGetBottom(long long vpage) { return ((CRDVPage*)vpage)->GetBottom(); }
            static inline int pgGetWidth(long long vpage) { return ((CRDVPage*)vpage)->GetWidth(); }
            static inline int pgGetHeight(long long vpage) { return ((CRDVPage*)vpage)->GetHeight(); }
            static inline double pgGetScale(long long vpage) { return ((CRDVPage*)vpage)->GetScale(); }
            static inline double pgGetPDFX(long long vpage, double vx) { return ((CRDVPage*)vpage)->GetPDFX(vx); }
            static inline double pgGetPDFY(long long vpage, double vy) { return ((CRDVPage*)vpage)->GetPDFY(vy); }
            static inline double pgGetVX(long long vpage, double pdfx) { return ((CRDVPage*)vpage)->GetVX(pdfx); }
            static inline double pgGetVY(long long vpage, double pdfy) { return ((CRDVPage*)vpage)->GetVY(pdfy); }
            static inline double pgToDIBX(long long vpage, double x) { return ((CRDVPage*)vpage)->ToDIBX(x); }
            static inline double pgToDIBY(long long vpage, double y) { return ((CRDVPage*)vpage)->ToDIBY(y); }
            static inline RDMatrix^ pgCreateInvertMatrix(long long vpage, double scrollx, double scrolly)
            {
                return ((CRDVPage*)vpage)->CreateInvertMatrix(scrollx, scrolly);
            }
        public:
            virtual void vpDrawSelRect(double left, double top, double right, double bottom)
            {
                if (!m_callback) return;
                RDRect rect;
                rect.left = left;
                rect.top = top;
                rect.right = right;
                rect.bottom = bottom;
                Windows::UI::Color clr;
                clr.A = 64;
                clr.B = 255;
                clr.G = 0;
                clr.R = 0;
                m_callback->cFillRect(rect, clr);
            }
            virtual void vpDrawMarkRect(double left, double top, double right, double bottom)
            {
                if (!m_callback) return;
                RDRect rect;
                rect.left = left;
                rect.top = top;
                rect.right = right;
                rect.bottom = bottom;
                Windows::UI::Color clr;
                clr.A = 64;
                clr.B = 0;
                clr.G = 0;
                clr.R = 0;
                m_callback->cFillRect(rect, clr);
            }
            virtual void vpShowBlock(Image^ img, double x, double y, double w, double h);
            virtual void vpRemoveBlock(Image^ img);
            virtual void vpShowPNO(TextBlock^ txt, double left, double top, double right, double bottom);
            virtual void vpRemovePNO(TextBlock^ txt);
            virtual void vpOnFound(bool found)
            {
                if (found)
                {
                    m_layout->vFindGoto();
                    if (m_callback)
                    {
                        m_callback->cSetPos(m_layout->vGetX(), m_layout->vGetY());
                        m_callback->cFound(found);
                    }
                }
                else if (m_callback)
                    m_callback->cFound(found);
            }
            virtual void vpDetachBmp(WriteableBitmap^ bmp)
            {
                if (m_callback)
                    m_callback->cDetachBmp(bmp);
            }
            virtual void vpAttachBmp(WriteableBitmap^ bmp, const Array<byte>^ arr)
            {
                if (m_callback)
                    m_callback->cAttachBmp(bmp, arr);
            }
            virtual CoreDispatcher^ vpGetDisp()
            {
                return Dispatcher;
            }
        protected:
            Windows::Foundation::Size MeasureOverride(Windows::Foundation::Size size) override
            {
                Windows::Foundation::Size ret = Canvas::MeasureOverride(size);
                if (m_layout)
                {
                    double mul_val = 1.0 / m_zoom;
                    ret.Width = m_layout->vGetLayW() * mul_val;
                    ret.Height = m_layout->vGetLayH() * mul_val;
                }
                else
                {
                    ret.Width = size.Width;
                    ret.Height = 0;
                }
                return ret;
            }
            Windows::Foundation::Size ArrangeOverride(Windows::Foundation::Size finalSize) override
            {
                Windows::Foundation::Size ret = Canvas::ArrangeOverride(finalSize);
                if (m_layout)
                {
                    double mul_val = 1.0 / m_zoom;
                    ret.Width = m_layout->vGetLayW() * mul_val;
                    ret.Height = m_layout->vGetLayH() * mul_val;
                }
                else
                {
                    ret.Width = finalSize.Width;
                    ret.Height = 0;
                }
                return ret;
            }
        private:
            Rectangle^ m_bound;
            DOCXDoc^ m_doc;
            IContentListener^ m_callback;
            double m_zoom;
            CRDVLayout* m_layout;
            int m_page_sel;
        };
    }
}
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100
