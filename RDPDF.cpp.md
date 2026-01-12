---
title: RDPDF.cpp

---

# RDDLIb/RDPDF.cpp






## Source code

```cpp
#include "pch.h"
#include "RDPDF.h"
#include "SHCore.h"
using namespace RDDLib::pdf;

PDFResForm^ PDFDocForm::AddResForm(PDFDocForm^ sub)
{
    PDF_PAGE_FORM hand = PDF_Document_addFormResForm(m_doc->m_doc, m_form, sub->m_form);
    if (!hand) return nullptr;
    PDFResForm^ form = ref new PDFResForm();
    form->m_form = hand;
    return form;
}

PDFResFont^ PDFDocForm::AddResFont(PDFDocFont^ font)
{
    PDF_PAGE_FONT hand = PDF_Document_addFormResFont(m_doc->m_doc, m_form, font->m_font);
    if (!hand) return nullptr;
    PDFResFont^ pf = ref new PDFResFont();
    pf->m_font = hand;
    return pf;
}

PDFResGState^ PDFDocForm::AddResGState(PDFDocGState^ gs)
{
    PDF_PAGE_GSTATE hand = PDF_Document_addFormResGState(m_doc->m_doc, m_form, gs->m_gs);
    if (!hand) return nullptr;
    PDFResGState^ pgs = ref new PDFResGState();
    pgs->m_gs = hand;
    return pgs;
}

PDFResImage^ PDFDocForm::AddResImage(PDFDocImage^ img)
{
    PDF_PAGE_IMAGE hand = PDF_Document_addFormResImage(m_doc->m_doc, m_form, img->m_image);
    if (!hand) return nullptr;
    PDFResImage^ pi = ref new PDFResImage();
    pi->m_image = hand;
    return pi;
}

void PDFDocForm::SetContent(PDFPageContent^ content, float x, float y, float w, float h)
{
    PDF_Document_setFormContent(m_doc->m_doc, m_form, x, y, w, h, content->m_content);
}

PDFDoc::PDFDoc()
{
    m_doc = NULL;
    m_inner = NULL;
}
PDFDoc::~PDFDoc()
{
    Close();
}

RD_ERROR PDFDoc::Open(IRandomAccessStream^ stream, String^ password)
{
    PDF_ERR err;
    char* pswd = cvt_str_cstr(password);
    m_doc = PDF_Document_open(stream, pswd, &err);
    free(pswd);
    if (m_doc) return RD_ERROR::err_ok;
    else return (RD_ERROR)err;
}

RD_ERROR PDFDoc::OpenStream(IRDStream^ stream, String^ password)
{
    if (!stream) return RD_ERROR::err_invalid_para;
    PDF_ERR err;
    char* pswd = cvt_str_cstr(password);
    m_inner = new PDFStreamInner;
    m_inner->Open(stream);
    m_doc = PDF_Document_openStream(m_inner, pswd, &err);
    free(pswd);
    if (m_doc) return RD_ERROR::err_ok;
    else return (RD_ERROR)err;
}

RD_ERROR PDFDoc::OpenPath(String^ path, String^ password)
{
    if (!path) return RD_ERROR::err_invalid_para;
    PDF_ERR err;
    char* pswd = cvt_str_cstr(password);
    m_doc = PDF_Document_openPathW(path->Data(), pswd, &err);
    free(pswd);
    if (m_doc) return RD_ERROR::err_ok;
    else return (RD_ERROR)err;
}

String^ PDFDoc::GetMeta(String^ tag)
{
    if (!tag) return nullptr;
    char* ctag = cvt_str_cstr(tag);
    int wlen = 1024;
    String^ meta = PDF_Document_getMeta(m_doc, ctag);
    free(ctag);
    return meta;
}

bool PDFDoc::SetMeta(String^ tag, String^ val)
{
    if (!tag || !val) return false;
    char* ctag = cvt_str_cstr(tag);
    bool ret = PDF_Document_setMeta(m_doc, ctag, val->Data());
    free(ctag);
    return ret;
}

String^ PDFDoc::ExportForm()
{
    char txt[2048];
    if (!PDF_Document_exportForm(m_doc, txt, 2048)) return nullptr;
    wchar_t wtxt[2048];
    ::MultiByteToWideChar(CP_UTF8, 0, txt, -1, wtxt, 2047);
    return ref new String(wtxt);
}

String^ PDFDoc::ExportXFDF(String^ href)
{
    return PDF_Document_exportXFDF(m_doc, href);
}

bool PDFDoc::ImportXFDF(String^ xfdf)
{
    return PDF_Document_importXFDF(m_doc, xfdf);
}

PDFPage^ PDFDoc::GetPage(int pageno)
{
    PDF_PAGE page = PDF_Document_getPage(m_doc, pageno);
    if (page)
    {
        PDFPage^ pg = ref new PDFPage();
        pg->m_page = page;
        //pg->m_doc = this;
        return pg;
    }
    else
        return nullptr;
}

PDFOutline^ PDFDoc::GetRootOutline()
{
    PDF_OUTLINE outline = PDF_Document_getOutlineNext(m_doc, NULL);
    if (outline)
    {
        PDFOutline^ otl = ref new PDFOutline();
        otl->m_doc = this;
        otl->m_outline = outline;
        return otl;
    }
    else return nullptr;
}

Boolean PDFDoc::AddRootOutline(String^ label, int dest, float y)
{
    return PDF_Document_addOutlineNext(m_doc, NULL, label->Data(), dest, y);
}

Boolean PDFDoc::Save()
{
    return PDF_Document_save(m_doc);
}

void PDFDoc::Close()
{
    PDF_Document_close(m_doc);
    m_doc = NULL;
    if (m_inner)
    {
        m_inner->Close();
        delete m_inner;
    }
    m_inner = NULL;
}

float PDFDoc::GetPageWidth(int pageno)
{
    return PDF_Document_getPageWidth(m_doc, pageno);
}

float PDFDoc::GetPageHeight(int pageno)
{
    return PDF_Document_getPageHeight(m_doc, pageno);
}

PDFDocImage^ PDFDoc::NewImage(WriteableBitmap^ bitmap, bool has_alpha, bool interpolate)
{
    PDF_DOC_IMAGE image = PDF_Document_newImage(m_doc, bitmap, has_alpha, interpolate);
    if (image)
    {
        PDFDocImage^ img = ref new PDFDocImage();
        img->m_image = image;
        return img;
    }
    else return nullptr;
}

PDFDocImage^ PDFDoc::NewImage(SoftwareBitmap^ bitmap, bool has_alpha, bool interpolate)
{
    PDF_DOC_IMAGE image = PDF_Document_newImage2(m_doc, bitmap, has_alpha, interpolate);
    if (image)
    {
        PDFDocImage^ img = ref new PDFDocImage();
        img->m_image = image;
        return img;
    }
    else return nullptr;
}

PDFDocImage^ PDFDoc::NewImage(WriteableBitmap^ bitmap, unsigned int matte, bool interpolate)
{
    PDF_DOC_IMAGE image = PDF_Document_newImageMatte(m_doc, bitmap, matte, interpolate);
    if (image)
    {
        PDFDocImage^ img = ref new PDFDocImage();
        img->m_image = image;
        return img;
    }
    else return nullptr;
}

PDFDocImage^ PDFDoc::NewImage(SoftwareBitmap^ bitmap, unsigned int matte, bool interpolate)
{
    PDF_DOC_IMAGE image = PDF_Document_newImage2Matte(m_doc, bitmap, matte, interpolate);
    if (image)
    {
        PDFDocImage^ img = ref new PDFDocImage();
        img->m_image = image;
        return img;
    }
    else return nullptr;
}

PDFDocImage^ PDFDoc::NewImageJPEG(String^ path, bool interpolate)
{
    char* cpath = cvt_str_cstr(path);
    PDF_DOC_IMAGE image = PDF_Document_newImageJPEG(m_doc, cpath, interpolate);
    free(cpath);
    if (image)
    {
        PDFDocImage^ img = ref new PDFDocImage();
        img->m_image = image;
        return img;
    }
    else return nullptr;
}

PDFDocImage^ PDFDoc::NewImageJPX(String^ path, bool interpolate)
{
    char* cpath = cvt_str_cstr(path);
    PDF_DOC_IMAGE image = PDF_Document_newImageJPX(m_doc, cpath, interpolate);
    free(cpath);
    if (image)
    {
        PDFDocImage^ img = ref new PDFDocImage();
        img->m_image = image;
        return img;
    }
    else return nullptr;
}

PDFDocFont^ PDFDoc::NewFontCID(String^ name, int style)
{
    char* fname = cvt_str_cstr(name);
    PDF_DOC_FONT font = PDF_Document_newFontCID(m_doc, fname, style);
    free(fname);
    if (font)
    {
        PDFDocFont^ fnt = ref new PDFDocFont();
        fnt->m_font = font;
        fnt->m_doc = this;
        return fnt;
    }
    else return nullptr;
}

PDFDocGState^ PDFDoc::NewGState()
{
    PDF_DOC_GSTATE gs = PDF_Document_newGState(m_doc);
    if (gs)
    {
        PDFDocGState^ state = ref new PDFDocGState();
        state->m_gs = gs;
        state->m_doc = this;
        return state;
    }
    else return nullptr;
}

PDFDocForm^ PDFDoc::NewForm()
{
    PDF_DOC_FORM hand = PDF_Document_newForm(m_doc);
    if (!hand) return nullptr;
    PDFDocForm^ form = ref new PDFDocForm();
    form->m_doc = this;
    form->m_form = hand;
    return form;
}

Boolean PDFDoc::RemovePage(int pageno)
{
    return PDF_Document_removePage(m_doc, pageno);
}

Boolean PDFDoc::MovePage(int srcno, int dstno)
{
    return PDF_Document_movePage(m_doc, srcno, dstno);
}

PDFPage^ PDFDoc::NewPage(int pageno, float w, float h)
{
    PDF_PAGE pg = PDF_Document_newPage(m_doc, pageno, w, h);
    if (pg)
    {
        PDFPage^ page = ref new PDFPage();
        //page->m_doc = this;
        page->m_page = pg;
        return page;
    }
    else return nullptr;
}

PDFImportCtx^ PDFDoc::ImportStart(PDFDoc^ src)
{
    PDF_IMPORTCTX ctx = PDF_Document_importStart(m_doc, src->m_doc);
    if (ctx)
    {
        PDFImportCtx^ ictx = ref new PDFImportCtx();
        ictx->m_doc = this;
        ictx->m_ctx = ctx;
        return ictx;
    }
    else return nullptr;
}

int PDFDoc::VerifySign(PDFSign^ sign)
{
    if (!sign) return -1;
    return PDF_Document_verifySign(m_doc, sign->m_sign);
}


PDFOutline^ PDFOutline::GetNext()
{
    PDF_OUTLINE otl = PDF_Document_getOutlineNext(m_doc->m_doc, m_outline);
    if (otl)
    {
        PDFOutline^ outline = ref new PDFOutline();
        outline->m_doc = m_doc;
        outline->m_outline = otl;
        return outline;
    }
    else return nullptr;
}

PDFOutline^ PDFOutline::GetChild()
{
    PDF_OUTLINE otl = PDF_Document_getOutlineChild(m_doc->m_doc, m_outline);
    if (otl)
    {
        PDFOutline^ outline = ref new PDFOutline();
        outline->m_doc = m_doc;
        outline->m_outline = otl;
        return outline;
    }
    else return nullptr;
}

Boolean PDFOutline::AddNext(String^ label, int dest, float y)
{
    return PDF_Document_addOutlineNext(m_doc->m_doc, m_outline, label->Data(), dest, y);
}

Boolean PDFOutline::AddChild(String^ label, int dest, float y)
{
    return PDF_Document_addOutlineChild(m_doc->m_doc, m_outline, label->Data(), dest, y);
}

Boolean PDFOutline::RemoveFromDoc()
{
    bool ret = PDF_Document_removeOutline(m_doc->m_doc, m_outline);
    if (ret)
    {
        m_outline = NULL;
        m_doc = nullptr;
    }
    return ret;
}

PDFAnnot^ PDFPage::GetAnnot(int index)
{
    PDF_ANNOT annot = PDF_Page_getAnnot(m_page, index);
    if (annot)
    {
        PDFAnnot^ annot1 = ref new PDFAnnot();
        annot1->m_annot = annot;
        annot1->m_page = this;
        return annot1;
    }
    else return nullptr;
}

PDFAnnot^ PDFPage::GetAnnot(float x, float y)
{
    PDF_ANNOT annot = PDF_Page_getAnnotFromPoint(m_page, x, y);
    if (annot)
    {
        PDFAnnot^ annot1 = ref new PDFAnnot();
        annot1->m_annot = annot;
        annot1->m_page = this;
        return annot1;
    }
    else return nullptr;
}

Boolean PDFPage::AddAnnotPopup(PDFAnnot^ parent, RDRect rect, bool open)
{
    return PDF_Page_addAnnotPopup(m_page, parent->m_annot, (const PDF_RECT*)&rect, open);
}
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
