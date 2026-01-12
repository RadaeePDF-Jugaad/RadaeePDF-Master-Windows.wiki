---
title: RDDLib.pdf.sealed
summary: class for HTML exporting. 

---

# RDDLib::pdf::sealed



class for HTML exporting.  [More...](#detailed-description)


`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFObj](Classes/classRDDLib.pdf.sealed.md#function-pdfobj)**() |
| bool | **[ExportPage](Classes/classRDDLib.pdf.sealed.md#function-exportpage)**(int pageno)<br>export page to destination file.  |
| void | **[ExportEnd](Classes/classRDDLib.pdf.sealed.md#function-exportend)**(bool binary)<br>finish exporting and release all related resources.  |
| | **[PDFDoc](Classes/classRDDLib.pdf.sealed.md#function-pdfdoc)**() |
| [RD_ERROR](Namespaces/namespaceRDDLib.comm.md#enum-rd-error) | **[Open](Classes/classRDDLib.pdf.sealed.md#function-open)**(IRandomAccessStream ^ stream, String ^ password)<br>open document.  |
| [RD_ERROR](RDDLib.comm.IRDStream)^ stream, String ^ password)<br>open document from customer stream.  |
| [RD_ERROR](Namespaces/namespaceRDDLib.comm.md#enum-rd-error) | **[OpenPath](Classes/classRDDLib.pdf.sealed.md#function-openpath)**(String ^ path, String ^ password)<br>open document.  |
| [RD_ERROR](Namespaces/namespaceRDDLib.comm.md#enum-rd-error) | **[Create](Classes/classRDDLib.pdf.sealed.md#function-create)**(IRandomAccessStream ^ stream)<br>create a empty PDF document  |
| [RD_ERROR](RDDLib.comm.IRDStream)^ stream)<br>create a empty PDF document  |
| [RD_ERROR](Namespaces/namespaceRDDLib.comm.md#enum-rd-error) | **[CreatePath](Classes/classRDDLib.pdf.sealed.md#function-createpath)**(String ^ path)<br>create a empty PDF document  |
| Boolean | **[SaveAs](Classes/classRDDLib.pdf.sealed.md#function-saveas)**(String ^ path)<br>save as the document to another file.  |
| Boolean | **[SaveAs](Classes/classRDDLib.pdf.sealed.md#function-saveas)**(String^ path, const Array< unsigned char >^ opts, float img_dpi)<br>save to file using optimize flags  |
| Boolean | **[EncryptAs](Classes/classRDDLib.pdf.sealed.md#function-encryptas)**(String^ dst, String ^ User_pswd, String ^ Owner_pswd, int perm, int method, const Array< BYTE > ^ fid)<br>encrypt document and save as the document to another file.  |
| void | **[Close](Classes/classRDDLib.pdf.sealed.md#function-close)**() |
| float | **[GetPageHeight](Classes/classRDDLib.pdf.sealed.md#function-getpageheight)**(int pageno)<br>get page height by page NO.  |
| String | **[GetPageLabel](Classes/classRDDLib.pdf.sealed.md#function-getpagelabel)**(int pageno)<br>get label of page  |
| bool | **[SetPageRotate](Classes/classRDDLib.pdf.sealed.md#function-setpagerotate)**(int pageno, int degree)<br>set page rotate.  |
| String | **[GetMeta](Classes/classRDDLib.pdf.sealed.md#function-getmeta)**(String ^ tag)<br>get meta data of document.  |
| bool | **[SetMeta](Classes/classRDDLib.pdf.sealed.md#function-setmeta)**(String^ tag, String^ val)<br>set meta data for document.  |
| String | **[ExportForm](Classes/classRDDLib.pdf.sealed.md#function-exportform)**()<br>export form data as xml string.  |
| String | **[ExportXFDF](Classes/classRDDLib.pdf.sealed.md#function-exportxfdf)**(String^ href)<br>export XFDF format from PDF document.  |
| bool | **[ImportXFDF](Classes/classRDDLib.pdf.sealed.md#function-importxfdf)**(String^ xfdf)<br>import XFDF to PDF document.  |
| [PDFOutline](Classes/classRDDLib.pdf.sealed.md#variable-pdfoutline) | **[GetRootOutline](Classes/classRDDLib.pdf.sealed.md#function-getrootoutline)**() |
| Boolean | **[AddRootOutline](Classes/classRDDLib.pdf.sealed.md#function-addrootoutline)**(String ^ label, int dest, float y) |
| [PDFPage](Classes/classRDDLib.pdf.sealed.md#variable-pdfpage) | **[GetPage](Classes/classRDDLib.pdf.sealed.md#function-getpage)**(int pageno)<br>get a Page object for page NO.  |
| [PDFDocImage](Classes/classRDDLib.pdf.sealed.md#function-pdfdocimage) | **[NewImage](Classes/classRDDLib.pdf.sealed.md#function-newimage)**(WriteableBitmap ^ bitmap, bool has_alpha, bool interpolate)<br>create an image from Bitmap object.  |
| [PDFDocImage](Classes/classRDDLib.pdf.sealed.md#function-pdfdocimage) | **[NewImage](Classes/classRDDLib.pdf.sealed.md#function-newimage)**(SoftwareBitmap^ bitmap, bool has_alpha, bool interpolate) |
| [PDFDocImage](Classes/classRDDLib.pdf.sealed.md#function-pdfdocimage) | **[NewImage](Classes/classRDDLib.pdf.sealed.md#function-newimage)**(WriteableBitmap^ bitmap, unsigned int matte, bool interpolate) |
| [PDFDocImage](Classes/classRDDLib.pdf.sealed.md#function-pdfdocimage) | **[NewImage](Classes/classRDDLib.pdf.sealed.md#function-newimage)**(SoftwareBitmap^ bitmap, unsigned int matte, bool interpolate) |
| [PDFDocImage](Classes/classRDDLib.pdf.sealed.md#function-pdfdocimage) | **[NewImageJPEG](Classes/classRDDLib.pdf.sealed.md#function-newimagejpeg)**(String ^ path, bool interpolate)<br>create an image from JPEG/JPG file.  |
| [PDFDocImage](Classes/classRDDLib.pdf.sealed.md#function-pdfdocimage) | **[NewImageJPX](Classes/classRDDLib.pdf.sealed.md#function-newimagejpx)**(String ^ path, bool interpolate)<br>create an image from JPX/JPEG 2k file.  |
| [PDFDocFont](Classes/classRDDLib.pdf.sealed.md#variable-pdfdocfont) | **[NewFontCID](Classes/classRDDLib.pdf.sealed.md#function-newfontcid)**(String ^ name, int style)<br>create a font object, used to write texts.  |
| [PDFDocGState](Classes/classRDDLib.pdf.sealed.md#variable-pdfdocgstate) | **[NewGState](Classes/classRDDLib.pdf.sealed.md#function-newgstate)**()<br>create a ExtGraphicState object, used to set alpha values.  |
| [PDFDocForm](Classes/classRDDLib.pdf.sealed.md#variable-pdfdocform) | **[NewForm](Classes/classRDDLib.pdf.sealed.md#function-newform)**()<br>new a form from Document level.  |
| [PDFPage](Classes/classRDDLib.pdf.sealed.md#variable-pdfpage) | **[NewPage](Classes/classRDDLib.pdf.sealed.md#function-newpage)**(int pageno, float w, float h)<br>insert a page to Document   if pagheno >= page_count, it do same as append.  |
| Boolean | **[RemovePage](Classes/classRDDLib.pdf.sealed.md#function-removepage)**(int pageno)<br>remove page by page NO.  |
| Boolean | **[MovePage](Classes/classRDDLib.pdf.sealed.md#function-movepage)**(int srcno, int dstno)<br>move the page to other position.  |
| [PDFImportCtx](Classes/classRDDLib.pdf.sealed.md#variable-pdfimportctx) | **[ImportStart](Classes/classRDDLib.pdf.sealed.md#function-importstart)**([PDFDoc](Classes/classRDDLib.pdf.sealed.md#variable-pdfdoc) ^ src)<br>Start import operations, import page from src   you shall maintenance the source Document object until all pages are imported and ImportContext.Destroy() invoked.  |
| PDFHtmlExporter | **[HtmlExportStart](Classes/classRDDLib.pdf.sealed.md#function-htmlexportstart)**(String ^ path) |
| void | **[SetFillAlpha](Classes/classRDDLib.pdf.sealed.md#function-setfillalpha)**(int alpha)<br>set alpha value for fill and other non-stroke operation  |
| void | **[SetStrokeAlpha](Classes/classRDDLib.pdf.sealed.md#function-setstrokealpha)**(int alpha)<br>set alpha value for stroke operation  |
| void | **[SetStrokeDash](Classes/classRDDLib.pdf.sealed.md#function-setstrokedash)**(const Array< float > ^ dash, float phase)<br>set dash for stroke operation.  |
| void | **[SetBlendMode](Classes/classRDDLib.pdf.sealed.md#function-setblendmode)**(int bmode)<br>set blend mode to graphic state.  |
| [PDFResForm](Classes/classRDDLib.pdf.sealed.md#function-pdfresform) | **[AddResForm](Classes/classRDDLib.pdf.sealed.md#function-addresform)**([PDFDocForm](Classes/classRDDLib.pdf.sealed.md#variable-pdfdocform) ^ sub)<br>add sub-form as resource of form.  |
| [PDFResFont](Classes/classRDDLib.pdf.sealed.md#function-pdfresfont) | **[AddResFont](Classes/classRDDLib.pdf.sealed.md#function-addresfont)**([PDFDocFont](Classes/classRDDLib.pdf.sealed.md#variable-pdfdocfont) ^ font)<br>add font as resource of form.  |
| [PDFResGState](Classes/classRDDLib.pdf.sealed.md#function-pdfresgstate) | **[AddResGState](Classes/classRDDLib.pdf.sealed.md#function-addresgstate)**([PDFDocGState](Classes/classRDDLib.pdf.sealed.md#variable-pdfdocgstate) ^ gs)<br>add Graphic State as resource of form.  |
| [PDFResImage](Classes/classRDDLib.pdf.sealed.md#function-pdfresimage) | **[AddResImage](Classes/classRDDLib.pdf.sealed.md#function-addresimage)**([PDFDocImage](Classes/classRDDLib.pdf.sealed.md#function-pdfdocimage) ^ img)<br>add image as resource of form.  |
| void | **[SetContent](Classes/classRDDLib.pdf.sealed.md#function-setcontent)**([PDFPageContent](Classes/classRDDLib.pdf.sealed.md#variable-pdfpagecontent) ^ content, float x, float y, float w, float h)<br>set content of form, need a box defined in form.  |
| void | **[SetTransparency](Classes/classRDDLib.pdf.sealed.md#function-settransparency)**(bool isolate, bool knockout)<br>set this form as transparency.  |
| Boolean | **[ImportPage](Classes/classRDDLib.pdf.sealed.md#function-importpage)**(int srcno, int dstno)<br>import a page to the document Do not forget to invoke ImportContext.Destroy() after all pages are imported.  |
| Boolean | **[ImportPage2Page](RDDLib.comm.RDRect) rect)<br>import a page to another page.  |
| [PDFOutline](Classes/classRDDLib.pdf.sealed.md#variable-pdfoutline) | **[GetNext](Classes/classRDDLib.pdf.sealed.md#function-getnext)**()<br>get next outline node.  |
| [PDFOutline](Classes/classRDDLib.pdf.sealed.md#variable-pdfoutline) | **[GetChild](Classes/classRDDLib.pdf.sealed.md#function-getchild)**()<br>get first child outline node.  |
| Boolean | **[AddNext](Classes/classRDDLib.pdf.sealed.md#function-addnext)**(String ^ label, int dest, float y)<br>insert outline after of this Outline.  |
| Boolean | **[AddChild](Classes/classRDDLib.pdf.sealed.md#function-addchild)**(String ^ label, int dest, float y)<br>insert outline as first child of this Outline.  |
| Boolean | **[RemoveFromDoc](Classes/classRDDLib.pdf.sealed.md#function-removefromdoc)**()<br>remove this Outline, and all children of this Outline.  |
| | **[PDFPageContent](Classes/classRDDLib.pdf.sealed.md#function-pdfpagecontent)**() |
| void | **[GSSave](Classes/classRDDLib.pdf.sealed.md#function-gssave)**()<br>PDF operator: gs_save, save current GraphicState.  |
| void | **[GSRestore](Classes/classRDDLib.pdf.sealed.md#function-gsrestore)**()<br>PDF operator: gs_restore, restore GraphicState.  |
| void | **[GSSet](Classes/classRDDLib.pdf.sealed.md#function-gsset)**([PDFResGState](Classes/classRDDLib.pdf.sealed.md#function-pdfresgstate) ^ gs)<br>PDF operator: set ExtGraphicState.  |
| void | **[GSSetMatrix](Classes/classRDDLib.pdf.sealed.md#function-gssetmatrix)**(RDMatrix^ mat)<br>PDF operator: set matrix.  |
| void | **[TextBegin](Classes/classRDDLib.pdf.sealed.md#function-textbegin)**()<br>PDF operator: begin text and set text position to (0,0).  |
| void | **[TextEnd](Classes/classRDDLib.pdf.sealed.md#function-textend)**()<br>PDF operator: text end.  |
| void | **[DrawImage](Classes/classRDDLib.pdf.sealed.md#function-drawimage)**([PDFResImage](Classes/classRDDLib.pdf.sealed.md#function-pdfresimage) ^ img)<br>PDF operator: show image.  |
| void | **[DrawForm](Classes/classRDDLib.pdf.sealed.md#function-drawform)**([PDFResForm](Classes/classRDDLib.pdf.sealed.md#function-pdfresform) ^ form)<br>PDF operator: show form.  |
| void | **[DrawText](Classes/classRDDLib.pdf.sealed.md#function-drawtext)**(String ^ text)<br>show text  |
| int | **[DrawText](Classes/classRDDLib.pdf.sealed.md#function-drawtext)**(String^ text, int align, float width)<br>show text with special width  |
| [PDFTextRet](RDDLib.pdf.PDFTextRet) | **[DrawText](Classes/classRDDLib.pdf.sealed.md#function-drawtext)**(String^ text, int align, float width, int max_lines)<br>show text with special width  |
| [RDPoint](RDDLib.comm.RDPoint) | **[GetTextSize](Classes/classRDDLib.pdf.sealed.md#function-gettextsize)**(String ^ text, [PDFResFont](Classes/classRDDLib.pdf.sealed.md#function-pdfresfont) ^ pfont, float width, float height, float char_space, float word_space) |
| void | **[StrokePath](Classes/classRDDLib.pdf.sealed.md#function-strokepath)**(RDPath ^ path)<br>stroke path.  |
| void | **[FillPath](Classes/classRDDLib.pdf.sealed.md#function-fillpath)**(RDPath ^ path, Boolean winding)<br>stroke path.  |
| void | **[ClipPath](Classes/classRDDLib.pdf.sealed.md#function-clippath)**(RDPath ^ path, Boolean winding)<br>set the path as clip path.  |
| void | **[SetFillColor](Classes/classRDDLib.pdf.sealed.md#function-setfillcolor)**(unsigned int color)<br>PDF operator: set fill and other operations color.  |
| void | **[SetStrokeColor](Classes/classRDDLib.pdf.sealed.md#function-setstrokecolor)**(unsigned int color)<br>PDF operator: set stroke color.  |
| void | **[SetStrokeCap](Classes/classRDDLib.pdf.sealed.md#function-setstrokecap)**(int cap)<br>PDF operator: set line cap.  |
| void | **[SetStrokeJoin](Classes/classRDDLib.pdf.sealed.md#function-setstrokejoin)**(int join)<br>PDF operator: set line join.  |
| void | **[SetStrokeWidth](Classes/classRDDLib.pdf.sealed.md#function-setstrokewidth)**(float w)<br>PDF operator: set line width.  |
| void | **[SetStrokeMiter](Classes/classRDDLib.pdf.sealed.md#function-setstrokemiter)**(float miter)<br>PDF operator: set miter limit.  |
| void | **[SetStrokeDash](Classes/classRDDLib.pdf.sealed.md#function-setstrokedash)**(const Array< float >^ dash, float phase) |
| void | **[TextSetCharSpace](Classes/classRDDLib.pdf.sealed.md#function-textsetcharspace)**(float space)<br>PDF operator: set char space(extra space between chars).  |
| void | **[TextSetWordSpace](Classes/classRDDLib.pdf.sealed.md#function-textsetwordspace)**(float space)<br>PDF operator: set word space(extra space between words spit by blank char ' ' ).  |
| void | **[TextSetLeading](Classes/classRDDLib.pdf.sealed.md#function-textsetleading)**(float leading)<br>PDF operator: set text leading, height between 2 text lines.  |
| void | **[TextSetRise](Classes/classRDDLib.pdf.sealed.md#function-textsetrise)**(float rise)<br>PDF operator: set text rise.  |
| void | **[TextSetHScale](Classes/classRDDLib.pdf.sealed.md#function-textsethscale)**(int scale)<br>PDF operator: set horizon scale for chars.  |
| void | **[TextNextLine](Classes/classRDDLib.pdf.sealed.md#function-textnextline)**()<br>PDF operator: new a text line.  |
| void | **[TextMove](Classes/classRDDLib.pdf.sealed.md#function-textmove)**(float x, float y)<br>PDF operator: move text position relative to previous line.  |
| void | **[TextSetFont](Classes/classRDDLib.pdf.sealed.md#function-textsetfont)**([PDFResFont](Classes/classRDDLib.pdf.sealed.md#function-pdfresfont) ^ font, float size)<br>set text font  |
| void | **[TextSetRenderMode](Classes/classRDDLib.pdf.sealed.md#function-textsetrendermode)**(int mode)<br>PDF operator: set text render mode.  |
| void | **[TagStart](Classes/classRDDLib.pdf.sealed.md#function-tagstart)**(PDFPageTag^ tag)<br>start a tag, this function shall pair with [TagEnd()]().  |
| void | **[TagEnd](Classes/classRDDLib.pdf.sealed.md#function-tagend)**()<br>end a tag, this function shall pair with TagBlockStart();  |
| int | **[GetCount](Classes/classRDDLib.pdf.sealed.md#function-getcount)**()<br>get matched count in this page.  |
| int | **[GetFirstChar](Classes/classRDDLib.pdf.sealed.md#function-getfirstchar)**(int index)<br>get first char index.  |
| int | **[GetLastChar](Classes/classRDDLib.pdf.sealed.md#function-getlastchar)**(int index) |
| long long | **[caret_regular_start](Classes/classRDDLib.pdf.sealed.md#function-caret-regular-start)**(long long pos) |
| long long | **[GetCharPos](Classes/classRDDLib.pdf.sealed.md#function-getcharpos)**(float pdfx, float pdfy) |
| long long | **[GetCharPrev](Classes/classRDDLib.pdf.sealed.md#function-getcharprev)**(long long pos) |
| long long | **[GetCharNext](Classes/classRDDLib.pdf.sealed.md#function-getcharnext)**(long long pos) |
| long long | **[GetCharPrevLine](Classes/classRDDLib.pdf.sealed.md#function-getcharprevline)**(float y, long long pos) |
| long long | **[GetCharNextLine](Classes/classRDDLib.pdf.sealed.md#function-getcharnextline)**(float y, long long pos) |
| [RDRect](RDDLib.comm.RDRect) | **[GetCharRect](Classes/classRDDLib.pdf.sealed.md#function-getcharrect)**(long long pos)<br>get relative rect area in Text block  |
| void | **[CharDelete](Classes/classRDDLib.pdf.sealed.md#function-chardelete)**(long long start, long long end) |
| String | **[CharGetString](Classes/classRDDLib.pdf.sealed.md#function-chargetstring)**(long long start, long long end) |
| void | **[CharReturn](Classes/classRDDLib.pdf.sealed.md#function-charreturn)**(long long pos) |
| long long | **[CharInsert](Classes/classRDDLib.pdf.sealed.md#function-charinsert)**(long long pos, String^ sval) |
| long long | **[CharHome](Classes/classRDDLib.pdf.sealed.md#function-charhome)**(long long pos) |
| long long | **[CharEnd](Classes/classRDDLib.pdf.sealed.md#function-charend)**(long long pos) |
| [PDFAnnot](Classes/classRDDLib.pdf.sealed.md#variable-pdfannot) | **[GetAnnot](Classes/classRDDLib.pdf.sealed.md#function-getannot)**(float x, float y)<br>get annotation by PDF point.  |
| Boolean | **[FlatAnnots](Classes/classRDDLib.pdf.sealed.md#function-flatannots)**()<br>remove all annotations and display it as normal content on page.  |
| Boolean | **[AddAnnotBitmap](RDDLib.comm.RDRect) rect)<br>add a bitmap object as an annotation to page.  |
| Boolean | **[AddAnnotBitmap](RDDLib.comm.RDRect) rect) |
| Boolean | **[AddAnnotRichMedia](RDDLib.comm.RDRect) rect)<br>add an RichMedia annotation to page.  |
| Boolean | **[AddAnnotInk](Classes/classRDDLib.pdf.sealed.md#function-addannotink)**(RDInk ^ ink)<br>add hand-writing to page.  |
| Boolean | **[AddAnnotPolygon](Classes/classRDDLib.pdf.sealed.md#function-addannotpolygon)**(RDPath ^ path, unsigned int color, unsigned int fill_color, float width)<br>add polygon to page.  |
| Boolean | **[AddAnnotPolyline](Classes/classRDDLib.pdf.sealed.md#function-addannotpolyline)**(RDPath ^ path, unsigned int color, int style1, int style2, unsigned int fill_color, float width)<br>add polyline to page.  |
| Boolean | **[AddAnnotLine](Classes/classRDDLib.pdf.sealed.md#function-addannotline)**(float x1, float y1, float x2, float y2, int style1, int style2, float width, unsigned int color, unsigned int icolor)<br>add line to page.  |
| Boolean | **[AddAnnotRect](RDDLib.comm.RDRect) rect, float width, unsigned int color, unsigned int icolor)<br>add rectangle to page.  |
| Boolean | **[AddAnnotEllipse](RDDLib.comm.RDRect) rect, float width, unsigned int color, unsigned int icolor)<br>add ellipse to page.  |
| Boolean | **[AddAnnotTextNote](Classes/classRDDLib.pdf.sealed.md#function-addannottextnote)**(float x, float y)<br>add a sticky text annotation to page.  |
| Boolean | **[AddAnnotEditbox](RDDLib.comm.RDRect) rect, unsigned int line_clr, float line_w, unsigned int fill_clr, float tsize, unsigned int text_clr)<br>add an edit-box on page.  |
| Boolean | **[AddAnnotAttachment](RDDLib.comm.RDRect) rect, String ^ path, int icon)<br>add a file as an attachment to page.  |
| void | **[SetOpenFlag](Classes/classRDDLib.pdf.sealed.md#function-setopenflag)**(int flag) |
| void | **[SetDefFont](Classes/classRDDLib.pdf.sealed.md#function-setdeffont)**(String^ fname) |
| void | **[SetDefCJKFont](Classes/classRDDLib.pdf.sealed.md#function-setdefcjkfont)**(String^ fname) |
| bool | **[caret_is_end](Classes/classRDDLib.pdf.sealed.md#function-caret-is-end)**(long long pos) |
| bool | **[caret_is_vert](Classes/classRDDLib.pdf.sealed.md#function-caret-is-vert)**(long long pos) |
| bool | **[caret_is_same](Classes/classRDDLib.pdf.sealed.md#function-caret-is-same)**(long long pos0, long long pos1) |
| long long | **[caret_regular_end](Classes/classRDDLib.pdf.sealed.md#function-caret-regular-end)**(long long pos) |
| bool | **[caret_is_first](Classes/classRDDLib.pdf.sealed.md#function-caret-is-first)**(long long pos) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| internal | **[__pad0__](Classes/classRDDLib.pdf.sealed.md#variable---pad0--)**  |
| property int | **[type](Classes/classRDDLib.pdf.sealed.md#variable-type)**  |
| [PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) | **[m_obj](Classes/classRDDLib.pdf.sealed.md#variable-m-obj)**  |
| bool | **[m_ref](Classes/classRDDLib.pdf.sealed.md#variable-m-ref)**  |
| internal [PDF_HTML_EXPORTER](Files/UWPPDF_8h.md#typedef-pdf-html-exporter) | **[exp](Classes/classRDDLib.pdf.sealed.md#variable-exp)**  |
| | **[m_exp](Classes/classRDDLib.pdf.sealed.md#variable-m-exp)**  |
| property int | **[LinearizedStatus](Classes/classRDDLib.pdf.sealed.md#variable-linearizedstatus)** <br>linearizied status.  |
| property [RDPoint](RDDLib.comm.RDPoint) | **[MaxPageSize](Classes/classRDDLib.pdf.sealed.md#variable-maxpagesize)** <br>max width and max height of all pages.  |
| property unsigned long long | **[Handler](Classes/classRDDLib.pdf.sealed.md#variable-handler)**  |
| property String | **[Issue](Classes/classRDDLib.pdf.sealed.md#variable-issue)**  |
| friend | **[PDFAnnot](Classes/classRDDLib.pdf.sealed.md#variable-pdfannot)**  |
| [PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) | **[m_sign](Classes/classRDDLib.pdf.sealed.md#variable-m-sign)**  |
| property float | **[Ascent](Classes/classRDDLib.pdf.sealed.md#variable-ascent)** <br>get ascent ascent based in 1, for example: 0.88f  |
| friend | **[PDFPageContent](Classes/classRDDLib.pdf.sealed.md#variable-pdfpagecontent)**  |
| [PDFDoc](Classes/classRDDLib.pdf.sealed.md#variable-pdfdoc) | **[m_doc](Classes/classRDDLib.pdf.sealed.md#variable-m-doc)**  |
| [PDF_DOC_FONT](Files/UWPPDF_8h.md#typedef-pdf-doc-font) | **[m_font](Classes/classRDDLib.pdf.sealed.md#variable-m-font)**  |
| property String | **[label](Classes/classRDDLib.pdf.sealed.md#variable-label)** <br>label of Outline  |
| [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) | **[m_outline](Classes/classRDDLib.pdf.sealed.md#variable-m-outline)**  |
| property int | **[Type](Classes/classRDDLib.pdf.sealed.md#variable-type)** <br>annotation type.  |
| property [RDRect](RDDLib.comm.RDRect) | **[CropBox](Classes/classRDDLib.pdf.sealed.md#variable-cropbox)** <br>rotated CropBox.  |
| property int | **[AnnotCount](Classes/classRDDLib.pdf.sealed.md#variable-annotcount)** <br>get annotations count in this page.  |
| property int | **[PGEditorNodeCount](Classes/classRDDLib.pdf.sealed.md#variable-pgeditornodecount)**  |
| [PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) | **[m_page](Classes/classRDDLib.pdf.sealed.md#variable-m-page)**  |
| [PDFPage](Classes/classRDDLib.pdf.sealed.md#variable-pdfpage) | **[m_page](Classes/classRDDLib.pdf.sealed.md#variable-m-page)**  |
| [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) | **[m_annot](Classes/classRDDLib.pdf.sealed.md#variable-m-annot)**  |

## Detailed Description

```cpp
class RDDLib::pdf::sealed;
```

class for HTML exporting. 

Outline node class.

Context handle for importing.

class to record handle value of graphic status object.

class to record handle value of font object.

class to record handle value of image object. 

## Public Functions Documentation

### function PDFObj

```cpp
inline PDFObj()
```


### function ExportPage

```cpp
inline bool ExportPage(
    int pageno
)
```

export page to destination file. 

### function ExportEnd

```cpp
inline void ExportEnd(
    bool binary
)
```

finish exporting and release all related resources. 

### function PDFDoc

```cpp
PDFDoc()
```


### function Open

```cpp
RD_ERROR Open(
    IRandomAccessStream ^ stream,
    String ^ password
)
```

open document. 

**Parameters**: 

  * **stream** IRandomAccessStream object. 
  * **password** password or null. 


**Return**: error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error 



 first time, SDK try password as user password, and then try password as owner password. 


### function OpenStream

```cpp
RD_ERROR OpenStream(
    IRDStream^ stream,
    String ^ password
)
```

open document from customer stream. 

**Parameters**: 

  * **stream** [IRDStream](RDDLib.comm.IRDStream) object. 
  * **password** password or null. 


**Return**: error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error 

first time, SDK try password as user password, and then try password as owner password. 


### function OpenPath

```cpp
RD_ERROR OpenPath(
    String ^ path,
    String ^ password
)
```

open document. 

**Parameters**: 

  * **path** PDF file to be open. 
  * **password** password or null. 


**Return**: error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error 



 first time, SDK try password as user password, and then try password as owner password. 


### function Create

```cpp
inline RD_ERROR Create(
    IRandomAccessStream ^ stream
)
```

create a empty PDF document 

**Parameters**: 

  * **stream** IRandomAccessStream object that is writable. 


**Return**: 0 or less than 0 means failed, same as Open. 

### function CreateStream

```cpp
inline RD_ERROR CreateStream(
    IRDStream^ stream
)
```

create a empty PDF document 

**Parameters**: 

  * **stream** stream to create 


**Return**: 0 or less than 0 means failed, same as Open. 

### function CreatePath

```cpp
inline RD_ERROR CreatePath(
    String ^ path
)
```

create a empty PDF document 

**Parameters**: 

  * **path** path to create 


**Return**: 0 or less than 0 means failed, same as Open. 

### function SaveAs

```cpp
inline Boolean SaveAs(
    String ^ path
)
```

save as the document to another file. 

**Parameters**: 

  * **path** path to save. 


**Return**: true or false. 

### function SaveAs

```cpp
inline Boolean SaveAs(
    String^ path,
    const Array< unsigned char >^ opts,
    float img_dpi
)
```

save to file using optimize flags 

**Parameters**: 

  * **path** dst path to save. 
  * **opts** 10 elements set flags, it can pass null, if using default flag.

 opts[0]: 1-convert transparency group to image, this may make poor quality. opts[1]: convert flag for colored images, 0-non, 1-to jpg, 2-to jpx(reserved), 3-to zlib. opts[2]: convert flag for grayed images, 0-non, 1-to zlib compressed opts[3]: convert for mask and mono images, 0-non, 1-to zlib, 2-to jbig2 opts[4]: remove unsed objects?(ignored, set to 0 or 1 has same effect) opts[5]: remove tags?(ignored, set to 0 or 1 has same effect) opts[6]: remove thumbnail for each page? opts[7]: merge little piece of images in same area to an big image?(not support yet) opts[8]: generate linearized header? this mean web optimizing. opts[9]: generate pdfa?(current only pdfa header generated.) 
  * **img_dpi** if dpi of image in page is greater than this value, image will be resized. 


**Return**: true or false 

### function EncryptAs

```cpp
inline Boolean EncryptAs(
    String^ dst,
    String ^ User_pswd,
    String ^ Owner_pswd,
    int perm,
    int method,
    const Array< BYTE > ^ fid
)
```

encrypt document and save as the document to another file. 

**Parameters**: 

  * **dst** path to save same as path parameter of SaveAs. 
  * **User_pswd** user password, can be null. 
  * **Owner_pswd** owner password, can be null. 
  * **perm** permission to set, same as GetPermission() method.

 bit 1-2 reserved

 bit 3(0x4) print

 bit 4(0x8) modify

 bit 5(0x10) extract text or image

 others: see PDF reference 
  * **method** set 3 means using AES 256bits encrypt(Acrobat X), V=5 and R = 6 mode, others AES with V=4 and R=4 mode. 
  * **id** must be 32 bytes for file ID. it is divided to 2 array in native library, as each 16 bytes. 


**Return**: true or false. 



 this method require premium license. 


### function Close

```cpp
void Close()
```


### function GetPageHeight

```cpp
float GetPageHeight(
    int pageno
)
```

get page height by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, GetPageCount()-1] 


**Return**: height value. 

### function GetPageLabel

```cpp
inline String GetPageLabel(
    int pageno
)
```

get label of page 

**Parameters**: 

  * **pageno** 0 based page index number 


**Return**: json string or pure text. for json: name is style name of number.

 for example:

 {"D":2} is "2"

 {"R":3} is "III"

 {"r":4} is "iv"

 {"A":5} is "E"

 {"a":6} is "f"

 for pure text: the text is the label. 

### function SetPageRotate

```cpp
inline bool SetPageRotate(
    int pageno,
    int degree
)
```

set page rotate. 

**Parameters**: 

  * **pageno** 0 based page NO. 
  * **degree** rotate angle in degree, must be 90 * n. 


**Return**: true or false 

### function GetMeta

```cpp
String GetMeta(
    String ^ tag
)
```

get meta data of document. 

**Parameters**: 

  * **tag** Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate".

or you can pass any key that self-defined. 


**Return**: Meta string value, or null. 

### function SetMeta

```cpp
bool SetMeta(
    String^ tag,
    String^ val
)
```

set meta data for document. 

**Parameters**: 

  * **tag** Predefined values:"Title", "Author", "Subject", "Keywords", "Creator", "Producer", "CreationDate", "ModDate".

or you can pass any key that self-defined. 
  * **val** string value. 


**Return**: true or false. 



 this method valid only in premium version. 


### function ExportForm

```cpp
String ExportForm()
```

export form data as xml string. 

**Return**: xml string or null. 



 this method require premium license. 


### function ExportXFDF

```cpp
String ExportXFDF(
    String^ href
)
```

export XFDF format from PDF document. 

**Parameters**: 

  * **href** reference to source PDF file path.


**Return**: XFDF format string

### function ImportXFDF

```cpp
bool ImportXFDF(
    String^ xfdf
)
```

import XFDF to PDF document. 

**Parameters**: 

  * **xfdf** XFDF format string, a xml string include encoding header.


**Return**: true or false.

### function GetRootOutline

```cpp
PDFOutline GetRootOutline()
```


### function AddRootOutline

```cpp
Boolean AddRootOutline(
    String ^ label,
    int dest,
    float y
)
```


### function GetPage

```cpp
PDFPage GetPage(
    int pageno
)
```

get a Page object for page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, GetPageCount()-1] 


**Return**: Page object or null. 

### function NewImage

```cpp
PDFDocImage NewImage(
    WriteableBitmap ^ bitmap,
    bool has_alpha,
    bool interpolate
)
```

create an image from Bitmap object. 

**Parameters**: 

  * **bmp** Bitmap object in ARGB_8888/ARGB_4444/RGB_565 format. 
  * **has_alpha** generate alpha channel information? 


**Return**: DocImage object or null. 

### function NewImage

```cpp
PDFDocImage NewImage(
    SoftwareBitmap^ bitmap,
    bool has_alpha,
    bool interpolate
)
```


### function NewImage

```cpp
PDFDocImage NewImage(
    WriteableBitmap^ bitmap,
    unsigned int matte,
    bool interpolate
)
```


### function NewImage

```cpp
PDFDocImage NewImage(
    SoftwareBitmap^ bitmap,
    unsigned int matte,
    bool interpolate
)
```


### function NewImageJPEG

```cpp
PDFDocImage NewImageJPEG(
    String ^ path,
    bool interpolate
)
```

create an image from JPEG/JPG file. 

**Parameters**: 

  * **path** path to JPEG file. 


**Return**: DocImage object or null. 



 supported image color space:
&ndash;GRAY
&ndash;RGB
&ndash;CMYK


### function NewImageJPX

```cpp
PDFDocImage NewImageJPX(
    String ^ path,
    bool interpolate
)
```

create an image from JPX/JPEG 2k file. 

**Parameters**: 

  * **path** path to JPX file. 


**Return**: DocImage object or null. 

### function NewFontCID

```cpp
PDFDocFont NewFontCID(
    String ^ name,
    int style
)
```

create a font object, used to write texts. 

**Parameters**: 

  * **name** 

 font name exists in font list.

 using Global.getFaceCount(), Global.getFaceName() to enumerate fonts. 
  * **style** 

 (style&1) means bold,

 (style&2) means Italic,

 (style&8) means embed,

 (style&16) means vertical writing, mostly used in Asia fonts. 


**Return**: DocFont object or null is failed. 

### function NewGState

```cpp
PDFDocGState NewGState()
```

create a ExtGraphicState object, used to set alpha values. 

**Return**: DocGState object or null. 

### function NewForm

```cpp
PDFDocForm NewForm()
```

new a form from Document level. 

**Return**: DocForm object or null. 

### function NewPage

```cpp
PDFPage NewPage(
    int pageno,
    float w,
    float h
)
```

insert a page to Document   if pagheno >= page_count, it do same as append. 

**Parameters**: 

  * **pageno** 0 based page NO. 
  * **w** page width in PDF coordinate 
  * **h** page height in PDF coordinate 


**Return**: Page object or null means failed. 



 otherwise, insert to pageno.


### function RemovePage

```cpp
Boolean RemovePage(
    int pageno
)
```

remove page by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. 


**Return**: true or false 

### function MovePage

```cpp
Boolean MovePage(
    int srcno,
    int dstno
)
```

move the page to other position. 

**Parameters**: 

  * **srcno** page NO, move from 
  * **dstno** page NO, move to 


**Return**: true or false 

### function ImportStart

```cpp
PDFImportCtx ImportStart(
    PDFDoc ^ src
)
```

Start import operations, import page from src   you shall maintenance the source Document object until all pages are imported and ImportContext.Destroy() invoked. 

**Parameters**: 

  * **src** source Document object that opened. 


**Return**: a context object used in ImportPage. 

### function HtmlExportStart

```cpp
inline PDFHtmlExporter HtmlExportStart(
    String ^ path
)
```


### function SetFillAlpha

```cpp
inline void SetFillAlpha(
    int alpha
)
```

set alpha value for fill and other non-stroke operation 

**Parameters**: 

  * **alpha** range: [0, 255] 


**Return**: true or false 

### function SetStrokeAlpha

```cpp
inline void SetStrokeAlpha(
    int alpha
)
```

set alpha value for stroke operation 

**Parameters**: 

  * **alpha** range: [0, 255] 


**Return**: true or false 

### function SetStrokeDash

```cpp
inline void SetStrokeDash(
    const Array< float > ^ dash,
    float phase
)
```

set dash for stroke operation. 

**Parameters**: 

  * **dash** dash arra, if null, means set to solid. 
  * **phase** phase value, mostly, it is 0. 


**Return**: true or false. eaxmple:

 [2, 1], 0 means 2 on, 1 off, 2 on, 1 off, 

 [2, 1], 0.5 means 1.5 on, 1 off, 2 on 1 off, 

 for more details, plz see PDF-Reference 1.7 (4.3.2) Line Dash Pattern.

### function SetBlendMode

```cpp
inline void SetBlendMode(
    int bmode
)
```

set blend mode to graphic state. 

**Parameters**: 

  * **bmode** 2:Multipy

 3:Screen

 4:Overlay

 5:Darken

 6:Lighten

 7:ColorDodge

 8:ColorBurn

 9:Difference

 10:Exclusion

 11:Hue

 12:Saturation

 13:Color

 14:Luminosity

 others:Normal 


**Return**: true or false. 

### function AddResForm

```cpp
PDFResForm AddResForm(
    PDFDocForm ^ sub
)
```

add sub-form as resource of form. 

**Parameters**: 

  * **dform** returned by PDFDoc.NewForm() 


**Return**: resource handle 

### function AddResFont

```cpp
PDFResFont AddResFont(
    PDFDocFont ^ font
)
```

add font as resource of form. 

**Parameters**: 

  * **dfont** returned by PDFDoc.NewFontCID() 


**Return**: resource handle 

### function AddResGState

```cpp
PDFResGState AddResGState(
    PDFDocGState ^ gs
)
```

add Graphic State as resource of form. 

**Parameters**: 

  * **dgs** returned by PDFDoc.NewGState() 


**Return**: resource handle 

### function AddResImage

```cpp
PDFResImage AddResImage(
    PDFDocImage ^ img
)
```

add image as resource of form. 

**Parameters**: 

  * **dimg** returned by PDFDoc.NewImageXXX() 


**Return**: resource handle 

### function SetContent

```cpp
void SetContent(
    PDFPageContent ^ content,
    float x,
    float y,
    float w,
    float h
)
```

set content of form, need a box defined in form. 

**Parameters**: 

  * **content** PDFPageContent object. 
  * **x** x of form's box 
  * **y** y of form's box 
  * **w** width of form's box 
  * **h** height of form's box 




 the box define edge of form area, which PDFPageContent object includes. 


### function SetTransparency

```cpp
inline void SetTransparency(
    bool isolate,
    bool knockout
)
```

set this form as transparency. 

**Parameters**: 

  * **isolate** set to isolate, mostly are false. 
  * **knockout** set to knockout, mostly are false. 


### function ImportPage

```cpp
inline Boolean ImportPage(
    int srcno,
    int dstno
)
```

import a page to the document Do not forget to invoke ImportContext.Destroy() after all pages are imported. 

**Parameters**: 

  * **srcno** 0 based page NO.from source Document that passed to ImportStart.
  * **dstno** 0 based page NO.to insert in this document object.


**Return**: True if successed, otherwise false

### function ImportPage2Page

```cpp
inline Boolean ImportPage2Page(
    int srcno,
    int dstno,
    RDRect rect
)
```

import a page to another page. 

**Parameters**: 

  * **srcno** 0 based page NO. from source Document that passed to ImportStart. 
  * **dstno** 0 based page NO. to insert in this document object. @rect rectangle in destno Page object, that srcno Page will display on. 


**Return**: true or false. 



 do not forget to invoke ImportContext.Destroy() after all pages are imported. 


### function GetNext

```cpp
PDFOutline GetNext()
```

get next outline node. 

### function GetChild

```cpp
PDFOutline GetChild()
```

get first child outline node. 

### function AddNext

```cpp
Boolean AddNext(
    String ^ label,
    int dest,
    float y
)
```

insert outline after of this Outline. 

### function AddChild

```cpp
Boolean AddChild(
    String ^ label,
    int dest,
    float y
)
```

insert outline as first child of this Outline. 

### function RemoveFromDoc

```cpp
Boolean RemoveFromDoc()
```

remove this Outline, and all children of this Outline. 

### function PDFPageContent

```cpp
inline PDFPageContent()
```


### function GSSave

```cpp
inline void GSSave()
```

PDF operator: gs_save, save current GraphicState. 

### function GSRestore

```cpp
inline void GSRestore()
```

PDF operator: gs_restore, restore GraphicState. 

### function GSSet

```cpp
inline void GSSet(
    PDFResGState ^ gs
)
```

PDF operator: set ExtGraphicState. 

**Parameters**: 

  * **gs** PDFResGState object created by PDFPage.AddResGState() or PDFDocForm.AddResGState() 


### function GSSetMatrix

```cpp
inline void GSSetMatrix(
    RDMatrix^ mat
)
```

PDF operator: set matrix. 

**Parameters**: 

  * **mat** Matrix object 


(concat matrix operator) 


### function TextBegin

```cpp
inline void TextBegin()
```

PDF operator: begin text and set text position to (0,0). 

### function TextEnd

```cpp
inline void TextEnd()
```

PDF operator: text end. 

### function DrawImage

```cpp
inline void DrawImage(
    PDFResImage ^ img
)
```

PDF operator: show image. 

**Parameters**: 

  * **image** image object created by PDFPage.AddResImage() or PDFDocForm.AddResImage() 


### function DrawForm

```cpp
inline void DrawForm(
    PDFResForm ^ form
)
```

PDF operator: show form. 

**Parameters**: 

  * **frm** Form object created by PDFPage.AddResForm() or PDFDocForm.AddResForm() 


### function DrawText

```cpp
inline void DrawText(
    String ^ text
)
```

show text 

**Parameters**: 

  * **text** text to show, '\r' or '

' in string start a new line. 


### function DrawText

```cpp
inline int DrawText(
    String^ text,
    int align,
    float width
)
```

show text with special width 

**Parameters**: 

  * **text** text to show. 
  * **align** 0:left, 1: middle, 2:right 
  * **width** bounding width to draw text 


**Return**: line count of this text drawing. 

### function DrawText

```cpp
inline PDFTextRet DrawText(
    String^ text,
    int align,
    float width,
    int max_lines
)
```

show text with special width 

**Parameters**: 

  * **text** text to show. 
  * **align** 0:left, 1: middle, 2:right 
  * **width** bounding width to draw text 
  * **max_lines** max line count will be drawn 


**Return**: [PDFTextRet](RDDLib.pdf.PDFTextRet) value struct. 

### function GetTextSize

```cpp
inline RDPoint GetTextSize(
    String ^ text,
    PDFResFont ^ pfont,
    float width,
    float height,
    float char_space,
    float word_space
)
```


### function StrokePath

```cpp
inline void StrokePath(
    RDPath ^ path
)
```

stroke path. 

**Parameters**: 

  * **path** RDPath object 


### function FillPath

```cpp
inline void FillPath(
    RDPath ^ path,
    Boolean winding
)
```

stroke path. 

**Parameters**: 

  * **path** RDPath object 
  * **winding** winding fill rules? 


### function ClipPath

```cpp
inline void ClipPath(
    RDPath ^ path,
    Boolean winding
)
```

set the path as clip path. 

**Parameters**: 

  * **path** RDPath object 
  * **winding** winding fill rule? 


### function SetFillColor

```cpp
inline void SetFillColor(
    unsigned int color
)
```

PDF operator: set fill and other operations color. 

**Parameters**: 

  * **color** formatted as 0xRRGGBB, no alpha channel. alpha value shall set by ExtGraphicState(ResGState). 


### function SetStrokeColor

```cpp
inline void SetStrokeColor(
    unsigned int color
)
```

PDF operator: set stroke color. 

**Parameters**: 

  * **color** formatted as 0xRRGGBB, no alpha channel. alpha value shall set by ExtGraphicState(ResGState). 


### function SetStrokeCap

```cpp
inline void SetStrokeCap(
    int cap
)
```

PDF operator: set line cap. 

**Parameters**: 

  * **cap** 0:butt, 1:round: 2:square 


### function SetStrokeJoin

```cpp
inline void SetStrokeJoin(
    int join
)
```

PDF operator: set line join. 

**Parameters**: 

  * **join** 0:miter, 1:round, 2:bevel 


### function SetStrokeWidth

```cpp
inline void SetStrokeWidth(
    float w
)
```

PDF operator: set line width. 

**Parameters**: 

  * **w** line width in PDF coordinate 


### function SetStrokeMiter

```cpp
inline void SetStrokeMiter(
    float miter
)
```

PDF operator: set miter limit. 

**Parameters**: 

  * **miter** miter limit. 


### function SetStrokeDash

```cpp
inline void SetStrokeDash(
    const Array< float >^ dash,
    float phase
)
```


### function TextSetCharSpace

```cpp
inline void TextSetCharSpace(
    float space
)
```

PDF operator: set char space(extra space between chars). 

**Parameters**: 

  * **space** char space 


### function TextSetWordSpace

```cpp
inline void TextSetWordSpace(
    float space
)
```

PDF operator: set word space(extra space between words spit by blank char ' ' ). 

**Parameters**: 

  * **space** word space. 


### function TextSetLeading

```cpp
inline void TextSetLeading(
    float leading
)
```

PDF operator: set text leading, height between 2 text lines. 

**Parameters**: 

  * **leading** leading in PDF coordinate 


### function TextSetRise

```cpp
inline void TextSetRise(
    float rise
)
```

PDF operator: set text rise. 

**Parameters**: 

  * **rise** 


### function TextSetHScale

```cpp
inline void TextSetHScale(
    int scale
)
```

PDF operator: set horizon scale for chars. 

**Parameters**: 

  * **scale** 100 means scale value 1.0f 


### function TextNextLine

```cpp
inline void TextNextLine()
```

PDF operator: new a text line. 

### function TextMove

```cpp
inline void TextMove(
    float x,
    float y
)
```

PDF operator: move text position relative to previous line. 

**Parameters**: 

  * **x** in PDF coordinate add to previous line position 
  * **y** in PDF coordinate add to previous line position 


### function TextSetFont

```cpp
inline void TextSetFont(
    PDFResFont ^ font,
    float size
)
```

set text font 

**Parameters**: 

  * **font** ResFont object created by PDFPage.AddResFont() or PDFDocForm.AddResFont() 
  * **size** text size in PDF coordinate. 


### function TextSetRenderMode

```cpp
inline void TextSetRenderMode(
    int mode
)
```

PDF operator: set text render mode. 

**Parameters**: 

  * **mode** 

 0: filling

 1: stroke

 2: fill and stroke

 3: do nothing

 4: fill and set clip path

 5: stroke and set clip path

 6: fill/stroke/clip

 7: set clip path. 


### function TagStart

```cpp
inline void TagStart(
    PDFPageTag^ tag
)
```

start a tag, this function shall pair with [TagEnd()](). 

**Parameters**: 

  * **blk** block tag return from Page.NewTagBlock(); 


### function TagEnd

```cpp
inline void TagEnd()
```

end a tag, this function shall pair with TagBlockStart(); 

### function GetCount

```cpp
inline int GetCount()
```

get matched count in this page. 

**Return**: count or 0 if no found. 

### function GetFirstChar

```cpp
inline int GetFirstChar(
    int index
)
```

get first char index. 

**Parameters**: 

  * **index** 0 based index value. range:[0, FindGetCount()-1] 


**Return**: the first char index of texts, see: ObjsGetString. range:[0, ObjsGetCharCount()-1] 

### function GetLastChar

```cpp
inline int GetLastChar(
    int index
)
```


### function caret_regular_start

```cpp
inline long long caret_regular_start(
    long long pos
)
```


### function GetCharPos

```cpp
inline long long GetCharPos(
    float pdfx,
    float pdfy
)
```


### function GetCharPrev

```cpp
inline long long GetCharPrev(
    long long pos
)
```


### function GetCharNext

```cpp
inline long long GetCharNext(
    long long pos
)
```


### function GetCharPrevLine

```cpp
inline long long GetCharPrevLine(
    float y,
    long long pos
)
```


### function GetCharNextLine

```cpp
inline long long GetCharNextLine(
    float y,
    long long pos
)
```


### function GetCharRect

```cpp
inline RDRect GetCharRect(
    long long pos
)
```

get relative rect area in Text block 

**Parameters**: 

  * **pos** return from GetCharPos 


**Return**: relative rect area in Text block 

### function CharDelete

```cpp
inline void CharDelete(
    long long start,
    long long end
)
```


### function CharGetString

```cpp
inline String CharGetString(
    long long start,
    long long end
)
```


### function CharReturn

```cpp
inline void CharReturn(
    long long pos
)
```


### function CharInsert

```cpp
inline long long CharInsert(
    long long pos,
    String^ sval
)
```


### function CharHome

```cpp
inline long long CharHome(
    long long pos
)
```


### function CharEnd

```cpp
inline long long CharEnd(
    long long pos
)
```


### function GetAnnot

```cpp
PDFAnnot GetAnnot(
    float x,
    float y
)
```

get annotation by PDF point. 

**Parameters**: 

  * **x** x value in PDF coordinate system. 
  * **y** y value in PDF coordinate system. 


**Return**: Annotation object, valid until Page.Close invoked. 



 this can be invoked after ObjsStart or Render or RenderToBmp.


### function FlatAnnots

```cpp
inline Boolean FlatAnnots()
```

remove all annotations and display it as normal content on page. 

**Return**: true or false 

### function AddAnnotBitmap

```cpp
inline Boolean AddAnnotBitmap(
    PDFDocImage ^ img,
    RDRect rect
)
```

add a bitmap object as an annotation to page. 

**Parameters**: 

  * **image** DocImage object return from Document.NewImage*(); 
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data in viewer.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license, and Document.SetCache() invoked. 


### function AddAnnotBitmap

```cpp
inline Boolean AddAnnotBitmap(
    PDFDocImage ^ img,
    RDMatrix^ mat,
    RDRect rect
)
```


### function AddAnnotRichMedia

```cpp
inline Boolean AddAnnotRichMedia(
    String ^ path_player,
    String ^ path_content,
    int type,
    PDFDocImage ^ img,
    RDRect rect
)
```

add an RichMedia annotation to page. 

**Parameters**: 

  * **path_player** path-name to flash player. example: "/sdcard/VideoPlayer.swf", "/sdcard/AudioPlayer.swf" 
  * **path_content** path-name to RichMedia content. example: "/sdcard/video.mp4", "/sdcard/audio.mp3" 
  * **type** 0: Video, 1: Audio, 2: Flash, 3: 3D

 Video like *.mpg, *.mp4 ...

 Audio like *.mp3 ...
  * **image** DocImage object return from Document.NewImage*(); 
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 


**Return**: true or false. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license, and Document.SetCache invoked. 


### function AddAnnotInk

```cpp
inline Boolean AddAnnotInk(
    RDInk ^ ink
)
```

add hand-writing to page. 

**Parameters**: 

  * **ink** Ink object in PDF coordinate. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotPolygon

```cpp
inline Boolean AddAnnotPolygon(
    RDPath ^ path,
    unsigned int color,
    unsigned int fill_color,
    float width
)
```

add polygon to page. 

**Parameters**: 

  * **path** must be a closed contour. 
  * **color** stroke color formated as 0xAARRGGBB. 
  * **fill_color** fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 
  * **width** stroke width in PDF coordinate 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotPolyline

```cpp
inline Boolean AddAnnotPolyline(
    RDPath ^ path,
    unsigned int color,
    int style1,
    int style2,
    unsigned int fill_color,
    float width
)
```

add polyline to page. 

**Parameters**: 

  * **path** must be a set of unclosed lines. do not container any move-to operation except the first point in the path. 
  * **style1** style for start point:

 0: None

 1: Arrow

 2: Closed Arrow

 3: Square

 4: Circle

 5: Butt

 6: Diamond

 7: Reverted Arrow

 8: Reverted Closed Arrow

 9: Slash 
  * **style2** style for end point, values are same as style1. 
  * **color** stroke color formated as 0xAARRGGBB. 
  * **fill_color** fill color, formated as 0xAARRGGBB. if AA == 0, no fill operations, otherwise alpha value is same to stroke color. 
  * **width** stroke width in PDF coordinate 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should re-render page to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotLine

```cpp
inline Boolean AddAnnotLine(
    float x1,
    float y1,
    float x2,
    float y2,
    int style1,
    int style2,
    float width,
    unsigned int color,
    unsigned int icolor
)
```

add line to page. 

**Parameters**: 

  * **pt1** start point in PDF coordinate, 2 elements for x,y 
  * **pt2** end point in PDF coordinate, 2 elements for x,y 
  * **style1** style for start point:

 0: None

 1: Arrow

 2: Closed Arrow

 3: Square

 4: Circle

 5: Butt

 6: Diamond

 7: Reverted Arrow

 8: Reverted Closed Arrow

 9: Slash 
  * **style2** style for end point, values are same as style1. 
  * **width** line width in DIB coordinate 
  * **color** line color. same as addAnnotRect. 
  * **icolor** fill color, used to fill arrows of the line. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotRect

```cpp
inline Boolean AddAnnotRect(
    RDRect rect,
    float width,
    unsigned int color,
    unsigned int icolor
)
```

add rectangle to page. 

**Parameters**: 

  * **rect** 4 elements for left, top, right, bottom in PDF coordinate system 
  * **width** line width in PDF coordinate. 
  * **color** rectangle color, formated as 0xAARRGGBB 
  * **icolor** fill color in rectangle, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotEllipse

```cpp
inline Boolean AddAnnotEllipse(
    RDRect rect,
    float width,
    unsigned int color,
    unsigned int icolor
)
```

add ellipse to page. 

**Parameters**: 

  * **rect** 4 elements for left, top, right, bottom in PDF coordinate system 
  * **width** line width in PDF coordinate 
  * **color** ellipse color, formated as 0xAARRGGBB 
  * **icolor** fill color in ellipse, formated as 0xAARRGGBB, if alpha channel is 0, means no fill operation, otherwise alpha channel are ignored. 


**Return**: true or false

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotTextNote

```cpp
inline Boolean AddAnnotTextNote(
    float x,
    float y
)
```

add a sticky text annotation to page. 

**Parameters**: 

  * **pt** 2 elements: x, y in PDF coordinate system. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license 


### function AddAnnotEditbox

```cpp
inline Boolean AddAnnotEditbox(
    RDRect rect,
    unsigned int line_clr,
    float line_w,
    unsigned int fill_clr,
    float tsize,
    unsigned int text_clr
)
```

add an edit-box on page. 

**Parameters**: 

  * **mat** Matrix object that passed to Render or RenderToBmp function. 
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 
  * **line_clr** color of border line, formated as 0xAARRGGBB. 
  * **line_w** width of border line. 
  * **fill_clr** color of background, formated as 0xAARRGGBB. AA must same to line_clr AA, or 0 means no fill color. 
  * **tsize** text size in DIB coordinate system. 
  * **text_clr** text color, formated as 0xAARRGGBB. AA must same to line_clr AA 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 the font of edit box is set by Global.setTextFont in Global.Init().

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require premium license. 


### function AddAnnotAttachment

```cpp
inline Boolean AddAnnotAttachment(
    RDRect rect,
    String ^ path,
    int icon
)
```

add a file as an attachment to page. 

**Parameters**: 

  * **path** absolute path name to the file. 
  * **icon** icon display to the page. values as:

 0: PushPin

 1: Graph

 2: Paperclip

 3: Tag
  * **rect** 4 elements: left, top, right, bottom in PDF coordinate system. 


**Return**: true or false.

 the added annotation can be obtained by Page.GetAnnot(Page.GetAnnotCount() - 1), if this method return true. 



 you should render page again to display modified data in viewer.

 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method require professional or premium license, and Document.SetCache invoked. 


### function SetOpenFlag

```cpp
static inline void SetOpenFlag(
    int flag
)
```


### function SetDefFont

```cpp
static inline void SetDefFont(
    String^ fname
)
```


### function SetDefCJKFont

```cpp
static inline void SetDefCJKFont(
    String^ fname
)
```


### function caret_is_end

```cpp
static inline bool caret_is_end(
    long long pos
)
```


### function caret_is_vert

```cpp
static inline bool caret_is_vert(
    long long pos
)
```


### function caret_is_same

```cpp
static inline bool caret_is_same(
    long long pos0,
    long long pos1
)
```


### function caret_regular_end

```cpp
static inline long long caret_regular_end(
    long long pos
)
```


### function caret_is_first

```cpp
static inline bool caret_is_first(
    long long pos
)
```


## Public Attributes Documentation

### variable __pad0__

```cpp
internal __pad0__;
```


### variable type

```cpp
property int type;
```


### variable m_obj

```cpp
PDF_OBJ m_obj;
```


### variable m_ref

```cpp
bool m_ref;
```


### variable exp

```cpp
internal PDF_HTML_EXPORTER exp {
                m_doc = doc;
```


### variable m_exp

```cpp
m_exp = exp;
```


### variable LinearizedStatus

```cpp
property int LinearizedStatus {
                int get() { return PDF_Document_getLinearizedStatus(m_doc); }
            }
            
            void SetCahce( String ^path )
            {
                char *cpath = cvt_str_cstr( path );
                PDF_Document_setCache( m_doc, cpath );
                free( cpath );
            }
            
            bool RunJS(String ^js, PDFJSDelegate ^del)
            {
                PDFJSDelegateInner idel(del);
                const wchar_t *wstmp = js->Data();
                int len = wcslen(wstmp) + 1;
                char *stmp = (char *)malloc(sizeof(wchar_t) * len);
                ::WideCharToMultiByte(CP_ACP, 0, wstmp, -1, stmp, len * sizeof(wchar_t), NULL, NULL);
                bool ret = PDF_Document_runJS(m_doc, stmp, &idel);
                free(stmp);
                return ret;
            }
            
            Boolean Save();
```

linearizied status. 

0: linearized header not loaded or no linearized header.(if setOpenFlag(0); cause always return 0)

 1: there is linearized header, but linearized entry checked as failed.

 2: there is linearized header, linearized entry checked succeeded, but hint table is damaged.


1. linearized header loaded succeeded. 


### variable MaxPageSize

```cpp
property RDPoint MaxPageSize {
                RDPoint get()
                {
                    PDF_POINT pt = PDF_Document_getPagesMaxSize(m_doc);
                    return *(RDPoint *)&pt;
                }
            }
            
            float GetPageWidth(int pageno);
```

max width and max height of all pages. 

### variable Handler

```cpp
property unsigned long long Handler;
```


### variable Issue

```cpp
property String Issue;
```


### variable PDFAnnot

```cpp
friend PDFAnnot;
```


### variable m_sign

```cpp
PDF_SIGN m_sign;
```


### variable Ascent

```cpp
property float Ascent {
                float get(){return PDF_Document_getFontAscent(m_doc->m_doc, m_font);}
            }
            
            property float Descent
            {
                float get(){return PDF_Document_getFontDescent(m_doc->m_doc, m_font);}
            }
        private:
            PDFDocFont()
            {
                m_font = NULL;
            }
            friend PDFDoc;
```

get ascent ascent based in 1, for example: 0.88f 

### variable PDFPageContent

```cpp
friend PDFPageContent;
```


### variable m_doc

```cpp
PDFDoc m_doc;
```


### variable m_font

```cpp
PDF_DOC_FONT m_font;
```


### variable label

```cpp
property String label {
                String ^get()
                {
                    return PDF_Document_getOutlineLabel( m_doc->m_doc, m_outline);
                }
            }
            
            property int dest
            {
                int get()
                {
                    return PDF_Document_getOutlineDest( m_doc->m_doc, m_outline );
                }
            }
            property Array<int>^ dest_para
            {
                Array<int>^ get()
                {
                    Array<int>^ tmp = ref new Array<int>(7);
                    PDF_Document_getOutlineDest2(m_doc->m_doc, m_outline, tmp->Data);
                    return tmp;
                }
            }
        private:
            PDFOutline()
            {
                m_doc = nullptr;
                m_outline = NULL;
            }
            friend PDFDoc;
```

label of Outline 

### variable m_outline

```cpp
PDF_OUTLINE m_outline;
```


### variable Type

```cpp
property int Type;
```

annotation type. 

type as following values:

 0: unknown

 1: text

 2: link

 3: free text

 4: line

 5: square

 6: circle

 7: polygon

 8: polyline

 9: text hilight

 10: text under line

 11: text squiggly

 12: text strikeout

 13: stamp

 14: caret

 15: ink

 16: popup

 17: file attachment

 18: sound

 19: movie

 20: widget

 21: screen

 22: print mark

 23: trap net

 24: water mark

 25: 3d object

 26: rich media 


### variable CropBox

```cpp
property RDRect CropBox;
```

rotated CropBox. 

### variable AnnotCount

```cpp
property int AnnotCount;
```

get annotations count in this page. 



 this can be invoked after ObjsStart or Render or RenderToBmp.


### variable PGEditorNodeCount

```cpp
property int PGEditorNodeCount;
```


### variable m_page

```cpp
PDF_PAGE m_page;
```


### variable m_page

```cpp
PDFPage m_page;
```


### variable m_annot

```cpp
PDF_ANNOT m_annot;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100