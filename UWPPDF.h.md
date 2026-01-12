---
title: UWPPDF.h

---

# RDDLIb/UWPPDF.h



## Types

|                | Name           |
| -------------- | -------------- |
| typedef struct _PDF_OUTLINE * | **[PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline)**  |
| typedef struct _PDF_PAGE * | **[PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page)**  |
| typedef struct _PDF_FINDER * | **[PDF_FINDER](Files/UWPPDF_8h.md#typedef-pdf-finder)**  |
| typedef struct _PDF_ANNOT * | **[PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot)**  |
| typedef struct _PDF_IMPORTCTX * | **[PDF_IMPORTCTX](Files/UWPPDF_8h.md#typedef-pdf-importctx)**  |
| typedef struct _PDF_PAGECONTENT * | **[PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent)**  |
| typedef struct _PDF_DOC_FONT * | **[PDF_DOC_FONT](Files/UWPPDF_8h.md#typedef-pdf-doc-font)**  |
| typedef struct _PDF_PAGE_FONT * | **[PDF_PAGE_FONT](Files/UWPPDF_8h.md#typedef-pdf-page-font)**  |
| typedef struct _PDF_DOC_GSTATE * | **[PDF_DOC_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-doc-gstate)**  |
| typedef struct _PDF_PAGE_GSTATE * | **[PDF_PAGE_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-page-gstate)**  |
| typedef struct _PDF_DOC_IMAGE * | **[PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image)**  |
| typedef struct _PDF_PAGE_IMAGE * | **[PDF_PAGE_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-page-image)**  |
| typedef struct _PDF_DOC_FORM * | **[PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form)**  |
| typedef struct _PDF_PAGE_FORM * | **[PDF_PAGE_FORM](Files/UWPPDF_8h.md#typedef-pdf-page-form)**  |
| typedef struct _PDF_OBJ * | **[PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj)**  |
| typedef unsigned long long | **[PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref)**  |
| typedef struct _PDF_HTML_EXPORTER * | **[PDF_HTML_EXPORTER](Files/UWPPDF_8h.md#typedef-pdf-html-exporter)**  |
| typedef struct _PDF_SIGN * | **[PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign)**  |
| typedef struct _PDF_TAG * | **[PDF_TAG](Files/UWPPDF_8h.md#typedef-pdf-tag)**  |
| typedef struct _PDF_EDITNODE_ * | **[PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[PDF_Document_setOpenFlag](Files/UWPPDF_8h.md#function-pdf-document-setopenflag)**(int flag) |
| [PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) | **[PDF_Document_openPath](Files/UWPPDF_8h.md#function-pdf-document-openpath)**(const char * path, const char * password, [PDF_ERR](Files/UWPCom_8h.md#enum-pdf-err) * err) |
| [PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) | **[PDF_Document_openPathW](Files/UWPPDF_8h.md#function-pdf-document-openpathw)**(const wchar_t * path, const char * password, [PDF_ERR](Files/UWPCom_8h.md#enum-pdf-err) * err) |
| [PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) | **[PDF_Document_open](Files/UWPPDF_8h.md#function-pdf-document-open)**(IRandomAccessStream ^ stream, const char * password, [PDF_ERR](Files/UWPCom_8h.md#enum-pdf-err) * err) |
| [PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) | **[PDF_Document_openStream](Files/UWPPDF_8h.md#function-pdf-document-openstream)**(IPDFStream * stream, const char * password, [PDF_ERR](Files/UWPCom_8h.md#enum-pdf-err) * err) |
| [PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) | **[PDF_Document_create](Files/UWPPDF_8h.md#function-pdf-document-create)**(IRandomAccessStream ^ stream, [PDF_ERR](Files/UWPCom_8h.md#enum-pdf-err) * err) |
| [PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) | **[PDF_Document_createForStream](Files/UWPPDF_8h.md#function-pdf-document-createforstream)**(IPDFStream * stream, [PDF_ERR](Files/UWPCom_8h.md#enum-pdf-err) * err) |
| [PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) | **[PDF_Document_createForPath](Files/UWPPDF_8h.md#function-pdf-document-createforpath)**(const char * path, [PDF_ERR](Files/UWPCom_8h.md#enum-pdf-err) * err) |
| bool | **[PDF_Document_setCache](Files/UWPPDF_8h.md#function-pdf-document-setcache)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const char * path) |
| String | **[PDF_Document_getXMP](Files/UWPPDF_8h.md#function-pdf-document-getxmp)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| bool | **[PDF_Document_setXMP](Files/UWPPDF_8h.md#function-pdf-document-setxmp)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, String^ xmp) |
| bool | **[PDF_Document_runJS](Files/UWPPDF_8h.md#function-pdf-document-runjs)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const char * js, IPDFJSDelegate * del) |
| [PDF_HTML_EXPORTER](Files/UWPPDF_8h.md#typedef-pdf-html-exporter) | **[PDF_Document_htmExpStart](Files/UWPPDF_8h.md#function-pdf-document-htmexpstart)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, String^ path) |
| bool | **[PDF_Document_htmExpPage](Files/UWPPDF_8h.md#function-pdf-document-htmexppage)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_HTML_EXPORTER](Files/UWPPDF_8h.md#typedef-pdf-html-exporter) exp, int pageno) |
| void | **[PDF_Document_htmExpEnd](Files/UWPPDF_8h.md#function-pdf-document-htmexpend)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_HTML_EXPORTER](Files/UWPPDF_8h.md#typedef-pdf-html-exporter) exp) |
| void | **[PDF_Document_htmExpBinEnd](Files/UWPPDF_8h.md#function-pdf-document-htmexpbinend)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_HTML_EXPORTER](Files/UWPPDF_8h.md#typedef-pdf-html-exporter) exp) |
| int | **[PDF_Document_getPermission](Files/UWPPDF_8h.md#function-pdf-document-getpermission)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| int | **[PDF_Document_getPerm](Files/UWPPDF_8h.md#function-pdf-document-getperm)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| int | **[PDF_Document_getEFCount](Files/UWPPDF_8h.md#function-pdf-document-getefcount)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| String | **[PDF_Document_getEFName](Files/UWPPDF_8h.md#function-pdf-document-getefname)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int index) |
| String | **[PDF_Document_getEFDesc](Files/UWPPDF_8h.md#function-pdf-document-getefdesc)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int index) |
| bool | **[PDF_Document_getEFData](Files/UWPPDF_8h.md#function-pdf-document-getefdata)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int index, String^ path) |
| bool | **[PDF_Document_delEF](Files/UWPPDF_8h.md#function-pdf-document-delef)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int index) |
| bool | **[PDF_Document_newEF](Files/UWPPDF_8h.md#function-pdf-document-newef)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, String^ path) |
| int | **[PDF_Document_getJSCount](Files/UWPPDF_8h.md#function-pdf-document-getjscount)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| String | **[PDF_Document_getJSName](Files/UWPPDF_8h.md#function-pdf-document-getjsname)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int index) |
| String | **[PDF_Document_getJS](Files/UWPPDF_8h.md#function-pdf-document-getjs)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int index) |
| bool | **[PDF_Document_exportForm](Files/UWPPDF_8h.md#function-pdf-document-exportform)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, char * str, int len) |
| String | **[PDF_Document_exportXFDF](Files/UWPPDF_8h.md#function-pdf-document-exportxfdf)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, String^ href) |
| bool | **[PDF_Document_importXFDF](Files/UWPPDF_8h.md#function-pdf-document-importxfdf)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, String^ xfdf) |
| bool | **[PDF_Document_canSave](Files/UWPPDF_8h.md#function-pdf-document-cansave)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| [PDF_TAG](Files/UWPPDF_8h.md#typedef-pdf-tag) | **[PDF_Document_newTagGroup](Files/UWPPDF_8h.md#function-pdf-document-newtaggroup)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_TAG](Files/UWPPDF_8h.md#typedef-pdf-tag) parent, String^ tag) |
| int | **[PDF_Document_getLinearizedStatus](Files/UWPPDF_8h.md#function-pdf-document-getlinearizedstatus)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| String | **[PDF_Document_getOutlineLabel](Files/UWPPDF_8h.md#function-pdf-document-getoutlinelabel)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) outlinenode) |
| int | **[PDF_Document_getOutlineDest](Files/UWPPDF_8h.md#function-pdf-document-getoutlinedest)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) outlinenode) |
| void | **[PDF_Document_getOutlineDest2](Files/UWPPDF_8h.md#function-pdf-document-getoutlinedest2)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) outlinenode, int * vals) |
| String | **[PDF_Document_getOutlineFileLink](Files/UWPPDF_8h.md#function-pdf-document-getoutlinefilelink)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) outlinenode) |
| [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) | **[PDF_Document_getOutlineChild](Files/UWPPDF_8h.md#function-pdf-document-getoutlinechild)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) outlinenode) |
| [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) | **[PDF_Document_getOutlineNext](Files/UWPPDF_8h.md#function-pdf-document-getoutlinenext)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) outlinenode) |
| bool | **[PDF_Document_addOutlineChild](Files/UWPPDF_8h.md#function-pdf-document-addoutlinechild)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) outlinenode, const wchar_t * label, int pageno, float top) |
| bool | **[PDF_Document_addOutlineNext](Files/UWPPDF_8h.md#function-pdf-document-addoutlinenext)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) outlinenode, const wchar_t * label, int pageno, float top) |
| bool | **[PDF_Document_removeOutline](Files/UWPPDF_8h.md#function-pdf-document-removeoutline)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_OUTLINE](Files/UWPPDF_8h.md#typedef-pdf-outline) outlinenode) |
| String | **[PDF_Document_getMeta](Files/UWPPDF_8h.md#function-pdf-document-getmeta)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const char * tag) |
| bool | **[PDF_Document_setMeta](Files/UWPPDF_8h.md#function-pdf-document-setmeta)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const char * tag, const wchar_t * meta) |
| [PDF_POINT](Classes/structPDF__POINT.md) | **[PDF_Document_getPagesMaxSize](Files/UWPPDF_8h.md#function-pdf-document-getpagesmaxsize)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| float | **[PDF_Document_getPageWidth](Files/UWPPDF_8h.md#function-pdf-document-getpagewidth)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int pageno) |
| float | **[PDF_Document_getPageHeight](Files/UWPPDF_8h.md#function-pdf-document-getpageheight)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int pageno) |
| int | **[PDF_Document_getPageCount](Files/UWPPDF_8h.md#function-pdf-document-getpagecount)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| bool | **[PDF_Document_getPageLabel](Files/UWPPDF_8h.md#function-pdf-document-getpagelabel)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int pageno, wchar_t * wtxt, int wlen) |
| bool | **[PDF_Document_setPageRotate](Files/UWPPDF_8h.md#function-pdf-document-setpagerotate)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int pageno, int degree) |
| bool | **[PDF_Document_changePageRect](Files/UWPPDF_8h.md#function-pdf-document-changepagerect)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int pageno, float dl, float dt, float dr, float db) |
| bool | **[PDF_Document_save](Files/UWPPDF_8h.md#function-pdf-document-save)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| bool | **[PDF_Document_saveAs](Files/UWPPDF_8h.md#function-pdf-document-saveas)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const char * dst) |
| bool | **[PDF_Document_saveAsW](Files/UWPPDF_8h.md#function-pdf-document-saveasw)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const wchar_t * dst) |
| bool | **[PDF_Document_optimizeAsW](Files/UWPPDF_8h.md#function-pdf-document-optimizeasw)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const wchar_t * dst, const unsigned char * opts, float img_dpi) |
| bool | **[PDF_Document_encryptAsW](Files/UWPPDF_8h.md#function-pdf-document-encryptasw)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const wchar_t * dst, const wchar_t * upswd, const wchar_t * opswd, int perm, int method, const BYTE * id) |
| bool | **[PDF_Document_isEncrypted](Files/UWPPDF_8h.md#function-pdf-document-isencrypted)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| int | **[PDF_Document_verifySign](Files/UWPPDF_8h.md#function-pdf-document-verifysign)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) sign) |
| void | **[PDF_Document_close](Files/UWPPDF_8h.md#function-pdf-document-close)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| [PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) | **[PDF_Document_getPage](Files/UWPPDF_8h.md#function-pdf-document-getpage)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int pageno) |
| [PDF_DOC_FONT](Files/UWPPDF_8h.md#typedef-pdf-doc-font) | **[PDF_Document_newFontCID](Files/UWPPDF_8h.md#function-pdf-document-newfontcid)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const char * name, int style) |
| float | **[PDF_Document_getFontAscent](Files/UWPPDF_8h.md#function-pdf-document-getfontascent)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_FONT](Files/UWPPDF_8h.md#typedef-pdf-doc-font) font) |
| float | **[PDF_Document_getFontDescent](Files/UWPPDF_8h.md#function-pdf-document-getfontdescent)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_FONT](Files/UWPPDF_8h.md#typedef-pdf-doc-font) font) |
| [PDF_DOC_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-doc-gstate) | **[PDF_Document_newGState](Files/UWPPDF_8h.md#function-pdf-document-newgstate)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| bool | **[PDF_Document_setGStateStrokeAlpha](Files/UWPPDF_8h.md#function-pdf-document-setgstatestrokealpha)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-doc-gstate) state, int alpha) |
| bool | **[PDF_Document_setGStateFillAlpha](Files/UWPPDF_8h.md#function-pdf-document-setgstatefillalpha)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-doc-gstate) state, int alpha) |
| bool | **[PDF_Document_setGStateStrokeDash](Files/UWPPDF_8h.md#function-pdf-document-setgstatestrokedash)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-doc-gstate) state, const float * dash, int dash_cnt, float phase) |
| bool | **[PDF_Document_setGStateBlendMode](Files/UWPPDF_8h.md#function-pdf-document-setgstateblendmode)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-doc-gstate) state, int bmode) |
| [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) | **[PDF_Document_newForm](Files/UWPPDF_8h.md#function-pdf-document-newform)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| [PDF_PAGE_FONT](Files/UWPPDF_8h.md#typedef-pdf-page-font) | **[PDF_Document_addFormResFont](Files/UWPPDF_8h.md#function-pdf-document-addformresfont)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) form, [PDF_DOC_FONT](Files/UWPPDF_8h.md#typedef-pdf-doc-font) font) |
| [PDF_PAGE_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-page-image) | **[PDF_Document_addFormResImage](Files/UWPPDF_8h.md#function-pdf-document-addformresimage)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) form, [PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image) image) |
| [PDF_PAGE_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-page-gstate) | **[PDF_Document_addFormResGState](Files/UWPPDF_8h.md#function-pdf-document-addformresgstate)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) form, [PDF_DOC_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-doc-gstate) gstate) |
| [PDF_PAGE_FORM](Files/UWPPDF_8h.md#typedef-pdf-page-form) | **[PDF_Document_addFormResForm](Files/UWPPDF_8h.md#function-pdf-document-addformresform)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) form, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) sub) |
| void | **[PDF_Document_setFormContent](Files/UWPPDF_8h.md#function-pdf-document-setformcontent)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) form, float x, float y, float w, float h, [PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content) |
| void | **[PDF_Document_setFormTransparency](Files/UWPPDF_8h.md#function-pdf-document-setformtransparency)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) form, bool isolate, bool knockout) |
| void | **[PDF_Document_freeForm](Files/UWPPDF_8h.md#function-pdf-document-freeform)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) form) |
| void | **[PDF_Document_setGenPDFA](Files/UWPPDF_8h.md#function-pdf-document-setgenpdfa)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, bool gen) |
| [PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) | **[PDF_Document_newPage](Files/UWPPDF_8h.md#function-pdf-document-newpage)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int pageno, float w, float h) |
| bool | **[PDF_Document_removePage](Files/UWPPDF_8h.md#function-pdf-document-removepage)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int pageno) |
| [PDF_IMPORTCTX](Files/UWPPDF_8h.md#typedef-pdf-importctx) | **[PDF_Document_importStart](Files/UWPPDF_8h.md#function-pdf-document-importstart)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc_src) |
| bool | **[PDF_Document_importPage](Files/UWPPDF_8h.md#function-pdf-document-importpage)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_IMPORTCTX](Files/UWPPDF_8h.md#typedef-pdf-importctx) ctx, int srcno, int dstno) |
| bool | **[PDF_Document_importPage2Page](Files/UWPPDF_8h.md#function-pdf-document-importpage2page)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_IMPORTCTX](Files/UWPPDF_8h.md#typedef-pdf-importctx) ctx, int srcno, int dstno, const [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| void | **[PDF_Document_importEnd](Files/UWPPDF_8h.md#function-pdf-document-importend)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_IMPORTCTX](Files/UWPPDF_8h.md#typedef-pdf-importctx) ctx) |
| bool | **[PDF_Document_movePage](Files/UWPPDF_8h.md#function-pdf-document-movepage)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, int pageno1, int pageno2) |
| [PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image) | **[PDF_Document_newImage](Files/UWPPDF_8h.md#function-pdf-document-newimage)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, WriteableBitmap ^ bitmap, bool has_alpha, bool interpolate) |
| [PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image) | **[PDF_Document_newImage2](Files/UWPPDF_8h.md#function-pdf-document-newimage2)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, SoftwareBitmap^ bitmap, bool has_alpha, bool interpolate) |
| [PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image) | **[PDF_Document_newImageMatte](Files/UWPPDF_8h.md#function-pdf-document-newimagematte)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, WriteableBitmap^ bitmap, unsigned int matte, bool interpolate) |
| [PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image) | **[PDF_Document_newImage2Matte](Files/UWPPDF_8h.md#function-pdf-document-newimage2matte)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, SoftwareBitmap^ bitmap, unsigned int matte, bool interpolate) |
| [PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image) | **[PDF_Document_newImageJPEG](Files/UWPPDF_8h.md#function-pdf-document-newimagejpeg)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const char * path, bool interpolate) |
| [PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image) | **[PDF_Document_newImageJPX](Files/UWPPDF_8h.md#function-pdf-document-newimagejpx)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const char * path, bool interpolate) |
| String | **[PDF_Sign_getIssue](Files/UWPPDF_8h.md#function-pdf-sign-getissue)**([PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) sign) |
| String | **[PDF_Sign_getSubject](Files/UWPPDF_8h.md#function-pdf-sign-getsubject)**([PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) sign) |
| long | **[PDF_Sign_getVersion](Files/UWPPDF_8h.md#function-pdf-sign-getversion)**([PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) sign) |
| String | **[PDF_Sign_getName](Files/UWPPDF_8h.md#function-pdf-sign-getname)**([PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) sign) |
| String | **[PDF_Sign_getLocation](Files/UWPPDF_8h.md#function-pdf-sign-getlocation)**([PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) sign) |
| String | **[PDF_Sign_getReason](Files/UWPPDF_8h.md#function-pdf-sign-getreason)**([PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) sign) |
| String | **[PDF_Sign_getContact](Files/UWPPDF_8h.md#function-pdf-sign-getcontact)**([PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) sign) |
| String | **[PDF_Sign_getModDT](Files/UWPPDF_8h.md#function-pdf-sign-getmoddt)**([PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) sign) |
| Array< BYTE > | **[PDF_Sign_getContent](Files/UWPPDF_8h.md#function-pdf-sign-getcontent)**([PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) sign) |
| int | **[PDF_Page_sign](Files/UWPPDF_8h.md#function-pdf-page-sign)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) appearence, const [PDF_RECT](Classes/structPDF__RECT.md) * box, const char * cert_file, const char * pswd, const char * name, const char * reason, const char * location, const char * contact) |
| bool | **[PDF_Page_getCropBox](Files/UWPPDF_8h.md#function-pdf-page-getcropbox)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_RECT](Classes/structPDF__RECT.md) * box) |
| bool | **[PDF_Page_getMediaBox](Files/UWPPDF_8h.md#function-pdf-page-getmediabox)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_RECT](Classes/structPDF__RECT.md) * box) |
| void | **[PDF_Page_close](Files/UWPPDF_8h.md#function-pdf-page-close)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| float | **[PDF_Page_reflowStart](Files/UWPPDF_8h.md#function-pdf-page-reflowstart)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, float width, float ratio, bool reflow_images) |
| bool | **[PDF_Page_reflow](Files/UWPPDF_8h.md#function-pdf-page-reflow)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib, float orgx, float orgy) |
| int | **[PDF_Page_reflowGetParaCount](Files/UWPPDF_8h.md#function-pdf-page-reflowgetparacount)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| int | **[PDF_Page_reflowGetCharCount](Files/UWPPDF_8h.md#function-pdf-page-reflowgetcharcount)**(long page, int iparagraph) |
| float | **[PDF_Page_reflowGetCharWidth](Files/UWPPDF_8h.md#function-pdf-page-reflowgetcharwidth)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int iparagraph, int ichar) |
| float | **[PDF_Page_reflowGetCharHeight](Files/UWPPDF_8h.md#function-pdf-page-reflowgetcharheight)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int iparagraph, int ichar) |
| int | **[PDF_Page_reflowGetCharColor](Files/UWPPDF_8h.md#function-pdf-page-reflowgetcharcolor)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int iparagraph, int ichar) |
| int | **[PDF_Page_reflowGetCharUnicode](Files/UWPPDF_8h.md#function-pdf-page-reflowgetcharunicode)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int iparagraph, int ichar) |
| [PDF_RECT](Classes/structPDF__RECT.md) | **[PDF_Page_reflowGetCharRect](Files/UWPPDF_8h.md#function-pdf-page-reflowgetcharrect)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int iparagraph, int ichar, int orgx, int orgy) |
| String | **[PDF_Page_reflowGetText](Files/UWPPDF_8h.md#function-pdf-page-reflowgettext)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int iparagraph1, int ichar1, int iparagraph2, int ichar2) |
| bool | **[PDF_Page_reflowToBmp](Files/UWPPDF_8h.md#function-pdf-page-reflowtobmp)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_BMP](Files/UWPCom_8h.md#typedef-pdf-bmp) bitmap, float orgx, float orgy) |
| int | **[PDF_Page_getPGEditorNodeCount](Files/UWPPDF_8h.md#function-pdf-page-getpgeditornodecount)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| void | **[PDF_Page_setPGEditorModified](Files/UWPPDF_8h.md#function-pdf-page-setpgeditormodified)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, bool modified) |
| [PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) | **[PDF_Page_getPGEditorNode1](Files/UWPPDF_8h.md#function-pdf-page-getpgeditornode1)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int idx) |
| [PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) | **[PDF_Page_getPGEditorNode2](Files/UWPPDF_8h.md#function-pdf-page-getpgeditornode2)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, float pdfx, float pdfy) |
| bool | **[PDF_Page_renderWithPGEditor](Files/UWPPDF_8h.md#function-pdf-page-renderwithpgeditor)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, bool show_annots, int quality) |
| bool | **[PDF_Page_updateWithPGEditor](Files/UWPPDF_8h.md#function-pdf-page-updatewithpgeditor)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| bool | **[PDF_Page_cancelWithPGEditor](Files/UWPPDF_8h.md#function-pdf-page-cancelwithpgeditor)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| void | **[PDF_Page_renderPrepare](Files/UWPPDF_8h.md#function-pdf-page-renderprepare)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib) |
| bool | **[PDF_Page_render](Files/UWPPDF_8h.md#function-pdf-page-render)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_DIB](Files/UWPCom_8h.md#typedef-pdf-dib) dib, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, bool show_annots, [PDF_RENDER_MODE](Files/UWPCom_8h.md#enum-pdf-render-mode) mode) |
| bool | **[PDF_Page_renderToBmp](Files/UWPPDF_8h.md#function-pdf-page-rendertobmp)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_BMP](Files/UWPCom_8h.md#typedef-pdf-bmp) bitmap, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, bool show_annots, [PDF_RENDER_MODE](Files/UWPCom_8h.md#enum-pdf-render-mode) mode) |
| bool | **[PDF_Page_renderAnnotToBmp](Files/UWPPDF_8h.md#function-pdf-page-renderannottobmp)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, [PDF_BMP](Files/UWPCom_8h.md#typedef-pdf-bmp) bitmap) |
| void | **[PDF_Page_renderCancel](Files/UWPPDF_8h.md#function-pdf-page-rendercancel)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| bool | **[PDF_Page_renderIsFinished](Files/UWPPDF_8h.md#function-pdf-page-renderisfinished)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| void | **[PDF_Page_objsStart](Files/UWPPDF_8h.md#function-pdf-page-objsstart)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| int | **[PDF_Page_objsGetCharIndex](Files/UWPPDF_8h.md#function-pdf-page-objsgetcharindex)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, float x, float y) |
| int | **[PDF_Page_objsGetCharCount](Files/UWPPDF_8h.md#function-pdf-page-objsgetcharcount)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| int | **[PDF_Page_objsGetString](Files/UWPPDF_8h.md#function-pdf-page-objsgetstring)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int from, int to, char * buf, int len) |
| int | **[PDF_Page_objsGetStringW](Files/UWPPDF_8h.md#function-pdf-page-objsgetstringw)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int from, int to, wchar_t * buf, int len) |
| void | **[PDF_Page_objsGetCharRect](Files/UWPPDF_8h.md#function-pdf-page-objsgetcharrect)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int index, [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| const char * | **[PDF_Page_objsGetCharFontName](Files/UWPPDF_8h.md#function-pdf-page-objsgetcharfontname)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int index) |
| int | **[PDF_Page_objsAlignWord](Files/UWPPDF_8h.md#function-pdf-page-objsalignword)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int from, int dir) |
| bool | **[PDF_Page_objsGetImageInfo](Files/UWPPDF_8h.md#function-pdf-page-objsgetimageinfo)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int index, int * info) |
| bool | **[PDF_Page_objsSetImageJPEG](Files/UWPPDF_8h.md#function-pdf-page-objssetimagejpeg)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int index, String^ path, bool interpolate) |
| bool | **[PDF_Page_objsSetImageJPX](Files/UWPPDF_8h.md#function-pdf-page-objssetimagejpx)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int index, String^ path, bool interpolate) |
| bool | **[PDF_Page_objsSetImageJPEGByMem](Files/UWPPDF_8h.md#function-pdf-page-objssetimagejpegbymem)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int index, const unsigned char * data, int len, bool interpolate) |
| bool | **[PDF_Page_objsRemove](Files/UWPPDF_8h.md#function-pdf-page-objsremove)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const int * ranges, int ranges_cnt, bool reload) |
| [PDF_FINDER](Files/UWPPDF_8h.md#typedef-pdf-finder) | **[PDF_Page_findOpenW](Files/UWPPDF_8h.md#function-pdf-page-findopenw)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const wchar_t * str, bool match_case, bool whole_word) |
| [PDF_FINDER](Files/UWPPDF_8h.md#typedef-pdf-finder) | **[PDF_Page_findOpen2W](Files/UWPPDF_8h.md#function-pdf-page-findopen2w)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const wchar_t * str, bool match_case, bool whole_word, bool skip_blanks) |
| int | **[PDF_Page_findGetCount](Files/UWPPDF_8h.md#function-pdf-page-findgetcount)**([PDF_FINDER](Files/UWPPDF_8h.md#typedef-pdf-finder) finder) |
| int | **[PDF_Page_findGetFirstChar](Files/UWPPDF_8h.md#function-pdf-page-findgetfirstchar)**([PDF_FINDER](Files/UWPPDF_8h.md#typedef-pdf-finder) finder, int index) |
| int | **[PDF_Page_findGetEndChar](Files/UWPPDF_8h.md#function-pdf-page-findgetendchar)**([PDF_FINDER](Files/UWPPDF_8h.md#typedef-pdf-finder) finder, int index) |
| void | **[PDF_Page_findClose](Files/UWPPDF_8h.md#function-pdf-page-findclose)**([PDF_FINDER](Files/UWPPDF_8h.md#typedef-pdf-finder) finder) |
| int | **[PDF_Page_getRotate](Files/UWPPDF_8h.md#function-pdf-page-getrotate)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| int | **[PDF_Page_getAnnotCount](Files/UWPPDF_8h.md#function-pdf-page-getannotcount)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) | **[PDF_Page_getAnnot](Files/UWPPDF_8h.md#function-pdf-page-getannot)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int index) |
| [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) | **[PDF_Page_getAnnotFromPoint](Files/UWPPDF_8h.md#function-pdf-page-getannotfrompoint)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, float x, float y) |
| int | **[PDF_Page_getAnnotSignStatus](Files/UWPPDF_8h.md#function-pdf-page-getannotsignstatus)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| [PDF_SIGN](Files/UWPPDF_8h.md#typedef-pdf-sign) | **[PDF_Page_getAnnotSign](Files/UWPPDF_8h.md#function-pdf-page-getannotsign)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| [PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) | **[PDF_Page_getAnnotSignLock](Files/UWPPDF_8h.md#function-pdf-page-getannotsignlock)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotSignLock](Files/UWPPDF_8h.md#function-pdf-page-setannotsignlock)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, [PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) obj) |
| bool | **[PDF_Page_isAnnotLocked](Files/UWPPDF_8h.md#function-pdf-page-isannotlocked)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| void | **[PDF_Page_setAnnotLock](Files/UWPPDF_8h.md#function-pdf-page-setannotlock)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, bool lock) |
| bool | **[PDF_Page_isAnnotLockedContent](Files/UWPPDF_8h.md#function-pdf-page-isannotlockedcontent)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_isAnnotHide](Files/UWPPDF_8h.md#function-pdf-page-isannothide)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| void | **[PDF_Page_setAnnotHide](Files/UWPPDF_8h.md#function-pdf-page-setannothide)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, bool hide) |
| int | **[PDF_Page_getAnnotType](Files/UWPPDF_8h.md#function-pdf-page-getannottype)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot)<br>get annotation type.  |
| int | **[PDF_Page_signAnnotField](Files/UWPPDF_8h.md#function-pdf-page-signannotfield)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) appearence, const char * cert_file, const char * pswd, const char * name, const char * reason, const char * location, const char * contact) |
| int | **[PDF_Page_getAnnotFieldType](Files/UWPPDF_8h.md#function-pdf-page-getannotfieldtype)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot)<br>get annotation field type in acroForm.  |
| int | **[PDF_Page_getAnnotFieldNameW](Files/UWPPDF_8h.md#function-pdf-page-getannotfieldnamew)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, wchar_t * buf, int len) |
| int | **[PDF_Page_getAnnotFieldNameWithNOW](Files/UWPPDF_8h.md#function-pdf-page-getannotfieldnamewithnow)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, wchar_t * buf, int len) |
| int | **[PDF_Page_getAnnotFieldFullNameW](Files/UWPPDF_8h.md#function-pdf-page-getannotfieldfullnamew)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, wchar_t * buf, int len) |
| int | **[PDF_Page_getAnnotFieldFullName2W](Files/UWPPDF_8h.md#function-pdf-page-getannotfieldfullname2w)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, wchar_t * buf, int len) |
| String | **[PDF_Page_getAnnotFieldJS](Files/UWPPDF_8h.md#function-pdf-page-getannotfieldjs)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int idx) |
| bool | **[PDF_Page_isAnnotReadOnly](Files/UWPPDF_8h.md#function-pdf-page-isannotreadonly)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| void | **[PDF_Page_setAnnotReadOnly](Files/UWPPDF_8h.md#function-pdf-page-setannotreadonly)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, bool lock) |
| void | **[PDF_Page_getAnnotRect](Files/UWPPDF_8h.md#function-pdf-page-getannotrect)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| void | **[PDF_Page_setAnnotRect](Files/UWPPDF_8h.md#function-pdf-page-setannotrect)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) | **[PDF_Page_getAnnotInkPath](Files/UWPPDF_8h.md#function-pdf-page-getannotinkpath)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotInkPath](Files/UWPPDF_8h.md#function-pdf-page-setannotinkpath)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path) |
| int | **[PDF_Page_getAnnotFillColor](Files/UWPPDF_8h.md#function-pdf-page-getannotfillcolor)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotFillColor](Files/UWPPDF_8h.md#function-pdf-page-setannotfillcolor)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int color) |
| int | **[PDF_Page_getAnnotStrokeColor](Files/UWPPDF_8h.md#function-pdf-page-getannotstrokecolor)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotStrokeColor](Files/UWPPDF_8h.md#function-pdf-page-setannotstrokecolor)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int color) |
| float | **[PDF_Page_getAnnotStrokeWidth](Files/UWPPDF_8h.md#function-pdf-page-getannotstrokewidth)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotStrokeWidth](Files/UWPPDF_8h.md#function-pdf-page-setannotstrokewidth)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, float width) |
| int | **[PDF_Page_getAnnotStrokeDash](Files/UWPPDF_8h.md#function-pdf-page-getannotstrokedash)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, float * dash, int max) |
| bool | **[PDF_Page_setAnnotStrokeDash](Files/UWPPDF_8h.md#function-pdf-page-setannotstrokedash)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const float * dash, int cnt) |
| bool | **[PDF_Page_setAnnotIcon](Files/UWPPDF_8h.md#function-pdf-page-setannoticon)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int icon)<br>set icon for sticky text note/file attachment annotation.  |
| int | **[PDF_Page_getAnnotIcon](Files/UWPPDF_8h.md#function-pdf-page-getannoticon)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot)<br>get icon value for sticky text note/file attachment annotation.  |
| int | **[PDF_Page_getAnnotDest](Files/UWPPDF_8h.md#function-pdf-page-getannotdest)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotJS](Files/UWPPDF_8h.md#function-pdf-page-getannotjs)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotURI](Files/UWPPDF_8h.md#function-pdf-page-getannoturi)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnot3D](Files/UWPPDF_8h.md#function-pdf-page-getannot3d)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotMovie](Files/UWPPDF_8h.md#function-pdf-page-getannotmovie)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotSound](Files/UWPPDF_8h.md#function-pdf-page-getannotsound)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotAttachment](Files/UWPPDF_8h.md#function-pdf-page-getannotattachment)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotRendition](Files/UWPPDF_8h.md#function-pdf-page-getannotrendition)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_getAnnot3DData](Files/UWPPDF_8h.md#function-pdf-page-getannot3ddata)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const char * path) |
| bool | **[PDF_Page_getAnnotMovieData](Files/UWPPDF_8h.md#function-pdf-page-getannotmoviedata)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const char * path) |
| bool | **[PDF_Page_getAnnotSoundData](Files/UWPPDF_8h.md#function-pdf-page-getannotsounddata)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int * paras, const char * path) |
| bool | **[PDF_Page_getAnnotAttachmentData](Files/UWPPDF_8h.md#function-pdf-page-getannotattachmentdata)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const char * path) |
| bool | **[PDF_Page_getAnnotRenditionData](Files/UWPPDF_8h.md#function-pdf-page-getannotrenditiondata)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const char * path) |
| int | **[PDF_Page_getAnnotRichMediaItemCount](Files/UWPPDF_8h.md#function-pdf-page-getannotrichmediaitemcount)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| int | **[PDF_Page_getAnnotRichMediaItemActived](Files/UWPPDF_8h.md#function-pdf-page-getannotrichmediaitemactived)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| int | **[PDF_Page_getAnnotRichMediaItemType](Files/UWPPDF_8h.md#function-pdf-page-getannotrichmediaitemtype)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int idx) |
| String | **[PDF_Page_getAnnotRichMediaItemAsset](Files/UWPPDF_8h.md#function-pdf-page-getannotrichmediaitemasset)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int idx) |
| String | **[PDF_Page_getAnnotRichMediaItemPara](Files/UWPPDF_8h.md#function-pdf-page-getannotrichmediaitempara)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int idx) |
| String | **[PDF_Page_getAnnotRichMediaItemSource](Files/UWPPDF_8h.md#function-pdf-page-getannotrichmediaitemsource)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int idx) |
| bool | **[PDF_Page_getAnnotRichMediaItemSourceData](Files/UWPPDF_8h.md#function-pdf-page-getannotrichmediaitemsourcedata)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int idx, String ^ save_path) |
| bool | **[PDF_Page_getAnnotRichMediaData](Files/UWPPDF_8h.md#function-pdf-page-getannotrichmediadata)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, String ^ asset, String ^ save_path) |
| String | **[PDF_Page_getAnnotFileLink](Files/UWPPDF_8h.md#function-pdf-page-getannotfilelink)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotRemoteDest](Files/UWPPDF_8h.md#function-pdf-page-getannotremotedest)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) | **[PDF_Page_getAnnotPopup](Files/UWPPDF_8h.md#function-pdf-page-getannotpopup)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_getAnnotPopupOpen](Files/UWPPDF_8h.md#function-pdf-page-getannotpopupopen)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotPopupOpen](Files/UWPPDF_8h.md#function-pdf-page-setannotpopupopen)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, bool open) |
| int | **[PDF_Page_getAnnotReplyCount](Files/UWPPDF_8h.md#function-pdf-page-getannotreplycount)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) | **[PDF_Page_getAnnotReply](Files/UWPPDF_8h.md#function-pdf-page-getannotreply)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int idx) |
| String | **[PDF_Page_getAnnotPopupSubject](Files/UWPPDF_8h.md#function-pdf-page-getannotpopupsubject)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotPopupText](Files/UWPPDF_8h.md#function-pdf-page-getannotpopuptext)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotPopupLabel](Files/UWPPDF_8h.md#function-pdf-page-getannotpopuplabel)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotPopupSubjectW](Files/UWPPDF_8h.md#function-pdf-page-setannotpopupsubjectw)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const wchar_t * subj) |
| bool | **[PDF_Page_setAnnotPopupTextW](Files/UWPPDF_8h.md#function-pdf-page-setannotpopuptextw)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const wchar_t * text) |
| bool | **[PDF_Page_setAnnotPopupLabelW](Files/UWPPDF_8h.md#function-pdf-page-setannotpopuplabelw)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const wchar_t * text) |
| [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) | **[PDF_Page_getAnnotPolygonPath](Files/UWPPDF_8h.md#function-pdf-page-getannotpolygonpath)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotPolygonPath](Files/UWPPDF_8h.md#function-pdf-page-setannotpolygonpath)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path) |
| [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) | **[PDF_Page_getAnnotPolylinePath](Files/UWPPDF_8h.md#function-pdf-page-getannotpolylinepath)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotPolylinePath](Files/UWPPDF_8h.md#function-pdf-page-setannotpolylinepath)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path) |
| bool | **[PDF_Page_getAnnotLinePoint](Files/UWPPDF_8h.md#function-pdf-page-getannotlinepoint)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int idx, [PDF_POINT](Classes/structPDF__POINT.md) * pt) |
| bool | **[PDF_Page_setAnnotLinePoint](Files/UWPPDF_8h.md#function-pdf-page-setannotlinepoint)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, float x1, float y1, float x2, float y2) |
| int | **[PDF_Page_getAnnotLineStyle](Files/UWPPDF_8h.md#function-pdf-page-getannotlinestyle)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotLineStyle](Files/UWPPDF_8h.md#function-pdf-page-setannotlinestyle)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int style) |
| int | **[PDF_Page_getAnnotEditType](Files/UWPPDF_8h.md#function-pdf-page-getannotedittype)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_getAnnotEditTextRect](Files/UWPPDF_8h.md#function-pdf-page-getannotedittextrect)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| float | **[PDF_Page_getAnnotEditTextSize](Files/UWPPDF_8h.md#function-pdf-page-getannotedittextsize)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotEditTextSize](Files/UWPPDF_8h.md#function-pdf-page-setannotedittextsize)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, float fsize) |
| int | **[PDF_Page_getAnnotEditTextAlign](Files/UWPPDF_8h.md#function-pdf-page-getannotedittextalign)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotEditTextAlign](Files/UWPPDF_8h.md#function-pdf-page-setannotedittextalign)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int align) |
| String | **[PDF_Page_getAnnotEditText](Files/UWPPDF_8h.md#function-pdf-page-getannotedittext)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotEditFont](Files/UWPPDF_8h.md#function-pdf-page-setannoteditfont)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, [PDF_DOC_FONT](Files/UWPPDF_8h.md#typedef-pdf-doc-font) font) |
| bool | **[PDF_Page_setAnnotEditTextW](Files/UWPPDF_8h.md#function-pdf-page-setannotedittextw)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const wchar_t * text) |
| unsigned int | **[PDF_Page_getAnnotEditTextColor](Files/UWPPDF_8h.md#function-pdf-page-getannotedittextcolor)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotEditTextColor](Files/UWPPDF_8h.md#function-pdf-page-setannotedittextcolor)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, unsigned int color) |
| int | **[PDF_Page_getAnnotComboItemCount](Files/UWPPDF_8h.md#function-pdf-page-getannotcomboitemcount)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotComboItem](Files/UWPPDF_8h.md#function-pdf-page-getannotcomboitem)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int item) |
| int | **[PDF_Page_getAnnotComboItemSel](Files/UWPPDF_8h.md#function-pdf-page-getannotcomboitemsel)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotComboItem](Files/UWPPDF_8h.md#function-pdf-page-setannotcomboitem)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int item) |
| int | **[PDF_Page_getAnnotListItemCount](Files/UWPPDF_8h.md#function-pdf-page-getannotlistitemcount)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotListItem](Files/UWPPDF_8h.md#function-pdf-page-getannotlistitem)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int item) |
| int | **[PDF_Page_getAnnotListSels](Files/UWPPDF_8h.md#function-pdf-page-getannotlistsels)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, int * sels, int sels_max) |
| bool | **[PDF_Page_setAnnotListSels](Files/UWPPDF_8h.md#function-pdf-page-setannotlistsels)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const int * sels, int sels_cnt) |
| int | **[PDF_Page_getAnnotCheckStatus](Files/UWPPDF_8h.md#function-pdf-page-getannotcheckstatus)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotCheckValue](Files/UWPPDF_8h.md#function-pdf-page-setannotcheckvalue)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, bool check) |
| bool | **[PDF_Page_setAnnotRadio](Files/UWPPDF_8h.md#function-pdf-page-setannotradio)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_getAnnotReset](Files/UWPPDF_8h.md#function-pdf-page-getannotreset)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_setAnnotReset](Files/UWPPDF_8h.md#function-pdf-page-setannotreset)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| String | **[PDF_Page_getAnnotSubmitTarget](Files/UWPPDF_8h.md#function-pdf-page-getannotsubmittarget)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_getAnnotSubmitParaW](Files/UWPPDF_8h.md#function-pdf-page-getannotsubmitparaw)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, wchar_t * para, int len) |
| bool | **[PDF_Page_moveAnnot](Files/UWPPDF_8h.md#function-pdf-page-moveannot)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) PDF_Page_src, [PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) PDF_Page_dst, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| bool | **[PDF_Page_copyAnnot](Files/UWPPDF_8h.md#function-pdf-page-copyannot)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, const [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| bool | **[PDF_Page_removeAnnot](Files/UWPPDF_8h.md#function-pdf-page-removeannot)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_addFieldButton](Files/UWPPDF_8h.md#function-pdf-page-addfieldbutton)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, String^ name, String^ label, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) app) |
| bool | **[PDF_Page_addFieldCheck](Files/UWPPDF_8h.md#function-pdf-page-addfieldcheck)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, String^ name, String^ val, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) app_on, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) app_off) |
| bool | **[PDF_Page_addFieldRadio](Files/UWPPDF_8h.md#function-pdf-page-addfieldradio)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, String^ name, String^ val, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) app_on, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) app_off) |
| bool | **[PDF_Page_addFieldCombo](Files/UWPPDF_8h.md#function-pdf-page-addfieldcombo)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, String^ name, const Array< String^>^ opts) |
| bool | **[PDF_Page_addFieldList](Files/UWPPDF_8h.md#function-pdf-page-addfieldlist)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, String^ name, const Array< String^>^ opts, bool multi_sel) |
| bool | **[PDF_Page_addFieldEditbox](Files/UWPPDF_8h.md#function-pdf-page-addfieldeditbox)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, String^ name, bool multi_line, bool password) |
| bool | **[PDF_Page_addFieldSign](Files/UWPPDF_8h.md#function-pdf-page-addfieldsign)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, String^ name) |
| int | **[PDF_Page_exportAnnot](Files/UWPPDF_8h.md#function-pdf-page-exportannot)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot, unsigned char * data, int data_len) |
| bool | **[PDF_Page_importAnnot](Files/UWPPDF_8h.md#function-pdf-page-importannot)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, const unsigned char * data, int data_len) |
| [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) | **[PDF_Page_getAnnotRef](Files/UWPPDF_8h.md#function-pdf-page-getannotref)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_addAnnot](Files/UWPPDF_8h.md#function-pdf-page-addannot)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) ref, int index) |
| bool | **[PDF_Page_addAnnotPopup](Files/UWPPDF_8h.md#function-pdf-page-addannotpopup)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) parent, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, bool open) |
| bool | **[PDF_Page_addAnnotMarkup2](Files/UWPPDF_8h.md#function-pdf-page-addannotmarkup2)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, int ci1, int ci2, int color, int type) |
| bool | **[PDF_Page_addAnnotMarkup](Files/UWPPDF_8h.md#function-pdf-page-addannotmarkup)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, const [PDF_RECT](Classes/structPDF__RECT.md) * rects, int rects_cnt, int color, int type) |
| bool | **[PDF_Page_addAnnotGoto](Files/UWPPDF_8h.md#function-pdf-page-addannotgoto)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, int pageno, float top) |
| bool | **[PDF_Page_addAnnotGoto2](Files/UWPPDF_8h.md#function-pdf-page-addannotgoto2)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, int pageno, float top) |
| bool | **[PDF_Page_addAnnotUri](Files/UWPPDF_8h.md#function-pdf-page-addannoturi)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, const char * uri) |
| bool | **[PDF_Page_addAnnotURI2](Files/UWPPDF_8h.md#function-pdf-page-addannoturi2)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, const char * uri) |
| bool | **[PDF_Page_addAnnotInk](Files/UWPPDF_8h.md#function-pdf-page-addannotink)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, [PDF_INK](Files/UWPCom_8h.md#typedef-pdf-ink) hand, float orgx, float orgy) |
| bool | **[PDF_Page_addAnnotInk2](Files/UWPPDF_8h.md#function-pdf-page-addannotink2)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_INK](Files/UWPCom_8h.md#typedef-pdf-ink) hand) |
| bool | **[PDF_Page_addAnnotPolygon](Files/UWPPDF_8h.md#function-pdf-page-addannotpolygon)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) hand, int color, int fill_color, float width) |
| bool | **[PDF_Page_addAnnotPolyline](Files/UWPPDF_8h.md#function-pdf-page-addannotpolyline)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) hand, int style1, int style2, int color, int fill_color, float width) |
| bool | **[PDF_Page_addAnnotLine](Files/UWPPDF_8h.md#function-pdf-page-addannotline)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, const [PDF_POINT](Classes/structPDF__POINT.md) * pt1, const [PDF_POINT](Classes/structPDF__POINT.md) * pt2, int style1, int style2, float width, int color, int icolor) |
| bool | **[PDF_Page_addAnnotLine2](Files/UWPPDF_8h.md#function-pdf-page-addannotline2)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_POINT](Classes/structPDF__POINT.md) * pt1, const [PDF_POINT](Classes/structPDF__POINT.md) * pt2, int style1, int style2, float width, int color, int icolor) |
| bool | **[PDF_Page_addAnnotRect](Files/UWPPDF_8h.md#function-pdf-page-addannotrect)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, float width, int color, int icolor) |
| bool | **[PDF_Page_addAnnotRect2](Files/UWPPDF_8h.md#function-pdf-page-addannotrect2)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, float width, int color, int icolor) |
| bool | **[PDF_Page_addAnnotEllipse](Files/UWPPDF_8h.md#function-pdf-page-addannotellipse)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, float width, int color, int icolor) |
| bool | **[PDF_Page_addAnnotEllipse2](Files/UWPPDF_8h.md#function-pdf-page-addannotellipse2)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, float width, int color, int icolor) |
| bool | **[PDF_Page_addAnnotText](Files/UWPPDF_8h.md#function-pdf-page-addannottext)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, float x, float y) |
| bool | **[PDF_Page_addAnnotText2](Files/UWPPDF_8h.md#function-pdf-page-addannottext2)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, float x, float y) |
| bool | **[PDF_Page_addAnnotEditbox](Files/UWPPDF_8h.md#function-pdf-page-addannoteditbox)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, int line_clr, float line_w, int fill_clr, float tsize, int text_clr) |
| bool | **[PDF_Page_addAnnotEditbox2](Files/UWPPDF_8h.md#function-pdf-page-addannoteditbox2)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const [PDF_RECT](Classes/structPDF__RECT.md) * rect, int line_clr, float line_w, int fill_clr, float tsize, int text_clr) |
| bool | **[PDF_Page_addAnnotBitmap](Files/UWPPDF_8h.md#function-pdf-page-addannotbitmap)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) matrix, [PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image) img, const [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| bool | **[PDF_Page_addAnnotBitmap2](Files/UWPPDF_8h.md#function-pdf-page-addannotbitmap2)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image) img, const [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| bool | **[PDF_Page_addAnnotAttachment](Files/UWPPDF_8h.md#function-pdf-page-addannotattachment)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, const char * path, int icon, const [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| bool | **[PDF_Page_addAnnotRichMedia](Files/UWPPDF_8h.md#function-pdf-page-addannotrichmedia)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, String ^ path_player, String ^ path_content, int type, [PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image) dimage, const [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| [PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) | **[PDF_PageContent_create](Files/UWPPDF_8h.md#function-pdf-pagecontent-create)**() |
| void | **[PDF_PageContent_gsSave](Files/UWPPDF_8h.md#function-pdf-pagecontent-gssave)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content) |
| void | **[PDF_PageContent_gsRestore](Files/UWPPDF_8h.md#function-pdf-pagecontent-gsrestore)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content) |
| void | **[PDF_PageContent_gsSet](Files/UWPPDF_8h.md#function-pdf-pagecontent-gsset)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, [PDF_PAGE_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-page-gstate) gs) |
| void | **[PDF_PageContent_gsSetMatrix](Files/UWPPDF_8h.md#function-pdf-pagecontent-gssetmatrix)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, [PDF_MATRIX](Files/UWPCom_8h.md#typedef-pdf-matrix) mat) |
| void | **[PDF_PageContent_textBegin](Files/UWPPDF_8h.md#function-pdf-pagecontent-textbegin)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content) |
| void | **[PDF_PageContent_textEnd](Files/UWPPDF_8h.md#function-pdf-pagecontent-textend)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content) |
| void | **[PDF_PageContent_drawImage](Files/UWPPDF_8h.md#function-pdf-pagecontent-drawimage)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, [PDF_PAGE_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-page-image) img) |
| void | **[PDF_PageContent_drawForm](Files/UWPPDF_8h.md#function-pdf-pagecontent-drawform)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, [PDF_PAGE_FORM](Files/UWPPDF_8h.md#typedef-pdf-page-form) form) |
| [PDF_POINT](Classes/structPDF__POINT.md) | **[PDF_PageContent_textGetSizeW](Files/UWPPDF_8h.md#function-pdf-pagecontent-textgetsizew)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, [PDF_PAGE_FONT](Files/UWPPDF_8h.md#typedef-pdf-page-font) font, const wchar_t * text, float width, float height, float char_space, float word_space) |
| void | **[PDF_PageContent_drawTextW](Files/UWPPDF_8h.md#function-pdf-pagecontent-drawtextw)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, const wchar_t * text) |
| int | **[PDF_PageContent_drawText2W](Files/UWPPDF_8h.md#function-pdf-pagecontent-drawtext2w)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, const wchar_t * text, int align, float width) |
| int | **[PDF_PageContent_drawText3W](Files/UWPPDF_8h.md#function-pdf-pagecontent-drawtext3w)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, const wchar_t * text, int align, float width, int max_lines) |
| void | **[PDF_PageContent_strokePath](Files/UWPPDF_8h.md#function-pdf-pagecontent-strokepath)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path) |
| void | **[PDF_PageContent_fillPath](Files/UWPPDF_8h.md#function-pdf-pagecontent-fillpath)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path, bool winding) |
| void | **[PDF_PageContent_clipPath](Files/UWPPDF_8h.md#function-pdf-pagecontent-clippath)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, [PDF_PATH](Files/UWPCom_8h.md#typedef-pdf-path) path, bool winding) |
| void | **[PDF_PageContent_setFillColor](Files/UWPPDF_8h.md#function-pdf-pagecontent-setfillcolor)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, int color) |
| void | **[PDF_PageContent_setStrokeColor](Files/UWPPDF_8h.md#function-pdf-pagecontent-setstrokecolor)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, int color) |
| void | **[PDF_PageContent_setStrokeCap](Files/UWPPDF_8h.md#function-pdf-pagecontent-setstrokecap)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, int cap) |
| void | **[PDF_PageContent_setStrokeJoin](Files/UWPPDF_8h.md#function-pdf-pagecontent-setstrokejoin)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, int join) |
| void | **[PDF_PageContent_setStrokeWidth](Files/UWPPDF_8h.md#function-pdf-pagecontent-setstrokewidth)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, float w) |
| void | **[PDF_PageContent_setStrokeMiter](Files/UWPPDF_8h.md#function-pdf-pagecontent-setstrokemiter)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, float miter) |
| void | **[PDF_PageContent_setStrokeDash](Files/UWPPDF_8h.md#function-pdf-pagecontent-setstrokedash)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, const float * dash, int dash_cnt, float phase) |
| void | **[PDF_PageContent_textSetCharSpace](Files/UWPPDF_8h.md#function-pdf-pagecontent-textsetcharspace)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, float space) |
| void | **[PDF_PageContent_textSetWordSpace](Files/UWPPDF_8h.md#function-pdf-pagecontent-textsetwordspace)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, float space) |
| void | **[PDF_PageContent_textSetLeading](Files/UWPPDF_8h.md#function-pdf-pagecontent-textsetleading)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, float leading) |
| void | **[PDF_PageContent_textSetRise](Files/UWPPDF_8h.md#function-pdf-pagecontent-textsetrise)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, float rise) |
| void | **[PDF_PageContent_textSetHScale](Files/UWPPDF_8h.md#function-pdf-pagecontent-textsethscale)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, int scale) |
| void | **[PDF_PageContent_textNextLine](Files/UWPPDF_8h.md#function-pdf-pagecontent-textnextline)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content) |
| void | **[PDF_PageContent_textMove](Files/UWPPDF_8h.md#function-pdf-pagecontent-textmove)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, float x, float y) |
| void | **[PDF_PageContent_textSetFont](Files/UWPPDF_8h.md#function-pdf-pagecontent-textsetfont)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, [PDF_PAGE_FONT](Files/UWPPDF_8h.md#typedef-pdf-page-font) font, float size) |
| void | **[PDF_PageContent_textSetRenderMode](Files/UWPPDF_8h.md#function-pdf-pagecontent-textsetrendermode)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, int mode) |
| void | **[PDF_PageContent_destroy](Files/UWPPDF_8h.md#function-pdf-pagecontent-destroy)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content) |
| void | **[PDF_PageContent_tagBlockStart](Files/UWPPDF_8h.md#function-pdf-pagecontent-tagblockstart)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, [PDF_TAG](Files/UWPPDF_8h.md#typedef-pdf-tag) block) |
| void | **[PDF_PageContent_tagBlockEnd](Files/UWPPDF_8h.md#function-pdf-pagecontent-tagblockend)**([PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content) |
| [PDF_TAG](Files/UWPPDF_8h.md#typedef-pdf-tag) | **[PDF_Page_newTagBlock](Files/UWPPDF_8h.md#function-pdf-page-newtagblock)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_TAG](Files/UWPPDF_8h.md#typedef-pdf-tag) parent, String^ tag) |
| [PDF_PAGE_FONT](Files/UWPPDF_8h.md#typedef-pdf-page-font) | **[PDF_Page_addResFont](Files/UWPPDF_8h.md#function-pdf-page-addresfont)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_DOC_FONT](Files/UWPPDF_8h.md#typedef-pdf-doc-font) font) |
| [PDF_PAGE_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-page-image) | **[PDF_Page_addResImage](Files/UWPPDF_8h.md#function-pdf-page-addresimage)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_DOC_IMAGE](Files/UWPPDF_8h.md#typedef-pdf-doc-image) image) |
| [PDF_PAGE_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-page-gstate) | **[PDF_Page_addResGState](Files/UWPPDF_8h.md#function-pdf-page-addresgstate)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_DOC_GSTATE](Files/UWPPDF_8h.md#typedef-pdf-doc-gstate) gstate) |
| [PDF_PAGE_FORM](Files/UWPPDF_8h.md#typedef-pdf-page-form) | **[PDF_Page_addResForm](Files/UWPPDF_8h.md#function-pdf-page-addresform)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_DOC_FORM](Files/UWPPDF_8h.md#typedef-pdf-doc-form) form) |
| bool | **[PDF_Page_flate](Files/UWPPDF_8h.md#function-pdf-page-flate)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| bool | **[PDF_Page_flateAnnot](Files/UWPPDF_8h.md#function-pdf-page-flateannot)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| bool | **[PDF_Page_addContent](Files/UWPPDF_8h.md#function-pdf-page-addcontent)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_PAGECONTENT](Files/UWPPDF_8h.md#typedef-pdf-pagecontent) content, bool flush) |
| void | **[PDF_EditNode_destroy](Files/UWPPDF_8h.md#function-pdf-editnode-destroy)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode) |
| void | **[PDF_EditNode_delete](Files/UWPPDF_8h.md#function-pdf-editnode-delete)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode) |
| int | **[PDF_EditNode_getType](Files/UWPPDF_8h.md#function-pdf-editnode-gettype)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode) |
| void | **[PDF_EditNode_updateRect](Files/UWPPDF_8h.md#function-pdf-editnode-updaterect)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode) |
| bool | **[PDF_EditNode_getRect](Files/UWPPDF_8h.md#function-pdf-editnode-getrect)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, [PDF_RECT](Classes/structPDF__RECT.md) * ret) |
| void | **[PDF_EditNode_setRect](Files/UWPPDF_8h.md#function-pdf-editnode-setrect)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, const [PDF_RECT](Classes/structPDF__RECT.md) * rect) |
| long long | **[PDF_EditNode_getCharPos](Files/UWPPDF_8h.md#function-pdf-editnode-getcharpos)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, float pdfx, float pdfy) |
| long long | **[PDF_EditNode_getCharPrev](Files/UWPPDF_8h.md#function-pdf-editnode-getcharprev)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, long long pos) |
| long long | **[PDF_EditNode_getCharNext](Files/UWPPDF_8h.md#function-pdf-editnode-getcharnext)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, long long pos) |
| long long | **[PDF_EditNode_getCharPrevLine](Files/UWPPDF_8h.md#function-pdf-editnode-getcharprevline)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, float y, long long pos) |
| long long | **[PDF_EditNode_getCharNextLine](Files/UWPPDF_8h.md#function-pdf-editnode-getcharnextline)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, float y, long long pos) |
| long long | **[PDF_EditNode_getCharBegLine](Files/UWPPDF_8h.md#function-pdf-editnode-getcharbegline)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, long long pos) |
| long long | **[PDF_EditNode_getCharEndLine](Files/UWPPDF_8h.md#function-pdf-editnode-getcharendline)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, long long pos) |
| bool | **[PDF_EditNode_getCharRect](Files/UWPPDF_8h.md#function-pdf-editnode-getcharrect)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, long long pos, [PDF_RECT](Classes/structPDF__RECT.md) * ret) |
| void | **[PDF_EditNode_charDelete](Files/UWPPDF_8h.md#function-pdf-editnode-chardelete)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, long long start, long long end) |
| long long | **[PDF_EditNode_charInsert](Files/UWPPDF_8h.md#function-pdf-editnode-charinsert)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, long long pos, String ^ val) |
| String | **[PDF_EditNode_charGetString](Files/UWPPDF_8h.md#function-pdf-editnode-chargetstring)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, long long pos0, long long pos1) |
| void | **[PDF_EditNode_charReturn](Files/UWPPDF_8h.md#function-pdf-editnode-charreturn)**([PDF_EDITNODE](Files/UWPPDF_8h.md#typedef-pdf-editnode) enode, long long pos) |
| void | **[PDF_EditNode_setDefFont](Files/UWPPDF_8h.md#function-pdf-editnode-setdeffont)**(String^ fname) |
| void | **[PDF_EditNode_setDefCJKFont](Files/UWPPDF_8h.md#function-pdf-editnode-setdefcjkfont)**(String^ fname) |
| [PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) | **[PDF_Obj_create](Files/UWPPDF_8h.md#function-pdf-obj-create)**() |
| void | **[PDF_Obj_destroy](Files/UWPPDF_8h.md#function-pdf-obj-destroy)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| int | **[PDF_Obj_dictGetItemCount](Files/UWPPDF_8h.md#function-pdf-obj-dictgetitemcount)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| const char * | **[PDF_Obj_dictGetItemName](Files/UWPPDF_8h.md#function-pdf-obj-dictgetitemname)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, int index) |
| [PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) | **[PDF_Obj_dictGetItemByIndex](Files/UWPPDF_8h.md#function-pdf-obj-dictgetitembyindex)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, int index) |
| [PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) | **[PDF_Obj_dictGetItemByName](Files/UWPPDF_8h.md#function-pdf-obj-dictgetitembyname)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, const char * name) |
| void | **[PDF_Obj_dictSetItem](Files/UWPPDF_8h.md#function-pdf-obj-dictsetitem)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, const char * name) |
| void | **[PDF_Obj_dictRemoveItem](Files/UWPPDF_8h.md#function-pdf-obj-dictremoveitem)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, const char * name) |
| int | **[PDF_Obj_arrayGetItemCount](Files/UWPPDF_8h.md#function-pdf-obj-arraygetitemcount)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| [PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) | **[PDF_Obj_arrayGetItem](Files/UWPPDF_8h.md#function-pdf-obj-arraygetitem)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, int index) |
| void | **[PDF_Obj_arrayAppendItem](Files/UWPPDF_8h.md#function-pdf-obj-arrayappenditem)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| void | **[PDF_Obj_arrayInsertItem](Files/UWPPDF_8h.md#function-pdf-obj-arrayinsertitem)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, int index) |
| void | **[PDF_Obj_arrayRemoveItem](Files/UWPPDF_8h.md#function-pdf-obj-arrayremoveitem)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, int index) |
| void | **[PDF_Obj_arrayClear](Files/UWPPDF_8h.md#function-pdf-obj-arrayclear)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| bool | **[PDF_Obj_getBoolean](Files/UWPPDF_8h.md#function-pdf-obj-getboolean)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| void | **[PDF_Obj_setBoolean](Files/UWPPDF_8h.md#function-pdf-obj-setboolean)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, bool v) |
| int | **[PDF_Obj_getInt](Files/UWPPDF_8h.md#function-pdf-obj-getint)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| void | **[PDF_Obj_setInt](Files/UWPPDF_8h.md#function-pdf-obj-setint)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, int v) |
| float | **[PDF_Obj_getReal](Files/UWPPDF_8h.md#function-pdf-obj-getreal)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| void | **[PDF_Obj_setReal](Files/UWPPDF_8h.md#function-pdf-obj-setreal)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, float v) |
| const char * | **[PDF_Obj_getName](Files/UWPPDF_8h.md#function-pdf-obj-getname)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| void | **[PDF_Obj_setName](Files/UWPPDF_8h.md#function-pdf-obj-setname)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, const char * v) |
| const char * | **[PDF_Obj_getAsciiString](Files/UWPPDF_8h.md#function-pdf-obj-getasciistring)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| String | **[PDF_Obj_getTextString](Files/UWPPDF_8h.md#function-pdf-obj-gettextstring)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| unsigned char * | **[PDF_Obj_getHexString](Files/UWPPDF_8h.md#function-pdf-obj-gethexstring)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, int * len) |
| void | **[PDF_Obj_setAsciiString](Files/UWPPDF_8h.md#function-pdf-obj-setasciistring)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, const char * v) |
| void | **[PDF_Obj_setTextString](Files/UWPPDF_8h.md#function-pdf-obj-settextstring)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, const wchar_t * v) |
| void | **[PDF_Obj_setHexString](Files/UWPPDF_8h.md#function-pdf-obj-sethexstring)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, unsigned char * v, int len) |
| [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) | **[PDF_Obj_getReference](Files/UWPPDF_8h.md#function-pdf-obj-getreference)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| void | **[PDF_Obj_setReference](Files/UWPPDF_8h.md#function-pdf-obj-setreference)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand, [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) v) |
| int | **[PDF_Obj_getType](Files/UWPPDF_8h.md#function-pdf-obj-gettype)**([PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) hand) |
| [PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) | **[PDF_Document_advGetObj](Files/UWPPDF_8h.md#function-pdf-document-advgetobj)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) ref) |
| [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) | **[PDF_Document_advNewIndirectObj](Files/UWPPDF_8h.md#function-pdf-document-advnewindirectobj)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) | **[PDF_Document_advNewIndirectObjWithData](Files/UWPPDF_8h.md#function-pdf-document-advnewindirectobjwithdata)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, [PDF_OBJ](Files/UWPPDF_8h.md#typedef-pdf-obj) PDF_Obj_hand) |
| [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) | **[PDF_Document_advGetRef](Files/UWPPDF_8h.md#function-pdf-document-advgetref)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| void | **[PDF_Document_advReload](Files/UWPPDF_8h.md#function-pdf-document-advreload)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc) |
| [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) | **[PDF_Document_advNewFlateStream](Files/UWPPDF_8h.md#function-pdf-document-advnewflatestream)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const unsigned char * source, int len) |
| [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) | **[PDF_Document_advNewRawStream](Files/UWPPDF_8h.md#function-pdf-document-advnewrawstream)**([PDF_DOC](Files/UWPCom_8h.md#typedef-pdf-doc) doc, const unsigned char * source, int len) |
| [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) | **[PDF_Page_advGetAnnotRef](Files/UWPPDF_8h.md#function-pdf-page-advgetannotref)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| [PDF_OBJ_REF](Files/UWPPDF_8h.md#typedef-pdf-obj-ref) | **[PDF_Page_advGetRef](Files/UWPPDF_8h.md#function-pdf-page-advgetref)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |
| void | **[PDF_Page_advReloadAnnot](Files/UWPPDF_8h.md#function-pdf-page-advreloadannot)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page, [PDF_ANNOT](Files/UWPPDF_8h.md#typedef-pdf-annot) annot) |
| void | **[PDF_Page_advReload](Files/UWPPDF_8h.md#function-pdf-page-advreload)**([PDF_PAGE](Files/UWPPDF_8h.md#typedef-pdf-page) page) |

## Types Documentation

### typedef PDF_OUTLINE

```cpp
typedef struct _PDF_OUTLINE* PDF_OUTLINE;
```


### typedef PDF_PAGE

```cpp
typedef struct _PDF_PAGE* PDF_PAGE;
```


### typedef PDF_FINDER

```cpp
typedef struct _PDF_FINDER* PDF_FINDER;
```


### typedef PDF_ANNOT

```cpp
typedef struct _PDF_ANNOT* PDF_ANNOT;
```


### typedef PDF_IMPORTCTX

```cpp
typedef struct _PDF_IMPORTCTX* PDF_IMPORTCTX;
```


### typedef PDF_PAGECONTENT

```cpp
typedef struct _PDF_PAGECONTENT* PDF_PAGECONTENT;
```


### typedef PDF_DOC_FONT

```cpp
typedef struct _PDF_DOC_FONT* PDF_DOC_FONT;
```


### typedef PDF_PAGE_FONT

```cpp
typedef struct _PDF_PAGE_FONT* PDF_PAGE_FONT;
```


### typedef PDF_DOC_GSTATE

```cpp
typedef struct _PDF_DOC_GSTATE* PDF_DOC_GSTATE;
```


### typedef PDF_PAGE_GSTATE

```cpp
typedef struct _PDF_PAGE_GSTATE* PDF_PAGE_GSTATE;
```


### typedef PDF_DOC_IMAGE

```cpp
typedef struct _PDF_DOC_IMAGE* PDF_DOC_IMAGE;
```


### typedef PDF_PAGE_IMAGE

```cpp
typedef struct _PDF_PAGE_IMAGE* PDF_PAGE_IMAGE;
```


### typedef PDF_DOC_FORM

```cpp
typedef struct _PDF_DOC_FORM* PDF_DOC_FORM;
```


### typedef PDF_PAGE_FORM

```cpp
typedef struct _PDF_PAGE_FORM* PDF_PAGE_FORM;
```


### typedef PDF_OBJ

```cpp
typedef struct _PDF_OBJ* PDF_OBJ;
```


### typedef PDF_OBJ_REF

```cpp
typedef unsigned long long PDF_OBJ_REF;
```


### typedef PDF_HTML_EXPORTER

```cpp
typedef struct _PDF_HTML_EXPORTER* PDF_HTML_EXPORTER;
```


### typedef PDF_SIGN

```cpp
typedef struct _PDF_SIGN* PDF_SIGN;
```


### typedef PDF_TAG

```cpp
typedef struct _PDF_TAG* PDF_TAG;
```


### typedef PDF_EDITNODE

```cpp
typedef struct _PDF_EDITNODE_* PDF_EDITNODE;
```



## Functions Documentation

### function PDF_Document_setOpenFlag

```cpp
void PDF_Document_setOpenFlag(
    int flag
)
```


### function PDF_Document_openPath

```cpp
PDF_DOC PDF_Document_openPath(
    const char * path,
    const char * password,
    PDF_ERR * err
)
```


### function PDF_Document_openPathW

```cpp
PDF_DOC PDF_Document_openPathW(
    const wchar_t * path,
    const char * password,
    PDF_ERR * err
)
```


### function PDF_Document_open

```cpp
PDF_DOC PDF_Document_open(
    IRandomAccessStream ^ stream,
    const char * password,
    PDF_ERR * err
)
```


### function PDF_Document_openStream

```cpp
PDF_DOC PDF_Document_openStream(
    IPDFStream * stream,
    const char * password,
    PDF_ERR * err
)
```


### function PDF_Document_create

```cpp
PDF_DOC PDF_Document_create(
    IRandomAccessStream ^ stream,
    PDF_ERR * err
)
```


### function PDF_Document_createForStream

```cpp
PDF_DOC PDF_Document_createForStream(
    IPDFStream * stream,
    PDF_ERR * err
)
```


### function PDF_Document_createForPath

```cpp
PDF_DOC PDF_Document_createForPath(
    const char * path,
    PDF_ERR * err
)
```


### function PDF_Document_setCache

```cpp
bool PDF_Document_setCache(
    PDF_DOC doc,
    const char * path
)
```


### function PDF_Document_getXMP

```cpp
String PDF_Document_getXMP(
    PDF_DOC doc
)
```


### function PDF_Document_setXMP

```cpp
bool PDF_Document_setXMP(
    PDF_DOC doc,
    String^ xmp
)
```


### function PDF_Document_runJS

```cpp
bool PDF_Document_runJS(
    PDF_DOC doc,
    const char * js,
    IPDFJSDelegate * del
)
```


### function PDF_Document_htmExpStart

```cpp
PDF_HTML_EXPORTER PDF_Document_htmExpStart(
    PDF_DOC doc,
    String^ path
)
```


### function PDF_Document_htmExpPage

```cpp
bool PDF_Document_htmExpPage(
    PDF_DOC doc,
    PDF_HTML_EXPORTER exp,
    int pageno
)
```


### function PDF_Document_htmExpEnd

```cpp
void PDF_Document_htmExpEnd(
    PDF_DOC doc,
    PDF_HTML_EXPORTER exp
)
```


### function PDF_Document_htmExpBinEnd

```cpp
void PDF_Document_htmExpBinEnd(
    PDF_DOC doc,
    PDF_HTML_EXPORTER exp
)
```


### function PDF_Document_getPermission

```cpp
int PDF_Document_getPermission(
    PDF_DOC doc
)
```


### function PDF_Document_getPerm

```cpp
int PDF_Document_getPerm(
    PDF_DOC doc
)
```


### function PDF_Document_getEFCount

```cpp
int PDF_Document_getEFCount(
    PDF_DOC doc
)
```


### function PDF_Document_getEFName

```cpp
String PDF_Document_getEFName(
    PDF_DOC doc,
    int index
)
```


### function PDF_Document_getEFDesc

```cpp
String PDF_Document_getEFDesc(
    PDF_DOC doc,
    int index
)
```


### function PDF_Document_getEFData

```cpp
bool PDF_Document_getEFData(
    PDF_DOC doc,
    int index,
    String^ path
)
```


### function PDF_Document_delEF

```cpp
bool PDF_Document_delEF(
    PDF_DOC doc,
    int index
)
```


### function PDF_Document_newEF

```cpp
bool PDF_Document_newEF(
    PDF_DOC doc,
    String^ path
)
```


### function PDF_Document_getJSCount

```cpp
int PDF_Document_getJSCount(
    PDF_DOC doc
)
```


### function PDF_Document_getJSName

```cpp
String PDF_Document_getJSName(
    PDF_DOC doc,
    int index
)
```


### function PDF_Document_getJS

```cpp
String PDF_Document_getJS(
    PDF_DOC doc,
    int index
)
```


### function PDF_Document_exportForm

```cpp
bool PDF_Document_exportForm(
    PDF_DOC doc,
    char * str,
    int len
)
```


### function PDF_Document_exportXFDF

```cpp
String PDF_Document_exportXFDF(
    PDF_DOC doc,
    String^ href
)
```


### function PDF_Document_importXFDF

```cpp
bool PDF_Document_importXFDF(
    PDF_DOC doc,
    String^ xfdf
)
```


### function PDF_Document_canSave

```cpp
bool PDF_Document_canSave(
    PDF_DOC doc
)
```


### function PDF_Document_newTagGroup

```cpp
PDF_TAG PDF_Document_newTagGroup(
    PDF_DOC doc,
    PDF_TAG parent,
    String^ tag
)
```


### function PDF_Document_getLinearizedStatus

```cpp
int PDF_Document_getLinearizedStatus(
    PDF_DOC doc
)
```


### function PDF_Document_getOutlineLabel

```cpp
String PDF_Document_getOutlineLabel(
    PDF_DOC doc,
    PDF_OUTLINE outlinenode
)
```


### function PDF_Document_getOutlineDest

```cpp
int PDF_Document_getOutlineDest(
    PDF_DOC doc,
    PDF_OUTLINE outlinenode
)
```


### function PDF_Document_getOutlineDest2

```cpp
void PDF_Document_getOutlineDest2(
    PDF_DOC doc,
    PDF_OUTLINE outlinenode,
    int * vals
)
```


### function PDF_Document_getOutlineFileLink

```cpp
String PDF_Document_getOutlineFileLink(
    PDF_DOC doc,
    PDF_OUTLINE outlinenode
)
```


### function PDF_Document_getOutlineChild

```cpp
PDF_OUTLINE PDF_Document_getOutlineChild(
    PDF_DOC doc,
    PDF_OUTLINE outlinenode
)
```


### function PDF_Document_getOutlineNext

```cpp
PDF_OUTLINE PDF_Document_getOutlineNext(
    PDF_DOC doc,
    PDF_OUTLINE outlinenode
)
```


### function PDF_Document_addOutlineChild

```cpp
bool PDF_Document_addOutlineChild(
    PDF_DOC doc,
    PDF_OUTLINE outlinenode,
    const wchar_t * label,
    int pageno,
    float top
)
```


### function PDF_Document_addOutlineNext

```cpp
bool PDF_Document_addOutlineNext(
    PDF_DOC doc,
    PDF_OUTLINE outlinenode,
    const wchar_t * label,
    int pageno,
    float top
)
```


### function PDF_Document_removeOutline

```cpp
bool PDF_Document_removeOutline(
    PDF_DOC doc,
    PDF_OUTLINE outlinenode
)
```


### function PDF_Document_getMeta

```cpp
String PDF_Document_getMeta(
    PDF_DOC doc,
    const char * tag
)
```


### function PDF_Document_setMeta

```cpp
bool PDF_Document_setMeta(
    PDF_DOC doc,
    const char * tag,
    const wchar_t * meta
)
```


### function PDF_Document_getPagesMaxSize

```cpp
PDF_POINT PDF_Document_getPagesMaxSize(
    PDF_DOC doc
)
```


### function PDF_Document_getPageWidth

```cpp
float PDF_Document_getPageWidth(
    PDF_DOC doc,
    int pageno
)
```


### function PDF_Document_getPageHeight

```cpp
float PDF_Document_getPageHeight(
    PDF_DOC doc,
    int pageno
)
```


### function PDF_Document_getPageCount

```cpp
int PDF_Document_getPageCount(
    PDF_DOC doc
)
```


### function PDF_Document_getPageLabel

```cpp
bool PDF_Document_getPageLabel(
    PDF_DOC doc,
    int pageno,
    wchar_t * wtxt,
    int wlen
)
```


### function PDF_Document_setPageRotate

```cpp
bool PDF_Document_setPageRotate(
    PDF_DOC doc,
    int pageno,
    int degree
)
```


### function PDF_Document_changePageRect

```cpp
bool PDF_Document_changePageRect(
    PDF_DOC doc,
    int pageno,
    float dl,
    float dt,
    float dr,
    float db
)
```


### function PDF_Document_save

```cpp
bool PDF_Document_save(
    PDF_DOC doc
)
```


### function PDF_Document_saveAs

```cpp
bool PDF_Document_saveAs(
    PDF_DOC doc,
    const char * dst
)
```


### function PDF_Document_saveAsW

```cpp
bool PDF_Document_saveAsW(
    PDF_DOC doc,
    const wchar_t * dst
)
```


### function PDF_Document_optimizeAsW

```cpp
bool PDF_Document_optimizeAsW(
    PDF_DOC doc,
    const wchar_t * dst,
    const unsigned char * opts,
    float img_dpi
)
```


### function PDF_Document_encryptAsW

```cpp
bool PDF_Document_encryptAsW(
    PDF_DOC doc,
    const wchar_t * dst,
    const wchar_t * upswd,
    const wchar_t * opswd,
    int perm,
    int method,
    const BYTE * id
)
```


### function PDF_Document_isEncrypted

```cpp
bool PDF_Document_isEncrypted(
    PDF_DOC doc
)
```


### function PDF_Document_verifySign

```cpp
int PDF_Document_verifySign(
    PDF_DOC doc,
    PDF_SIGN sign
)
```


### function PDF_Document_close

```cpp
void PDF_Document_close(
    PDF_DOC doc
)
```


### function PDF_Document_getPage

```cpp
PDF_PAGE PDF_Document_getPage(
    PDF_DOC doc,
    int pageno
)
```


### function PDF_Document_newFontCID

```cpp
PDF_DOC_FONT PDF_Document_newFontCID(
    PDF_DOC doc,
    const char * name,
    int style
)
```


### function PDF_Document_getFontAscent

```cpp
float PDF_Document_getFontAscent(
    PDF_DOC doc,
    PDF_DOC_FONT font
)
```


### function PDF_Document_getFontDescent

```cpp
float PDF_Document_getFontDescent(
    PDF_DOC doc,
    PDF_DOC_FONT font
)
```


### function PDF_Document_newGState

```cpp
PDF_DOC_GSTATE PDF_Document_newGState(
    PDF_DOC doc
)
```


### function PDF_Document_setGStateStrokeAlpha

```cpp
bool PDF_Document_setGStateStrokeAlpha(
    PDF_DOC doc,
    PDF_DOC_GSTATE state,
    int alpha
)
```


### function PDF_Document_setGStateFillAlpha

```cpp
bool PDF_Document_setGStateFillAlpha(
    PDF_DOC doc,
    PDF_DOC_GSTATE state,
    int alpha
)
```


### function PDF_Document_setGStateStrokeDash

```cpp
bool PDF_Document_setGStateStrokeDash(
    PDF_DOC doc,
    PDF_DOC_GSTATE state,
    const float * dash,
    int dash_cnt,
    float phase
)
```


### function PDF_Document_setGStateBlendMode

```cpp
bool PDF_Document_setGStateBlendMode(
    PDF_DOC doc,
    PDF_DOC_GSTATE state,
    int bmode
)
```


### function PDF_Document_newForm

```cpp
PDF_DOC_FORM PDF_Document_newForm(
    PDF_DOC doc
)
```


### function PDF_Document_addFormResFont

```cpp
PDF_PAGE_FONT PDF_Document_addFormResFont(
    PDF_DOC doc,
    PDF_DOC_FORM form,
    PDF_DOC_FONT font
)
```


### function PDF_Document_addFormResImage

```cpp
PDF_PAGE_IMAGE PDF_Document_addFormResImage(
    PDF_DOC doc,
    PDF_DOC_FORM form,
    PDF_DOC_IMAGE image
)
```


### function PDF_Document_addFormResGState

```cpp
PDF_PAGE_GSTATE PDF_Document_addFormResGState(
    PDF_DOC doc,
    PDF_DOC_FORM form,
    PDF_DOC_GSTATE gstate
)
```


### function PDF_Document_addFormResForm

```cpp
PDF_PAGE_FORM PDF_Document_addFormResForm(
    PDF_DOC doc,
    PDF_DOC_FORM form,
    PDF_DOC_FORM sub
)
```


### function PDF_Document_setFormContent

```cpp
void PDF_Document_setFormContent(
    PDF_DOC doc,
    PDF_DOC_FORM form,
    float x,
    float y,
    float w,
    float h,
    PDF_PAGECONTENT content
)
```


### function PDF_Document_setFormTransparency

```cpp
void PDF_Document_setFormTransparency(
    PDF_DOC doc,
    PDF_DOC_FORM form,
    bool isolate,
    bool knockout
)
```


### function PDF_Document_freeForm

```cpp
void PDF_Document_freeForm(
    PDF_DOC doc,
    PDF_DOC_FORM form
)
```


### function PDF_Document_setGenPDFA

```cpp
void PDF_Document_setGenPDFA(
    PDF_DOC doc,
    bool gen
)
```


### function PDF_Document_newPage

```cpp
PDF_PAGE PDF_Document_newPage(
    PDF_DOC doc,
    int pageno,
    float w,
    float h
)
```


### function PDF_Document_removePage

```cpp
bool PDF_Document_removePage(
    PDF_DOC doc,
    int pageno
)
```


### function PDF_Document_importStart

```cpp
PDF_IMPORTCTX PDF_Document_importStart(
    PDF_DOC doc,
    PDF_DOC doc_src
)
```


### function PDF_Document_importPage

```cpp
bool PDF_Document_importPage(
    PDF_DOC doc,
    PDF_IMPORTCTX ctx,
    int srcno,
    int dstno
)
```


### function PDF_Document_importPage2Page

```cpp
bool PDF_Document_importPage2Page(
    PDF_DOC doc,
    PDF_IMPORTCTX ctx,
    int srcno,
    int dstno,
    const PDF_RECT * rect
)
```


### function PDF_Document_importEnd

```cpp
void PDF_Document_importEnd(
    PDF_DOC doc,
    PDF_IMPORTCTX ctx
)
```


### function PDF_Document_movePage

```cpp
bool PDF_Document_movePage(
    PDF_DOC doc,
    int pageno1,
    int pageno2
)
```


### function PDF_Document_newImage

```cpp
PDF_DOC_IMAGE PDF_Document_newImage(
    PDF_DOC doc,
    WriteableBitmap ^ bitmap,
    bool has_alpha,
    bool interpolate
)
```


### function PDF_Document_newImage2

```cpp
PDF_DOC_IMAGE PDF_Document_newImage2(
    PDF_DOC doc,
    SoftwareBitmap^ bitmap,
    bool has_alpha,
    bool interpolate
)
```


### function PDF_Document_newImageMatte

```cpp
PDF_DOC_IMAGE PDF_Document_newImageMatte(
    PDF_DOC doc,
    WriteableBitmap^ bitmap,
    unsigned int matte,
    bool interpolate
)
```


### function PDF_Document_newImage2Matte

```cpp
PDF_DOC_IMAGE PDF_Document_newImage2Matte(
    PDF_DOC doc,
    SoftwareBitmap^ bitmap,
    unsigned int matte,
    bool interpolate
)
```


### function PDF_Document_newImageJPEG

```cpp
PDF_DOC_IMAGE PDF_Document_newImageJPEG(
    PDF_DOC doc,
    const char * path,
    bool interpolate
)
```


### function PDF_Document_newImageJPX

```cpp
PDF_DOC_IMAGE PDF_Document_newImageJPX(
    PDF_DOC doc,
    const char * path,
    bool interpolate
)
```


### function PDF_Sign_getIssue

```cpp
String PDF_Sign_getIssue(
    PDF_SIGN sign
)
```


### function PDF_Sign_getSubject

```cpp
String PDF_Sign_getSubject(
    PDF_SIGN sign
)
```


### function PDF_Sign_getVersion

```cpp
long PDF_Sign_getVersion(
    PDF_SIGN sign
)
```


### function PDF_Sign_getName

```cpp
String PDF_Sign_getName(
    PDF_SIGN sign
)
```


### function PDF_Sign_getLocation

```cpp
String PDF_Sign_getLocation(
    PDF_SIGN sign
)
```


### function PDF_Sign_getReason

```cpp
String PDF_Sign_getReason(
    PDF_SIGN sign
)
```


### function PDF_Sign_getContact

```cpp
String PDF_Sign_getContact(
    PDF_SIGN sign
)
```


### function PDF_Sign_getModDT

```cpp
String PDF_Sign_getModDT(
    PDF_SIGN sign
)
```


### function PDF_Sign_getContent

```cpp
Array< BYTE > PDF_Sign_getContent(
    PDF_SIGN sign
)
```


### function PDF_Page_sign

```cpp
int PDF_Page_sign(
    PDF_PAGE page,
    PDF_DOC_FORM appearence,
    const PDF_RECT * box,
    const char * cert_file,
    const char * pswd,
    const char * name,
    const char * reason,
    const char * location,
    const char * contact
)
```


### function PDF_Page_getCropBox

```cpp
bool PDF_Page_getCropBox(
    PDF_PAGE page,
    PDF_RECT * box
)
```


### function PDF_Page_getMediaBox

```cpp
bool PDF_Page_getMediaBox(
    PDF_PAGE page,
    PDF_RECT * box
)
```


### function PDF_Page_close

```cpp
void PDF_Page_close(
    PDF_PAGE page
)
```


### function PDF_Page_reflowStart

```cpp
float PDF_Page_reflowStart(
    PDF_PAGE page,
    float width,
    float ratio,
    bool reflow_images
)
```


### function PDF_Page_reflow

```cpp
bool PDF_Page_reflow(
    PDF_PAGE page,
    PDF_DIB dib,
    float orgx,
    float orgy
)
```


### function PDF_Page_reflowGetParaCount

```cpp
int PDF_Page_reflowGetParaCount(
    PDF_PAGE page
)
```


### function PDF_Page_reflowGetCharCount

```cpp
int PDF_Page_reflowGetCharCount(
    long page,
    int iparagraph
)
```


### function PDF_Page_reflowGetCharWidth

```cpp
float PDF_Page_reflowGetCharWidth(
    PDF_PAGE page,
    int iparagraph,
    int ichar
)
```


### function PDF_Page_reflowGetCharHeight

```cpp
float PDF_Page_reflowGetCharHeight(
    PDF_PAGE page,
    int iparagraph,
    int ichar
)
```


### function PDF_Page_reflowGetCharColor

```cpp
int PDF_Page_reflowGetCharColor(
    PDF_PAGE page,
    int iparagraph,
    int ichar
)
```


### function PDF_Page_reflowGetCharUnicode

```cpp
int PDF_Page_reflowGetCharUnicode(
    PDF_PAGE page,
    int iparagraph,
    int ichar
)
```


### function PDF_Page_reflowGetCharRect

```cpp
PDF_RECT PDF_Page_reflowGetCharRect(
    PDF_PAGE page,
    int iparagraph,
    int ichar,
    int orgx,
    int orgy
)
```


### function PDF_Page_reflowGetText

```cpp
String PDF_Page_reflowGetText(
    PDF_PAGE page,
    int iparagraph1,
    int ichar1,
    int iparagraph2,
    int ichar2
)
```


### function PDF_Page_reflowToBmp

```cpp
bool PDF_Page_reflowToBmp(
    PDF_PAGE page,
    PDF_BMP bitmap,
    float orgx,
    float orgy
)
```


### function PDF_Page_getPGEditorNodeCount

```cpp
int PDF_Page_getPGEditorNodeCount(
    PDF_PAGE page
)
```


### function PDF_Page_setPGEditorModified

```cpp
void PDF_Page_setPGEditorModified(
    PDF_PAGE page,
    bool modified
)
```


### function PDF_Page_getPGEditorNode1

```cpp
PDF_EDITNODE PDF_Page_getPGEditorNode1(
    PDF_PAGE page,
    int idx
)
```


### function PDF_Page_getPGEditorNode2

```cpp
PDF_EDITNODE PDF_Page_getPGEditorNode2(
    PDF_PAGE page,
    float pdfx,
    float pdfy
)
```


### function PDF_Page_renderWithPGEditor

```cpp
bool PDF_Page_renderWithPGEditor(
    PDF_PAGE page,
    PDF_DIB dib,
    PDF_MATRIX matrix,
    bool show_annots,
    int quality
)
```


### function PDF_Page_updateWithPGEditor

```cpp
bool PDF_Page_updateWithPGEditor(
    PDF_PAGE page
)
```


### function PDF_Page_cancelWithPGEditor

```cpp
bool PDF_Page_cancelWithPGEditor(
    PDF_PAGE page
)
```


### function PDF_Page_renderPrepare

```cpp
void PDF_Page_renderPrepare(
    PDF_PAGE page,
    PDF_DIB dib
)
```


### function PDF_Page_render

```cpp
bool PDF_Page_render(
    PDF_PAGE page,
    PDF_DIB dib,
    PDF_MATRIX matrix,
    bool show_annots,
    PDF_RENDER_MODE mode
)
```


### function PDF_Page_renderToBmp

```cpp
bool PDF_Page_renderToBmp(
    PDF_PAGE page,
    PDF_BMP bitmap,
    PDF_MATRIX matrix,
    bool show_annots,
    PDF_RENDER_MODE mode
)
```


### function PDF_Page_renderAnnotToBmp

```cpp
bool PDF_Page_renderAnnotToBmp(
    PDF_PAGE page,
    PDF_ANNOT annot,
    PDF_BMP bitmap
)
```


### function PDF_Page_renderCancel

```cpp
void PDF_Page_renderCancel(
    PDF_PAGE page
)
```


### function PDF_Page_renderIsFinished

```cpp
bool PDF_Page_renderIsFinished(
    PDF_PAGE page
)
```


### function PDF_Page_objsStart

```cpp
void PDF_Page_objsStart(
    PDF_PAGE page
)
```


### function PDF_Page_objsGetCharIndex

```cpp
int PDF_Page_objsGetCharIndex(
    PDF_PAGE page,
    float x,
    float y
)
```


### function PDF_Page_objsGetCharCount

```cpp
int PDF_Page_objsGetCharCount(
    PDF_PAGE page
)
```


### function PDF_Page_objsGetString

```cpp
int PDF_Page_objsGetString(
    PDF_PAGE page,
    int from,
    int to,
    char * buf,
    int len
)
```


### function PDF_Page_objsGetStringW

```cpp
int PDF_Page_objsGetStringW(
    PDF_PAGE page,
    int from,
    int to,
    wchar_t * buf,
    int len
)
```


### function PDF_Page_objsGetCharRect

```cpp
void PDF_Page_objsGetCharRect(
    PDF_PAGE page,
    int index,
    PDF_RECT * rect
)
```


### function PDF_Page_objsGetCharFontName

```cpp
const char * PDF_Page_objsGetCharFontName(
    PDF_PAGE page,
    int index
)
```


### function PDF_Page_objsAlignWord

```cpp
int PDF_Page_objsAlignWord(
    PDF_PAGE page,
    int from,
    int dir
)
```


### function PDF_Page_objsGetImageInfo

```cpp
bool PDF_Page_objsGetImageInfo(
    PDF_PAGE page,
    int index,
    int * info
)
```


### function PDF_Page_objsSetImageJPEG

```cpp
bool PDF_Page_objsSetImageJPEG(
    PDF_PAGE page,
    int index,
    String^ path,
    bool interpolate
)
```


### function PDF_Page_objsSetImageJPX

```cpp
bool PDF_Page_objsSetImageJPX(
    PDF_PAGE page,
    int index,
    String^ path,
    bool interpolate
)
```


### function PDF_Page_objsSetImageJPEGByMem

```cpp
bool PDF_Page_objsSetImageJPEGByMem(
    PDF_PAGE page,
    int index,
    const unsigned char * data,
    int len,
    bool interpolate
)
```


### function PDF_Page_objsRemove

```cpp
bool PDF_Page_objsRemove(
    PDF_PAGE page,
    const int * ranges,
    int ranges_cnt,
    bool reload
)
```


### function PDF_Page_findOpenW

```cpp
PDF_FINDER PDF_Page_findOpenW(
    PDF_PAGE page,
    const wchar_t * str,
    bool match_case,
    bool whole_word
)
```


### function PDF_Page_findOpen2W

```cpp
PDF_FINDER PDF_Page_findOpen2W(
    PDF_PAGE page,
    const wchar_t * str,
    bool match_case,
    bool whole_word,
    bool skip_blanks
)
```


### function PDF_Page_findGetCount

```cpp
int PDF_Page_findGetCount(
    PDF_FINDER finder
)
```


### function PDF_Page_findGetFirstChar

```cpp
int PDF_Page_findGetFirstChar(
    PDF_FINDER finder,
    int index
)
```


### function PDF_Page_findGetEndChar

```cpp
int PDF_Page_findGetEndChar(
    PDF_FINDER finder,
    int index
)
```


### function PDF_Page_findClose

```cpp
void PDF_Page_findClose(
    PDF_FINDER finder
)
```


### function PDF_Page_getRotate

```cpp
int PDF_Page_getRotate(
    PDF_PAGE page
)
```


### function PDF_Page_getAnnotCount

```cpp
int PDF_Page_getAnnotCount(
    PDF_PAGE page
)
```


### function PDF_Page_getAnnot

```cpp
PDF_ANNOT PDF_Page_getAnnot(
    PDF_PAGE page,
    int index
)
```


### function PDF_Page_getAnnotFromPoint

```cpp
PDF_ANNOT PDF_Page_getAnnotFromPoint(
    PDF_PAGE page,
    float x,
    float y
)
```


### function PDF_Page_getAnnotSignStatus

```cpp
int PDF_Page_getAnnotSignStatus(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotSign

```cpp
PDF_SIGN PDF_Page_getAnnotSign(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotSignLock

```cpp
PDF_OBJ PDF_Page_getAnnotSignLock(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotSignLock

```cpp
bool PDF_Page_setAnnotSignLock(
    PDF_PAGE page,
    PDF_ANNOT annot,
    PDF_OBJ obj
)
```


### function PDF_Page_isAnnotLocked

```cpp
bool PDF_Page_isAnnotLocked(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotLock

```cpp
void PDF_Page_setAnnotLock(
    PDF_PAGE page,
    PDF_ANNOT annot,
    bool lock
)
```


### function PDF_Page_isAnnotLockedContent

```cpp
bool PDF_Page_isAnnotLockedContent(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_isAnnotHide

```cpp
bool PDF_Page_isAnnotHide(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotHide

```cpp
void PDF_Page_setAnnotHide(
    PDF_PAGE page,
    PDF_ANNOT annot,
    bool hide
)
```


### function PDF_Page_getAnnotType

```cpp
int PDF_Page_getAnnotType(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```

get annotation type. 

**Return**: type as these values:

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



 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method valid in professional or premium version 


### function PDF_Page_signAnnotField

```cpp
int PDF_Page_signAnnotField(
    PDF_PAGE page,
    PDF_ANNOT annot,
    PDF_DOC_FORM appearence,
    const char * cert_file,
    const char * pswd,
    const char * name,
    const char * reason,
    const char * location,
    const char * contact
)
```


### function PDF_Page_getAnnotFieldType

```cpp
int PDF_Page_getAnnotFieldType(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```

get annotation field type in acroForm. 

**Return**: type as these values:

 0: unknown

 1: button field

 2: text field

 3: choice field

 4: signature field



 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method valid in premium version 


### function PDF_Page_getAnnotFieldNameW

```cpp
int PDF_Page_getAnnotFieldNameW(
    PDF_PAGE page,
    PDF_ANNOT annot,
    wchar_t * buf,
    int len
)
```


### function PDF_Page_getAnnotFieldNameWithNOW

```cpp
int PDF_Page_getAnnotFieldNameWithNOW(
    PDF_PAGE page,
    PDF_ANNOT annot,
    wchar_t * buf,
    int len
)
```


### function PDF_Page_getAnnotFieldFullNameW

```cpp
int PDF_Page_getAnnotFieldFullNameW(
    PDF_PAGE page,
    PDF_ANNOT annot,
    wchar_t * buf,
    int len
)
```


### function PDF_Page_getAnnotFieldFullName2W

```cpp
int PDF_Page_getAnnotFieldFullName2W(
    PDF_PAGE page,
    PDF_ANNOT annot,
    wchar_t * buf,
    int len
)
```


### function PDF_Page_getAnnotFieldJS

```cpp
String PDF_Page_getAnnotFieldJS(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int idx
)
```


### function PDF_Page_isAnnotReadOnly

```cpp
bool PDF_Page_isAnnotReadOnly(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotReadOnly

```cpp
void PDF_Page_setAnnotReadOnly(
    PDF_PAGE page,
    PDF_ANNOT annot,
    bool lock
)
```


### function PDF_Page_getAnnotRect

```cpp
void PDF_Page_getAnnotRect(
    PDF_PAGE page,
    PDF_ANNOT annot,
    PDF_RECT * rect
)
```


### function PDF_Page_setAnnotRect

```cpp
void PDF_Page_setAnnotRect(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const PDF_RECT * rect
)
```


### function PDF_Page_getAnnotInkPath

```cpp
PDF_PATH PDF_Page_getAnnotInkPath(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotInkPath

```cpp
bool PDF_Page_setAnnotInkPath(
    PDF_PAGE page,
    PDF_ANNOT annot,
    PDF_PATH path
)
```


### function PDF_Page_getAnnotFillColor

```cpp
int PDF_Page_getAnnotFillColor(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotFillColor

```cpp
bool PDF_Page_setAnnotFillColor(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int color
)
```


### function PDF_Page_getAnnotStrokeColor

```cpp
int PDF_Page_getAnnotStrokeColor(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotStrokeColor

```cpp
bool PDF_Page_setAnnotStrokeColor(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int color
)
```


### function PDF_Page_getAnnotStrokeWidth

```cpp
float PDF_Page_getAnnotStrokeWidth(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotStrokeWidth

```cpp
bool PDF_Page_setAnnotStrokeWidth(
    PDF_PAGE page,
    PDF_ANNOT annot,
    float width
)
```


### function PDF_Page_getAnnotStrokeDash

```cpp
int PDF_Page_getAnnotStrokeDash(
    PDF_PAGE page,
    PDF_ANNOT annot,
    float * dash,
    int max
)
```


### function PDF_Page_setAnnotStrokeDash

```cpp
bool PDF_Page_setAnnotStrokeDash(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const float * dash,
    int cnt
)
```


### function PDF_Page_setAnnotIcon

```cpp
bool PDF_Page_setAnnotIcon(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int icon
)
```

set icon for sticky text note/file attachment annotation. 

**Parameters**: 

  * **icon** icon value depends on annotation type.
**For sticky text note:**

 0: Note

 1: Comment

 2: Key

 3: Help

 4: NewParagraph

 5: Paragraph

 6: Insert

 7: Check

 8: Circle

 9: Cross
**For file attachment:**

 0: PushPin

 1: Graph

 2: Paperclip

 3: Tag


**Return**: true or false. 



 this can be invoked after ObjsStart or Render or RenderToBmp.

 you need render page again to show modified annotation.

 this method valid in professional or premium version 


### function PDF_Page_getAnnotIcon

```cpp
int PDF_Page_getAnnotIcon(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```

get icon value for sticky text note/file attachment annotation. 

**Return**: icon value depends on annotation type.
**For sticky text note:**

 0: Note

 1: Comment

 2: Key

 3: Help

 4: NewParagraph

 5: Paragraph

 6: Insert

 7: Check

 8: Circle

 9: Cross
**For file attachment:**

 0: PushPin

 1: Graph

 2: Paperclip

 3: Tag



 this can be invoked after ObjsStart or Render or RenderToBmp.

 this method valid in professional or premium version 


### function PDF_Page_getAnnotDest

```cpp
int PDF_Page_getAnnotDest(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotJS

```cpp
String PDF_Page_getAnnotJS(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotURI

```cpp
String PDF_Page_getAnnotURI(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnot3D

```cpp
String PDF_Page_getAnnot3D(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotMovie

```cpp
String PDF_Page_getAnnotMovie(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotSound

```cpp
String PDF_Page_getAnnotSound(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotAttachment

```cpp
String PDF_Page_getAnnotAttachment(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotRendition

```cpp
String PDF_Page_getAnnotRendition(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnot3DData

```cpp
bool PDF_Page_getAnnot3DData(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const char * path
)
```


### function PDF_Page_getAnnotMovieData

```cpp
bool PDF_Page_getAnnotMovieData(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const char * path
)
```


### function PDF_Page_getAnnotSoundData

```cpp
bool PDF_Page_getAnnotSoundData(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int * paras,
    const char * path
)
```


### function PDF_Page_getAnnotAttachmentData

```cpp
bool PDF_Page_getAnnotAttachmentData(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const char * path
)
```


### function PDF_Page_getAnnotRenditionData

```cpp
bool PDF_Page_getAnnotRenditionData(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const char * path
)
```


### function PDF_Page_getAnnotRichMediaItemCount

```cpp
int PDF_Page_getAnnotRichMediaItemCount(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotRichMediaItemActived

```cpp
int PDF_Page_getAnnotRichMediaItemActived(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotRichMediaItemType

```cpp
int PDF_Page_getAnnotRichMediaItemType(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int idx
)
```


### function PDF_Page_getAnnotRichMediaItemAsset

```cpp
String PDF_Page_getAnnotRichMediaItemAsset(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int idx
)
```


### function PDF_Page_getAnnotRichMediaItemPara

```cpp
String PDF_Page_getAnnotRichMediaItemPara(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int idx
)
```


### function PDF_Page_getAnnotRichMediaItemSource

```cpp
String PDF_Page_getAnnotRichMediaItemSource(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int idx
)
```


### function PDF_Page_getAnnotRichMediaItemSourceData

```cpp
bool PDF_Page_getAnnotRichMediaItemSourceData(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int idx,
    String ^ save_path
)
```


### function PDF_Page_getAnnotRichMediaData

```cpp
bool PDF_Page_getAnnotRichMediaData(
    PDF_PAGE page,
    PDF_ANNOT annot,
    String ^ asset,
    String ^ save_path
)
```


### function PDF_Page_getAnnotFileLink

```cpp
String PDF_Page_getAnnotFileLink(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotRemoteDest

```cpp
String PDF_Page_getAnnotRemoteDest(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotPopup

```cpp
PDF_ANNOT PDF_Page_getAnnotPopup(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotPopupOpen

```cpp
bool PDF_Page_getAnnotPopupOpen(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotPopupOpen

```cpp
bool PDF_Page_setAnnotPopupOpen(
    PDF_PAGE page,
    PDF_ANNOT annot,
    bool open
)
```


### function PDF_Page_getAnnotReplyCount

```cpp
int PDF_Page_getAnnotReplyCount(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotReply

```cpp
PDF_ANNOT PDF_Page_getAnnotReply(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int idx
)
```


### function PDF_Page_getAnnotPopupSubject

```cpp
String PDF_Page_getAnnotPopupSubject(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotPopupText

```cpp
String PDF_Page_getAnnotPopupText(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotPopupLabel

```cpp
String PDF_Page_getAnnotPopupLabel(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotPopupSubjectW

```cpp
bool PDF_Page_setAnnotPopupSubjectW(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const wchar_t * subj
)
```


### function PDF_Page_setAnnotPopupTextW

```cpp
bool PDF_Page_setAnnotPopupTextW(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const wchar_t * text
)
```


### function PDF_Page_setAnnotPopupLabelW

```cpp
bool PDF_Page_setAnnotPopupLabelW(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const wchar_t * text
)
```


### function PDF_Page_getAnnotPolygonPath

```cpp
PDF_PATH PDF_Page_getAnnotPolygonPath(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotPolygonPath

```cpp
bool PDF_Page_setAnnotPolygonPath(
    PDF_PAGE page,
    PDF_ANNOT annot,
    PDF_PATH path
)
```


### function PDF_Page_getAnnotPolylinePath

```cpp
PDF_PATH PDF_Page_getAnnotPolylinePath(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotPolylinePath

```cpp
bool PDF_Page_setAnnotPolylinePath(
    PDF_PAGE page,
    PDF_ANNOT annot,
    PDF_PATH path
)
```


### function PDF_Page_getAnnotLinePoint

```cpp
bool PDF_Page_getAnnotLinePoint(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int idx,
    PDF_POINT * pt
)
```


### function PDF_Page_setAnnotLinePoint

```cpp
bool PDF_Page_setAnnotLinePoint(
    PDF_PAGE page,
    PDF_ANNOT annot,
    float x1,
    float y1,
    float x2,
    float y2
)
```


### function PDF_Page_getAnnotLineStyle

```cpp
int PDF_Page_getAnnotLineStyle(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotLineStyle

```cpp
bool PDF_Page_setAnnotLineStyle(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int style
)
```


### function PDF_Page_getAnnotEditType

```cpp
int PDF_Page_getAnnotEditType(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotEditTextRect

```cpp
bool PDF_Page_getAnnotEditTextRect(
    PDF_PAGE page,
    PDF_ANNOT annot,
    PDF_RECT * rect
)
```


### function PDF_Page_getAnnotEditTextSize

```cpp
float PDF_Page_getAnnotEditTextSize(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotEditTextSize

```cpp
bool PDF_Page_setAnnotEditTextSize(
    PDF_PAGE page,
    PDF_ANNOT annot,
    float fsize
)
```


### function PDF_Page_getAnnotEditTextAlign

```cpp
int PDF_Page_getAnnotEditTextAlign(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotEditTextAlign

```cpp
bool PDF_Page_setAnnotEditTextAlign(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int align
)
```


### function PDF_Page_getAnnotEditText

```cpp
String PDF_Page_getAnnotEditText(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotEditFont

```cpp
bool PDF_Page_setAnnotEditFont(
    PDF_PAGE page,
    PDF_ANNOT annot,
    PDF_DOC_FONT font
)
```


### function PDF_Page_setAnnotEditTextW

```cpp
bool PDF_Page_setAnnotEditTextW(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const wchar_t * text
)
```


### function PDF_Page_getAnnotEditTextColor

```cpp
unsigned int PDF_Page_getAnnotEditTextColor(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotEditTextColor

```cpp
bool PDF_Page_setAnnotEditTextColor(
    PDF_PAGE page,
    PDF_ANNOT annot,
    unsigned int color
)
```


### function PDF_Page_getAnnotComboItemCount

```cpp
int PDF_Page_getAnnotComboItemCount(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotComboItem

```cpp
String PDF_Page_getAnnotComboItem(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int item
)
```


### function PDF_Page_getAnnotComboItemSel

```cpp
int PDF_Page_getAnnotComboItemSel(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotComboItem

```cpp
bool PDF_Page_setAnnotComboItem(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int item
)
```


### function PDF_Page_getAnnotListItemCount

```cpp
int PDF_Page_getAnnotListItemCount(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotListItem

```cpp
String PDF_Page_getAnnotListItem(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int item
)
```


### function PDF_Page_getAnnotListSels

```cpp
int PDF_Page_getAnnotListSels(
    PDF_PAGE page,
    PDF_ANNOT annot,
    int * sels,
    int sels_max
)
```


### function PDF_Page_setAnnotListSels

```cpp
bool PDF_Page_setAnnotListSels(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const int * sels,
    int sels_cnt
)
```


### function PDF_Page_getAnnotCheckStatus

```cpp
int PDF_Page_getAnnotCheckStatus(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotCheckValue

```cpp
bool PDF_Page_setAnnotCheckValue(
    PDF_PAGE page,
    PDF_ANNOT annot,
    bool check
)
```


### function PDF_Page_setAnnotRadio

```cpp
bool PDF_Page_setAnnotRadio(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotReset

```cpp
bool PDF_Page_getAnnotReset(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_setAnnotReset

```cpp
bool PDF_Page_setAnnotReset(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotSubmitTarget

```cpp
String PDF_Page_getAnnotSubmitTarget(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_getAnnotSubmitParaW

```cpp
bool PDF_Page_getAnnotSubmitParaW(
    PDF_PAGE page,
    PDF_ANNOT annot,
    wchar_t * para,
    int len
)
```


### function PDF_Page_moveAnnot

```cpp
bool PDF_Page_moveAnnot(
    PDF_PAGE PDF_Page_src,
    PDF_PAGE PDF_Page_dst,
    PDF_ANNOT annot,
    const PDF_RECT * rect
)
```


### function PDF_Page_copyAnnot

```cpp
bool PDF_Page_copyAnnot(
    PDF_PAGE page,
    PDF_ANNOT annot,
    const PDF_RECT * rect
)
```


### function PDF_Page_removeAnnot

```cpp
bool PDF_Page_removeAnnot(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_addFieldButton

```cpp
bool PDF_Page_addFieldButton(
    PDF_PAGE page,
    const PDF_RECT * rect,
    String^ name,
    String^ label,
    PDF_DOC_FORM app
)
```


### function PDF_Page_addFieldCheck

```cpp
bool PDF_Page_addFieldCheck(
    PDF_PAGE page,
    const PDF_RECT * rect,
    String^ name,
    String^ val,
    PDF_DOC_FORM app_on,
    PDF_DOC_FORM app_off
)
```


### function PDF_Page_addFieldRadio

```cpp
bool PDF_Page_addFieldRadio(
    PDF_PAGE page,
    const PDF_RECT * rect,
    String^ name,
    String^ val,
    PDF_DOC_FORM app_on,
    PDF_DOC_FORM app_off
)
```


### function PDF_Page_addFieldCombo

```cpp
bool PDF_Page_addFieldCombo(
    PDF_PAGE page,
    const PDF_RECT * rect,
    String^ name,
    const Array< String^>^ opts
)
```


### function PDF_Page_addFieldList

```cpp
bool PDF_Page_addFieldList(
    PDF_PAGE page,
    const PDF_RECT * rect,
    String^ name,
    const Array< String^>^ opts,
    bool multi_sel
)
```


### function PDF_Page_addFieldEditbox

```cpp
bool PDF_Page_addFieldEditbox(
    PDF_PAGE page,
    const PDF_RECT * rect,
    String^ name,
    bool multi_line,
    bool password
)
```


### function PDF_Page_addFieldSign

```cpp
bool PDF_Page_addFieldSign(
    PDF_PAGE page,
    const PDF_RECT * rect,
    String^ name
)
```


### function PDF_Page_exportAnnot

```cpp
int PDF_Page_exportAnnot(
    PDF_PAGE page,
    PDF_ANNOT annot,
    unsigned char * data,
    int data_len
)
```


### function PDF_Page_importAnnot

```cpp
bool PDF_Page_importAnnot(
    PDF_PAGE page,
    const PDF_RECT * rect,
    const unsigned char * data,
    int data_len
)
```


### function PDF_Page_getAnnotRef

```cpp
PDF_OBJ_REF PDF_Page_getAnnotRef(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_addAnnot

```cpp
bool PDF_Page_addAnnot(
    PDF_PAGE page,
    PDF_OBJ_REF ref,
    int index
)
```


### function PDF_Page_addAnnotPopup

```cpp
bool PDF_Page_addAnnotPopup(
    PDF_PAGE page,
    PDF_ANNOT parent,
    const PDF_RECT * rect,
    bool open
)
```


### function PDF_Page_addAnnotMarkup2

```cpp
bool PDF_Page_addAnnotMarkup2(
    PDF_PAGE page,
    int ci1,
    int ci2,
    int color,
    int type
)
```


### function PDF_Page_addAnnotMarkup

```cpp
bool PDF_Page_addAnnotMarkup(
    PDF_PAGE page,
    PDF_MATRIX matrix,
    const PDF_RECT * rects,
    int rects_cnt,
    int color,
    int type
)
```


### function PDF_Page_addAnnotGoto

```cpp
bool PDF_Page_addAnnotGoto(
    PDF_PAGE page,
    PDF_MATRIX matrix,
    const PDF_RECT * rect,
    int pageno,
    float top
)
```


### function PDF_Page_addAnnotGoto2

```cpp
bool PDF_Page_addAnnotGoto2(
    PDF_PAGE page,
    const PDF_RECT * rect,
    int pageno,
    float top
)
```


### function PDF_Page_addAnnotUri

```cpp
bool PDF_Page_addAnnotUri(
    PDF_PAGE page,
    PDF_MATRIX matrix,
    const PDF_RECT * rect,
    const char * uri
)
```


### function PDF_Page_addAnnotURI2

```cpp
bool PDF_Page_addAnnotURI2(
    PDF_PAGE page,
    const PDF_RECT * rect,
    const char * uri
)
```


### function PDF_Page_addAnnotInk

```cpp
bool PDF_Page_addAnnotInk(
    PDF_PAGE page,
    PDF_MATRIX matrix,
    PDF_INK hand,
    float orgx,
    float orgy
)
```


### function PDF_Page_addAnnotInk2

```cpp
bool PDF_Page_addAnnotInk2(
    PDF_PAGE page,
    PDF_INK hand
)
```


### function PDF_Page_addAnnotPolygon

```cpp
bool PDF_Page_addAnnotPolygon(
    PDF_PAGE page,
    PDF_PATH hand,
    int color,
    int fill_color,
    float width
)
```


### function PDF_Page_addAnnotPolyline

```cpp
bool PDF_Page_addAnnotPolyline(
    PDF_PAGE page,
    PDF_PATH hand,
    int style1,
    int style2,
    int color,
    int fill_color,
    float width
)
```


### function PDF_Page_addAnnotLine

```cpp
bool PDF_Page_addAnnotLine(
    PDF_PAGE page,
    PDF_MATRIX matrix,
    const PDF_POINT * pt1,
    const PDF_POINT * pt2,
    int style1,
    int style2,
    float width,
    int color,
    int icolor
)
```


### function PDF_Page_addAnnotLine2

```cpp
bool PDF_Page_addAnnotLine2(
    PDF_PAGE page,
    const PDF_POINT * pt1,
    const PDF_POINT * pt2,
    int style1,
    int style2,
    float width,
    int color,
    int icolor
)
```


### function PDF_Page_addAnnotRect

```cpp
bool PDF_Page_addAnnotRect(
    PDF_PAGE page,
    PDF_MATRIX matrix,
    const PDF_RECT * rect,
    float width,
    int color,
    int icolor
)
```


### function PDF_Page_addAnnotRect2

```cpp
bool PDF_Page_addAnnotRect2(
    PDF_PAGE page,
    const PDF_RECT * rect,
    float width,
    int color,
    int icolor
)
```


### function PDF_Page_addAnnotEllipse

```cpp
bool PDF_Page_addAnnotEllipse(
    PDF_PAGE page,
    PDF_MATRIX matrix,
    const PDF_RECT * rect,
    float width,
    int color,
    int icolor
)
```


### function PDF_Page_addAnnotEllipse2

```cpp
bool PDF_Page_addAnnotEllipse2(
    PDF_PAGE page,
    const PDF_RECT * rect,
    float width,
    int color,
    int icolor
)
```


### function PDF_Page_addAnnotText

```cpp
bool PDF_Page_addAnnotText(
    PDF_PAGE page,
    PDF_MATRIX matrix,
    float x,
    float y
)
```


### function PDF_Page_addAnnotText2

```cpp
bool PDF_Page_addAnnotText2(
    PDF_PAGE page,
    float x,
    float y
)
```


### function PDF_Page_addAnnotEditbox

```cpp
bool PDF_Page_addAnnotEditbox(
    PDF_PAGE page,
    PDF_MATRIX matrix,
    const PDF_RECT * rect,
    int line_clr,
    float line_w,
    int fill_clr,
    float tsize,
    int text_clr
)
```


### function PDF_Page_addAnnotEditbox2

```cpp
bool PDF_Page_addAnnotEditbox2(
    PDF_PAGE page,
    const PDF_RECT * rect,
    int line_clr,
    float line_w,
    int fill_clr,
    float tsize,
    int text_clr
)
```


### function PDF_Page_addAnnotBitmap

```cpp
bool PDF_Page_addAnnotBitmap(
    PDF_PAGE page,
    PDF_MATRIX matrix,
    PDF_DOC_IMAGE img,
    const PDF_RECT * rect
)
```


### function PDF_Page_addAnnotBitmap2

```cpp
bool PDF_Page_addAnnotBitmap2(
    PDF_PAGE page,
    PDF_DOC_IMAGE img,
    const PDF_RECT * rect
)
```


### function PDF_Page_addAnnotAttachment

```cpp
bool PDF_Page_addAnnotAttachment(
    PDF_PAGE page,
    const char * path,
    int icon,
    const PDF_RECT * rect
)
```


### function PDF_Page_addAnnotRichMedia

```cpp
bool PDF_Page_addAnnotRichMedia(
    PDF_PAGE page,
    String ^ path_player,
    String ^ path_content,
    int type,
    PDF_DOC_IMAGE dimage,
    const PDF_RECT * rect
)
```


### function PDF_PageContent_create

```cpp
PDF_PAGECONTENT PDF_PageContent_create()
```


### function PDF_PageContent_gsSave

```cpp
void PDF_PageContent_gsSave(
    PDF_PAGECONTENT content
)
```


### function PDF_PageContent_gsRestore

```cpp
void PDF_PageContent_gsRestore(
    PDF_PAGECONTENT content
)
```


### function PDF_PageContent_gsSet

```cpp
void PDF_PageContent_gsSet(
    PDF_PAGECONTENT content,
    PDF_PAGE_GSTATE gs
)
```


### function PDF_PageContent_gsSetMatrix

```cpp
void PDF_PageContent_gsSetMatrix(
    PDF_PAGECONTENT content,
    PDF_MATRIX mat
)
```


### function PDF_PageContent_textBegin

```cpp
void PDF_PageContent_textBegin(
    PDF_PAGECONTENT content
)
```


### function PDF_PageContent_textEnd

```cpp
void PDF_PageContent_textEnd(
    PDF_PAGECONTENT content
)
```


### function PDF_PageContent_drawImage

```cpp
void PDF_PageContent_drawImage(
    PDF_PAGECONTENT content,
    PDF_PAGE_IMAGE img
)
```


### function PDF_PageContent_drawForm

```cpp
void PDF_PageContent_drawForm(
    PDF_PAGECONTENT content,
    PDF_PAGE_FORM form
)
```


### function PDF_PageContent_textGetSizeW

```cpp
PDF_POINT PDF_PageContent_textGetSizeW(
    PDF_PAGECONTENT content,
    PDF_PAGE_FONT font,
    const wchar_t * text,
    float width,
    float height,
    float char_space,
    float word_space
)
```


### function PDF_PageContent_drawTextW

```cpp
void PDF_PageContent_drawTextW(
    PDF_PAGECONTENT content,
    const wchar_t * text
)
```


### function PDF_PageContent_drawText2W

```cpp
int PDF_PageContent_drawText2W(
    PDF_PAGECONTENT content,
    const wchar_t * text,
    int align,
    float width
)
```


### function PDF_PageContent_drawText3W

```cpp
int PDF_PageContent_drawText3W(
    PDF_PAGECONTENT content,
    const wchar_t * text,
    int align,
    float width,
    int max_lines
)
```


### function PDF_PageContent_strokePath

```cpp
void PDF_PageContent_strokePath(
    PDF_PAGECONTENT content,
    PDF_PATH path
)
```


### function PDF_PageContent_fillPath

```cpp
void PDF_PageContent_fillPath(
    PDF_PAGECONTENT content,
    PDF_PATH path,
    bool winding
)
```


### function PDF_PageContent_clipPath

```cpp
void PDF_PageContent_clipPath(
    PDF_PAGECONTENT content,
    PDF_PATH path,
    bool winding
)
```


### function PDF_PageContent_setFillColor

```cpp
void PDF_PageContent_setFillColor(
    PDF_PAGECONTENT content,
    int color
)
```


### function PDF_PageContent_setStrokeColor

```cpp
void PDF_PageContent_setStrokeColor(
    PDF_PAGECONTENT content,
    int color
)
```


### function PDF_PageContent_setStrokeCap

```cpp
void PDF_PageContent_setStrokeCap(
    PDF_PAGECONTENT content,
    int cap
)
```


### function PDF_PageContent_setStrokeJoin

```cpp
void PDF_PageContent_setStrokeJoin(
    PDF_PAGECONTENT content,
    int join
)
```


### function PDF_PageContent_setStrokeWidth

```cpp
void PDF_PageContent_setStrokeWidth(
    PDF_PAGECONTENT content,
    float w
)
```


### function PDF_PageContent_setStrokeMiter

```cpp
void PDF_PageContent_setStrokeMiter(
    PDF_PAGECONTENT content,
    float miter
)
```


### function PDF_PageContent_setStrokeDash

```cpp
void PDF_PageContent_setStrokeDash(
    PDF_PAGECONTENT content,
    const float * dash,
    int dash_cnt,
    float phase
)
```


### function PDF_PageContent_textSetCharSpace

```cpp
void PDF_PageContent_textSetCharSpace(
    PDF_PAGECONTENT content,
    float space
)
```


### function PDF_PageContent_textSetWordSpace

```cpp
void PDF_PageContent_textSetWordSpace(
    PDF_PAGECONTENT content,
    float space
)
```


### function PDF_PageContent_textSetLeading

```cpp
void PDF_PageContent_textSetLeading(
    PDF_PAGECONTENT content,
    float leading
)
```


### function PDF_PageContent_textSetRise

```cpp
void PDF_PageContent_textSetRise(
    PDF_PAGECONTENT content,
    float rise
)
```


### function PDF_PageContent_textSetHScale

```cpp
void PDF_PageContent_textSetHScale(
    PDF_PAGECONTENT content,
    int scale
)
```


### function PDF_PageContent_textNextLine

```cpp
void PDF_PageContent_textNextLine(
    PDF_PAGECONTENT content
)
```


### function PDF_PageContent_textMove

```cpp
void PDF_PageContent_textMove(
    PDF_PAGECONTENT content,
    float x,
    float y
)
```


### function PDF_PageContent_textSetFont

```cpp
void PDF_PageContent_textSetFont(
    PDF_PAGECONTENT content,
    PDF_PAGE_FONT font,
    float size
)
```


### function PDF_PageContent_textSetRenderMode

```cpp
void PDF_PageContent_textSetRenderMode(
    PDF_PAGECONTENT content,
    int mode
)
```


### function PDF_PageContent_destroy

```cpp
void PDF_PageContent_destroy(
    PDF_PAGECONTENT content
)
```


### function PDF_PageContent_tagBlockStart

```cpp
void PDF_PageContent_tagBlockStart(
    PDF_PAGECONTENT content,
    PDF_TAG block
)
```


### function PDF_PageContent_tagBlockEnd

```cpp
void PDF_PageContent_tagBlockEnd(
    PDF_PAGECONTENT content
)
```


### function PDF_Page_newTagBlock

```cpp
PDF_TAG PDF_Page_newTagBlock(
    PDF_PAGE page,
    PDF_TAG parent,
    String^ tag
)
```


### function PDF_Page_addResFont

```cpp
PDF_PAGE_FONT PDF_Page_addResFont(
    PDF_PAGE page,
    PDF_DOC_FONT font
)
```


### function PDF_Page_addResImage

```cpp
PDF_PAGE_IMAGE PDF_Page_addResImage(
    PDF_PAGE page,
    PDF_DOC_IMAGE image
)
```


### function PDF_Page_addResGState

```cpp
PDF_PAGE_GSTATE PDF_Page_addResGState(
    PDF_PAGE page,
    PDF_DOC_GSTATE gstate
)
```


### function PDF_Page_addResForm

```cpp
PDF_PAGE_FORM PDF_Page_addResForm(
    PDF_PAGE page,
    PDF_DOC_FORM form
)
```


### function PDF_Page_flate

```cpp
bool PDF_Page_flate(
    PDF_PAGE page
)
```


### function PDF_Page_flateAnnot

```cpp
bool PDF_Page_flateAnnot(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_addContent

```cpp
bool PDF_Page_addContent(
    PDF_PAGE page,
    PDF_PAGECONTENT content,
    bool flush
)
```


### function PDF_EditNode_destroy

```cpp
void PDF_EditNode_destroy(
    PDF_EDITNODE enode
)
```


### function PDF_EditNode_delete

```cpp
void PDF_EditNode_delete(
    PDF_EDITNODE enode
)
```


### function PDF_EditNode_getType

```cpp
int PDF_EditNode_getType(
    PDF_EDITNODE enode
)
```


### function PDF_EditNode_updateRect

```cpp
void PDF_EditNode_updateRect(
    PDF_EDITNODE enode
)
```


### function PDF_EditNode_getRect

```cpp
bool PDF_EditNode_getRect(
    PDF_EDITNODE enode,
    PDF_RECT * ret
)
```


### function PDF_EditNode_setRect

```cpp
void PDF_EditNode_setRect(
    PDF_EDITNODE enode,
    const PDF_RECT * rect
)
```


### function PDF_EditNode_getCharPos

```cpp
long long PDF_EditNode_getCharPos(
    PDF_EDITNODE enode,
    float pdfx,
    float pdfy
)
```


### function PDF_EditNode_getCharPrev

```cpp
long long PDF_EditNode_getCharPrev(
    PDF_EDITNODE enode,
    long long pos
)
```


### function PDF_EditNode_getCharNext

```cpp
long long PDF_EditNode_getCharNext(
    PDF_EDITNODE enode,
    long long pos
)
```


### function PDF_EditNode_getCharPrevLine

```cpp
long long PDF_EditNode_getCharPrevLine(
    PDF_EDITNODE enode,
    float y,
    long long pos
)
```


### function PDF_EditNode_getCharNextLine

```cpp
long long PDF_EditNode_getCharNextLine(
    PDF_EDITNODE enode,
    float y,
    long long pos
)
```


### function PDF_EditNode_getCharBegLine

```cpp
long long PDF_EditNode_getCharBegLine(
    PDF_EDITNODE enode,
    long long pos
)
```


### function PDF_EditNode_getCharEndLine

```cpp
long long PDF_EditNode_getCharEndLine(
    PDF_EDITNODE enode,
    long long pos
)
```


### function PDF_EditNode_getCharRect

```cpp
bool PDF_EditNode_getCharRect(
    PDF_EDITNODE enode,
    long long pos,
    PDF_RECT * ret
)
```


### function PDF_EditNode_charDelete

```cpp
void PDF_EditNode_charDelete(
    PDF_EDITNODE enode,
    long long start,
    long long end
)
```


### function PDF_EditNode_charInsert

```cpp
long long PDF_EditNode_charInsert(
    PDF_EDITNODE enode,
    long long pos,
    String ^ val
)
```


### function PDF_EditNode_charGetString

```cpp
String PDF_EditNode_charGetString(
    PDF_EDITNODE enode,
    long long pos0,
    long long pos1
)
```


### function PDF_EditNode_charReturn

```cpp
void PDF_EditNode_charReturn(
    PDF_EDITNODE enode,
    long long pos
)
```


### function PDF_EditNode_setDefFont

```cpp
void PDF_EditNode_setDefFont(
    String^ fname
)
```


### function PDF_EditNode_setDefCJKFont

```cpp
void PDF_EditNode_setDefCJKFont(
    String^ fname
)
```


### function PDF_Obj_create

```cpp
PDF_OBJ PDF_Obj_create()
```


### function PDF_Obj_destroy

```cpp
void PDF_Obj_destroy(
    PDF_OBJ hand
)
```


### function PDF_Obj_dictGetItemCount

```cpp
int PDF_Obj_dictGetItemCount(
    PDF_OBJ hand
)
```


### function PDF_Obj_dictGetItemName

```cpp
const char * PDF_Obj_dictGetItemName(
    PDF_OBJ hand,
    int index
)
```


### function PDF_Obj_dictGetItemByIndex

```cpp
PDF_OBJ PDF_Obj_dictGetItemByIndex(
    PDF_OBJ hand,
    int index
)
```


### function PDF_Obj_dictGetItemByName

```cpp
PDF_OBJ PDF_Obj_dictGetItemByName(
    PDF_OBJ hand,
    const char * name
)
```


### function PDF_Obj_dictSetItem

```cpp
void PDF_Obj_dictSetItem(
    PDF_OBJ hand,
    const char * name
)
```


### function PDF_Obj_dictRemoveItem

```cpp
void PDF_Obj_dictRemoveItem(
    PDF_OBJ hand,
    const char * name
)
```


### function PDF_Obj_arrayGetItemCount

```cpp
int PDF_Obj_arrayGetItemCount(
    PDF_OBJ hand
)
```


### function PDF_Obj_arrayGetItem

```cpp
PDF_OBJ PDF_Obj_arrayGetItem(
    PDF_OBJ hand,
    int index
)
```


### function PDF_Obj_arrayAppendItem

```cpp
void PDF_Obj_arrayAppendItem(
    PDF_OBJ hand
)
```


### function PDF_Obj_arrayInsertItem

```cpp
void PDF_Obj_arrayInsertItem(
    PDF_OBJ hand,
    int index
)
```


### function PDF_Obj_arrayRemoveItem

```cpp
void PDF_Obj_arrayRemoveItem(
    PDF_OBJ hand,
    int index
)
```


### function PDF_Obj_arrayClear

```cpp
void PDF_Obj_arrayClear(
    PDF_OBJ hand
)
```


### function PDF_Obj_getBoolean

```cpp
bool PDF_Obj_getBoolean(
    PDF_OBJ hand
)
```


### function PDF_Obj_setBoolean

```cpp
void PDF_Obj_setBoolean(
    PDF_OBJ hand,
    bool v
)
```


### function PDF_Obj_getInt

```cpp
int PDF_Obj_getInt(
    PDF_OBJ hand
)
```


### function PDF_Obj_setInt

```cpp
void PDF_Obj_setInt(
    PDF_OBJ hand,
    int v
)
```


### function PDF_Obj_getReal

```cpp
float PDF_Obj_getReal(
    PDF_OBJ hand
)
```


### function PDF_Obj_setReal

```cpp
void PDF_Obj_setReal(
    PDF_OBJ hand,
    float v
)
```


### function PDF_Obj_getName

```cpp
const char * PDF_Obj_getName(
    PDF_OBJ hand
)
```


### function PDF_Obj_setName

```cpp
void PDF_Obj_setName(
    PDF_OBJ hand,
    const char * v
)
```


### function PDF_Obj_getAsciiString

```cpp
const char * PDF_Obj_getAsciiString(
    PDF_OBJ hand
)
```


### function PDF_Obj_getTextString

```cpp
String PDF_Obj_getTextString(
    PDF_OBJ hand
)
```


### function PDF_Obj_getHexString

```cpp
unsigned char * PDF_Obj_getHexString(
    PDF_OBJ hand,
    int * len
)
```


### function PDF_Obj_setAsciiString

```cpp
void PDF_Obj_setAsciiString(
    PDF_OBJ hand,
    const char * v
)
```


### function PDF_Obj_setTextString

```cpp
void PDF_Obj_setTextString(
    PDF_OBJ hand,
    const wchar_t * v
)
```


### function PDF_Obj_setHexString

```cpp
void PDF_Obj_setHexString(
    PDF_OBJ hand,
    unsigned char * v,
    int len
)
```


### function PDF_Obj_getReference

```cpp
PDF_OBJ_REF PDF_Obj_getReference(
    PDF_OBJ hand
)
```


### function PDF_Obj_setReference

```cpp
void PDF_Obj_setReference(
    PDF_OBJ hand,
    PDF_OBJ_REF v
)
```


### function PDF_Obj_getType

```cpp
int PDF_Obj_getType(
    PDF_OBJ hand
)
```


### function PDF_Document_advGetObj

```cpp
PDF_OBJ PDF_Document_advGetObj(
    PDF_DOC doc,
    PDF_OBJ_REF ref
)
```


### function PDF_Document_advNewIndirectObj

```cpp
PDF_OBJ_REF PDF_Document_advNewIndirectObj(
    PDF_DOC doc
)
```


### function PDF_Document_advNewIndirectObjWithData

```cpp
PDF_OBJ_REF PDF_Document_advNewIndirectObjWithData(
    PDF_DOC doc,
    PDF_OBJ PDF_Obj_hand
)
```


### function PDF_Document_advGetRef

```cpp
PDF_OBJ_REF PDF_Document_advGetRef(
    PDF_DOC doc
)
```


### function PDF_Document_advReload

```cpp
void PDF_Document_advReload(
    PDF_DOC doc
)
```


### function PDF_Document_advNewFlateStream

```cpp
PDF_OBJ_REF PDF_Document_advNewFlateStream(
    PDF_DOC doc,
    const unsigned char * source,
    int len
)
```


### function PDF_Document_advNewRawStream

```cpp
PDF_OBJ_REF PDF_Document_advNewRawStream(
    PDF_DOC doc,
    const unsigned char * source,
    int len
)
```


### function PDF_Page_advGetAnnotRef

```cpp
PDF_OBJ_REF PDF_Page_advGetAnnotRef(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_advGetRef

```cpp
PDF_OBJ_REF PDF_Page_advGetRef(
    PDF_PAGE page
)
```


### function PDF_Page_advReloadAnnot

```cpp
void PDF_Page_advReloadAnnot(
    PDF_PAGE page,
    PDF_ANNOT annot
)
```


### function PDF_Page_advReload

```cpp
void PDF_Page_advReload(
    PDF_PAGE page
)
```




## Source code

```cpp
#ifndef _PDF_WINDOWS_RT_
#define _PDF_WINDOWS_RT_
#include "UWPCom.h"
#ifdef __cplusplus
extern "C" {
#endif

typedef struct _PDF_OUTLINE * PDF_OUTLINE;
typedef struct _PDF_PAGE *PDF_PAGE;
typedef struct _PDF_FINDER * PDF_FINDER;
typedef struct _PDF_ANNOT * PDF_ANNOT;
typedef struct _PDF_IMPORTCTX * PDF_IMPORTCTX;

typedef struct _PDF_PAGECONTENT * PDF_PAGECONTENT;
typedef struct _PDF_DOC_FONT * PDF_DOC_FONT;
typedef struct _PDF_PAGE_FONT * PDF_PAGE_FONT;
typedef struct _PDF_DOC_GSTATE * PDF_DOC_GSTATE;
typedef struct _PDF_PAGE_GSTATE * PDF_PAGE_GSTATE;
typedef struct _PDF_DOC_IMAGE * PDF_DOC_IMAGE;
typedef struct _PDF_PAGE_IMAGE * PDF_PAGE_IMAGE;
typedef struct _PDF_DOC_FORM * PDF_DOC_FORM;
typedef struct _PDF_PAGE_FORM * PDF_PAGE_FORM;
typedef struct _PDF_OBJ * PDF_OBJ;
typedef unsigned long long PDF_OBJ_REF;
typedef struct _PDF_HTML_EXPORTER* PDF_HTML_EXPORTER;
typedef struct _PDF_SIGN *PDF_SIGN;
typedef struct _PDF_TAG* PDF_TAG;
typedef struct _PDF_EDITNODE_* PDF_EDITNODE;

void PDF_Document_setOpenFlag(int flag);
PDF_DOC PDF_Document_openPath( const char *path, const char *password, PDF_ERR *err );
PDF_DOC PDF_Document_openPathW(const wchar_t* path, const char* password, PDF_ERR* err);
PDF_DOC PDF_Document_open( IRandomAccessStream ^stream, const char *password, PDF_ERR *err );
PDF_DOC PDF_Document_openStream( IPDFStream *stream, const char *password, PDF_ERR *err );
PDF_DOC PDF_Document_create( IRandomAccessStream ^stream, PDF_ERR *err );
PDF_DOC PDF_Document_createForStream( IPDFStream *stream, PDF_ERR *err );
PDF_DOC PDF_Document_createForPath( const char *path, PDF_ERR *err );
bool PDF_Document_setCache( PDF_DOC doc, const char *path );
String^ PDF_Document_getXMP(PDF_DOC doc);
bool PDF_Document_setXMP(PDF_DOC doc, String^ xmp);
bool PDF_Document_runJS( PDF_DOC doc, const char *js, IPDFJSDelegate *del);
PDF_HTML_EXPORTER PDF_Document_htmExpStart(PDF_DOC doc, String^ path);
bool PDF_Document_htmExpPage(PDF_DOC doc, PDF_HTML_EXPORTER exp, int pageno);
void PDF_Document_htmExpEnd(PDF_DOC doc, PDF_HTML_EXPORTER exp);
void PDF_Document_htmExpBinEnd(PDF_DOC doc, PDF_HTML_EXPORTER exp);
int PDF_Document_getPermission( PDF_DOC doc );
int PDF_Document_getPerm( PDF_DOC doc );
int PDF_Document_getEFCount(PDF_DOC doc);
String^ PDF_Document_getEFName(PDF_DOC doc, int index);
String^ PDF_Document_getEFDesc(PDF_DOC doc, int index);
bool PDF_Document_getEFData(PDF_DOC doc, int index, String^ path);
bool PDF_Document_delEF(PDF_DOC doc, int index);
bool PDF_Document_newEF(PDF_DOC doc, String^ path);
int PDF_Document_getJSCount(PDF_DOC doc);
String^ PDF_Document_getJSName(PDF_DOC doc, int index);
String^ PDF_Document_getJS(PDF_DOC doc, int index);
bool PDF_Document_exportForm(PDF_DOC doc, char* str, int len);
String^ PDF_Document_exportXFDF(PDF_DOC doc, String^ href);
bool PDF_Document_importXFDF(PDF_DOC doc, String^ xfdf);
bool PDF_Document_canSave( PDF_DOC doc );
PDF_TAG PDF_Document_newTagGroup(PDF_DOC doc, PDF_TAG parent, String^ tag);
int PDF_Document_getLinearizedStatus(PDF_DOC doc);

String ^PDF_Document_getOutlineLabel(PDF_DOC doc, PDF_OUTLINE outlinenode);
int PDF_Document_getOutlineDest( PDF_DOC doc, PDF_OUTLINE outlinenode );
void PDF_Document_getOutlineDest2(PDF_DOC doc, PDF_OUTLINE outlinenode, int* vals);
String^ PDF_Document_getOutlineFileLink(PDF_DOC doc, PDF_OUTLINE outlinenode);
PDF_OUTLINE PDF_Document_getOutlineChild(PDF_DOC doc, PDF_OUTLINE outlinenode);
PDF_OUTLINE PDF_Document_getOutlineNext(PDF_DOC doc, PDF_OUTLINE outlinenode);
bool PDF_Document_addOutlineChild(PDF_DOC doc, PDF_OUTLINE outlinenode, const wchar_t *label, int pageno, float top);
bool PDF_Document_addOutlineNext(PDF_DOC doc, PDF_OUTLINE outlinenode, const wchar_t *label, int pageno, float top);
bool PDF_Document_removeOutline(PDF_DOC doc, PDF_OUTLINE outlinenode);

String^ PDF_Document_getMeta(PDF_DOC doc, const char* tag);
bool PDF_Document_setMeta(PDF_DOC doc, const char* tag, const wchar_t* meta);
PDF_POINT PDF_Document_getPagesMaxSize(PDF_DOC doc);
float PDF_Document_getPageWidth( PDF_DOC doc, int pageno );
float PDF_Document_getPageHeight( PDF_DOC doc, int pageno );
int PDF_Document_getPageCount( PDF_DOC doc );
bool PDF_Document_getPageLabel(PDF_DOC doc, int pageno, wchar_t *wtxt, int wlen);
bool PDF_Document_setPageRotate(PDF_DOC doc, int pageno, int degree);
bool PDF_Document_changePageRect(PDF_DOC doc, int pageno, float dl, float dt, float dr, float db);
bool PDF_Document_save( PDF_DOC doc );
bool PDF_Document_saveAs( PDF_DOC doc, const char *dst );
bool PDF_Document_saveAsW(PDF_DOC doc, const wchar_t* dst);
bool PDF_Document_optimizeAsW(PDF_DOC doc, const wchar_t* dst, const unsigned char* opts, float img_dpi);
bool PDF_Document_encryptAsW(PDF_DOC doc, const wchar_t* dst, const wchar_t* upswd, const wchar_t* opswd, int perm, int method, const BYTE* id);
bool PDF_Document_isEncrypted( PDF_DOC doc );
int PDF_Document_verifySign(PDF_DOC doc, PDF_SIGN sign);
void PDF_Document_close( PDF_DOC doc );
PDF_PAGE PDF_Document_getPage( PDF_DOC doc, int pageno );
PDF_DOC_FONT PDF_Document_newFontCID( PDF_DOC doc, const char *name, int style );
float PDF_Document_getFontAscent( PDF_DOC doc, PDF_DOC_FONT font );
float PDF_Document_getFontDescent( PDF_DOC doc, PDF_DOC_FONT font );
PDF_DOC_GSTATE PDF_Document_newGState( PDF_DOC doc );
bool PDF_Document_setGStateStrokeAlpha( PDF_DOC doc, PDF_DOC_GSTATE state, int alpha );
bool PDF_Document_setGStateFillAlpha( PDF_DOC doc, PDF_DOC_GSTATE state, int alpha );
bool PDF_Document_setGStateStrokeDash(PDF_DOC doc, PDF_DOC_GSTATE state, const float *dash, int dash_cnt, float phase);
bool PDF_Document_setGStateBlendMode(PDF_DOC doc, PDF_DOC_GSTATE state, int bmode);

PDF_DOC_FORM PDF_Document_newForm(PDF_DOC doc);
PDF_PAGE_FONT PDF_Document_addFormResFont(PDF_DOC doc, PDF_DOC_FORM form, PDF_DOC_FONT font);
PDF_PAGE_IMAGE PDF_Document_addFormResImage(PDF_DOC doc, PDF_DOC_FORM form, PDF_DOC_IMAGE image);
PDF_PAGE_GSTATE PDF_Document_addFormResGState(PDF_DOC doc, PDF_DOC_FORM form, PDF_DOC_GSTATE gstate);
PDF_PAGE_FORM PDF_Document_addFormResForm(PDF_DOC doc, PDF_DOC_FORM form, PDF_DOC_FORM sub);
void PDF_Document_setFormContent(PDF_DOC doc, PDF_DOC_FORM form, float x, float y, float w, float h, PDF_PAGECONTENT content);
void PDF_Document_setFormTransparency(PDF_DOC doc, PDF_DOC_FORM form, bool isolate, bool knockout);
void PDF_Document_freeForm(PDF_DOC doc, PDF_DOC_FORM form);
void PDF_Document_setGenPDFA(PDF_DOC doc, bool gen);

PDF_PAGE PDF_Document_newPage( PDF_DOC doc, int pageno, float w, float h );
bool PDF_Document_removePage( PDF_DOC doc, int pageno );
PDF_IMPORTCTX PDF_Document_importStart( PDF_DOC doc, PDF_DOC doc_src );
bool PDF_Document_importPage( PDF_DOC doc, PDF_IMPORTCTX ctx, int srcno, int dstno );
bool PDF_Document_importPage2Page(PDF_DOC doc, PDF_IMPORTCTX ctx, int srcno, int dstno, const PDF_RECT* rect);
void PDF_Document_importEnd( PDF_DOC doc, PDF_IMPORTCTX ctx );
bool PDF_Document_movePage( PDF_DOC doc, int pageno1, int pageno2 );
PDF_DOC_IMAGE PDF_Document_newImage(PDF_DOC doc, WriteableBitmap ^bitmap, bool has_alpha, bool interpolate);
PDF_DOC_IMAGE PDF_Document_newImage2(PDF_DOC doc, SoftwareBitmap^ bitmap, bool has_alpha, bool interpolate);
PDF_DOC_IMAGE PDF_Document_newImageMatte(PDF_DOC doc, WriteableBitmap^ bitmap, unsigned int matte, bool interpolate);
PDF_DOC_IMAGE PDF_Document_newImage2Matte(PDF_DOC doc, SoftwareBitmap^ bitmap, unsigned int matte, bool interpolate);
PDF_DOC_IMAGE PDF_Document_newImageJPEG(PDF_DOC doc, const char *path, bool interpolate);
PDF_DOC_IMAGE PDF_Document_newImageJPX(PDF_DOC doc, const char *path, bool interpolate);

String ^PDF_Sign_getIssue(PDF_SIGN sign);
String ^ PDF_Sign_getSubject(PDF_SIGN sign);
long PDF_Sign_getVersion(PDF_SIGN sign);
String^ PDF_Sign_getName(PDF_SIGN sign);
String^ PDF_Sign_getLocation(PDF_SIGN sign);
String^ PDF_Sign_getReason(PDF_SIGN sign);
String^ PDF_Sign_getContact(PDF_SIGN sign);
String^ PDF_Sign_getModDT(PDF_SIGN sign);
Array<BYTE>^ PDF_Sign_getContent(PDF_SIGN sign);

int PDF_Page_sign(PDF_PAGE page, PDF_DOC_FORM appearence, const PDF_RECT *box, const char *cert_file, const char *pswd, const char *name, const char *reason, const char *location, const char *contact);
bool PDF_Page_getCropBox( PDF_PAGE page, PDF_RECT *box );
bool PDF_Page_getMediaBox( PDF_PAGE page, PDF_RECT *box );
void PDF_Page_close( PDF_PAGE page );

float PDF_Page_reflowStart(PDF_PAGE page, float width, float ratio, bool reflow_images);
bool PDF_Page_reflow(PDF_PAGE page, PDF_DIB dib, float orgx, float orgy);
int PDF_Page_reflowGetParaCount(PDF_PAGE page);
int PDF_Page_reflowGetCharCount(long page, int iparagraph);
float PDF_Page_reflowGetCharWidth(PDF_PAGE page, int iparagraph, int ichar);
float PDF_Page_reflowGetCharHeight(PDF_PAGE page, int iparagraph, int ichar);
int PDF_Page_reflowGetCharColor(PDF_PAGE page, int iparagraph, int ichar);
int PDF_Page_reflowGetCharUnicode(PDF_PAGE page, int iparagraph, int ichar);
PDF_RECT PDF_Page_reflowGetCharRect(PDF_PAGE page, int iparagraph, int ichar, int orgx, int orgy);
String ^PDF_Page_reflowGetText(PDF_PAGE page, int iparagraph1, int ichar1, int iparagraph2, int ichar2);
bool PDF_Page_reflowToBmp(PDF_PAGE page, PDF_BMP bitmap, float orgx, float orgy);

int PDF_Page_getPGEditorNodeCount(PDF_PAGE page);
void PDF_Page_setPGEditorModified(PDF_PAGE page, bool modified);
PDF_EDITNODE PDF_Page_getPGEditorNode1(PDF_PAGE page, int idx);
PDF_EDITNODE PDF_Page_getPGEditorNode2(PDF_PAGE page, float pdfx, float pdfy);
bool PDF_Page_renderWithPGEditor(PDF_PAGE page, PDF_DIB dib, PDF_MATRIX matrix, bool show_annots, int quality);
bool PDF_Page_updateWithPGEditor(PDF_PAGE page);
bool PDF_Page_cancelWithPGEditor(PDF_PAGE page);

void PDF_Page_renderPrepare( PDF_PAGE page, PDF_DIB dib );
bool PDF_Page_render( PDF_PAGE page, PDF_DIB dib, PDF_MATRIX matrix, bool show_annots, PDF_RENDER_MODE mode );
bool PDF_Page_renderToBmp( PDF_PAGE page, PDF_BMP bitmap, PDF_MATRIX matrix, bool show_annots, PDF_RENDER_MODE mode );
bool PDF_Page_renderAnnotToBmp(PDF_PAGE page, PDF_ANNOT annot, PDF_BMP bitmap);
void PDF_Page_renderCancel( PDF_PAGE page );
bool PDF_Page_renderIsFinished( PDF_PAGE page );
void PDF_Page_objsStart( PDF_PAGE page );
int PDF_Page_objsGetCharIndex( PDF_PAGE page, float x, float y );
int PDF_Page_objsGetCharCount( PDF_PAGE page );
int PDF_Page_objsGetString( PDF_PAGE page, int from, int to, char *buf, int len );
int PDF_Page_objsGetStringW( PDF_PAGE page, int from, int to, wchar_t *buf, int len );
void PDF_Page_objsGetCharRect( PDF_PAGE page, int index, PDF_RECT *rect );
const char *PDF_Page_objsGetCharFontName( PDF_PAGE page, int index );
int PDF_Page_objsAlignWord( PDF_PAGE page, int from, int dir );
bool PDF_Page_objsGetImageInfo(PDF_PAGE page, int index, int* info);
bool PDF_Page_objsSetImageJPEG(PDF_PAGE page, int index, String^ path, bool interpolate);
bool PDF_Page_objsSetImageJPX(PDF_PAGE page, int index, String^ path, bool interpolate);
bool PDF_Page_objsSetImageJPEGByMem(PDF_PAGE page, int index, const unsigned char* data, int len, bool interpolate);
bool PDF_Page_objsRemove(PDF_PAGE page, const int* ranges, int ranges_cnt, bool reload);

PDF_FINDER PDF_Page_findOpenW( PDF_PAGE page, const wchar_t *str, bool match_case, bool whole_word );
PDF_FINDER PDF_Page_findOpen2W(PDF_PAGE page, const wchar_t* str, bool match_case, bool whole_word, bool skip_blanks);
int PDF_Page_findGetCount( PDF_FINDER finder );
int PDF_Page_findGetFirstChar( PDF_FINDER finder, int index );
int PDF_Page_findGetEndChar(PDF_FINDER finder, int index);
void PDF_Page_findClose( PDF_FINDER finder );
int PDF_Page_getRotate(PDF_PAGE page);
int PDF_Page_getAnnotCount( PDF_PAGE page );
PDF_ANNOT PDF_Page_getAnnot( PDF_PAGE page, int index );
PDF_ANNOT PDF_Page_getAnnotFromPoint( PDF_PAGE page, float x, float y );
int PDF_Page_getAnnotSignStatus(PDF_PAGE page, PDF_ANNOT annot);
PDF_SIGN PDF_Page_getAnnotSign(PDF_PAGE page, PDF_ANNOT annot);
PDF_OBJ PDF_Page_getAnnotSignLock(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_setAnnotSignLock(PDF_PAGE page, PDF_ANNOT annot, PDF_OBJ obj);

bool PDF_Page_isAnnotLocked( PDF_PAGE page, PDF_ANNOT annot );
void PDF_Page_setAnnotLock(PDF_PAGE page, PDF_ANNOT annot, bool lock);
bool PDF_Page_isAnnotLockedContent( PDF_PAGE page, PDF_ANNOT annot );
bool PDF_Page_isAnnotHide( PDF_PAGE page, PDF_ANNOT annot );
void PDF_Page_setAnnotHide( PDF_PAGE page, PDF_ANNOT annot, bool hide );

int PDF_Page_getAnnotType( PDF_PAGE page, PDF_ANNOT annot );
int PDF_Page_signAnnotField(PDF_PAGE page, PDF_ANNOT annot, PDF_DOC_FORM appearence, const char *cert_file, const char *pswd, const char* name, const char *reason, const char *location, const char *contact);

int PDF_Page_getAnnotFieldType( PDF_PAGE page, PDF_ANNOT annot );
int PDF_Page_getAnnotFieldNameW( PDF_PAGE page, PDF_ANNOT annot, wchar_t *buf, int len );
int PDF_Page_getAnnotFieldNameWithNOW(PDF_PAGE page, PDF_ANNOT annot, wchar_t *buf, int len);
int PDF_Page_getAnnotFieldFullNameW( PDF_PAGE page, PDF_ANNOT annot, wchar_t *buf, int len );
int PDF_Page_getAnnotFieldFullName2W( PDF_PAGE page, PDF_ANNOT annot, wchar_t *buf, int len );
String ^PDF_Page_getAnnotFieldJS(PDF_PAGE page, PDF_ANNOT annot, int idx);
bool PDF_Page_isAnnotReadOnly(PDF_PAGE page, PDF_ANNOT annot);
void PDF_Page_setAnnotReadOnly(PDF_PAGE page, PDF_ANNOT annot, bool lock);
void PDF_Page_getAnnotRect( PDF_PAGE page, PDF_ANNOT annot, PDF_RECT *rect );
void PDF_Page_setAnnotRect( PDF_PAGE page, PDF_ANNOT annot, const PDF_RECT *rect );

PDF_PATH PDF_Page_getAnnotInkPath(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_setAnnotInkPath(PDF_PAGE page, PDF_ANNOT annot, PDF_PATH path);
int PDF_Page_getAnnotFillColor( PDF_PAGE page, PDF_ANNOT annot );
bool PDF_Page_setAnnotFillColor( PDF_PAGE page, PDF_ANNOT annot, int color );
int PDF_Page_getAnnotStrokeColor( PDF_PAGE page, PDF_ANNOT annot );
bool PDF_Page_setAnnotStrokeColor( PDF_PAGE page, PDF_ANNOT annot, int color );
float PDF_Page_getAnnotStrokeWidth( PDF_PAGE page, PDF_ANNOT annot );
bool PDF_Page_setAnnotStrokeWidth( PDF_PAGE page, PDF_ANNOT annot, float width );
int PDF_Page_getAnnotStrokeDash(PDF_PAGE page, PDF_ANNOT annot, float* dash, int max);
bool PDF_Page_setAnnotStrokeDash(PDF_PAGE page, PDF_ANNOT annot, const float *dash, int cnt);
bool PDF_Page_setAnnotIcon( PDF_PAGE page, PDF_ANNOT annot, int icon );
int PDF_Page_getAnnotIcon( PDF_PAGE page, PDF_ANNOT annot );

int PDF_Page_getAnnotDest( PDF_PAGE page, PDF_ANNOT annot );
String ^PDF_Page_getAnnotJS(PDF_PAGE page, PDF_ANNOT annot);
String ^PDF_Page_getAnnotURI(PDF_PAGE page, PDF_ANNOT annot);
String^ PDF_Page_getAnnot3D( PDF_PAGE page, PDF_ANNOT annot);
String^ PDF_Page_getAnnotMovie(PDF_PAGE page, PDF_ANNOT annot);
String^ PDF_Page_getAnnotSound(PDF_PAGE page, PDF_ANNOT annot);
String^ PDF_Page_getAnnotAttachment(PDF_PAGE page, PDF_ANNOT annot);
String^ PDF_Page_getAnnotRendition(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_getAnnot3DData( PDF_PAGE page, PDF_ANNOT annot, const char *path );
bool PDF_Page_getAnnotMovieData( PDF_PAGE page, PDF_ANNOT annot, const char *path );
bool PDF_Page_getAnnotSoundData( PDF_PAGE page, PDF_ANNOT annot, int *paras, const char *path );
bool PDF_Page_getAnnotAttachmentData( PDF_PAGE page, PDF_ANNOT annot, const char *path );
bool PDF_Page_getAnnotRenditionData(PDF_PAGE page, PDF_ANNOT annot, const char* path);
int PDF_Page_getAnnotRichMediaItemCount(PDF_PAGE page, PDF_ANNOT annot);
int PDF_Page_getAnnotRichMediaItemActived(PDF_PAGE page, PDF_ANNOT annot);
int PDF_Page_getAnnotRichMediaItemType(PDF_PAGE page, PDF_ANNOT annot, int idx);
String ^PDF_Page_getAnnotRichMediaItemAsset(PDF_PAGE page, PDF_ANNOT annot, int idx);
String ^PDF_Page_getAnnotRichMediaItemPara(PDF_PAGE page, PDF_ANNOT annot, int idx);
String ^PDF_Page_getAnnotRichMediaItemSource(PDF_PAGE page, PDF_ANNOT annot, int idx);
bool PDF_Page_getAnnotRichMediaItemSourceData(PDF_PAGE page, PDF_ANNOT annot, int idx, String ^save_path);
bool PDF_Page_getAnnotRichMediaData(PDF_PAGE page, PDF_ANNOT annot, String ^asset, String ^save_path);

String^ PDF_Page_getAnnotFileLink(PDF_PAGE page, PDF_ANNOT annot);
String^ PDF_Page_getAnnotRemoteDest(PDF_PAGE page, PDF_ANNOT annot);
PDF_ANNOT PDF_Page_getAnnotPopup(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_getAnnotPopupOpen(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_setAnnotPopupOpen(PDF_PAGE page, PDF_ANNOT annot, bool open);
int PDF_Page_getAnnotReplyCount(PDF_PAGE page, PDF_ANNOT annot);
PDF_ANNOT PDF_Page_getAnnotReply(PDF_PAGE page, PDF_ANNOT annot, int idx);
String^ PDF_Page_getAnnotPopupSubject(PDF_PAGE page, PDF_ANNOT annot);
String^ PDF_Page_getAnnotPopupText(PDF_PAGE page, PDF_ANNOT annot);
String^ PDF_Page_getAnnotPopupLabel(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_setAnnotPopupSubjectW( PDF_PAGE page, PDF_ANNOT annot, const wchar_t *subj );
bool PDF_Page_setAnnotPopupTextW( PDF_PAGE page, PDF_ANNOT annot, const wchar_t *text );
bool PDF_Page_setAnnotPopupLabelW(PDF_PAGE page, PDF_ANNOT annot, const wchar_t *text);
PDF_PATH PDF_Page_getAnnotPolygonPath(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_setAnnotPolygonPath(PDF_PAGE page, PDF_ANNOT annot, PDF_PATH path);
PDF_PATH PDF_Page_getAnnotPolylinePath(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_setAnnotPolylinePath(PDF_PAGE page, PDF_ANNOT annot, PDF_PATH path);
bool PDF_Page_getAnnotLinePoint(PDF_PAGE page, PDF_ANNOT annot, int idx, PDF_POINT* pt);
bool PDF_Page_setAnnotLinePoint(PDF_PAGE page, PDF_ANNOT annot, float x1, float y1, float x2, float y2);
int PDF_Page_getAnnotLineStyle(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_setAnnotLineStyle(PDF_PAGE page, PDF_ANNOT annot, int style);

int PDF_Page_getAnnotEditType( PDF_PAGE page, PDF_ANNOT annot );
bool PDF_Page_getAnnotEditTextRect( PDF_PAGE page, PDF_ANNOT annot, PDF_RECT *rect );
float PDF_Page_getAnnotEditTextSize( PDF_PAGE page, PDF_ANNOT annot );
bool PDF_Page_setAnnotEditTextSize(PDF_PAGE page, PDF_ANNOT annot, float fsize);
int PDF_Page_getAnnotEditTextAlign(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_setAnnotEditTextAlign(PDF_PAGE page, PDF_ANNOT annot, int align);

String^ PDF_Page_getAnnotEditText(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_setAnnotEditFont(PDF_PAGE page, PDF_ANNOT annot, PDF_DOC_FONT font);
bool PDF_Page_setAnnotEditTextW( PDF_PAGE page, PDF_ANNOT annot, const wchar_t *text );
unsigned int PDF_Page_getAnnotEditTextColor(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_setAnnotEditTextColor(PDF_PAGE page, PDF_ANNOT annot, unsigned int color);
int PDF_Page_getAnnotComboItemCount( PDF_PAGE page, PDF_ANNOT annot );
String^ PDF_Page_getAnnotComboItem(PDF_PAGE page, PDF_ANNOT annot, int item);
int PDF_Page_getAnnotComboItemSel( PDF_PAGE page, PDF_ANNOT annot );
bool PDF_Page_setAnnotComboItem( PDF_PAGE page, PDF_ANNOT annot, int item );
int PDF_Page_getAnnotListItemCount( PDF_PAGE page, PDF_ANNOT annot );
String^ PDF_Page_getAnnotListItem(PDF_PAGE page, PDF_ANNOT annot, int item);
int PDF_Page_getAnnotListSels( PDF_PAGE page, PDF_ANNOT annot, int *sels, int sels_max );
bool PDF_Page_setAnnotListSels( PDF_PAGE page, PDF_ANNOT annot, const int *sels, int sels_cnt );
int PDF_Page_getAnnotCheckStatus( PDF_PAGE page, PDF_ANNOT annot );
bool PDF_Page_setAnnotCheckValue( PDF_PAGE page, PDF_ANNOT annot, bool check );
bool PDF_Page_setAnnotRadio( PDF_PAGE page, PDF_ANNOT annot );
bool PDF_Page_getAnnotReset( PDF_PAGE page, PDF_ANNOT annot );
bool PDF_Page_setAnnotReset( PDF_PAGE page, PDF_ANNOT annot );
String ^PDF_Page_getAnnotSubmitTarget( PDF_PAGE page, PDF_ANNOT annot );
bool PDF_Page_getAnnotSubmitParaW( PDF_PAGE page, PDF_ANNOT annot, wchar_t *para, int len );

bool PDF_Page_moveAnnot( PDF_PAGE PDF_Page_src, PDF_PAGE PDF_Page_dst, PDF_ANNOT annot, const PDF_RECT *rect );
bool PDF_Page_copyAnnot( PDF_PAGE page, PDF_ANNOT annot, const PDF_RECT *rect );
bool PDF_Page_removeAnnot( PDF_PAGE page, PDF_ANNOT annot );

bool PDF_Page_addFieldButton(PDF_PAGE page, const PDF_RECT* rect, String^ name, String^ label, PDF_DOC_FORM app);
bool PDF_Page_addFieldCheck(PDF_PAGE page, const PDF_RECT* rect, String^ name, String^ val, PDF_DOC_FORM app_on, PDF_DOC_FORM app_off);
bool PDF_Page_addFieldRadio(PDF_PAGE page, const PDF_RECT* rect, String^ name, String^ val, PDF_DOC_FORM app_on, PDF_DOC_FORM app_off);
bool PDF_Page_addFieldCombo(PDF_PAGE page, const PDF_RECT* rect, String^ name, const Array<String^>^ opts);
bool PDF_Page_addFieldList(PDF_PAGE page, const PDF_RECT* rect, String^ name, const Array<String^>^ opts, bool multi_sel);
bool PDF_Page_addFieldEditbox(PDF_PAGE page, const PDF_RECT* rect, String^ name, bool multi_line, bool password);
bool PDF_Page_addFieldSign(PDF_PAGE page, const PDF_RECT* rect, String^ name);

int PDF_Page_exportAnnot(PDF_PAGE page, PDF_ANNOT annot, unsigned char *data, int data_len);
bool PDF_Page_importAnnot(PDF_PAGE page, const PDF_RECT *rect, const unsigned char *data, int data_len);
PDF_OBJ_REF PDF_Page_getAnnotRef(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_addAnnot(PDF_PAGE page, PDF_OBJ_REF ref, int index);
bool PDF_Page_addAnnotPopup(PDF_PAGE page, PDF_ANNOT parent, const PDF_RECT *rect, bool open);
bool PDF_Page_addAnnotMarkup2(PDF_PAGE page, int ci1, int ci2, int color, int type);
bool PDF_Page_addAnnotMarkup( PDF_PAGE page, PDF_MATRIX matrix, const PDF_RECT *rects, int rects_cnt, int color, int type );
bool PDF_Page_addAnnotGoto( PDF_PAGE page, PDF_MATRIX matrix, const PDF_RECT *rect, int pageno, float top );
bool PDF_Page_addAnnotGoto2( PDF_PAGE page, const PDF_RECT *rect, int pageno, float top );
bool PDF_Page_addAnnotUri( PDF_PAGE page, PDF_MATRIX matrix, const PDF_RECT *rect, const char *uri );
bool PDF_Page_addAnnotURI2( PDF_PAGE page, const PDF_RECT *rect, const char *uri );
bool PDF_Page_addAnnotInk( PDF_PAGE page, PDF_MATRIX matrix, PDF_INK hand, float orgx, float orgy );
bool PDF_Page_addAnnotInk2( PDF_PAGE page, PDF_INK hand );
bool PDF_Page_addAnnotPolygon(PDF_PAGE page, PDF_PATH hand, int color, int fill_color, float width);
bool PDF_Page_addAnnotPolyline(PDF_PAGE page, PDF_PATH hand, int style1, int style2, int color, int fill_color, float width);
bool PDF_Page_addAnnotLine( PDF_PAGE page, PDF_MATRIX matrix, const PDF_POINT *pt1, const PDF_POINT *pt2, int style1, int style2, float width, int color, int icolor );
bool PDF_Page_addAnnotLine2( PDF_PAGE page, const PDF_POINT *pt1, const PDF_POINT *pt2, int style1, int style2, float width, int color, int icolor );
bool PDF_Page_addAnnotRect( PDF_PAGE page, PDF_MATRIX matrix, const PDF_RECT *rect, float width, int color, int icolor );
bool PDF_Page_addAnnotRect2( PDF_PAGE page, const PDF_RECT *rect, float width, int color, int icolor );
bool PDF_Page_addAnnotEllipse( PDF_PAGE page, PDF_MATRIX matrix, const PDF_RECT *rect, float width, int color, int icolor );
bool PDF_Page_addAnnotEllipse2( PDF_PAGE page, const PDF_RECT *rect, float width, int color, int icolor );
bool PDF_Page_addAnnotText( PDF_PAGE page, PDF_MATRIX matrix, float x, float y );
bool PDF_Page_addAnnotText2( PDF_PAGE page, float x, float y );
bool PDF_Page_addAnnotEditbox( PDF_PAGE page, PDF_MATRIX matrix, const PDF_RECT *rect, int line_clr, float line_w, int fill_clr, float tsize, int text_clr );
bool PDF_Page_addAnnotEditbox2( PDF_PAGE page, const PDF_RECT *rect, int line_clr, float line_w, int fill_clr, float tsize, int text_clr );
bool PDF_Page_addAnnotBitmap( PDF_PAGE page, PDF_MATRIX matrix, PDF_DOC_IMAGE img, const PDF_RECT *rect );
bool PDF_Page_addAnnotBitmap2( PDF_PAGE page, PDF_DOC_IMAGE img, const PDF_RECT *rect );
bool PDF_Page_addAnnotAttachment( PDF_PAGE page, const char *path, int icon, const PDF_RECT *rect );
bool PDF_Page_addAnnotRichMedia(PDF_PAGE page, String ^path_player, String ^path_content, int type, PDF_DOC_IMAGE dimage, const PDF_RECT *rect);


PDF_PAGECONTENT PDF_PageContent_create();
void PDF_PageContent_gsSave( PDF_PAGECONTENT content );
void PDF_PageContent_gsRestore( PDF_PAGECONTENT content );
void PDF_PageContent_gsSet( PDF_PAGECONTENT content, PDF_PAGE_GSTATE gs );
void PDF_PageContent_gsSetMatrix( PDF_PAGECONTENT content, PDF_MATRIX mat );
void PDF_PageContent_textBegin( PDF_PAGECONTENT content );
void PDF_PageContent_textEnd( PDF_PAGECONTENT content );
void PDF_PageContent_drawImage( PDF_PAGECONTENT content, PDF_PAGE_IMAGE img );
void PDF_PageContent_drawForm(PDF_PAGECONTENT content, PDF_PAGE_FORM form);
PDF_POINT PDF_PageContent_textGetSizeW(PDF_PAGECONTENT content, PDF_PAGE_FONT font, const wchar_t *text, float width, float height, float char_space, float word_space);
void PDF_PageContent_drawTextW( PDF_PAGECONTENT content, const wchar_t *text );
int PDF_PageContent_drawText2W(PDF_PAGECONTENT content, const wchar_t* text, int align, float width);
int PDF_PageContent_drawText3W(PDF_PAGECONTENT content, const wchar_t* text, int align, float width, int max_lines);
void PDF_PageContent_strokePath( PDF_PAGECONTENT content, PDF_PATH path );
void PDF_PageContent_fillPath( PDF_PAGECONTENT content, PDF_PATH path, bool winding );
void PDF_PageContent_clipPath( PDF_PAGECONTENT content, PDF_PATH path, bool winding );
void PDF_PageContent_setFillColor( PDF_PAGECONTENT content, int color );
void PDF_PageContent_setStrokeColor( PDF_PAGECONTENT content, int color );
void PDF_PageContent_setStrokeCap( PDF_PAGECONTENT content, int cap );
void PDF_PageContent_setStrokeJoin( PDF_PAGECONTENT content, int join );
void PDF_PageContent_setStrokeWidth( PDF_PAGECONTENT content, float w );
void PDF_PageContent_setStrokeMiter( PDF_PAGECONTENT content, float miter );
void PDF_PageContent_setStrokeDash(PDF_PAGECONTENT content, const float* dash, int dash_cnt, float phase);
void PDF_PageContent_textSetCharSpace( PDF_PAGECONTENT content, float space );
void PDF_PageContent_textSetWordSpace( PDF_PAGECONTENT content, float space );
void PDF_PageContent_textSetLeading( PDF_PAGECONTENT content, float leading );
void PDF_PageContent_textSetRise( PDF_PAGECONTENT content, float rise );
void PDF_PageContent_textSetHScale( PDF_PAGECONTENT content, int scale );
void PDF_PageContent_textNextLine( PDF_PAGECONTENT content );
void PDF_PageContent_textMove( PDF_PAGECONTENT content, float x, float y );
void PDF_PageContent_textSetFont( PDF_PAGECONTENT content, PDF_PAGE_FONT font, float size );
void PDF_PageContent_textSetRenderMode( PDF_PAGECONTENT content, int mode );
void PDF_PageContent_destroy( PDF_PAGECONTENT content );
void PDF_PageContent_tagBlockStart(PDF_PAGECONTENT content, PDF_TAG block);
void PDF_PageContent_tagBlockEnd(PDF_PAGECONTENT content);

PDF_TAG PDF_Page_newTagBlock(PDF_PAGE page, PDF_TAG parent, String^ tag);
PDF_PAGE_FONT PDF_Page_addResFont( PDF_PAGE page, PDF_DOC_FONT font );
PDF_PAGE_IMAGE PDF_Page_addResImage( PDF_PAGE page, PDF_DOC_IMAGE image );
PDF_PAGE_GSTATE PDF_Page_addResGState( PDF_PAGE page, PDF_DOC_GSTATE gstate );
PDF_PAGE_FORM PDF_Page_addResForm(PDF_PAGE page, PDF_DOC_FORM form);
bool PDF_Page_flate(PDF_PAGE page);
bool PDF_Page_flateAnnot(PDF_PAGE page, PDF_ANNOT annot);
bool PDF_Page_addContent( PDF_PAGE page, PDF_PAGECONTENT content, bool flush );

void PDF_EditNode_destroy(PDF_EDITNODE enode);
void PDF_EditNode_delete(PDF_EDITNODE enode);
int PDF_EditNode_getType(PDF_EDITNODE enode);
void PDF_EditNode_updateRect(PDF_EDITNODE enode);
bool PDF_EditNode_getRect(PDF_EDITNODE enode, PDF_RECT* ret);
void PDF_EditNode_setRect(PDF_EDITNODE enode, const PDF_RECT* rect);
long long PDF_EditNode_getCharPos(PDF_EDITNODE enode, float pdfx, float pdfy);
long long PDF_EditNode_getCharPrev(PDF_EDITNODE enode, long long pos);
long long PDF_EditNode_getCharNext(PDF_EDITNODE enode, long long pos);
long long PDF_EditNode_getCharPrevLine(PDF_EDITNODE enode, float y, long long pos);
long long PDF_EditNode_getCharNextLine(PDF_EDITNODE enode, float y, long long pos);
long long PDF_EditNode_getCharBegLine(PDF_EDITNODE enode, long long pos);
long long PDF_EditNode_getCharEndLine(PDF_EDITNODE enode, long long pos);
bool PDF_EditNode_getCharRect(PDF_EDITNODE enode, long long pos, PDF_RECT* ret);
void PDF_EditNode_charDelete(PDF_EDITNODE enode, long long start, long long end);
long long PDF_EditNode_charInsert(PDF_EDITNODE enode, long long pos, String ^val);
String^ PDF_EditNode_charGetString(PDF_EDITNODE enode, long long pos0, long long pos1);
void PDF_EditNode_charReturn(PDF_EDITNODE enode, long long pos);
void PDF_EditNode_setDefFont(String^ fname);
void PDF_EditNode_setDefCJKFont(String^ fname);

PDF_OBJ PDF_Obj_create();
void PDF_Obj_destroy(PDF_OBJ hand);
int PDF_Obj_dictGetItemCount(PDF_OBJ hand);
const char *PDF_Obj_dictGetItemName(PDF_OBJ hand, int index);
PDF_OBJ PDF_Obj_dictGetItemByIndex(PDF_OBJ hand, int index);
PDF_OBJ PDF_Obj_dictGetItemByName(PDF_OBJ hand, const char *name);
void PDF_Obj_dictSetItem(PDF_OBJ hand, const char *name);
void PDF_Obj_dictRemoveItem(PDF_OBJ hand, const char *name);
int PDF_Obj_arrayGetItemCount(PDF_OBJ hand);
PDF_OBJ PDF_Obj_arrayGetItem(PDF_OBJ hand, int index);
void PDF_Obj_arrayAppendItem(PDF_OBJ hand);
void PDF_Obj_arrayInsertItem(PDF_OBJ hand, int index);
void PDF_Obj_arrayRemoveItem(PDF_OBJ hand, int index);
void PDF_Obj_arrayClear(PDF_OBJ hand);
bool PDF_Obj_getBoolean(PDF_OBJ hand);
void PDF_Obj_setBoolean(PDF_OBJ hand, bool v);
int PDF_Obj_getInt(PDF_OBJ hand);
void PDF_Obj_setInt(PDF_OBJ hand, int v);
float PDF_Obj_getReal(PDF_OBJ hand);
void PDF_Obj_setReal(PDF_OBJ hand, float v);
const char *PDF_Obj_getName(PDF_OBJ hand);
void PDF_Obj_setName(PDF_OBJ hand, const char *v);
const char *PDF_Obj_getAsciiString(PDF_OBJ hand);
String ^PDF_Obj_getTextString(PDF_OBJ hand);
unsigned char *PDF_Obj_getHexString(PDF_OBJ hand, int *len);
void PDF_Obj_setAsciiString(PDF_OBJ hand, const char *v);
void PDF_Obj_setTextString(PDF_OBJ hand, const wchar_t *v);
void PDF_Obj_setHexString(PDF_OBJ hand, unsigned char *v, int len);
PDF_OBJ_REF PDF_Obj_getReference(PDF_OBJ hand);
void PDF_Obj_setReference(PDF_OBJ hand, PDF_OBJ_REF v);
int PDF_Obj_getType(PDF_OBJ hand);
PDF_OBJ PDF_Document_advGetObj(PDF_DOC doc, PDF_OBJ_REF ref);
PDF_OBJ_REF PDF_Document_advNewIndirectObj(PDF_DOC doc);
PDF_OBJ_REF PDF_Document_advNewIndirectObjWithData(PDF_DOC doc, PDF_OBJ PDF_Obj_hand);
PDF_OBJ_REF PDF_Document_advGetRef(PDF_DOC doc);
void PDF_Document_advReload(PDF_DOC doc);
PDF_OBJ_REF PDF_Document_advNewFlateStream(PDF_DOC doc, const unsigned char *source, int len);
PDF_OBJ_REF PDF_Document_advNewRawStream(PDF_DOC doc, const unsigned char *source, int len);
PDF_OBJ_REF PDF_Page_advGetAnnotRef(PDF_PAGE page, PDF_ANNOT annot);
PDF_OBJ_REF PDF_Page_advGetRef(PDF_PAGE page);
void PDF_Page_advReloadAnnot(PDF_PAGE page, PDF_ANNOT annot);
void PDF_Page_advReload(PDF_PAGE page);

#ifdef __cplusplus
}
#endif

#endif
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
