---
title: RDDLib.reader.sealed

---

# RDDLib::reader::sealed






`#include <DOCXViewer.h>`

Inherits from Canvas, Canvas, [RDDLib::pdfv::IVCallback](RDDLib.reader.IPDFOPItem)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DOCXVCanvas](classRDDLib.reader.sealed#function-docxvcanvas)**() |
| virtual | **[~DOCXVCanvas](classRDDLib.reader.sealed#function-~docxvcanvas)**() |
| void | **[fill_rect](RDDLib.comm.RDRect) rect, Windows::UI::Color clr)<br>Draw a rectangle onto the canvas and fill it with specified color.  |
| void | **[draw_rect](RDDLib.comm.RDRect) rect, float width, unsigned int color)<br>Draw a rectangle onto the canvas.  |
| int | **[draw_ink](classRDDLib.reader.sealed#function-draw-ink)**(RDInk^ ink, Path^ path, int pos, float offsetx, float offsety)<br>Draw a ink (doodle) onto the canvas.  |
| int | **[draw_polygon](classRDDLib.reader.sealed#function-draw-polygon)**(RDPath^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polygon to the view.  |
| int | **[draw_polyline](classRDDLib.reader.sealed#function-draw-polyline)**(RDPath^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polyline to the view.  |
| void | **[draw_stamps](RDDLib.comm.RDPoint) >^ pts, int cnt, WriteableBitmap ^ bmp, float offsetx, float offsety)<br>Draw a stamp to the view.  |
| void | **[draw_rects](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a Rectangle to the view.  |
| void | **[draw_ovals](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a ellipse to the view.  |
| void | **[draw_lines](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw lines to the view.  |
| void | **[clear](classRDDLib.reader.sealed#function-clear)**() |
| | **[DOCXVContent](classRDDLib.reader.sealed#function-docxvcontent)**() |
| virtual | **[~DOCXVContent](classRDDLib.reader.sealed#function-~docxvcontent)**() |
| double | **[vGetScale](classRDDLib.reader.sealed#function-vgetscale)**()<br>Get scale of the content.  |
| [DOCXPos](RDDLib.docxv.DOCXPos) | **[vGetPos](classRDDLib.reader.sealed#function-vgetpos)**(double vx, double vy)<br>Get [DOCXPos]() base on specified x and y coordinates on view element.  |
| bool | **[vCanSetPos](classRDDLib.reader.sealed#function-vcansetpos)**()<br>Check if it is possible to set position of the content.  |
| void | **[vSetPos](RDDLib.docxv.DOCXPos) & pos)<br>Set and jump to specified position.  |
| double | **[vGetX](classRDDLib.reader.sealed#function-vgetx)**()<br>Get view x of the content.  |
| double | **[vGetY](classRDDLib.reader.sealed#function-vgety)**()<br>Get view y of the content.  |
| void | **[vSetPageSel](classRDDLib.reader.sealed#function-vsetpagesel)**(int pageno)<br>Set selected page.  |
| int | **[vGetPageSel](classRDDLib.reader.sealed#function-vgetpagesel)**()<br>Get index of selected page.  |
| long long | **[vGetPage](classRDDLib.reader.sealed#function-vgetpage)**(int pgno)<br>Get a reference of a DOCX view page.  |
| int | **[vGetPage](classRDDLib.reader.sealed#function-vgetpage)**(double vx, double vy)<br>Get a reference of a DOCX view page with specified coordinate.  |
| bool | **[vOpen](RDDLib.reader.IContentListener) ^ callback)<br>Open and display a opened PDFDoc.  |
| void | **[vSetView](classRDDLib.reader.sealed#function-vsetview)**([RDLAYOUT_MODE](namespaceRDDLib.reader#enum-rdlayout-mode) vmode)<br>Set and update view mode.  |
| void | **[vSetAutoFit](classRDDLib.reader.sealed#function-vsetautofit)**(bool autofit)<br>Set if auto resize the PDF pages to fit view size.  |
| bool | **[vGetAutoFit](classRDDLib.reader.sealed#function-vgetautofit)**()<br>Check if auto fit view size is set.  |
| void | **[vResize](classRDDLib.reader.sealed#function-vresize)**(double vw, double vh, double scale)<br>Resize the view.  |
| void | **[vDraw](classRDDLib.reader.sealed#function-vdraw)**(double vx, double vy)<br>Draw on view.  |
| void | **[vDrawFind](classRDDLib.reader.sealed#function-vdrawfind)**(double vx, double vy)<br>Draw highlight background mark the text found during search.  |
| void | **[vFindStart](classRDDLib.reader.sealed#function-vfindstart)**(String^ pat, bool match_case, bool whole_word)<br>Activate text search mode.  |
| void | **[vFind](classRDDLib.reader.sealed#function-vfind)**(int dir)<br>Find next match to texts set in vFindStart.  |
| void | **[vFindEnd](classRDDLib.reader.sealed#function-vfindend)**()<br>Deactivate text search mode.  |
| void | **[vClose](classRDDLib.reader.sealed#function-vclose)**()<br>Close view and release holding resources.  |
| void | **[vZoomStart](classRDDLib.reader.sealed#function-vzoomstart)**()<br>Activate zoom mode.  |
| void | **[vZoomConfirm](classRDDLib.reader.sealed#function-vzoomconfirm)**()<br>Deactivate zoom mode.  |
| void | **[vZoomSet](classRDDLib.reader.sealed#function-vzoomset)**(double scale)<br>Set scale and zoom in/out current displaying content.  |
| void | **[vRenderPage](classRDDLib.reader.sealed#function-vrenderpage)**(long long page)<br>Render a PDF page on view.  |
| virtual void | **[vpDrawSelRect](classRDDLib.reader.sealed#function-vpdrawselrect)**(double left, double top, double right, double bottom)<br>Draw text selecting rectangle to mark selected texts.  |
| virtual void | **[vpDrawMarkRect](classRDDLib.reader.sealed#function-vpdrawmarkrect)**(double left, double top, double right, double bottom)<br>Draw a mark rectangle.  |
| virtual void | **[vpShowBlock](classRDDLib.reader.sealed#function-vpshowblock)**(Image^ img, double x, double y, double w, double h) |
| virtual void | **[vpRemoveBlock](classRDDLib.reader.sealed#function-vpremoveblock)**(Image^ img) |
| virtual void | **[vpShowPNO](classRDDLib.reader.sealed#function-vpshowpno)**(TextBlock^ txt, double left, double top, double right, double bottom) |
| virtual void | **[vpRemovePNO](classRDDLib.reader.sealed#function-vpremovepno)**(TextBlock^ txt) |
| virtual void | **[vpOnFound](classRDDLib.reader.sealed#function-vponfound)**(bool found)<br>callback for text search mode.  |
| virtual void | **[vpDetachBmp](classRDDLib.reader.sealed#function-vpdetachbmp)**(WriteableBitmap^ bmp)<br>Detach specified image.  |
| virtual void | **[vpAttachBmp](classRDDLib.reader.sealed#function-vpattachbmp)**(WriteableBitmap^ bmp, const Array< byte >^ arr)<br>Attach data to an image.  |
| virtual CoreDispatcher | **[vpGetDisp](classRDDLib.reader.sealed#function-vpgetdisp)**() |
| | **[PDFVCanvas](classRDDLib.reader.sealed#function-pdfvcanvas)**() |
| virtual | **[~PDFVCanvas](classRDDLib.reader.sealed#function-~pdfvcanvas)**() |
| void | **[fill_rect](RDDLib.comm.RDRect) rect, Windows::UI::Color clr)<br>Fill a PDFRect object with specified color.  |
| void | **[draw_rect](RDDLib.comm.RDRect) rect, float width, unsigned int color)<br>Draw a PDFRect to view.  |
| int | **[draw_ink](classRDDLib.reader.sealed#function-draw-ink)**(RDInk^ ink, Path^ path, int pos, float offsetx, float offsety)<br>Draw a PDFInk object to the view.  |
| int | **[draw_polygon](classRDDLib.reader.sealed#function-draw-polygon)**(RDPath^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polygon to the view.  |
| int | **[draw_polyline](classRDDLib.reader.sealed#function-draw-polyline)**(RDPath^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polyline to the view.  |
| void | **[draw_stamps](RDDLib.comm.RDPoint) >^ pts, int cnt, WriteableBitmap ^ bmp, float offsetx, float offsety)<br>Draw a stamp to the view.  |
| void | **[draw_rects](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a Rectangle to the view.  |
| void | **[draw_ovals](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a ellipse to the view.  |
| void | **[draw_lines](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw lines to the view.  |
| void | **[draw_lines_and_blks](RDDLib.comm.RDPoint) >^ pts, int cnt, float width, int gap, unsigned int color)<br>Draw lines and blocks to the view.  |
| void | **[clear](classRDDLib.reader.sealed#function-clear)**() |
| | **[PDFVContent](classRDDLib.reader.sealed#function-pdfvcontent)**() |
| virtual | **[~PDFVContent](classRDDLib.reader.sealed#function-~pdfvcontent)**() |
| double | **[vGetScale](classRDDLib.reader.sealed#function-vgetscale)**()<br>Get scale of the content.  |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[vGetPos](classRDDLib.reader.sealed#function-vgetpos)**(double vx, double vy)<br>Get [PDFPos]() base on specified x and y coordinates on view element.  |
| bool | **[vCanSetPos](classRDDLib.reader.sealed#function-vcansetpos)**()<br>Check if it is possible to set position of the content.  |
| void | **[vSetPos](RDDLib.pdfv.PDFPos) & pos)<br>Set and jump to specified position.  |
| double | **[vGetX](classRDDLib.reader.sealed#function-vgetx)**()<br>Get view x of the content.  |
| double | **[vGetY](classRDDLib.reader.sealed#function-vgety)**()<br>Get view y of the content.  |
| void | **[vSetPageSel](classRDDLib.reader.sealed#function-vsetpagesel)**(int pageno)<br>Set selected page.  |
| int | **[vGetPageSel](classRDDLib.reader.sealed#function-vgetpagesel)**()<br>Get index of selected page.  |
| long long | **[vGetPage](classRDDLib.reader.sealed#function-vgetpage)**(int pgno)<br>Get a reference of a PDF view page.  |
| int | **[vGetPage](classRDDLib.reader.sealed#function-vgetpage)**(double vx, double vy)<br>Get a reference of a PDF view page with specified coordinate.  |
| bool | **[vOpen](RDDLib.reader.IContentListener) ^ callback)<br>Open and display a opened PDFDoc.  |
| void | **[vSetView](classRDDLib.reader.sealed#function-vsetview)**([RDLAYOUT_MODE](namespaceRDDLib.reader#enum-rdlayout-mode) vmode)<br>Set and update view mode.  |
| void | **[vSetAutoFit](classRDDLib.reader.sealed#function-vsetautofit)**(bool autofit)<br>Set if auto resize the PDF pages to fit view size.  |
| bool | **[vGetAutoFit](classRDDLib.reader.sealed#function-vgetautofit)**()<br>Check if auto fit view size is set.  |
| void | **[vResize](classRDDLib.reader.sealed#function-vresize)**(double vw, double vh, double scale)<br>Resize the view.  |
| void | **[vDraw](classRDDLib.reader.sealed#function-vdraw)**(double vx, double vy)<br>Draw on view.  |
| void | **[vDrawFind](classRDDLib.reader.sealed#function-vdrawfind)**(double vx, double vy)<br>Draw highlight background mark the text found during search.  |
| void | **[vFindStart](classRDDLib.reader.sealed#function-vfindstart)**(String^ pat, bool match_case, bool whole_word)<br>Activate text search mode.  |
| void | **[vFind](classRDDLib.reader.sealed#function-vfind)**(int dir)<br>Find next match to texts set in vFindStart.  |
| void | **[vFindEnd](classRDDLib.reader.sealed#function-vfindend)**()<br>Deactivate text search mode.  |
| void | **[vClose](classRDDLib.reader.sealed#function-vclose)**()<br>Close view and release holding resources.  |
| void | **[vZoomStart](classRDDLib.reader.sealed#function-vzoomstart)**()<br>Activate zoom mode.  |
| void | **[vZoomConfirm](classRDDLib.reader.sealed#function-vzoomconfirm)**()<br>Deactivate zoom mode.  |
| void | **[vZoomSet](classRDDLib.reader.sealed#function-vzoomset)**(double scale)<br>Set scale and zoom in/out current displaying content.  |
| void | **[vRenderPage](classRDDLib.reader.sealed#function-vrenderpage)**(long long page)<br>Render a PDF page on view.  |
| virtual void | **[vpDrawSelRect](classRDDLib.reader.sealed#function-vpdrawselrect)**(double left, double top, double right, double bottom)<br>Draw text selecting rectangle to mark selected texts.  |
| virtual void | **[vpDrawMarkRect](classRDDLib.reader.sealed#function-vpdrawmarkrect)**(double left, double top, double right, double bottom)<br>Draw a mark up rectangle.  |
| virtual void | **[vpShowBlock](classRDDLib.reader.sealed#function-vpshowblock)**(Image^ img, double x, double y, double w, double h) |
| virtual void | **[vpRemoveBlock](classRDDLib.reader.sealed#function-vpremoveblock)**(Image^ img) |
| virtual void | **[vpShowPNO](classRDDLib.reader.sealed#function-vpshowpno)**(TextBlock^ txt, double left, double top, double right, double bottom) |
| virtual void | **[vpRemovePNO](classRDDLib.reader.sealed#function-vpremovepno)**(TextBlock^ txt) |
| virtual void | **[vpOnFound](classRDDLib.reader.sealed#function-vponfound)**(bool found)<br>callback for text search mode.  |
| virtual void | **[vpDetachBmp](classRDDLib.reader.sealed#function-vpdetachbmp)**(WriteableBitmap^ bmp)<br>Detach specified image.  |
| virtual void | **[vpAttachBmp](classRDDLib.reader.sealed#function-vpattachbmp)**(WriteableBitmap^ bmp, const Array< byte >^ arr)<br>Attach data to an image.  |
| virtual CoreDispatcher | **[vpGetDisp](classRDDLib.reader.sealed#function-vpgetdisp)**() |
| | **[PDFOPAdd](classRDDLib.reader.sealed#function-pdfopadd)**(int pageno, PDFPage^ page, int idx) |
| virtual void | **[undo](classRDDLib.reader.sealed#function-undo)**(PDFDoc^ doc) override<br>Perform an undo to last operation.  |
| virtual void | **[redo](classRDDLib.reader.sealed#function-redo)**(PDFDoc^ doc) override<br>Perform an redo to last operation.  |
| virtual int | **[get_pgno](classRDDLib.reader.sealed#function-get-pgno)**(int idx) override<br>Get 0 based page index of specified operation.  |
| | **[PDFOPDel](classRDDLib.reader.sealed#function-pdfopdel)**(int pageno, PDFPage^ page, int idx) |
| virtual void | **[undo](classRDDLib.reader.sealed#function-undo)**(PDFDoc^ doc) override<br>Perform an undo to last operation.  |
| virtual void | **[redo](classRDDLib.reader.sealed#function-redo)**(PDFDoc^ doc) override<br>Perform an redo to last operation.  |
| virtual int | **[get_pgno](classRDDLib.reader.sealed#function-get-pgno)**(int idx) override<br>Get 0 based page index of specified operation.  |
| | **[PDFOPMove](RDDLib.comm.RDRect) dst_rect) |
| virtual void | **[undo](classRDDLib.reader.sealed#function-undo)**(PDFDoc^ doc) override<br>Perform an undo to last operation.  |
| virtual void | **[redo](classRDDLib.reader.sealed#function-redo)**(PDFDoc^ doc) override<br>Perform an redo to last operation.  |
| virtual int | **[get_pgno](classRDDLib.reader.sealed#function-get-pgno)**(int idx) override<br>Get 0 based page index of specified operation.  |
| | **[PDFOPStack](classRDDLib.reader.sealed#function-pdfopstack)**() |
| void | **[push](RDDLib.reader.IPDFOPItem)^ item) |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) | **[undo](classRDDLib.reader.sealed#function-undo)**() |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) | **[redo](classRDDLib.reader.sealed#function-redo)**() |
| bool | **[has_undo](classRDDLib.reader.sealed#function-has-undo)**() |
| bool | **[has_redo](classRDDLib.reader.sealed#function-has-redo)**() |
| int | **[pgGetPageNo](classRDDLib.reader.sealed#function-pggetpageno)**(long long vpage) |
| int | **[pgGetLeft](classRDDLib.reader.sealed#function-pggetleft)**(long long vpage) |
| int | **[pgGetTop](classRDDLib.reader.sealed#function-pggettop)**(long long vpage) |
| int | **[pgGetRight](classRDDLib.reader.sealed#function-pggetright)**(long long vpage) |
| int | **[pgGetBottom](classRDDLib.reader.sealed#function-pggetbottom)**(long long vpage) |
| int | **[pgGetWidth](classRDDLib.reader.sealed#function-pggetwidth)**(long long vpage) |
| int | **[pgGetHeight](classRDDLib.reader.sealed#function-pggetheight)**(long long vpage) |
| double | **[pgGetScale](classRDDLib.reader.sealed#function-pggetscale)**(long long vpage) |
| double | **[pgGetPDFX](classRDDLib.reader.sealed#function-pggetpdfx)**(long long vpage, double vx) |
| double | **[pgGetPDFY](classRDDLib.reader.sealed#function-pggetpdfy)**(long long vpage, double vy) |
| double | **[pgGetVX](classRDDLib.reader.sealed#function-pggetvx)**(long long vpage, double pdfx) |
| double | **[pgGetVY](classRDDLib.reader.sealed#function-pggetvy)**(long long vpage, double pdfy) |
| double | **[pgToDIBX](classRDDLib.reader.sealed#function-pgtodibx)**(long long vpage, double x) |
| double | **[pgToDIBY](classRDDLib.reader.sealed#function-pgtodiby)**(long long vpage, double y) |
| RDMatrix | **[pgCreateInvertMatrix](classRDDLib.reader.sealed#function-pgcreateinvertmatrix)**(long long vpage, double scrollx, double scrolly) |
| int | **[pgGetPageNo](classRDDLib.reader.sealed#function-pggetpageno)**(long long vpage) |
| int | **[pgGetLeft](classRDDLib.reader.sealed#function-pggetleft)**(long long vpage) |
| int | **[pgGetTop](classRDDLib.reader.sealed#function-pggettop)**(long long vpage) |
| int | **[pgGetRight](classRDDLib.reader.sealed#function-pggetright)**(long long vpage) |
| int | **[pgGetBottom](classRDDLib.reader.sealed#function-pggetbottom)**(long long vpage) |
| int | **[pgGetWidth](classRDDLib.reader.sealed#function-pggetwidth)**(long long vpage) |
| int | **[pgGetHeight](classRDDLib.reader.sealed#function-pggetheight)**(long long vpage) |
| double | **[pgGetScale](classRDDLib.reader.sealed#function-pggetscale)**(long long vpage) |
| double | **[pgGetPDFX](classRDDLib.reader.sealed#function-pggetpdfx)**(long long vpage, double vx) |
| double | **[pgGetPDFY](classRDDLib.reader.sealed#function-pggetpdfy)**(long long vpage, double vy) |
| double | **[pgGetVX](classRDDLib.reader.sealed#function-pggetvx)**(long long vpage, double pdfx) |
| double | **[pgGetVY](classRDDLib.reader.sealed#function-pggetvy)**(long long vpage, double pdfy) |
| double | **[pgToDIBX](classRDDLib.reader.sealed#function-pgtodibx)**(long long vpage, double x) |
| double | **[pgToDIBY](classRDDLib.reader.sealed#function-pgtodiby)**(long long vpage, double y) |
| double | **[pgToPDFX](classRDDLib.reader.sealed#function-pgtopdfx)**(long long vpage, double x, double scrollx) |
| double | **[pgToPDFY](classRDDLib.reader.sealed#function-pgtopdfy)**(long long vpage, double y, double scrolly) |
| RDMatrix | **[pgCreateInvertMatrix](classRDDLib.reader.sealed#function-pgcreateinvertmatrix)**(long long vpage, double scrollx, double scrolly) |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) | **[new_add](classRDDLib.reader.sealed#function-new-add)**(int pageno, PDFPage^ page, int idx) |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) | **[new_del](classRDDLib.reader.sealed#function-new-del)**(int pageno, PDFPage^ page, int idx) |
| [IPDFOPItem](RDDLib.comm.RDRect) dst_rect) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| Windows::Foundation::Size | **[MeasureOverride](classRDDLib.reader.sealed#function-measureoverride)**(Windows::Foundation::Size size) override |
| Windows::Foundation::Size | **[ArrangeOverride](classRDDLib.reader.sealed#function-arrangeoverride)**(Windows::Foundation::Size finalSize) override |
| Windows::Foundation::Size | **[MeasureOverride](classRDDLib.reader.sealed#function-measureoverride)**(Windows::Foundation::Size size) override |
| Windows::Foundation::Size | **[ArrangeOverride](classRDDLib.reader.sealed#function-arrangeoverride)**(Windows::Foundation::Size finalSize) override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_head](classRDDLib.reader.sealed#variable-m-head)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_tail](classRDDLib.reader.sealed#variable-m-tail)**  |

## Additional inherited members

**Public Functions inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| virtual int | **[get_cur](classRDDLib.reader.PDFOPItem#function-get-cur)**()<br>Get current operation.  |

**Public Attributes inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| internal int | **[idx](classRDDLib.reader.PDFOPItem#variable-idx)**  |
| | **[m_idx](classRDDLib.reader.PDFOPItem#variable-m-idx)**  |
| | **[m_prev](classRDDLib.reader.PDFOPItem#variable-m-prev)**  |
| | **[m_next](classRDDLib.reader.PDFOPItem#variable-m-next)**  |
| int | **[m_pageno](classRDDLib.reader.PDFOPItem#variable-m-pageno)**  |
| int | **[m_idx](classRDDLib.reader.PDFOPItem#variable-m-idx)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_prev](classRDDLib.reader.PDFOPItem#variable-m-prev)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_next](classRDDLib.reader.PDFOPItem#variable-m-next)**  |

**Public Functions inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| virtual int | **[get_cur](classRDDLib.reader.PDFOPItem#function-get-cur)**()<br>Get current operation.  |

**Public Attributes inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| internal int | **[idx](classRDDLib.reader.PDFOPItem#variable-idx)**  |
| | **[m_idx](classRDDLib.reader.PDFOPItem#variable-m-idx)**  |
| | **[m_prev](classRDDLib.reader.PDFOPItem#variable-m-prev)**  |
| | **[m_next](classRDDLib.reader.PDFOPItem#variable-m-next)**  |
| int | **[m_pageno](classRDDLib.reader.PDFOPItem#variable-m-pageno)**  |
| int | **[m_idx](classRDDLib.reader.PDFOPItem#variable-m-idx)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_prev](classRDDLib.reader.PDFOPItem#variable-m-prev)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_next](classRDDLib.reader.PDFOPItem#variable-m-next)**  |

**Public Functions inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| virtual int | **[get_cur](classRDDLib.reader.PDFOPItem#function-get-cur)**()<br>Get current operation.  |

**Public Attributes inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| internal int | **[idx](classRDDLib.reader.PDFOPItem#variable-idx)**  |
| | **[m_idx](classRDDLib.reader.PDFOPItem#variable-m-idx)**  |
| | **[m_prev](classRDDLib.reader.PDFOPItem#variable-m-prev)**  |
| | **[m_next](classRDDLib.reader.PDFOPItem#variable-m-next)**  |
| int | **[m_pageno](classRDDLib.reader.PDFOPItem#variable-m-pageno)**  |
| int | **[m_idx](classRDDLib.reader.PDFOPItem#variable-m-idx)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_prev](classRDDLib.reader.PDFOPItem#variable-m-prev)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_next](classRDDLib.reader.PDFOPItem#variable-m-next)**  |

**Public Functions inherited from [RDDLib::reader::IPDFOPItem](RDDLib.reader.IPDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| int | **[get_cur](interfaceRDDLib.reader.IPDFOPItem#function-get-cur)**()<br>Get current operation.  |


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

  * **polygon** A RDPath which contains drawing operations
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

  * **polygon** A RDPath which contains drawing operations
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


### function DOCXVContent

```cpp
inline DOCXVContent()
```


### function ~DOCXVContent

```cpp
inline virtual ~DOCXVContent()
```


### function vGetScale

```cpp
inline double vGetScale()
```

Get scale of the content. 

**Return**: The scale

### function vGetPos

```cpp
inline DOCXPos vGetPos(
    double vx,
    double vy
)
```

Get [DOCXPos]() base on specified x and y coordinates on view element. 

**Parameters**: 

  * **vx** x coordinate on view element
  * **vy** y coordinate on view element


**Return**: 

### function vCanSetPos

```cpp
inline bool vCanSetPos()
```

Check if it is possible to set position of the content. 

**Return**: 

### function vSetPos

```cpp
inline void vSetPos(
    double vx,
    double vy,
    const DOCXPos & pos
)
```

Set and jump to specified position. 

**Parameters**: 

  * **vx** offset on x coordinate on view component
  * **vy** offset on y coordinate on view component
  * **pos** A PDFPos object to specify where the content should be placed on the PDF document


### function vGetX

```cpp
inline double vGetX()
```

Get view x of the content. 

**Return**: x coordinate on view content

### function vGetY

```cpp
inline double vGetY()
```

Get view y of the content. 

**Return**: y coordinate on view content

### function vSetPageSel

```cpp
inline void vSetPageSel(
    int pageno
)
```

Set selected page. 

**Parameters**: 

  * **pageno** 0 base page index


### function vGetPageSel

```cpp
inline int vGetPageSel()
```

Get index of selected page. 

**Return**: Index of selected page

### function vGetPage

```cpp
inline long long vGetPage(
    int pgno
)
```

Get a reference of a DOCX view page. 

**Return**: Reference of page

### function vGetPage

```cpp
inline int vGetPage(
    double vx,
    double vy
)
```

Get a reference of a DOCX view page with specified coordinate. 

**Parameters**: 

  * **vx** x coordinate on view component
  * **vy** y coordinate on view component


**Return**: Reference of page

### function vOpen

```cpp
inline bool vOpen(
    DOCXDoc^ doc,
    RDLAYOUT_MODE lmode,
    IContentListener ^ callback
)
```

Open and display a opened PDFDoc. 

**Parameters**: 

  * **doc** Opened PDFDoc to display on the view
  * **lmode** View mode for displaying, please refer to definition of PDF_LAYOUT_MODE
  * **callback** Callcall to deal with graphic tasks. Please refer to definition of IPDFContentListener


**Return**: True if successed, otherwise false

### function vSetView

```cpp
inline void vSetView(
    RDLAYOUT_MODE vmode
)
```

Set and update view mode. 

**Parameters**: 

  * **vmode** New view mode, please refer to definition of PDF_LAYOUT_MODE


### function vSetAutoFit

```cpp
inline void vSetAutoFit(
    bool autofit
)
```

Set if auto resize the PDF pages to fit view size. 

**Parameters**: 

  * **autofit** 


### function vGetAutoFit

```cpp
inline bool vGetAutoFit()
```

Check if auto fit view size is set. 

**Return**: True or false

### function vResize

```cpp
inline void vResize(
    double vw,
    double vh,
    double scale
)
```

Resize the view. 

**Parameters**: 

  * **vw** New view width
  * **vh** New view height
  * **scale** PDF page scale


### function vDraw

```cpp
inline void vDraw(
    double vx,
    double vy
)
```

Draw on view. 

**Parameters**: 

  * **vx** x coordinate to draw on view
  * **vy** y coordinate to draw on view


### function vDrawFind

```cpp
inline void vDrawFind(
    double vx,
    double vy
)
```

Draw highlight background mark the text found during search. 

**Parameters**: 

  * **vx** x coordinate of the top left point of highlight area
  * **vy** y coordinate of the top left point of highlight area


### function vFindStart

```cpp
inline void vFindStart(
    String^ pat,
    bool match_case,
    bool whole_word
)
```

Activate text search mode. 

**Parameters**: 

  * **pat** Texts to search
  * **match_case** True if search with case sensitive, otherwise false
  * **whole_word** True if search with whole word match, otherwise false


### function vFind

```cpp
inline void vFind(
    int dir
)
```

Find next match to texts set in vFindStart. 

**Parameters**: 

  * **dir** Direction to search. if dir < 0, search backward, otherwise search forward


### function vFindEnd

```cpp
inline void vFindEnd()
```

Deactivate text search mode. 

### function vClose

```cpp
inline void vClose()
```

Close view and release holding resources. 

### function vZoomStart

```cpp
inline void vZoomStart()
```

Activate zoom mode. 

### function vZoomConfirm

```cpp
inline void vZoomConfirm()
```

Deactivate zoom mode. 

### function vZoomSet

```cpp
inline void vZoomSet(
    double scale
)
```

Set scale and zoom in/out current displaying content. 

**Parameters**: 

  * **scale** zoom scale


### function vRenderPage

```cpp
inline void vRenderPage(
    long long page
)
```

Render a PDF page on view. 

**Parameters**: 

  * **page** Reference of a PDF page to render


### function vpDrawSelRect

```cpp
inline virtual void vpDrawSelRect(
    double left,
    double top,
    double right,
    double bottom
)
```

Draw text selecting rectangle to mark selected texts. 

**Parameters**: 

  * **left** x coordinate of the top left point of the rectangle
  * **top** y coordinate of the top left point of the rectangle
  * **right** x coordinate of the bottom right point of the rectangle
  * **bottom** y coordinate of the bottom right point of the rectangle


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDrawSelRect](interfaceRDDLib.pdfv.IVCallback#function-vpdrawselrect)


### function vpDrawMarkRect

```cpp
inline virtual void vpDrawMarkRect(
    double left,
    double top,
    double right,
    double bottom
)
```

Draw a mark rectangle. 

**Parameters**: 

  * **left** x coordinate of the top left point of the rectangle
  * **top** y coordinate of the top left point of the rectangle
  * **right** x coordinate of the bottom right point of the rectangle
  * **bottom** y coordinate of the bottom right point of the rectangle


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDrawMarkRect](interfaceRDDLib.pdfv.IVCallback#function-vpdrawmarkrect)


### function vpShowBlock

```cpp
virtual void vpShowBlock(
    Image^ img,
    double x,
    double y,
    double w,
    double h
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpShowBlock](interfaceRDDLib.pdfv.IVCallback#function-vpshowblock)


### function vpRemoveBlock

```cpp
virtual void vpRemoveBlock(
    Image^ img
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpRemoveBlock](interfaceRDDLib.pdfv.IVCallback#function-vpremoveblock)


### function vpShowPNO

```cpp
virtual void vpShowPNO(
    TextBlock^ txt,
    double left,
    double top,
    double right,
    double bottom
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpShowPNO](interfaceRDDLib.pdfv.IVCallback#function-vpshowpno)


### function vpRemovePNO

```cpp
virtual void vpRemovePNO(
    TextBlock^ txt
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpRemovePNO](interfaceRDDLib.pdfv.IVCallback#function-vpremovepno)


### function vpOnFound

```cpp
inline virtual void vpOnFound(
    bool found
)
```

callback for text search mode. 

**Parameters**: 

  * **found** 


**Reimplements**: [RDDLib::pdfv::IVCallback::vpOnFound](interfaceRDDLib.pdfv.IVCallback#function-vponfound)


Invoked on text found or search reaches the end of page


### function vpDetachBmp

```cpp
inline virtual void vpDetachBmp(
    WriteableBitmap^ bmp
)
```

Detach specified image. 

**Parameters**: 

  * **bmp** Image to detach from the view


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDetachBmp](interfaceRDDLib.pdfv.IVCallback#function-vpdetachbmp)


### function vpAttachBmp

```cpp
inline virtual void vpAttachBmp(
    WriteableBitmap^ bmp,
    const Array< byte >^ arr
)
```

Attach data to an image. 

**Parameters**: 

  * **bmp** Image to receive the data
  * **arr** Data will be written to image


**Reimplements**: [RDDLib::pdfv::IVCallback::vpAttachBmp](interfaceRDDLib.pdfv.IVCallback#function-vpattachbmp)


### function vpGetDisp

```cpp
inline virtual CoreDispatcher vpGetDisp()
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpGetDisp](interfaceRDDLib.pdfv.IVCallback#function-vpgetdisp)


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

Draw a PDFRect to view. 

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

Draw a PDFInk object to the view. 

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

  * **polygon** A RDPath which contains drawing operations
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

  * **polygon** A RDPath which contains drawing operations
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


### function PDFVContent

```cpp
inline PDFVContent()
```


### function ~PDFVContent

```cpp
inline virtual ~PDFVContent()
```


### function vGetScale

```cpp
inline double vGetScale()
```

Get scale of the content. 

**Return**: The scale

### function vGetPos

```cpp
inline PDFPos vGetPos(
    double vx,
    double vy
)
```

Get [PDFPos]() base on specified x and y coordinates on view element. 

**Parameters**: 

  * **vx** x coordinate on view element
  * **vy** y coordinate on view element


**Return**: 

### function vCanSetPos

```cpp
inline bool vCanSetPos()
```

Check if it is possible to set position of the content. 

**Return**: 

### function vSetPos

```cpp
inline void vSetPos(
    double vx,
    double vy,
    const PDFPos & pos
)
```

Set and jump to specified position. 

**Parameters**: 

  * **vx** offset on x coordinate on view component
  * **vy** offset on y coordinate on view component
  * **pos** A [PDFPos](RDDLib.pdfv.PDFPos) object to specify where the content should be placed on the PDF document


### function vGetX

```cpp
inline double vGetX()
```

Get view x of the content. 

**Return**: x coordinate on view content

### function vGetY

```cpp
inline double vGetY()
```

Get view y of the content. 

**Return**: y coordinate on view content

### function vSetPageSel

```cpp
inline void vSetPageSel(
    int pageno
)
```

Set selected page. 

**Parameters**: 

  * **pageno** 0 base page index


### function vGetPageSel

```cpp
inline int vGetPageSel()
```

Get index of selected page. 

**Return**: Index of selected page

### function vGetPage

```cpp
inline long long vGetPage(
    int pgno
)
```

Get a reference of a PDF view page. 

**Return**: Reference of page

### function vGetPage

```cpp
inline int vGetPage(
    double vx,
    double vy
)
```

Get a reference of a PDF view page with specified coordinate. 

**Parameters**: 

  * **vx** x coordinate on view component
  * **vy** y coordinate on view component


**Return**: Reference of page

### function vOpen

```cpp
inline bool vOpen(
    PDFDoc^ doc,
    RDLAYOUT_MODE lmode,
    IContentListener ^ callback
)
```

Open and display a opened PDFDoc. 

**Parameters**: 

  * **doc** Opened PDFDoc to display on the view
  * **lmode** View mode for displaying, please refer to definition of PDF_LAYOUT_MODE
  * **callback** Callcall to deal with graphic tasks. Please refer to definition of IPDFContentListener


**Return**: True if successed, otherwise false

### function vSetView

```cpp
inline void vSetView(
    RDLAYOUT_MODE vmode
)
```

Set and update view mode. 

**Parameters**: 

  * **vmode** New view mode, please refer to definition of PDF_LAYOUT_MODE


### function vSetAutoFit

```cpp
inline void vSetAutoFit(
    bool autofit
)
```

Set if auto resize the PDF pages to fit view size. 

**Parameters**: 

  * **autofit** 


### function vGetAutoFit

```cpp
inline bool vGetAutoFit()
```

Check if auto fit view size is set. 

**Return**: True or false

### function vResize

```cpp
inline void vResize(
    double vw,
    double vh,
    double scale
)
```

Resize the view. 

**Parameters**: 

  * **vw** New view width
  * **vh** New view height
  * **scale** PDF page scale


### function vDraw

```cpp
inline void vDraw(
    double vx,
    double vy
)
```

Draw on view. 

**Parameters**: 

  * **vx** x coordinate to draw on view
  * **vy** y coordinate to draw on view


### function vDrawFind

```cpp
inline void vDrawFind(
    double vx,
    double vy
)
```

Draw highlight background mark the text found during search. 

**Parameters**: 

  * **vx** x coordinate of the top left point of highlight area
  * **vy** y coordinate of the top left point of highlight area


### function vFindStart

```cpp
inline void vFindStart(
    String^ pat,
    bool match_case,
    bool whole_word
)
```

Activate text search mode. 

**Parameters**: 

  * **pat** Texts to search
  * **match_case** True if search with case sensitive, otherwise false
  * **whole_word** True if search with whole word match, otherwise false


### function vFind

```cpp
inline void vFind(
    int dir
)
```

Find next match to texts set in vFindStart. 

**Parameters**: 

  * **dir** Direction to search. if dir < 0, search backward, otherwise search forward


### function vFindEnd

```cpp
inline void vFindEnd()
```

Deactivate text search mode. 

### function vClose

```cpp
inline void vClose()
```

Close view and release holding resources. 

### function vZoomStart

```cpp
inline void vZoomStart()
```

Activate zoom mode. 

### function vZoomConfirm

```cpp
inline void vZoomConfirm()
```

Deactivate zoom mode. 

### function vZoomSet

```cpp
inline void vZoomSet(
    double scale
)
```

Set scale and zoom in/out current displaying content. 

**Parameters**: 

  * **scale** zoom scale


### function vRenderPage

```cpp
inline void vRenderPage(
    long long page
)
```

Render a PDF page on view. 

**Parameters**: 

  * **page** Reference of a PDF page to render


### function vpDrawSelRect

```cpp
inline virtual void vpDrawSelRect(
    double left,
    double top,
    double right,
    double bottom
)
```

Draw text selecting rectangle to mark selected texts. 

**Parameters**: 

  * **left** x coordinate of the top left point of the rectangle
  * **top** y coordinate of the top left point of the rectangle
  * **right** x coordinate of the bottom right point of the rectangle
  * **bottom** y coordinate of the bottom right point of the rectangle


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDrawSelRect](interfaceRDDLib.pdfv.IVCallback#function-vpdrawselrect)


### function vpDrawMarkRect

```cpp
inline virtual void vpDrawMarkRect(
    double left,
    double top,
    double right,
    double bottom
)
```

Draw a mark up rectangle. 

**Parameters**: 

  * **left** x coordinate of the top left point of the rectangle
  * **top** y coordinate of the top left point of the rectangle
  * **right** x coordinate of the bottom right point of the rectangle
  * **bottom** y coordinate of the bottom right point of the rectangle


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDrawMarkRect](interfaceRDDLib.pdfv.IVCallback#function-vpdrawmarkrect)


### function vpShowBlock

```cpp
virtual void vpShowBlock(
    Image^ img,
    double x,
    double y,
    double w,
    double h
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpShowBlock](interfaceRDDLib.pdfv.IVCallback#function-vpshowblock)


### function vpRemoveBlock

```cpp
virtual void vpRemoveBlock(
    Image^ img
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpRemoveBlock](interfaceRDDLib.pdfv.IVCallback#function-vpremoveblock)


### function vpShowPNO

```cpp
virtual void vpShowPNO(
    TextBlock^ txt,
    double left,
    double top,
    double right,
    double bottom
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpShowPNO](interfaceRDDLib.pdfv.IVCallback#function-vpshowpno)


### function vpRemovePNO

```cpp
virtual void vpRemovePNO(
    TextBlock^ txt
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpRemovePNO](interfaceRDDLib.pdfv.IVCallback#function-vpremovepno)


### function vpOnFound

```cpp
inline virtual void vpOnFound(
    bool found
)
```

callback for text search mode. 

**Parameters**: 

  * **found** 


**Reimplements**: [RDDLib::pdfv::IVCallback::vpOnFound](interfaceRDDLib.pdfv.IVCallback#function-vponfound)


Invoked on text found or search reaches the end of page


### function vpDetachBmp

```cpp
inline virtual void vpDetachBmp(
    WriteableBitmap^ bmp
)
```

Detach specified image. 

**Parameters**: 

  * **bmp** Image to detach from the view


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDetachBmp](interfaceRDDLib.pdfv.IVCallback#function-vpdetachbmp)


### function vpAttachBmp

```cpp
inline virtual void vpAttachBmp(
    WriteableBitmap^ bmp,
    const Array< byte >^ arr
)
```

Attach data to an image. 

**Parameters**: 

  * **bmp** Image to receive the data
  * **arr** Data will be written to image


**Reimplements**: [RDDLib::pdfv::IVCallback::vpAttachBmp](interfaceRDDLib.pdfv.IVCallback#function-vpattachbmp)


### function vpGetDisp

```cpp
inline virtual CoreDispatcher vpGetDisp()
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpGetDisp](interfaceRDDLib.pdfv.IVCallback#function-vpgetdisp)


### function PDFOPAdd

```cpp
inline PDFOPAdd(
    int pageno,
    PDFPage^ page,
    int idx
)
```


### function undo

```cpp
inline virtual void undo(
    PDFDoc^ doc
) override
```

Perform an undo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the undo operation


**Reimplements**: [RDDLib::reader::PDFOPItem::undo](classRDDLib.reader.PDFOPItem#function-undo)


### function redo

```cpp
inline virtual void redo(
    PDFDoc^ doc
) override
```

Perform an redo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the redo operation


**Reimplements**: [RDDLib::reader::PDFOPItem::redo](classRDDLib.reader.PDFOPItem#function-redo)


### function get_pgno

```cpp
inline virtual int get_pgno(
    int idx
) override
```

Get 0 based page index of specified operation. 

**Parameters**: 

  * **idx** Index of operation


**Return**: 

**Reimplements**: [RDDLib::reader::PDFOPItem::get_pgno](classRDDLib.reader.PDFOPItem#function-get-pgno)


### function PDFOPDel

```cpp
inline PDFOPDel(
    int pageno,
    PDFPage^ page,
    int idx
)
```


### function undo

```cpp
inline virtual void undo(
    PDFDoc^ doc
) override
```

Perform an undo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the undo operation


**Reimplements**: [RDDLib::reader::PDFOPItem::undo](classRDDLib.reader.PDFOPItem#function-undo)


### function redo

```cpp
inline virtual void redo(
    PDFDoc^ doc
) override
```

Perform an redo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the redo operation


**Reimplements**: [RDDLib::reader::PDFOPItem::redo](classRDDLib.reader.PDFOPItem#function-redo)


### function get_pgno

```cpp
inline virtual int get_pgno(
    int idx
) override
```

Get 0 based page index of specified operation. 

**Parameters**: 

  * **idx** Index of operation


**Return**: 

**Reimplements**: [RDDLib::reader::PDFOPItem::get_pgno](classRDDLib.reader.PDFOPItem#function-get-pgno)


### function PDFOPMove

```cpp
inline PDFOPMove(
    int src_pageno,
    RDRect src_rect,
    int dst_pageno,
    int dst_idx,
    RDRect dst_rect
)
```


### function undo

```cpp
inline virtual void undo(
    PDFDoc^ doc
) override
```

Perform an undo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the undo operation


**Reimplements**: [RDDLib::reader::PDFOPItem::undo](classRDDLib.reader.PDFOPItem#function-undo)


### function redo

```cpp
inline virtual void redo(
    PDFDoc^ doc
) override
```

Perform an redo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the redo operation


**Reimplements**: [RDDLib::reader::PDFOPItem::redo](classRDDLib.reader.PDFOPItem#function-redo)


### function get_pgno

```cpp
inline virtual int get_pgno(
    int idx
) override
```

Get 0 based page index of specified operation. 

**Parameters**: 

  * **idx** Index of operation


**Return**: 

**Reimplements**: [RDDLib::reader::PDFOPItem::get_pgno](classRDDLib.reader.PDFOPItem#function-get-pgno)


### function PDFOPStack

```cpp
inline PDFOPStack()
```


### function push

```cpp
inline void push(
    IPDFOPItem^ item
)
```


### function undo

```cpp
inline IPDFOPItem undo()
```


### function redo

```cpp
inline IPDFOPItem redo()
```


### function has_undo

```cpp
inline bool has_undo()
```


### function has_redo

```cpp
inline bool has_redo()
```


### function pgGetPageNo

```cpp
static inline int pgGetPageNo(
    long long vpage
)
```


### function pgGetLeft

```cpp
static inline int pgGetLeft(
    long long vpage
)
```


### function pgGetTop

```cpp
static inline int pgGetTop(
    long long vpage
)
```


### function pgGetRight

```cpp
static inline int pgGetRight(
    long long vpage
)
```


### function pgGetBottom

```cpp
static inline int pgGetBottom(
    long long vpage
)
```


### function pgGetWidth

```cpp
static inline int pgGetWidth(
    long long vpage
)
```


### function pgGetHeight

```cpp
static inline int pgGetHeight(
    long long vpage
)
```


### function pgGetScale

```cpp
static inline double pgGetScale(
    long long vpage
)
```


### function pgGetPDFX

```cpp
static inline double pgGetPDFX(
    long long vpage,
    double vx
)
```


### function pgGetPDFY

```cpp
static inline double pgGetPDFY(
    long long vpage,
    double vy
)
```


### function pgGetVX

```cpp
static inline double pgGetVX(
    long long vpage,
    double pdfx
)
```


### function pgGetVY

```cpp
static inline double pgGetVY(
    long long vpage,
    double pdfy
)
```


### function pgToDIBX

```cpp
static inline double pgToDIBX(
    long long vpage,
    double x
)
```


### function pgToDIBY

```cpp
static inline double pgToDIBY(
    long long vpage,
    double y
)
```


### function pgCreateInvertMatrix

```cpp
static inline RDMatrix pgCreateInvertMatrix(
    long long vpage,
    double scrollx,
    double scrolly
)
```


### function pgGetPageNo

```cpp
static inline int pgGetPageNo(
    long long vpage
)
```


### function pgGetLeft

```cpp
static inline int pgGetLeft(
    long long vpage
)
```


### function pgGetTop

```cpp
static inline int pgGetTop(
    long long vpage
)
```


### function pgGetRight

```cpp
static inline int pgGetRight(
    long long vpage
)
```


### function pgGetBottom

```cpp
static inline int pgGetBottom(
    long long vpage
)
```


### function pgGetWidth

```cpp
static inline int pgGetWidth(
    long long vpage
)
```


### function pgGetHeight

```cpp
static inline int pgGetHeight(
    long long vpage
)
```


### function pgGetScale

```cpp
static inline double pgGetScale(
    long long vpage
)
```


### function pgGetPDFX

```cpp
static inline double pgGetPDFX(
    long long vpage,
    double vx
)
```


### function pgGetPDFY

```cpp
static inline double pgGetPDFY(
    long long vpage,
    double vy
)
```


### function pgGetVX

```cpp
static inline double pgGetVX(
    long long vpage,
    double pdfx
)
```


### function pgGetVY

```cpp
static inline double pgGetVY(
    long long vpage,
    double pdfy
)
```


### function pgToDIBX

```cpp
static inline double pgToDIBX(
    long long vpage,
    double x
)
```


### function pgToDIBY

```cpp
static inline double pgToDIBY(
    long long vpage,
    double y
)
```


### function pgToPDFX

```cpp
static inline double pgToPDFX(
    long long vpage,
    double x,
    double scrollx
)
```


### function pgToPDFY

```cpp
static inline double pgToPDFY(
    long long vpage,
    double y,
    double scrolly
)
```


### function pgCreateInvertMatrix

```cpp
static inline RDMatrix pgCreateInvertMatrix(
    long long vpage,
    double scrollx,
    double scrolly
)
```


### function new_add

```cpp
static inline IPDFOPItem new_add(
    int pageno,
    PDFPage^ page,
    int idx
)
```


### function new_del

```cpp
static inline IPDFOPItem new_del(
    int pageno,
    PDFPage^ page,
    int idx
)
```


### function new_move

```cpp
static inline IPDFOPItem new_move(
    int src_pageno,
    RDRect src_rect,
    int dst_pageno,
    int dst_idx,
    RDRect dst_rect
)
```


## Protected Functions Documentation

### function MeasureOverride

```cpp
inline Windows::Foundation::Size MeasureOverride(
    Windows::Foundation::Size size
) override
```


### function ArrangeOverride

```cpp
inline Windows::Foundation::Size ArrangeOverride(
    Windows::Foundation::Size finalSize
) override
```


### function MeasureOverride

```cpp
inline Windows::Foundation::Size MeasureOverride(
    Windows::Foundation::Size size
) override
```


### function ArrangeOverride

```cpp
inline Windows::Foundation::Size ArrangeOverride(
    Windows::Foundation::Size finalSize
) override
```


## Public Attributes Documentation

### variable m_head

```cpp
PDFOPItem m_head;
```


### variable m_tail

```cpp
PDFOPItem m_tail;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100