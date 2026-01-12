---
title: RDDLib.reader.sealed

---

# RDDLib::reader::sealed






`#include <DOCXViewer.h>`

Inherits from Canvas, Canvas, [RDDLib::pdfv::IVCallback](RDDLib.pdfv.IVCallback), Canvas, Canvas, [RDDLib::pdfv::IVCallback](RDDLib.pdfv.IVCallback), [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem), [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem), [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem), [RDDLib::reader::IPDFOPItem](RDDLib.reader.IPDFOPItem)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DOCXVCanvas](RDDLib.reader.sealed#function-docxvcanvas)**() |
| virtual | **[~DOCXVCanvas](RDDLib.reader.sealed#function-~docxvcanvas)**() |
| void | **[fill_rect](RDDLib.reader.sealed#function-fill-rect)**([RDRect](RDDLib.comm.RDRect) rect, Windows::UI::Color clr)<br>Draw a rectangle onto the canvas and fill it with specified color.  |
| void | **[draw_rect](RDDLib.reader.sealed#function-draw-rect)**([RDRect](RDDLib.comm.RDRect) rect, float width, unsigned int color)<br>Draw a rectangle onto the canvas.  |
| int | **[draw_ink](RDDLib.reader.sealed#function-draw-ink)**(RDInk^ ink, Path^ path, int pos, float offsetx, float offsety)<br>Draw a ink (doodle) onto the canvas.  |
| int | **[draw_polygon](RDDLib.reader.sealed#function-draw-polygon)**(RDPath^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polygon to the view.  |
| int | **[draw_polyline](RDDLib.reader.sealed#function-draw-polyline)**(RDPath^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polyline to the view.  |
| void | **[draw_stamps](RDDLib.reader.sealed#function-draw-stamps)**(const Array< [RDPoint](RDDLib.comm.RDPoint) >^ pts, int cnt, WriteableBitmap ^ bmp, float offsetx, float offsety)<br>Draw a stamp to the view.  |
| void | **[draw_rects](RDDLib.reader.sealed#function-draw-rects)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a Rectangle to the view.  |
| void | **[draw_ovals](RDDLib.reader.sealed#function-draw-ovals)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a ellipse to the view.  |
| void | **[draw_lines](RDDLib.reader.sealed#function-draw-lines)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw lines to the view.  |
| void | **[clear](RDDLib.reader.sealed#function-clear)**() |
| | **[DOCXVContent](RDDLib.reader.sealed#function-docxvcontent)**() |
| virtual | **[~DOCXVContent](RDDLib.reader.sealed#function-~docxvcontent)**() |
| double | **[vGetScale](RDDLib.reader.sealed#function-vgetscale)**()<br>Get scale of the content.  |
| [DOCXPos](RDDLib.docxv.DOCXPos) | **[vGetPos](RDDLib.reader.sealed#function-vgetpos)**(double vx, double vy)<br>Get [DOCXPos]() base on specified x and y coordinates on view element.  |
| bool | **[vCanSetPos](RDDLib.reader.sealed#function-vcansetpos)**()<br>Check if it is possible to set position of the content.  |
| void | **[vSetPos](RDDLib.reader.sealed#function-vsetpos)**(double vx, double vy, const [DOCXPos](RDDLib.docxv.DOCXPos) & pos)<br>Set and jump to specified position.  |
| double | **[vGetX](RDDLib.reader.sealed#function-vgetx)**()<br>Get view x of the content.  |
| double | **[vGetY](RDDLib.reader.sealed#function-vgety)**()<br>Get view y of the content.  |
| void | **[vSetPageSel](RDDLib.reader.sealed#function-vsetpagesel)**(int pageno)<br>Set selected page.  |
| int | **[vGetPageSel](RDDLib.reader.sealed#function-vgetpagesel)**()<br>Get index of selected page.  |
| long long | **[vGetPage](RDDLib.reader.sealed#function-vgetpage)**(int pgno)<br>Get a reference of a DOCX view page.  |
| int | **[vGetPage](RDDLib.reader.sealed#function-vgetpage)**(double vx, double vy)<br>Get a reference of a DOCX view page with specified coordinate.  |
| bool | **[vOpen](RDDLib.reader.sealed#function-vopen)**(DOCXDoc^ doc, [RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) lmode, [IContentListener](RDDLib.reader.IContentListener) ^ callback)<br>Open and display a opened PDFDoc.  |
| void | **[vSetView](RDDLib.reader.sealed#function-vsetview)**([RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) vmode)<br>Set and update view mode.  |
| void | **[vSetAutoFit](RDDLib.reader.sealed#function-vsetautofit)**(bool autofit)<br>Set if auto resize the PDF pages to fit view size.  |
| bool | **[vGetAutoFit](RDDLib.reader.sealed#function-vgetautofit)**()<br>Check if auto fit view size is set.  |
| void | **[vResize](RDDLib.reader.sealed#function-vresize)**(double vw, double vh, double scale)<br>Resize the view.  |
| void | **[vDraw](RDDLib.reader.sealed#function-vdraw)**(double vx, double vy)<br>Draw on view.  |
| void | **[vDrawFind](RDDLib.reader.sealed#function-vdrawfind)**(double vx, double vy)<br>Draw highlight background mark the text found during search.  |
| void | **[vFindStart](RDDLib.reader.sealed#function-vfindstart)**(String^ pat, bool match_case, bool whole_word)<br>Activate text search mode.  |
| void | **[vFind](RDDLib.reader.sealed#function-vfind)**(int dir)<br>Find next match to texts set in vFindStart.  |
| void | **[vFindEnd](RDDLib.reader.sealed#function-vfindend)**()<br>Deactivate text search mode.  |
| void | **[vClose](RDDLib.reader.sealed#function-vclose)**()<br>Close view and release holding resources.  |
| void | **[vZoomStart](RDDLib.reader.sealed#function-vzoomstart)**()<br>Activate zoom mode.  |
| void | **[vZoomConfirm](RDDLib.reader.sealed#function-vzoomconfirm)**()<br>Deactivate zoom mode.  |
| void | **[vZoomSet](RDDLib.reader.sealed#function-vzoomset)**(double scale)<br>Set scale and zoom in/out current displaying content.  |
| void | **[vRenderPage](RDDLib.reader.sealed#function-vrenderpage)**(long long page)<br>Render a PDF page on view.  |
| virtual void | **[vpDrawSelRect](RDDLib.reader.sealed#function-vpdrawselrect)**(double left, double top, double right, double bottom)<br>Draw text selecting rectangle to mark selected texts.  |
| virtual void | **[vpDrawMarkRect](RDDLib.reader.sealed#function-vpdrawmarkrect)**(double left, double top, double right, double bottom)<br>Draw a mark rectangle.  |
| virtual void | **[vpShowBlock](RDDLib.reader.sealed#function-vpshowblock)**(Image^ img, double x, double y, double w, double h) |
| virtual void | **[vpRemoveBlock](RDDLib.reader.sealed#function-vpremoveblock)**(Image^ img) |
| virtual void | **[vpShowPNO](RDDLib.reader.sealed#function-vpshowpno)**(TextBlock^ txt, double left, double top, double right, double bottom) |
| virtual void | **[vpRemovePNO](RDDLib.reader.sealed#function-vpremovepno)**(TextBlock^ txt) |
| virtual void | **[vpOnFound](RDDLib.reader.sealed#function-vponfound)**(bool found)<br>callback for text search mode.  |
| virtual void | **[vpDetachBmp](RDDLib.reader.sealed#function-vpdetachbmp)**(WriteableBitmap^ bmp)<br>Detach specified image.  |
| virtual void | **[vpAttachBmp](RDDLib.reader.sealed#function-vpattachbmp)**(WriteableBitmap^ bmp, const Array< byte >^ arr)<br>Attach data to an image.  |
| virtual CoreDispatcher | **[vpGetDisp](RDDLib.reader.sealed#function-vpgetdisp)**() |
| | **[PDFVCanvas](RDDLib.reader.sealed#function-pdfvcanvas)**() |
| virtual | **[~PDFVCanvas](RDDLib.reader.sealed#function-~pdfvcanvas)**() |
| void | **[fill_rect](RDDLib.reader.sealed#function-fill-rect)**([RDRect](RDDLib.comm.RDRect) rect, Windows::UI::Color clr)<br>Fill a PDFRect object with specified color.  |
| void | **[draw_rect](RDDLib.reader.sealed#function-draw-rect)**([RDRect](RDDLib.comm.RDRect) rect, float width, unsigned int color)<br>Draw a PDFRect to view.  |
| int | **[draw_ink](RDDLib.reader.sealed#function-draw-ink)**(RDInk^ ink, Path^ path, int pos, float offsetx, float offsety)<br>Draw a PDFInk object to the view.  |
| int | **[draw_polygon](RDDLib.reader.sealed#function-draw-polygon)**(RDPath^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polygon to the view.  |
| int | **[draw_polyline](RDDLib.reader.sealed#function-draw-polyline)**(RDPath^ polygon, Path^ path, int pos, float offsetx, float offsety)<br>Draw a polyline to the view.  |
| void | **[draw_stamps](RDDLib.reader.sealed#function-draw-stamps)**(const Array< [RDPoint](RDDLib.comm.RDPoint) >^ pts, int cnt, WriteableBitmap ^ bmp, float offsetx, float offsety)<br>Draw a stamp to the view.  |
| void | **[draw_rects](RDDLib.reader.sealed#function-draw-rects)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a Rectangle to the view.  |
| void | **[draw_ovals](RDDLib.reader.sealed#function-draw-ovals)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw a ellipse to the view.  |
| void | **[draw_lines](RDDLib.reader.sealed#function-draw-lines)**(const Array< [RDPoint](RDDLib.comm.RDPoint) > ^ pts, int cnt, float width, unsigned int color, float offsetx, float offsety)<br>Draw lines to the view.  |
| void | **[draw_lines_and_blks](RDDLib.reader.sealed#function-draw-lines-and-blks)**(const Array< [RDPoint](RDDLib.comm.RDPoint) >^ pts, int cnt, float width, int gap, unsigned int color)<br>Draw lines and blocks to the view.  |
| void | **[clear](RDDLib.reader.sealed#function-clear)**() |
| | **[PDFVContent](RDDLib.reader.sealed#function-pdfvcontent)**() |
| virtual | **[~PDFVContent](RDDLib.reader.sealed#function-~pdfvcontent)**() |
| double | **[vGetScale](RDDLib.reader.sealed#function-vgetscale)**()<br>Get scale of the content.  |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[vGetPos](RDDLib.reader.sealed#function-vgetpos)**(double vx, double vy)<br>Get [PDFPos]() base on specified x and y coordinates on view element.  |
| bool | **[vCanSetPos](RDDLib.reader.sealed#function-vcansetpos)**()<br>Check if it is possible to set position of the content.  |
| void | **[vSetPos](RDDLib.reader.sealed#function-vsetpos)**(double vx, double vy, const [PDFPos](RDDLib.pdfv.PDFPos) & pos)<br>Set and jump to specified position.  |
| double | **[vGetX](RDDLib.reader.sealed#function-vgetx)**()<br>Get view x of the content.  |
| double | **[vGetY](RDDLib.reader.sealed#function-vgety)**()<br>Get view y of the content.  |
| void | **[vSetPageSel](RDDLib.reader.sealed#function-vsetpagesel)**(int pageno)<br>Set selected page.  |
| int | **[vGetPageSel](RDDLib.reader.sealed#function-vgetpagesel)**()<br>Get index of selected page.  |
| long long | **[vGetPage](RDDLib.reader.sealed#function-vgetpage)**(int pgno)<br>Get a reference of a PDF view page.  |
| int | **[vGetPage](RDDLib.reader.sealed#function-vgetpage)**(double vx, double vy)<br>Get a reference of a PDF view page with specified coordinate.  |
| bool | **[vOpen](RDDLib.reader.sealed#function-vopen)**(PDFDoc^ doc, [RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) lmode, [IContentListener](RDDLib.reader.IContentListener) ^ callback)<br>Open and display a opened PDFDoc.  |
| void | **[vSetView](RDDLib.reader.sealed#function-vsetview)**([RDLAYOUT_MODE](RDDLib.reader#enum-rdlayout-mode) vmode)<br>Set and update view mode.  |
| void | **[vSetAutoFit](RDDLib.reader.sealed#function-vsetautofit)**(bool autofit)<br>Set if auto resize the PDF pages to fit view size.  |
| bool | **[vGetAutoFit](RDDLib.reader.sealed#function-vgetautofit)**()<br>Check if auto fit view size is set.  |
| void | **[vResize](RDDLib.reader.sealed#function-vresize)**(double vw, double vh, double scale)<br>Resize the view.  |
| void | **[vDraw](RDDLib.reader.sealed#function-vdraw)**(double vx, double vy)<br>Draw on view.  |
| void | **[vDrawFind](RDDLib.reader.sealed#function-vdrawfind)**(double vx, double vy)<br>Draw highlight background mark the text found during search.  |
| void | **[vFindStart](RDDLib.reader.sealed#function-vfindstart)**(String^ pat, bool match_case, bool whole_word)<br>Activate text search mode.  |
| void | **[vFind](RDDLib.reader.sealed#function-vfind)**(int dir)<br>Find next match to texts set in vFindStart.  |
| void | **[vFindEnd](RDDLib.reader.sealed#function-vfindend)**()<br>Deactivate text search mode.  |
| void | **[vClose](RDDLib.reader.sealed#function-vclose)**()<br>Close view and release holding resources.  |
| void | **[vZoomStart](RDDLib.reader.sealed#function-vzoomstart)**()<br>Activate zoom mode.  |
| void | **[vZoomConfirm](RDDLib.reader.sealed#function-vzoomconfirm)**()<br>Deactivate zoom mode.  |
| void | **[vZoomSet](RDDLib.reader.sealed#function-vzoomset)**(double scale)<br>Set scale and zoom in/out current displaying content.  |
| void | **[vRenderPage](RDDLib.reader.sealed#function-vrenderpage)**(long long page)<br>Render a PDF page on view.  |
| virtual void | **[vpDrawSelRect](RDDLib.reader.sealed#function-vpdrawselrect)**(double left, double top, double right, double bottom)<br>Draw text selecting rectangle to mark selected texts.  |
| virtual void | **[vpDrawMarkRect](RDDLib.reader.sealed#function-vpdrawmarkrect)**(double left, double top, double right, double bottom)<br>Draw a mark up rectangle.  |
| virtual void | **[vpShowBlock](RDDLib.reader.sealed#function-vpshowblock)**(Image^ img, double x, double y, double w, double h) |
| virtual void | **[vpRemoveBlock](RDDLib.reader.sealed#function-vpremoveblock)**(Image^ img) |
| virtual void | **[vpShowPNO](RDDLib.reader.sealed#function-vpshowpno)**(TextBlock^ txt, double left, double top, double right, double bottom) |
| virtual void | **[vpRemovePNO](RDDLib.reader.sealed#function-vpremovepno)**(TextBlock^ txt) |
| virtual void | **[vpOnFound](RDDLib.reader.sealed#function-vponfound)**(bool found)<br>callback for text search mode.  |
| virtual void | **[vpDetachBmp](RDDLib.reader.sealed#function-vpdetachbmp)**(WriteableBitmap^ bmp)<br>Detach specified image.  |
| virtual void | **[vpAttachBmp](RDDLib.reader.sealed#function-vpattachbmp)**(WriteableBitmap^ bmp, const Array< byte >^ arr)<br>Attach data to an image.  |
| virtual CoreDispatcher | **[vpGetDisp](RDDLib.reader.sealed#function-vpgetdisp)**() |
| | **[PDFOPAdd](RDDLib.reader.sealed#function-pdfopadd)**(int pageno, PDFPage^ page, int idx) |
| virtual void | **[undo](RDDLib.reader.sealed#function-undo)**(PDFDoc^ doc) override<br>Perform an undo to last operation.  |
| virtual void | **[redo](RDDLib.reader.sealed#function-redo)**(PDFDoc^ doc) override<br>Perform an redo to last operation.  |
| virtual int | **[get_pgno](RDDLib.reader.sealed#function-get-pgno)**(int idx) override<br>Get 0 based page index of specified operation.  |
| | **[PDFOPDel](RDDLib.reader.sealed#function-pdfopdel)**(int pageno, PDFPage^ page, int idx) |
| virtual void | **[undo](RDDLib.reader.sealed#function-undo)**(PDFDoc^ doc) override<br>Perform an undo to last operation.  |
| virtual void | **[redo](RDDLib.reader.sealed#function-redo)**(PDFDoc^ doc) override<br>Perform an redo to last operation.  |
| virtual int | **[get_pgno](RDDLib.reader.sealed#function-get-pgno)**(int idx) override<br>Get 0 based page index of specified operation.  |
| | **[PDFOPMove](RDDLib.reader.sealed#function-pdfopmove)**(int src_pageno, [RDRect](RDDLib.comm.RDRect) src_rect, int dst_pageno, int dst_idx, [RDRect](RDDLib.comm.RDRect) dst_rect) |
| virtual void | **[undo](RDDLib.reader.sealed#function-undo)**(PDFDoc^ doc) override<br>Perform an undo to last operation.  |
| virtual void | **[redo](RDDLib.reader.sealed#function-redo)**(PDFDoc^ doc) override<br>Perform an redo to last operation.  |
| virtual int | **[get_pgno](RDDLib.reader.sealed#function-get-pgno)**(int idx) override<br>Get 0 based page index of specified operation.  |
| | **[PDFOPStack](RDDLib.reader.sealed#function-pdfopstack)**() |
| void | **[push](RDDLib.reader.sealed#function-push)**([IPDFOPItem](RDDLib.reader.IPDFOPItem)^ item) |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) | **[undo](RDDLib.reader.sealed#function-undo)**() |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) | **[redo](RDDLib.reader.sealed#function-redo)**() |
| bool | **[has_undo](RDDLib.reader.sealed#function-has-undo)**() |
| bool | **[has_redo](RDDLib.reader.sealed#function-has-redo)**() |
| int | **[pgGetPageNo](RDDLib.reader.sealed#function-pggetpageno)**(long long vpage) |
| int | **[pgGetLeft](RDDLib.reader.sealed#function-pggetleft)**(long long vpage) |
| int | **[pgGetTop](RDDLib.reader.sealed#function-pggettop)**(long long vpage) |
| int | **[pgGetRight](RDDLib.reader.sealed#function-pggetright)**(long long vpage) |
| int | **[pgGetBottom](RDDLib.reader.sealed#function-pggetbottom)**(long long vpage) |
| int | **[pgGetWidth](RDDLib.reader.sealed#function-pggetwidth)**(long long vpage) |
| int | **[pgGetHeight](RDDLib.reader.sealed#function-pggetheight)**(long long vpage) |
| double | **[pgGetScale](RDDLib.reader.sealed#function-pggetscale)**(long long vpage) |
| double | **[pgGetPDFX](RDDLib.reader.sealed#function-pggetpdfx)**(long long vpage, double vx) |
| double | **[pgGetPDFY](RDDLib.reader.sealed#function-pggetpdfy)**(long long vpage, double vy) |
| double | **[pgGetVX](RDDLib.reader.sealed#function-pggetvx)**(long long vpage, double pdfx) |
| double | **[pgGetVY](RDDLib.reader.sealed#function-pggetvy)**(long long vpage, double pdfy) |
| double | **[pgToDIBX](RDDLib.reader.sealed#function-pgtodibx)**(long long vpage, double x) |
| double | **[pgToDIBY](RDDLib.reader.sealed#function-pgtodiby)**(long long vpage, double y) |
| RDMatrix | **[pgCreateInvertMatrix](RDDLib.reader.sealed#function-pgcreateinvertmatrix)**(long long vpage, double scrollx, double scrolly) |
| int | **[pgGetPageNo](RDDLib.reader.sealed#function-pggetpageno)**(long long vpage) |
| int | **[pgGetLeft](RDDLib.reader.sealed#function-pggetleft)**(long long vpage) |
| int | **[pgGetTop](RDDLib.reader.sealed#function-pggettop)**(long long vpage) |
| int | **[pgGetRight](RDDLib.reader.sealed#function-pggetright)**(long long vpage) |
| int | **[pgGetBottom](RDDLib.reader.sealed#function-pggetbottom)**(long long vpage) |
| int | **[pgGetWidth](RDDLib.reader.sealed#function-pggetwidth)**(long long vpage) |
| int | **[pgGetHeight](RDDLib.reader.sealed#function-pggetheight)**(long long vpage) |
| double | **[pgGetScale](RDDLib.reader.sealed#function-pggetscale)**(long long vpage) |
| double | **[pgGetPDFX](RDDLib.reader.sealed#function-pggetpdfx)**(long long vpage, double vx) |
| double | **[pgGetPDFY](RDDLib.reader.sealed#function-pggetpdfy)**(long long vpage, double vy) |
| double | **[pgGetVX](RDDLib.reader.sealed#function-pggetvx)**(long long vpage, double pdfx) |
| double | **[pgGetVY](RDDLib.reader.sealed#function-pggetvy)**(long long vpage, double pdfy) |
| double | **[pgToDIBX](RDDLib.reader.sealed#function-pgtodibx)**(long long vpage, double x) |
| double | **[pgToDIBY](RDDLib.reader.sealed#function-pgtodiby)**(long long vpage, double y) |
| double | **[pgToPDFX](RDDLib.reader.sealed#function-pgtopdfx)**(long long vpage, double x, double scrollx) |
| double | **[pgToPDFY](RDDLib.reader.sealed#function-pgtopdfy)**(long long vpage, double y, double scrolly) |
| RDMatrix | **[pgCreateInvertMatrix](RDDLib.reader.sealed#function-pgcreateinvertmatrix)**(long long vpage, double scrollx, double scrolly) |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) | **[new_add](RDDLib.reader.sealed#function-new-add)**(int pageno, PDFPage^ page, int idx) |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) | **[new_del](RDDLib.reader.sealed#function-new-del)**(int pageno, PDFPage^ page, int idx) |
| [IPDFOPItem](RDDLib.reader.IPDFOPItem) | **[new_move](RDDLib.reader.sealed#function-new-move)**(int src_pageno, [RDRect](RDDLib.comm.RDRect) src_rect, int dst_pageno, int dst_idx, [RDRect](RDDLib.comm.RDRect) dst_rect) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| Windows::Foundation::Size | **[MeasureOverride](RDDLib.reader.sealed#function-measureoverride)**(Windows::Foundation::Size size) override |
| Windows::Foundation::Size | **[ArrangeOverride](RDDLib.reader.sealed#function-arrangeoverride)**(Windows::Foundation::Size finalSize) override |
| Windows::Foundation::Size | **[MeasureOverride](RDDLib.reader.sealed#function-measureoverride)**(Windows::Foundation::Size size) override |
| Windows::Foundation::Size | **[ArrangeOverride](RDDLib.reader.sealed#function-arrangeoverride)**(Windows::Foundation::Size finalSize) override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_head](RDDLib.reader.sealed#variable-m-head)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_tail](RDDLib.reader.sealed#variable-m-tail)**  |

## Additional inherited members

**Public Functions inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| virtual int | **[get_cur](RDDLib.reader.PDFOPItem#function-get-cur)**()<br>Get current operation.  |

**Public Attributes inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| internal int | **[idx](RDDLib.reader.PDFOPItem#variable-idx)**  |
| | **[m_idx](RDDLib.reader.PDFOPItem#variable-m-idx)**  |
| | **[m_prev](RDDLib.reader.PDFOPItem#variable-m-prev)**  |
| | **[m_next](RDDLib.reader.PDFOPItem#variable-m-next)**  |
| int | **[m_pageno](RDDLib.reader.PDFOPItem#variable-m-pageno)**  |
| int | **[m_idx](RDDLib.reader.PDFOPItem#variable-m-idx)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_prev](RDDLib.reader.PDFOPItem#variable-m-prev)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_next](RDDLib.reader.PDFOPItem#variable-m-next)**  |

**Public Functions inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| virtual int | **[get_cur](RDDLib.reader.PDFOPItem#function-get-cur)**()<br>Get current operation.  |

**Public Attributes inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| internal int | **[idx](RDDLib.reader.PDFOPItem#variable-idx)**  |
| | **[m_idx](RDDLib.reader.PDFOPItem#variable-m-idx)**  |
| | **[m_prev](RDDLib.reader.PDFOPItem#variable-m-prev)**  |
| | **[m_next](RDDLib.reader.PDFOPItem#variable-m-next)**  |
| int | **[m_pageno](RDDLib.reader.PDFOPItem#variable-m-pageno)**  |
| int | **[m_idx](RDDLib.reader.PDFOPItem#variable-m-idx)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_prev](RDDLib.reader.PDFOPItem#variable-m-prev)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_next](RDDLib.reader.PDFOPItem#variable-m-next)**  |

**Public Functions inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| virtual int | **[get_cur](RDDLib.reader.PDFOPItem#function-get-cur)**()<br>Get current operation.  |

**Public Attributes inherited from [RDDLib::reader::PDFOPItem](RDDLib.reader.PDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| internal int | **[idx](RDDLib.reader.PDFOPItem#variable-idx)**  |
| | **[m_idx](RDDLib.reader.PDFOPItem#variable-m-idx)**  |
| | **[m_prev](RDDLib.reader.PDFOPItem#variable-m-prev)**  |
| | **[m_next](RDDLib.reader.PDFOPItem#variable-m-next)**  |
| int | **[m_pageno](RDDLib.reader.PDFOPItem#variable-m-pageno)**  |
| int | **[m_idx](RDDLib.reader.PDFOPItem#variable-m-idx)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_prev](RDDLib.reader.PDFOPItem#variable-m-prev)**  |
| [PDFOPItem](RDDLib.reader.PDFOPItem) | **[m_next](RDDLib.reader.PDFOPItem#variable-m-next)**  |

**Public Functions inherited from [RDDLib::reader::IPDFOPItem](RDDLib.reader.IPDFOPItem)**

|                | Name           |
| -------------- | -------------- |
| int | **[get_cur](RDDLib.reader.IPDFOPItem#function-get-cur)**()<br>Get current operation.  |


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDrawSelRect](RDDLib.pdfv.IVCallback#function-vpdrawselrect)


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDrawMarkRect](RDDLib.pdfv.IVCallback#function-vpdrawmarkrect)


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpShowBlock](RDDLib.pdfv.IVCallback#function-vpshowblock)


### function vpRemoveBlock

```cpp
virtual void vpRemoveBlock(
    Image^ img
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpRemoveBlock](RDDLib.pdfv.IVCallback#function-vpremoveblock)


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpShowPNO](RDDLib.pdfv.IVCallback#function-vpshowpno)


### function vpRemovePNO

```cpp
virtual void vpRemovePNO(
    TextBlock^ txt
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpRemovePNO](RDDLib.pdfv.IVCallback#function-vpremovepno)


### function vpOnFound

```cpp
inline virtual void vpOnFound(
    bool found
)
```

callback for text search mode. 

**Parameters**: 

  * **found** 


**Reimplements**: [RDDLib::pdfv::IVCallback::vpOnFound](RDDLib.pdfv.IVCallback#function-vponfound)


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDetachBmp](RDDLib.pdfv.IVCallback#function-vpdetachbmp)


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpAttachBmp](RDDLib.pdfv.IVCallback#function-vpattachbmp)


### function vpGetDisp

```cpp
inline virtual CoreDispatcher vpGetDisp()
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpGetDisp](RDDLib.pdfv.IVCallback#function-vpgetdisp)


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDrawSelRect](RDDLib.pdfv.IVCallback#function-vpdrawselrect)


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDrawMarkRect](RDDLib.pdfv.IVCallback#function-vpdrawmarkrect)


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpShowBlock](RDDLib.pdfv.IVCallback#function-vpshowblock)


### function vpRemoveBlock

```cpp
virtual void vpRemoveBlock(
    Image^ img
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpRemoveBlock](RDDLib.pdfv.IVCallback#function-vpremoveblock)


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpShowPNO](RDDLib.pdfv.IVCallback#function-vpshowpno)


### function vpRemovePNO

```cpp
virtual void vpRemovePNO(
    TextBlock^ txt
)
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpRemovePNO](RDDLib.pdfv.IVCallback#function-vpremovepno)


### function vpOnFound

```cpp
inline virtual void vpOnFound(
    bool found
)
```

callback for text search mode. 

**Parameters**: 

  * **found** 


**Reimplements**: [RDDLib::pdfv::IVCallback::vpOnFound](RDDLib.pdfv.IVCallback#function-vponfound)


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpDetachBmp](RDDLib.pdfv.IVCallback#function-vpdetachbmp)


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


**Reimplements**: [RDDLib::pdfv::IVCallback::vpAttachBmp](RDDLib.pdfv.IVCallback#function-vpattachbmp)


### function vpGetDisp

```cpp
inline virtual CoreDispatcher vpGetDisp()
```


**Reimplements**: [RDDLib::pdfv::IVCallback::vpGetDisp](RDDLib.pdfv.IVCallback#function-vpgetdisp)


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


**Reimplements**: [RDDLib::reader::PDFOPItem::undo](RDDLib.reader.PDFOPItem#function-undo)


### function redo

```cpp
inline virtual void redo(
    PDFDoc^ doc
) override
```

Perform an redo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the redo operation


**Reimplements**: [RDDLib::reader::PDFOPItem::redo](RDDLib.reader.PDFOPItem#function-redo)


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

**Reimplements**: [RDDLib::reader::PDFOPItem::get_pgno](RDDLib.reader.PDFOPItem#function-get-pgno)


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


**Reimplements**: [RDDLib::reader::PDFOPItem::undo](RDDLib.reader.PDFOPItem#function-undo)


### function redo

```cpp
inline virtual void redo(
    PDFDoc^ doc
) override
```

Perform an redo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the redo operation


**Reimplements**: [RDDLib::reader::PDFOPItem::redo](RDDLib.reader.PDFOPItem#function-redo)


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

**Reimplements**: [RDDLib::reader::PDFOPItem::get_pgno](RDDLib.reader.PDFOPItem#function-get-pgno)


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


**Reimplements**: [RDDLib::reader::PDFOPItem::undo](RDDLib.reader.PDFOPItem#function-undo)


### function redo

```cpp
inline virtual void redo(
    PDFDoc^ doc
) override
```

Perform an redo to last operation. 

**Parameters**: 

  * **doc** PDFDoc object to perform the redo operation


**Reimplements**: [RDDLib::reader::PDFOPItem::redo](RDDLib.reader.PDFOPItem#function-redo)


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

**Reimplements**: [RDDLib::reader::PDFOPItem::get_pgno](RDDLib.reader.PDFOPItem#function-get-pgno)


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

Updated on 2026-01-12 at 14:44:24 +0100