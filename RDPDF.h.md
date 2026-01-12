---
title: RDPDF.h

---

# RDDLIb/RDPDF.h



## Namespaces

| Name           |
| -------------- |
| **[RDDLib](RDDLib)**  |
| **[RDDLib::pdf](RDDLib.pdf)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[RDDLib::pdf::PDFRef](RDDLib.pdf.PDFRef)** <br>value to record object reference.  |
| struct | **[RDDLib::pdf::PDFTextRet](RDDLib.pdf.PDFTextRet)** <br>value to record text layout results.  |
| interface | **[RDDLib::pdf::PDFJSDelegate](RDDLib.pdf.PDFJSDelegate)**  |
| class | **[RDDLib::pdf::sealed](RDDLib.pdf.sealed)** <br>class for HTML exporting.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| char * | **[cvt_str_cstr](RDPDF.h#function-cvt-str-cstr)**(String ^ str) |
| String | **[cvt_cstr_str](RDPDF.h#function-cvt-cstr-str)**(const char * str) |


## Functions Documentation

### function cvt_str_cstr

```cpp
char * cvt_str_cstr(
    String ^ str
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

#include "UWPPDF.h"
#include "RDCom.h"
#include <stdlib.h>
#include <windows.h>

using namespace Platform;
using namespace Windows::Graphics::Imaging;
using namespace RDDLib::comm;
char *cvt_str_cstr( String ^str );
String ^cvt_cstr_str( const char *str );

namespace RDDLib
{
    namespace pdf
    {
        ref class PDFOutline;
        ref class PDFPage;
        ref class PDFAnnot;
        ref class PDFDocImage;
        ref class PDFDocFont;
        ref class PDFDocForm;
        ref class PDFDocGState;
        ref class PDFSign;
        ref class PDFImportCtx;
        ref class PDFPageContent;
        ref class PDFResForm;
        ref class PDFResFont;
        ref class PDFResImage;
        ref class PDFResGState;
        ref class PDFDoc;
        public value struct PDFRef
        {
            unsigned long long ref;
        };
        public value struct PDFTextRet
        {
            int num_unicodes;
            int num_lines;
        };
        public interface class PDFJSDelegate
        {
        public:
            void OnConsole(int cmd, String ^para);
            int OnAlert(int btn, String ^msg, String ^title);
            bool OnDocClose();
            String^ OnTmpFile();
            void OnUncaughtException(int code, String^ msg);
        };
        public ref class PDFDocTag sealed
        {
        internal:
            PDFDocTag(PDF_TAG tag)
            {
                m_tag = tag;
            }
        private:
            friend PDFDoc;
            friend PDFPage;
            PDF_TAG m_tag;
        };
        public ref class PDFObj sealed
        {
        public:
            PDFObj()
            {
                m_obj = PDF_Obj_create();
                m_ref = false;
            }
            property int type
            {
                int get(){ return PDF_Obj_getType(m_obj); }
            }
            property int IntVal
            {
                int get(){ return PDF_Obj_getInt(m_obj); }
                void set(int v){ PDF_Obj_setInt(m_obj, v); }
            }
            property float RealVal
            {
                float get(){ return PDF_Obj_getReal(m_obj); }
                void set(float v){ PDF_Obj_setReal(m_obj, v); }
            }
            property bool BoolVal
            {
                bool get(){ return PDF_Obj_getBoolean(m_obj); }
                void set(bool v){ PDF_Obj_setBoolean(m_obj, v); }
            }
            property String ^NameVal
            {
                String ^get()
                {
                    const char *cname = PDF_Obj_getName(m_obj);
                    if (!cname) return nullptr;
                    int clen = strlen(cname);
                    wchar_t *wsname = (wchar_t *)malloc(sizeof(wchar_t) * (clen + 1));
                    MultiByteToWideChar(CP_ACP, 0, cname, -1, wsname, clen + 1);
                    String ^ret = ref new String(wsname);
                    free(wsname);
                    return ret;
                }
                void set(String ^name)
                {
                    const wchar_t *wsname = name->Data();
                    int wlen = name->Length();
                    char *cname = (char *)malloc(wlen * 4 + 4);
                    WideCharToMultiByte(CP_ACP, 0, wsname, -1, cname, wlen * 4 + 4, NULL, NULL);
                    PDF_Obj_setName(m_obj, cname);
                    free(cname);
                }
            }
            property String ^AsciiStringVal
            {
                String ^get()
                {
                    const char *cname = PDF_Obj_getAsciiString(m_obj);
                    if (!cname) return nullptr;
                    int clen = strlen(cname);
                    wchar_t *wsname = (wchar_t *)malloc(sizeof(wchar_t) * (clen + 1));
                    MultiByteToWideChar(CP_ACP, 0, cname, -1, wsname, clen + 1);
                    String ^ret = ref new String(wsname);
                    free(wsname);
                    return ret;
                }
                void set(String ^name)
                {
                    const wchar_t *wsname = name->Data();
                    int wlen = name->Length();
                    char *cname = (char *)malloc(wlen * 4 + 4);
                    WideCharToMultiByte(CP_ACP, 0, wsname, -1, cname, wlen * 4 + 4, NULL, NULL);
                    PDF_Obj_setAsciiString(m_obj, cname);
                    free(cname);
                }
            }
            property String ^TextStringVal
            {
                String ^get()
                {
                    return PDF_Obj_getTextString(m_obj);
                }
                void set(String ^name)
                {
                    PDF_Obj_setTextString(m_obj, name->Data());
                }
            }
            property Array<BYTE> ^HexStringVal
            {
                Array<BYTE> ^get()
                {
                    int len;
                    unsigned char *data = PDF_Obj_getHexString(m_obj, &len);
                    if (!data) return nullptr;
                    return ArrayReference<BYTE>((BYTE *)data, len);
                }
                void set(const Array<BYTE> ^v)
                {
                    BYTE *data = v->Data;
                    int len = v->Length;
                    PDF_Obj_setHexString(m_obj, data, len);
                }
            }
            property PDFRef RefVal
            {
                PDFRef get()
                {
                    PDFRef ref;
                    ref.ref = PDF_Obj_getReference(m_obj);
                    return ref;
                }
                void set(PDFRef ref)
                {
                    PDF_Obj_setReference(m_obj, ref.ref);
                }
            }
            void SetDictionary()
            {
                PDF_Obj_dictGetItemCount(m_obj);
            }
            int DictGetItemCount()
            {
                return PDF_Obj_dictGetItemCount(m_obj);
            }
            String ^DictGetItemTag(int index)
            {
                const char *tag = PDF_Obj_dictGetItemName(m_obj, index);
                if (!tag) return nullptr;
                int clen = strlen(tag);
                wchar_t *wsname = (wchar_t *)malloc(sizeof(wchar_t) * (clen + 1));
                MultiByteToWideChar(CP_ACP, 0, tag, -1, wsname, clen + 1);
                String ^ret = ref new String(wsname);
                free(wsname);
                return ret;
            }
            PDFObj ^DictGetItem(int index)
            {
                PDF_OBJ obj = PDF_Obj_dictGetItemByIndex(m_obj, index);
                if (!obj) return nullptr;
                PDFObj ^ret = ref new PDFObj(obj);
                return ret;
            }
            PDFObj ^DictGetItem(String ^tag)
            {
                const wchar_t *wsname = tag->Data();
                int wlen = tag->Length();
                char *cname = (char *)malloc(wlen * 4 + 4);
                WideCharToMultiByte(CP_ACP, 0, wsname, -1, cname, wlen * 4 + 4, NULL, NULL);
                PDF_OBJ obj = PDF_Obj_dictGetItemByName(m_obj, cname);
                free(cname);
                if (!obj) return nullptr;
                PDFObj ^ret = ref new PDFObj(obj);
                return ret;
            }
            void DictSetItem(String ^tag)
            {
                const wchar_t *wsname = tag->Data();
                int wlen = tag->Length();
                char *cname = (char *)malloc(wlen * 4 + 4);
                WideCharToMultiByte(CP_ACP, 0, wsname, -1, cname, wlen * 4 + 4, NULL, NULL);
                PDF_Obj_dictSetItem(m_obj, cname);
                free(cname);
            }
            void DictRemoveItem(String ^tag)
            {
                const wchar_t *wsname = tag->Data();
                int wlen = tag->Length();
                char *cname = (char *)malloc(wlen * 4 + 4);
                WideCharToMultiByte(CP_ACP, 0, wsname, -1, cname, wlen * 4 + 4, NULL, NULL);
                PDF_Obj_dictRemoveItem(m_obj, cname);
                free(cname);
            }
            void SetArray()
            {
                PDF_Obj_arrayClear(m_obj);
            }
            int ArrayGetItemCount()
            {
                return PDF_Obj_arrayGetItemCount(m_obj);
            }
            PDFObj ^ArrayGetItem(int index)
            {
                PDF_OBJ obj = PDF_Obj_arrayGetItem(m_obj, index);
                if (!obj) return nullptr;
                PDFObj ^ret = ref new PDFObj(obj);
                return ret;
            }
            void ArrayAppendItem()
            {
                PDF_Obj_arrayAppendItem(m_obj);
            }
            void ArrayInsertItem(int index)
            {
                PDF_Obj_arrayInsertItem(m_obj, index);
            }
            void ArrayRemoveItem(int index)
            {
                PDF_Obj_arrayRemoveItem(m_obj, index);
            }
            void ArrayClear()
            {
                PDF_Obj_arrayClear(m_obj);
            }
        private:
            PDFObj(PDF_OBJ obj)
            {
                m_obj = obj;
                m_ref = true;
            }
            ~PDFObj()
            {
                if (!m_ref)
                {
                    PDF_Obj_destroy(m_obj);
                }
            }
            friend ref class PDFDoc;
            friend ref class PDFAnnot;
            PDF_OBJ m_obj;
            bool m_ref;
        };
        public ref class PDFHtmlExporter sealed
        {
        internal:
            PDFHtmlExporter(PDF_DOC doc, PDF_HTML_EXPORTER exp)
            {
                m_doc = doc;
                m_exp = exp;
            }
            bool ExportPage(int pageno)
            {
                return PDF_Document_htmExpPage(m_doc, m_exp, pageno);
            }
            void ExportEnd(bool binary)
            {
                if (binary) PDF_Document_htmExpBinEnd(m_doc, m_exp);
                else PDF_Document_htmExpEnd(m_doc, m_exp);
                m_exp = NULL;
            }
        private:
            ~PDFHtmlExporter()
            {
                if(m_exp) PDF_Document_htmExpEnd(m_doc, m_exp);
            }
            PDF_DOC m_doc;
            PDF_HTML_EXPORTER m_exp;
        };
        public ref class PDFDoc sealed
        {
        public:
            PDFDoc();
            static void SetOpenFlag(int flag)
            {
                PDF_Document_setOpenFlag(flag);
            }
            RD_ERROR Open( IRandomAccessStream ^stream, String ^password );
            RD_ERROR OpenStream(IRDStream^stream, String ^password );
            RD_ERROR OpenPath( String ^path, String ^password );
            RD_ERROR Create( IRandomAccessStream ^stream )
            {
                PDF_ERR err;
                m_doc = PDF_Document_create( stream, &err );
                return (RD_ERROR)err;
            }
            RD_ERROR CreateStream(IRDStream^stream )
            {
                PDF_ERR err;
                m_inner = new PDFStreamInner;
                m_inner->Open( stream );
                m_doc = PDF_Document_createForStream( m_inner, &err );
                return (RD_ERROR)err;
            }
            RD_ERROR CreatePath( String ^path )
            {
                PDF_ERR err;
                char *cpath = cvt_str_cstr( path );
                m_doc = PDF_Document_createForPath( cpath, &err );
                free( cpath );
                return (RD_ERROR)err;
            }
            property int LinearizedStatus
            {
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
            Boolean SaveAs(String ^path)
            {
                if (!path) return false;
                return PDF_Document_saveAsW(m_doc, path->Data());
            }
            Boolean SaveAs(String^ path, const Array<unsigned char>^ opts, float img_dpi)
            {
                if (!path || !opts || opts->Length < 10) return false;
                return PDF_Document_optimizeAsW(m_doc, path->Data(), opts->Data, img_dpi);
            }
            Boolean EncryptAs(String^ dst, String ^User_pswd, String ^Owner_pswd, int perm, int method, const Array<BYTE> ^fid)
            {
                if (!dst || !fid || fid->Length < 32) return false;
                const wchar_t* ws_path = dst->Data();
                const wchar_t* ws_upswd = User_pswd->Data();
                const wchar_t* ws_opswd = Owner_pswd->Data();
                const BYTE* pb_fid = fid->Data;
                return PDF_Document_encryptAsW(m_doc, ws_path, ws_upswd, ws_opswd, perm, method, pb_fid);
            }
            void Close();
            property RDPoint MaxPageSize
            {
                RDPoint get()
                {
                    PDF_POINT pt = PDF_Document_getPagesMaxSize(m_doc);
                    return *(RDPoint *)&pt;
                }
            }
            float GetPageWidth(int pageno);
            float GetPageHeight(int pageno);
            String ^GetPageLabel(int pageno)
            {
                wchar_t wtxt[512];
                if (!PDF_Document_getPageLabel(m_doc, pageno, wtxt, 511)) return nullptr;
                return ref new String(wtxt);
            }
            bool SetPageRotate(int pageno, int degree)
            {
                return PDF_Document_setPageRotate(m_doc, pageno, degree);
            }
            String ^GetMeta(String ^tag);
            bool SetMeta(String^ tag, String^ val);
            String ^ExportForm();
            String^ ExportXFDF(String^ href);
            bool ImportXFDF(String^ xfdf);
            PDFOutline ^GetRootOutline();
            Boolean AddRootOutline( String ^label, int dest, float y );
            PDFPage ^GetPage(int pageno);
            PDFDocImage ^NewImage(WriteableBitmap ^bitmap, bool has_alpha, bool interpolate);
            PDFDocImage^ NewImage(SoftwareBitmap^ bitmap, bool has_alpha, bool interpolate);
            PDFDocImage^ NewImage(WriteableBitmap^ bitmap, unsigned int matte, bool interpolate);
            PDFDocImage^ NewImage(SoftwareBitmap^ bitmap, unsigned int matte, bool interpolate);
            PDFDocImage ^NewImageJPEG(String ^path, bool interpolate);
            PDFDocImage ^NewImageJPX(String ^path, bool interpolate);
            PDFDocFont ^NewFontCID( String ^name, int style );
            PDFDocGState ^NewGState();
            PDFDocForm  ^NewForm();
            PDFPage ^NewPage( int pageno, float w, float h );
            Boolean RemovePage( int pageno );
            Boolean MovePage( int srcno, int dstno );
            PDFImportCtx ^ImportStart(PDFDoc ^src);
            property unsigned long long Handler
            {
                unsigned long long get() { return (unsigned long long)m_doc; }
            }
            property int PageCount
            {
                int get() {return PDF_Document_getPageCount(m_doc);}
            }
            property int Permission
            {
                int get() {return PDF_Document_getPermission( m_doc );}
            }
            property String^ XMP
            {
                String^ get() { return PDF_Document_getXMP(m_doc); }
                void set(String^ xmp) { PDF_Document_setXMP(m_doc, xmp); }
            }
            property int Perm
            {
                int get() {return PDF_Document_getPerm( m_doc );}
            }
            property int EFCount
            {
                int get() { return PDF_Document_getEFCount(m_doc); }
            }
            String^ GetEFDesc(int index)
            {
                return PDF_Document_getEFDesc(m_doc, index);
            }
            String^ GetEFName(int index)
            {
                return PDF_Document_getEFName(m_doc, index);
            }
            bool GetEFData(int index, String ^path)
            {
                return PDF_Document_getEFData(m_doc, index, path);
            }
            bool DelEFData(int index)
            {
                return PDF_Document_delEF(m_doc, index);
            }
            bool NewEF(String ^path)
            {
                return PDF_Document_newEF(m_doc, path);
            }
            property int JSCount
            {
                int get() { return PDF_Document_getJSCount(m_doc); }
            }
            String^ GetJS(int index)
            {
                return PDF_Document_getJS(m_doc, index);
            }
            String^ GetJSName(int index)
            {
                return PDF_Document_getJSName(m_doc, index);
            }
            PDFDocTag^ NewTagGroup(PDFDocTag^ parent, String^ stag)
            {
                PDF_TAG ret = NULL;
                if (parent) ret = PDF_Document_newTagGroup(m_doc, parent->m_tag, stag);
                else ret = PDF_Document_newTagGroup(m_doc, NULL, stag);
                if (!ret) return nullptr;
                else return ref new PDFDocTag(ret);
            }
            property Boolean CanSave
            {
                Boolean get() {return PDF_Document_canSave( m_doc );}
            }
            property Boolean IsEncrypted
            {
                Boolean get() {return PDF_Document_isEncrypted( m_doc );}
            }
            property Boolean IsOpened
            {
                Boolean get() { return m_doc != NULL; }
            }
            PDFObj ^Advance_GetObj(PDFRef ref)
            {
                PDF_OBJ obj = PDF_Document_advGetObj(m_doc, ref.ref);
                if (!obj) return nullptr;
                PDFObj ^ret = ref new PDFObj(obj);
                return ret;
            }
            PDFRef Advance_GetRef()
            {
                PDF_OBJ_REF ref = PDF_Document_advGetRef(m_doc);
                PDFRef ret;
                ret.ref = ref;
                return ret;
            }
            PDFRef Advance_NewIndirect()
            {
                PDF_OBJ_REF ref = PDF_Document_advNewIndirectObj(m_doc);
                PDFRef ret;
                ret.ref = ref;
                return ret;
            }
            PDFRef Advance_NewIndirectAndCopy(PDFObj ^obj)
            {
                PDF_OBJ_REF ref = PDF_Document_advNewIndirectObjWithData(m_doc, obj->m_obj);
                PDFRef ret;
                ret.ref = ref;
                return ret;
            }
            void Advance_Reload()
            {
                PDF_Document_advReload(m_doc);
            }
            PDFRef Advance_NewFlateStream(const Array<BYTE> ^src)
            {
                int len = src->Length;
                const unsigned char *data = src->Data;
                PDF_OBJ_REF ref = PDF_Document_advNewFlateStream(m_doc, data, len);
                PDFRef ret;
                ret.ref = ref;
                return ret;
            }
            PDFRef Advance_NewRawStream(const Array<BYTE> ^src)
            {
                int len = src->Length;
                const unsigned char *data = src->Data;
                PDF_OBJ_REF ref = PDF_Document_advNewRawStream(m_doc, data, len);
                PDFRef ret;
                ret.ref = ref;
                return ret;
            }
            int VerifySign(PDFSign ^sign);
            PDFHtmlExporter^ HtmlExportStart(String ^path)
            {
                PDF_HTML_EXPORTER exp = PDF_Document_htmExpStart(m_doc, path);
                if (!exp) return nullptr;
                return ref new PDFHtmlExporter(m_doc, exp);
            }
        private:
            class PDFStreamInner:public IPDFStream
            {
            public:
                void Open(IRDStream^stream )
                {
                    m_stream = stream;
                }
                virtual bool Writeable() const
                {
                    return m_stream->Writeable();
                }
                virtual unsigned long long GetLen() const
                {
                    return m_stream->GetLength();
                }
                virtual unsigned long long GetPos() const
                {
                    return m_stream->GetPosition();
                }
                virtual bool SetPos( unsigned long long off )
                {
                    return m_stream->SetPosition(off);
                }
                virtual unsigned int Read( void *pBuf, unsigned int dwBuf )
                {
                    ArrayReference<BYTE> tmp((BYTE*)pBuf, dwBuf);
                    return m_stream->Read( tmp );
                }
                virtual unsigned int Write( const void *pBuf, unsigned int dwBuf )
                {
                    ArrayReference<BYTE> tmp((BYTE*)pBuf, dwBuf);
                    return m_stream->Write( tmp );
                }
                virtual void Close()
                {
                    m_stream->Close();
                    m_stream = nullptr;
                }
                virtual void Flush()
                {
                    m_stream->Flush();
                }
            protected:
                IRDStream^m_stream;
            };
            class PDFJSDelegateInner : public IPDFJSDelegate
            {
            public:
                PDFJSDelegateInner(PDFJSDelegate ^del)
                {
                    m_del = del;
                }
                virtual void OnConsole(int cmd, const char *para)
                {
                    int max = strlen(para) + 1;
                    wchar_t *wstmp = (wchar_t *)malloc(sizeof(wchar_t) * max);
                    ::MultiByteToWideChar(CP_ACP, 0, para, -1, wstmp, max);
                    String ^tmp = ref new String(wstmp);
                    free(wstmp);
                    m_del->OnConsole(cmd, tmp);
                }
                virtual int OnAlert(int btn, const char *msg, const char *title)
                {
                    int max_msg = strlen(msg) + 1;
                    wchar_t *wsmsg = (wchar_t *)malloc(sizeof(wchar_t) * max_msg);
                    ::MultiByteToWideChar(CP_ACP, 0, msg, -1, wsmsg, max_msg);
                    String ^tmp_msg = ref new String(wsmsg);
                    free(wsmsg);

                    int max_title = strlen(title) + 1;
                    wchar_t *wstitle = (wchar_t *)malloc(sizeof(wchar_t) * max_title);
                    ::MultiByteToWideChar(CP_ACP, 0, title, -1, wstitle, max_title);
                    String ^tmp_title = ref new String(wstitle);
                    free(wstitle);
                    return m_del->OnAlert(btn, tmp_msg, tmp_title);
                }
                virtual bool OnDocClose()
                {
                    return m_del->OnDocClose();
                }
                virtual char *OnTmpFile()
                {
                    String ^tmp = m_del->OnTmpFile();
                    const wchar_t *wstmp = tmp->Data();
                    int len = wcslen(wstmp) + 1;
                    char *stmp = (char *)malloc(len * sizeof(wchar_t));
                    ::WideCharToMultiByte(CP_ACP, 0, wstmp, -1, stmp, len * sizeof(wchar_t), NULL, NULL);
                    return stmp;
                }
                virtual void OnUncaughtException(int code, const char *msg)
                {
                    int max = strlen(msg) + 1;
                    wchar_t *wstmp = (wchar_t *)malloc(sizeof(wchar_t) * max);
                    ::MultiByteToWideChar(CP_ACP, 0, msg, -1, wstmp, max);
                    String ^tmp = ref new String(wstmp);
                    free(wstmp);
                    m_del->OnUncaughtException(code, tmp);
                }
            private:
                PDFJSDelegate ^m_del;
            };
            friend PDFDocFont;
            friend PDFDocGState;
            friend PDFDocForm;
            friend PDFImportCtx;
            friend PDFOutline;
            friend docx::DOCXDoc;
            ~PDFDoc();
            PDF_DOC m_doc;
            PDFStreamInner *m_inner;
        };
        public ref class PDFSign sealed
        {
        public:
            property String ^Issue
            {
                String ^get()
                {
                    return PDF_Sign_getIssue(m_sign);
                }
            }
            property String ^Subject
            {
                String ^get()
                {
                    return PDF_Sign_getSubject(m_sign);
                }
            }
            property long long Version
            {
                long long get()
                {
                    return PDF_Sign_getVersion(m_sign);
                }
            }
            property String^ Name
            {
                String^ get()
                {
                    return PDF_Sign_getName(m_sign);
                }
            }
            property String^ Reason
            {
                String^ get()
                {
                    return PDF_Sign_getReason(m_sign);
                }
            }
            property String^ Location
            {
                String^ get()
                {
                    return PDF_Sign_getLocation(m_sign);
                }
            }
            property String^ Contact
            {
                String^ get()
                {
                    return PDF_Sign_getContact(m_sign);
                }
            }
            property String^ ModTime
            {
                String^ get()
                {
                    return PDF_Sign_getModDT(m_sign);
                }
            }
            property Array<BYTE>^ Content
            {
                Array<BYTE>^ get()
                {
                    return PDF_Sign_getContent(m_sign);
                }
            }
        private:
            PDFSign()
            {
                m_sign = NULL;
            }
            friend PDFDoc;
            friend PDFPage;
            friend PDFDocForm;
            friend PDFAnnot;
            PDF_SIGN m_sign;
        };
        public ref class PDFDocImage sealed
        {
        public:
        private:
            PDFDocImage()
            {
                m_image = NULL;
            }
            friend PDFDoc;
            friend PDFPage;
            friend PDFDocForm;
            PDF_DOC_IMAGE m_image;
        };
        public ref class PDFDocFont sealed
        {
        public:
            property float Ascent
            {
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
            friend PDFPage;
            friend PDFDocForm;
            friend PDFAnnot;
            friend PDFPageContent;
            PDFDoc ^m_doc;
            PDF_DOC_FONT m_font;
        };
        public ref class PDFDocGState sealed
        {
        public:
            void SetFillAlpha(int alpha)
            {
                PDF_Document_setGStateFillAlpha(m_doc->m_doc, m_gs, alpha);
            }
            void SetStrokeAlpha(int alpha)
            {
                PDF_Document_setGStateStrokeAlpha(m_doc->m_doc, m_gs, alpha);
            }
            void SetStrokeDash(const Array<float> ^dash, float phase)
            {
                if(dash)
                    PDF_Document_setGStateStrokeDash(m_doc->m_doc, m_gs, dash->Data, dash->Length, phase);
                else
                    PDF_Document_setGStateStrokeDash(m_doc->m_doc, m_gs, NULL, 0, 0);
            }
            void SetBlendMode(int bmode)
            {
                PDF_Document_setGStateBlendMode(m_doc->m_doc, m_gs, bmode);
            }
        private:
            PDFDocGState()
            {
                m_gs = NULL;
            }
            friend PDFDoc;
            friend PDFPage;
            friend PDFDocForm;
            PDF_DOC_GSTATE m_gs;
            PDFDoc ^m_doc;
        };
        public ref class PDFDocForm sealed
        {
        public:
            PDFResForm ^AddResForm(PDFDocForm ^sub);
            PDFResFont ^AddResFont(PDFDocFont ^font);
            PDFResGState ^AddResGState(PDFDocGState ^gs);
            PDFResImage ^AddResImage(PDFDocImage ^img);
            void SetContent(PDFPageContent ^content, float x, float y, float w, float h);
            void SetTransparency(bool isolate, bool knockout)
            {
                PDF_Document_setFormTransparency(m_doc->m_doc, m_form, isolate, knockout);
            }
        private:
            PDFDocForm()
            {
                m_form = NULL;
            }
            ~PDFDocForm()
            {
                PDF_Document_freeForm(m_doc->m_doc, m_form);
            }
            friend PDFDoc;
            friend PDFPage;
            friend PDFAnnot;
            PDFDoc ^m_doc;
            PDF_DOC_FORM m_form;
        };
        public ref class PDFImportCtx sealed
        {
        public:
            Boolean ImportPage(int srcno, int dstno)
            {
                return PDF_Document_importPage(m_doc->m_doc, m_ctx, srcno, dstno);
            }
            Boolean ImportPage2Page(int srcno, int dstno, RDRect rect)
            {
                return PDF_Document_importPage2Page(m_doc->m_doc, m_ctx, srcno, dstno, (const PDF_RECT *)&rect);
            }
        private:
            PDFImportCtx()
            {
                m_ctx = NULL;
                m_doc = nullptr;
            }
            ~PDFImportCtx()
            {
                PDF_Document_importEnd( m_doc->m_doc, m_ctx );
            }
            friend PDFDoc;
            friend PDFPage;
            PDFDoc ^m_doc;
            PDF_IMPORTCTX m_ctx;
        };
        public ref class PDFOutline sealed
        {
        public:
            PDFOutline ^GetNext();
            PDFOutline ^GetChild();
            Boolean AddNext( String ^label, int dest, float y );
            Boolean AddChild( String ^label, int dest, float y );
            Boolean RemoveFromDoc();
            property String^label
            {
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
            PDFDoc ^m_doc;
            PDF_OUTLINE m_outline;
        };
        public ref class PDFPageTag sealed
        {
        internal:
            PDFPageTag(PDF_TAG tag)
            {
                m_tag = tag;
            }
        private:
            friend PDFPage;
            friend PDFPageContent;
            PDF_TAG m_tag;
        };
        public ref class PDFResGState sealed
        {
        public:
        private:
            PDFResGState()
            {
                m_gs = NULL;
            }
            friend PDFDocForm;
            friend PDFPage;
            friend PDFPageContent;
            PDF_PAGE_GSTATE m_gs;
        };
        public ref class PDFResImage sealed
        {
        public:
        private:
            PDFResImage()
            {
                m_image = NULL;
            }
            friend PDFDocForm;
            friend PDFPage;
            friend PDFPageContent;
            PDF_PAGE_IMAGE m_image;
        };
        public ref class PDFResFont sealed
        {
        public:
        private:
            PDFResFont()
            {
                m_font = NULL;
            }
            friend PDFDocForm;
            friend PDFPage;
            friend PDFPageContent;
            PDF_PAGE_FONT m_font;
        };
        public ref class PDFResForm sealed
        {
        public:
        private:
            PDFResForm()
            {
                m_form = NULL;
            }
            friend PDFDocForm;
            friend PDFPage;
            friend PDFPageContent;
            PDF_PAGE_FORM m_form;
        };
        public ref class PDFPageContent sealed
        {
        public:
            PDFPageContent()
            {
                m_content = PDF_PageContent_create();
            }
            void GSSave()
            {
                PDF_PageContent_gsSave( m_content );
            }
            void GSRestore()
            {
                PDF_PageContent_gsRestore( m_content );
            }
            void GSSet( PDFResGState ^gs )
            {
                PDF_PageContent_gsSet( m_content, gs->m_gs );
            }
            void GSSetMatrix(RDMatrix^mat )
            {
                PDF_PageContent_gsSetMatrix( m_content, mat->m_mat );
            }
            void TextBegin()
            {
                PDF_PageContent_textBegin( m_content );
            }
            void TextEnd()
            {
                PDF_PageContent_textEnd( m_content );
            }
            void DrawImage( PDFResImage ^img )
            {
                PDF_PageContent_drawImage( m_content, img->m_image );
            }
            void DrawForm(PDFResForm ^form)
            {
                PDF_PageContent_drawForm(m_content, form->m_form);
            }
            void DrawText(String ^text)
            {
                PDF_PageContent_drawTextW( m_content, text->Data() );
            }
            int DrawText(String^ text, int align, float width)
            {
                return PDF_PageContent_drawText2W(m_content, text->Data(), align, width);
            }
            PDFTextRet DrawText(String^ text, int align, float width, int max_lines)
            {
                int val = PDF_PageContent_drawText3W(m_content, text->Data(), align, width, max_lines);
                PDFTextRet ret;
                ret.num_unicodes = val & ((1 << 20) - 1);
                ret.num_lines = val >> 20;
                return ret;
            }
            RDPoint GetTextSize(String ^text, PDFResFont ^pfont, float width, float height, float char_space, float word_space)
            {
                PDF_POINT pt = PDF_PageContent_textGetSizeW(m_content, pfont->m_font, text->Data(), width, height, char_space, word_space);
                return *(RDPoint *)&pt;
            }
            void StrokePath( RDPath ^path )
            {
                PDF_PageContent_strokePath( m_content, path->m_path );
            }
            void FillPath( RDPath ^path, Boolean winding )
            {
                PDF_PageContent_fillPath( m_content, path->m_path, winding );
            }
            void ClipPath( RDPath ^path, Boolean winding )
            {
                PDF_PageContent_clipPath( m_content, path->m_path, winding );
            }
            void SetFillColor( unsigned int color )
            {
                PDF_PageContent_setFillColor(m_content, color);
            }
            void SetStrokeColor(unsigned int color )
            {
                PDF_PageContent_setStrokeColor(m_content, color);
            }
            void SetStrokeCap( int cap )
            {
                PDF_PageContent_setStrokeCap(m_content, cap);
            }
            void SetStrokeJoin( int join )
            {
                PDF_PageContent_setStrokeJoin(m_content, join);
            }
            void SetStrokeWidth( float w )
            {
                PDF_PageContent_setStrokeWidth(m_content, w);
            }
            void SetStrokeMiter( float miter )
            {
                PDF_PageContent_setStrokeMiter(m_content, miter);
            }
            void SetStrokeDash(const Array<float>^ dash, float phase)
            {
                if (dash && dash->Length > 0)
                    PDF_PageContent_setStrokeDash(m_content, dash->Data, dash->Length, phase);
                else
                    PDF_PageContent_setStrokeDash(m_content, NULL, 0, phase);
            }
            void TextSetCharSpace( float space )
            {
                PDF_PageContent_textSetCharSpace( m_content, space );
            }
            void TextSetWordSpace( float space )
            {
                PDF_PageContent_textSetWordSpace( m_content, space );
            }
            void TextSetLeading( float leading )
            {
                PDF_PageContent_textSetLeading( m_content, leading );
            }
            void TextSetRise( float rise )
            {
                PDF_PageContent_textSetRise( m_content, rise );
            }
            void TextSetHScale( int scale )
            {
                PDF_PageContent_textSetHScale( m_content, scale );
            }
            void TextNextLine()
            {
                PDF_PageContent_textNextLine( m_content );
            }
            void TextMove( float x, float y )
            {
                PDF_PageContent_textMove( m_content, x, y );
            }
            void TextSetFont( PDFResFont ^font, float size )
            {
                PDF_PageContent_textSetFont( m_content, font->m_font, size );
            }
            void TextSetRenderMode( int mode )
            {
                PDF_PageContent_textSetRenderMode( m_content, mode );
            }
            void TagStart(PDFPageTag^ tag)
            {
                PDF_PageContent_tagBlockStart(m_content, tag->m_tag);
            }
            void TagEnd()
            {
                PDF_PageContent_tagBlockEnd(m_content);
            }
        private:
            friend PDFPage;
            friend PDFDocForm;
            ~PDFPageContent()
            {
                PDF_PageContent_destroy( m_content );
            }
            PDF_PAGECONTENT m_content;
        };
        public ref class PDFFinder sealed
        {
        public:
            int GetCount()
            {
                return PDF_Page_findGetCount( m_finder );
            }
            int GetFirstChar( int index )
            {
                return PDF_Page_findGetFirstChar( m_finder, index );
            }
            int GetLastChar(int index)
            {
                return PDF_Page_findGetEndChar(m_finder, index);
            }
        private:
            PDFFinder()
            {
                m_finder = 0;
            }
            ~PDFFinder()
            {
                PDF_Page_findClose( m_finder );
            }
            friend PDFPage;
            PDF_FINDER m_finder;
        };
        public ref class PDFEditNode sealed
        {
        public:
            static void SetDefFont(String^ fname)
            {
                PDF_EditNode_setDefFont(fname);
            }
            static void SetDefCJKFont(String^ fname)
            {
                PDF_EditNode_setDefCJKFont(fname);
            }
            static bool caret_is_end(long long pos)
            {
                return (pos & 1) != 0;
            }
            static bool caret_is_vert(long long pos)
            {
                return (pos & 2) != 0;
            }
            static bool caret_is_same(long long pos0, long long pos1)
            {
                if (pos0 == pos1) return true;
                int ic0 = (int)((pos0 >> 16) & 65535);
                int ic1 = (int)((pos1 >> 16) & 65535);
                return ((pos0 >> 32) == (pos1 >> 32) && ic0 + 1 == ic1 && !caret_is_end(pos0) && caret_is_end(pos1));
            }
            static long long caret_regular_end(long long pos)
            {
                if (caret_is_end(pos))
                {
                    int ic0 = ((int)((pos >> 16) & 65535)) + 1;
                    int if0 = ((int)(pos & 65535)) & (~1);
                    pos &= (~0xffffffffl);
                    pos += (ic0 << 16) + if0;
                }
                return pos;
            }
            static bool caret_is_first(long long pos)
            {
                return ((pos >> 32) == 0 && ((pos >> 16) & 65535) == 0 && (pos & 1) == 0);
            }

            long long caret_regular_start(long long pos)
            {
                if (caret_is_end(pos))
                {
                    pos &= (~1l);
                    pos = GetCharNext(pos);
                }
                return pos;
            }
            long long GetCharPos(float pdfx, float pdfy)
            {
                return PDF_EditNode_getCharPos(m_node, pdfx, pdfy);
            }
            long long GetCharPrev(long long pos)
            {
                return PDF_EditNode_getCharPrev(m_node, pos);
            }
            long long GetCharNext(long long pos)
            {
                return PDF_EditNode_getCharNext(m_node, pos);
            }
            long long GetCharPrevLine(float y, long long pos)
            {
                return PDF_EditNode_getCharPrevLine(m_node, y, pos);
            }
            long long GetCharNextLine(float y, long long pos)
            {
                return PDF_EditNode_getCharNextLine(m_node, y, pos);
            }
            RDRect GetCharRect(long long pos)
            {
                PDF_RECT rect;
                if (!PDF_EditNode_getCharRect(m_node, pos, &rect))
                {
                    rect.left = 0;
                    rect.right = 0;
                    rect.top = 0;
                    rect.bottom = 0;
                }
                return *(RDRect *)&rect;
            }
            void CharDelete(long long start, long long end)
            {
                PDF_EditNode_charDelete(m_node, start, end);
            }
            String^ CharGetString(long long start, long long end)
            {
                return PDF_EditNode_charGetString(m_node, start, end);
            }
            void CharReturn(long long pos)
            {
                PDF_EditNode_charReturn(m_node, pos);
            }
            long long CharInsert(long long pos, String^ sval)
            {
                return PDF_EditNode_charInsert(m_node, pos, sval);
            }
            long long CharHome(long long pos)
            {
                return PDF_EditNode_getCharBegLine(m_node, pos);
            }
            long long CharEnd(long long pos)
            {
                return PDF_EditNode_getCharEndLine(m_node, pos);
            }
            property int Type
            {
                int get() { return PDF_EditNode_getType(m_node); }
            }
            property RDRect Rect
            {
                RDRect get()
                {
                    PDF_RECT rect;
                    if (!PDF_EditNode_getRect(m_node, &rect))
                    {
                        rect.left = 0;
                        rect.right = 0;
                        rect.top = 0;
                        rect.bottom = 0;
                    }
                    return *(RDRect *)&rect;
                }
                void set(RDRect rect)
                {
                    PDF_EditNode_setRect(m_node, (PDF_RECT *)&rect);
                }
            }
            void UpdateRect()
            {
                PDF_EditNode_updateRect(m_node);
            }
            void Delete()
            {
                PDF_EditNode_delete(m_node);
                m_node = NULL;
            }
        internal:
            PDFEditNode(PDF_EDITNODE node)
            {
                m_node = node;
            }
        private:
            ~PDFEditNode()
            {
                PDF_EditNode_destroy(m_node);
                m_node = NULL;
            }
            PDF_EDITNODE m_node;
        };
        public ref class PDFPage sealed
        {
        public:
            property RDRect CropBox
            {
                RDRect get()
                {
                    PDF_RECT rc;
                    PDF_Page_getCropBox( m_page, &rc );
                    return *(RDRect *)&rc;
                }
            }
            property RDRect MediaBox
            {
                RDRect get()
                {
                    PDF_RECT rc;
                    PDF_Page_getMediaBox( m_page, &rc );
                    return *(RDRect *)&rc;
                }
            }
            bool ImportAnnot(RDRect rect, const Array<BYTE> ^buf, int buf_len)
            {
                return PDF_Page_importAnnot(m_page, (PDF_RECT *)&rect, buf->Data, buf_len);
            }

            float ReflowStart(float width, float ratio, bool reflow_images)
            {
                return PDF_Page_reflowStart(m_page, width, ratio, reflow_images);
            }
            Boolean Reflow(RDDIB ^dib, float orgx, float orgy)
            {
                return PDF_Page_reflow(m_page, dib->m_dib, orgx, orgy);
            }
            Boolean ReflowToBmp(RDBmp ^bmp, float orgx, float orgy)
            {
                return PDF_Page_reflowToBmp(m_page, bmp->m_bmp, orgx, orgy);
            }

            void RenderPrepare( RDDIB ^dib )
            {
                if (dib)
                    PDF_Page_renderPrepare(m_page, dib->m_dib);
                else
                    PDF_Page_renderPrepare(m_page, NULL);
            }
            void RenderPrepare()
            {
                PDF_Page_renderPrepare( m_page, NULL );
            }
            Boolean Render( RDDIB ^dib, RDMatrix^mat, Boolean show_annot, RD_RENDER_MODE mode )
            {
                return PDF_Page_render( m_page, dib->m_dib, mat->m_mat, show_annot, (::PDF_RENDER_MODE)mode );
            }
            Boolean RenderToBmp( RDBmp ^bmp, RDMatrix^mat, Boolean show_annot, RD_RENDER_MODE mode )
            {
                return PDF_Page_renderToBmp( m_page, bmp->m_bmp, mat->m_mat, show_annot, (::PDF_RENDER_MODE)mode );
            }
            Boolean RenderToSoftBmp( RDSoftBmp^ bmp, RDMatrix^ mat, Boolean show_annot, RD_RENDER_MODE mode)
            {
                return PDF_Page_renderToBmp(m_page, bmp->m_bmp, mat->m_mat, show_annot, (::PDF_RENDER_MODE)mode);
            }
            void RenderCancel()
            {
                PDF_Page_renderCancel( m_page );
            }
            Boolean RenderIsFinished()
            {
                return PDF_Page_renderIsFinished( m_page );
            }
            PDFResFont ^AddResFont( PDFDocFont ^font )
            {
                PDF_PAGE_FONT pf = PDF_Page_addResFont( m_page, font->m_font );
                if( pf )
                {
                    PDFResFont ^font = ref new PDFResFont();
                    font->m_font = pf;
                    return font;
                }
                else return nullptr;
            }
            PDFResImage ^AddResImage( PDFDocImage ^image )
            {
                PDF_PAGE_IMAGE pf = PDF_Page_addResImage( m_page, image->m_image );
                if( pf )
                {
                    PDFResImage ^font = ref new PDFResImage();
                    font->m_image = pf;
                    return font;
                }
                else return nullptr;
            }
            PDFResGState ^AddResGState( PDFDocGState ^gs )
            {
                PDF_PAGE_GSTATE pf = PDF_Page_addResGState( m_page, gs->m_gs );
                if( pf )
                {
                    PDFResGState ^font = ref new PDFResGState();
                    font->m_gs = pf;
                    return font;
                }
                else return nullptr;
            }
            PDFResForm ^AddResForm(PDFDocForm ^form)
            {
                PDF_PAGE_FORM pf = PDF_Page_addResForm(m_page, form->m_form);
                if (pf)
                {
                    PDFResForm ^font = ref new PDFResForm();
                    font->m_form = pf;
                    return font;
                }
                else return nullptr;
            }
            Boolean AddContent(PDFPageContent ^content, Boolean flush)
            {
                return PDF_Page_addContent( m_page, content->m_content, flush );
            }
            void ObjsStart()
            {
                PDF_Page_objsStart( m_page );
            }
            int ObjsGetCharCount()
            {
                return PDF_Page_objsGetCharCount(m_page);
            }
            RDRect ObjsGetCharRect( int index )
            {
                RDRect rect;
                PDF_Page_objsGetCharRect( m_page, index, (PDF_RECT *)&rect );
                return rect;
            }
            int ObjsGetCharIndex( float x, float y )
            {
                return PDF_Page_objsGetCharIndex( m_page, x, y );
            }
            int ObjsAlignWord( int index, int dir )
            {
                return PDF_Page_objsAlignWord( m_page, index, dir );
            }
            String^ ObjsGetCharFontName(int index)
            {
                return cvt_cstr_str(PDF_Page_objsGetCharFontName(m_page, index));
            }
            String ^ObjsGetString( int from, int to )
            {
                wchar_t *txt = (wchar_t *)malloc( sizeof( wchar_t ) * (to - from + 3) );
                PDF_Page_objsGetStringW( m_page, from, to, txt, to - from + 2 );
                String ^ret = ref new String( txt );
                free( txt );
                return ret;
            }
            bool ObjsRemove(const Array<int>^ ranges, bool reload)
            {
                return PDF_Page_objsRemove(m_page, ranges->Data, ranges->Length, reload);
            }
            Array<int>^ ObjsGetImageInfo(int index)
            {
                int ibuf[10];
                if (!PDF_Page_objsGetImageInfo(m_page, index, ibuf)) return nullptr;
                return ref new Array<int>(ibuf, 10);
            }
            bool ObjsSetImageJPEG(int index, String^ path, bool interpolate)
            {
                return PDF_Page_objsSetImageJPEG(m_page, index, path, interpolate);
            }
            bool ObjsSetImageJPEGByMem(int index, const Array<BYTE> ^buf, bool interpolate)
            {
                return PDF_Page_objsSetImageJPEGByMem(m_page, index, buf->Data, buf->Length, interpolate);
            }
            bool ObjsSetImageJPX(int index, String^ path, bool interpolate)
            {
                return PDF_Page_objsSetImageJPX(m_page, index, path, interpolate);
            }
            PDFFinder ^GetFinder( String ^key, Boolean match_case, Boolean whole_word )
            {
                PDF_FINDER find = PDF_Page_findOpenW( m_page, key->Data(), match_case, whole_word );
                if( find )
                {
                    PDFFinder ^finder = ref new PDFFinder();
                    finder->m_finder = find;
                    return finder;
                }
                else return nullptr;
            }
            PDFFinder^ GetFinder(String^ key, Boolean match_case, Boolean whole_word, Boolean skip_blanks)
            {
                PDF_FINDER find = PDF_Page_findOpen2W(m_page, key->Data(), match_case, whole_word, skip_blanks);
                if (find)
                {
                    PDFFinder^ finder = ref new PDFFinder();
                    finder->m_finder = find;
                    return finder;
                }
                else return nullptr;
            }
            PDFAnnot ^GetAnnot( int index );
            PDFAnnot ^GetAnnot( float x, float y );
            Boolean FlatAnnots()
            {
                return PDF_Page_flate(m_page);
            }
            property int AnnotCount
            {
                int get(){return PDF_Page_getAnnotCount(m_page);}
            }
            property int Rotate
            {
                int get() { return PDF_Page_getRotate(m_page); }
            }
            Boolean AddAnnot(PDFRef ref, int index)
            {
                return PDF_Page_addAnnot(m_page, ref.ref, index);
            }
            Boolean AddAnnotMarkup( int ci1, int ci2, unsigned int color, int type )
            {
                return PDF_Page_addAnnotMarkup2( m_page, ci1, ci2, color, type );
            }
            Boolean AddAnnotGoto( RDRect rect, int dest, float y )
            {
                return PDF_Page_addAnnotGoto2( m_page, (const PDF_RECT *)&rect, dest, y );
            }
            Boolean AddAnnotURI( RDRect rect, String ^uri )
            {
                char *tmp = cvt_str_cstr( uri );
                bool ret = PDF_Page_addAnnotURI2( m_page, (const PDF_RECT *)&rect, tmp );
                free(tmp);
                return ret;
            }
            Boolean AddAnnotPopup(PDFAnnot ^parent, RDRect rect, bool open);
            Boolean AddAnnotBitmap(PDFDocImage ^img, RDRect rect)
            {
                return PDF_Page_addAnnotBitmap2(m_page, img->m_image, (const PDF_RECT *)&rect);
            }
            Boolean AddAnnotBitmap(PDFDocImage ^img, RDMatrix^mat, RDRect rect)
            {
                return PDF_Page_addAnnotBitmap(m_page, mat->m_mat, img->m_image, (const PDF_RECT *)&rect);
            }
            Boolean AddAnnotRichMedia(String ^path_player, String ^path_content, int type, PDFDocImage ^img, RDRect rect)
            {
                return PDF_Page_addAnnotRichMedia(m_page, path_player, path_content, type, img->m_image, (const PDF_RECT *)&rect);
            }
            Boolean AddAnnotInk( RDInk ^ink )
            {
                return PDF_Page_addAnnotInk2( m_page, ink->m_ink );
            }
            Boolean AddAnnotPolygon(RDPath ^path, unsigned int color, unsigned int fill_color, float width)
            {
                if (!path) return false;
                return PDF_Page_addAnnotPolygon(m_page, path->m_path, color, fill_color, width);
            }
            Boolean AddAnnotPolyline(RDPath ^path, unsigned int color, int style1, int style2, unsigned int fill_color, float width)
            {
                if (!path) return false;
                return PDF_Page_addAnnotPolyline(m_page, path->m_path, style1, style2, color, fill_color, width);
            }
            Boolean AddAnnotLine( float x1, float y1, float x2, float y2, int style1, int style2, float width, unsigned int color, unsigned int icolor )
            {
                PDF_POINT pt1;
                PDF_POINT pt2;
                pt1.x = x1;
                pt1.y = y1;
                pt2.x = x2;
                pt2.y = y2;
                return PDF_Page_addAnnotLine2( m_page, &pt1, &pt2, style1, style2, width, color, icolor );
            }
            Boolean AddAnnotRect( RDRect rect, float width, unsigned int color, unsigned int icolor )
            {
                return PDF_Page_addAnnotRect2( m_page, (const PDF_RECT *)&rect, width, color, icolor );
            }
            Boolean AddAnnotEllipse( RDRect rect, float width, unsigned int color, unsigned int icolor )
            {
                return PDF_Page_addAnnotEllipse2( m_page, (const PDF_RECT *)&rect, width, color, icolor );
            }
            Boolean AddAnnotTextNote( float x, float y )
            {
                return PDF_Page_addAnnotText2( m_page, x, y );
            }
            Boolean AddAnnotEditbox( RDRect rect, unsigned int line_clr, float line_w, unsigned int fill_clr, float tsize, unsigned int text_clr )
            {
                return PDF_Page_addAnnotEditbox2( m_page, (const PDF_RECT *)&rect, line_clr, line_w, fill_clr, tsize, text_clr );
            }
            Boolean AddAnnotAttachment( RDRect rect, String ^path, int icon )
            {
                char *tmp = cvt_str_cstr(path);
                bool ret = PDF_Page_addAnnotAttachment( m_page, tmp, icon, (const PDF_RECT *)&rect );
                free( tmp );
                return ret;
            }
            property int PGEditorNodeCount
            {
                int get() { return PDF_Page_getPGEditorNodeCount(m_page); }
            }

            void SetPGEditorModified(bool modified)
            {
                PDF_Page_setPGEditorModified(m_page, modified);
            }
            PDFEditNode^ GetPGEditorNode(int index)
            {
                PDF_EDITNODE node = PDF_Page_getPGEditorNode1(m_page, index);
                if (!node) return nullptr;
                return ref new PDFEditNode(node);
            }
            PDFEditNode^ GetPGEditorNode(float pdfx, float pdfy)
            {
                PDF_EDITNODE node = PDF_Page_getPGEditorNode2(m_page, pdfx, pdfy);
                if (!node) return nullptr;
                return ref new PDFEditNode(node);
            }
            bool RenderWithPGEditor(RDDIB^ dib, RDMatrix^ mat, int quality)
            {
                return PDF_Page_renderWithPGEditor(m_page, dib->m_dib, mat->m_mat, true, quality);
            }
            bool UpdateWithPGEditor()
            {
                return PDF_Page_updateWithPGEditor(m_page);
            }
            bool CancelWithPGEditor()
            {
                return PDF_Page_cancelWithPGEditor(m_page);
            }
            Boolean AddFieldCheck(RDRect rect, String^ name, String^ val, PDFDocForm ^app_on, PDFDocForm ^app_off)
            {
                return PDF_Page_addFieldCheck(m_page, (const PDF_RECT*)&rect, name, val, (app_on) ? app_on->m_form : NULL, (app_off) ? app_off->m_form : NULL);
            }
            Boolean AddFieldRadio(RDRect rect, String^ name, String^ val, PDFDocForm^ app_on, PDFDocForm^ app_off)
            {
                return PDF_Page_addFieldRadio(m_page, (const PDF_RECT*)&rect, name, val, (app_on) ? app_on->m_form : NULL, (app_off) ? app_off->m_form : NULL);
            }
            Boolean AddFieldCombo(RDRect rect, String^ name, const Array<String ^> ^opts)
            {
                return PDF_Page_addFieldCombo(m_page, (const PDF_RECT*)&rect, name, opts);
            }
            Boolean AddFieldList(RDRect rect, String^ name, const Array<String^>^ opts, bool multi_sel)
            {
                return PDF_Page_addFieldList(m_page, (const PDF_RECT*)&rect, name, opts, multi_sel);
            }
            Boolean AddFieldEditbox(RDRect rect, String^ name, bool multi_line, bool password)
            {
                return PDF_Page_addFieldEditbox(m_page, (const PDF_RECT*)&rect, name, multi_line, password);
            }
            Boolean AddFieldSign(RDRect rect, String^ name)
            {
                return PDF_Page_addFieldSign(m_page, (const PDF_RECT*)&rect, name);
            }
            PDFPageTag^ NewTagBlock(PDFDocTag^ parent, String^ stag)
            {
                PDF_TAG ret = NULL;
                if(parent) ret = PDF_Page_newTagBlock(m_page, parent->m_tag, stag);
                else ret = PDF_Page_newTagBlock(m_page, NULL, stag);
                if (!ret) return nullptr;
                return ref new PDFPageTag(ret);
            }
            void Close()
            {
                if (!m_ref && m_page)
                    PDF_Page_close(m_page);
                m_page = NULL;
                m_ref = false;
            }
            PDFRef Advance_GetRef()
            {
                PDF_OBJ_REF ref = PDF_Page_advGetRef(m_page);
                PDFRef ret;
                ret.ref = ref;
                return ret;
            }
            void Advance_Reload()
            {
                PDF_Page_advReload(m_page);
            }
            int Sign(PDFDocForm ^form, RDRect rect, String ^cert_file, String ^pswd, String ^name, String ^reason, String ^location, String ^contact)
            {
                char *ccert_file = cvt_str_cstr(cert_file);
                char *cpswd = cvt_str_cstr(pswd);
                char* cname = cvt_str_cstr(name);
                char *creason = cvt_str_cstr(reason);
                char *clocation = cvt_str_cstr(location);
                char *ccontact = cvt_str_cstr(contact);
                return PDF_Page_sign(m_page, form->m_form, (const PDF_RECT *)&rect, ccert_file, cpswd, cname, creason, clocation, ccontact);
                free(ccontact);
                free(clocation);
                free(creason);
                free(cname);
                free(cpswd);
                free(ccert_file);
            }
        private:
            PDFPage()
            {
                //m_doc = nullptr;
                m_page = NULL;
                m_ref = false;
            }
            ~PDFPage()
            {
                Close();
            }
            friend PDFDoc;
            friend PDFAnnot;
            bool m_ref;
            //PDFDoc ^m_doc;
            PDF_PAGE m_page;
        };
        public ref class PDFAnnot sealed
        {
        public:
            property int Type
            {
                int get(){return PDF_Page_getAnnotType(m_page->m_page, m_annot);}
            }
            property int FieldType
            {
                int get(){return PDF_Page_getAnnotFieldType(m_page->m_page, m_annot);}
            }
            property String ^FieldName
            {
                String ^get()
                {
                    wchar_t tmp[512] = {0};
                    if( PDF_Page_getAnnotFieldNameW(m_page->m_page, m_annot, tmp, 511 ) <= 0 ) return nullptr;
                    else return ref new String( tmp );
                }
            }
            property String ^FieldNameWithNO
            {
                String ^get()
                {
                    wchar_t tmp[512] = { 0 };
                    if (PDF_Page_getAnnotFieldNameWithNOW(m_page->m_page, m_annot, tmp, 511) <= 0) return nullptr;
                    else return ref new String(tmp);
                }
            }
            property String ^FieldFullName
            {
                String ^get()
                {
                    wchar_t tmp[512] = {0};
                    if( PDF_Page_getAnnotFieldFullNameW(m_page->m_page, m_annot, tmp, 511 ) <= 0 ) return nullptr;
                    else return ref new String( tmp );
                }
            }
            property String ^FieldFullName2
            {
                String ^get()
                {
                    wchar_t tmp[512] = {0};
                    if( PDF_Page_getAnnotFieldFullName2W(m_page->m_page, m_annot, tmp, 511 ) <= 0 ) return nullptr;
                    else return ref new String( tmp );
                }
            }
            String ^GetFieldJS(int idx)
            {
                return PDF_Page_getAnnotFieldJS(m_page->m_page, m_annot, idx);
            }
            property Boolean Locked
            {
                Boolean get(){return PDF_Page_isAnnotLocked(m_page->m_page, m_annot);}
                void set(Boolean val) { PDF_Page_setAnnotLock(m_page->m_page, m_annot, val); }
            }
            property Boolean LockedContent
            {
                Boolean get(){return PDF_Page_isAnnotLockedContent(m_page->m_page, m_annot);}
            }
            property Boolean Hide
            {
                Boolean get(){return PDF_Page_isAnnotHide(m_page->m_page, m_annot);}
                void set(Boolean val){ PDF_Page_setAnnotHide( m_page->m_page, m_annot, val ); }
            }
            property Boolean ReadOnly
            {
                Boolean get() { return PDF_Page_isAnnotReadOnly(m_page->m_page, m_annot); }
                void set(Boolean val) { PDF_Page_setAnnotReadOnly(m_page->m_page, m_annot, val); }
            }
            property RDRect Rect
            {
                RDRect get(){RDRect rect; PDF_Page_getAnnotRect(m_page->m_page, m_annot, (PDF_RECT *)&rect); return rect;}
                void set( RDRect rect ){ PDF_Page_setAnnotRect( m_page->m_page, m_annot, (const PDF_RECT *)&rect);}
            }
            property int FillColor
            {
                int get(){return PDF_Page_getAnnotFillColor(m_page->m_page, m_annot);}
                void set( int color ){ PDF_Page_setAnnotFillColor(m_page->m_page, m_annot, color);}
            }
            property int StrokeColor
            {
                int get(){return PDF_Page_getAnnotStrokeColor(m_page->m_page, m_annot);}
                void set( int color ){ PDF_Page_setAnnotStrokeColor(m_page->m_page, m_annot, color);}
            }
            property float StrokeWidth
            {
                float get(){return PDF_Page_getAnnotStrokeWidth(m_page->m_page, m_annot);}
                void set( float val ){ PDF_Page_setAnnotStrokeWidth(m_page->m_page, m_annot, val);}
            }
            property RDPath ^InkPath
            {
                RDPath ^get()
                {
                    PDF_PATH path = PDF_Page_getAnnotInkPath(m_page->m_page, m_annot);
                    if (!path) return nullptr;
                    return ref new RDPath(path);
                }
                void set(RDPath ^path)
                {
                    PDF_Page_setAnnotInkPath(m_page->m_page, m_annot, path->m_path);
                }
            }
            property RDPath ^PolygonPath
            {
                RDPath ^get()
                {
                    PDF_PATH path = PDF_Page_getAnnotPolygonPath(m_page->m_page, m_annot);
                    if (!path) return nullptr;
                    return ref new RDPath(path);
                }
                void set(RDPath ^path)
                {
                    PDF_Page_setAnnotPolygonPath(m_page->m_page, m_annot, path->m_path);
                }
            }
            property RDPath ^PolylinePath
            {
                RDPath ^get()
                {
                    PDF_PATH path = PDF_Page_getAnnotPolylinePath(m_page->m_page, m_annot);
                    if (!path) return nullptr;
                    return ref new RDPath(path);
                }
                void set(RDPath ^path)
                {
                    PDF_Page_setAnnotPolylinePath(m_page->m_page, m_annot, path->m_path);
                }
            }
            property int LineStyle
            {
                int get() { return PDF_Page_getAnnotLineStyle(m_page->m_page, m_annot); }
                void set(int val) { PDF_Page_setAnnotLineStyle(m_page->m_page, m_annot, val); }
            }
            property int Icon
            {
                int get(){return PDF_Page_getAnnotIcon(m_page->m_page, m_annot);}
                void set( int icon ){ PDF_Page_setAnnotIcon(m_page->m_page, m_annot, icon);}
            }
            property int Dest
            {
                int get(){return PDF_Page_getAnnotDest(m_page->m_page, m_annot);}
            }
            property String ^JS
            {
                String ^get() {return PDF_Page_getAnnotJS(m_page->m_page, m_annot);}
            }
            property bool IsURI
            {
                bool get()
                {
                    String^ ret = PDF_Page_getAnnotURI(m_page->m_page, m_annot);
                    return (ret != nullptr && !ret->IsEmpty());
                }
            }
            property String ^URI
            {
                String ^get()
                {
                    return PDF_Page_getAnnotURI(m_page->m_page, m_annot);
                }
            }
            property bool IsFileLink
            {
                bool get()
                {
                    String ^ret = PDF_Page_getAnnotFileLink(m_page->m_page, m_annot);
                    return (ret != nullptr && !ret->IsEmpty());
                }
            }
            property String ^FileLink
            {
                String ^get()
                {
                    return PDF_Page_getAnnotFileLink(m_page->m_page, m_annot);
                }
            }
            property bool IsRemoteDest
            {
                bool get()
                {
                    String^ ret = PDF_Page_getAnnotRemoteDest(m_page->m_page, m_annot);
                    return (ret != nullptr && !ret->IsEmpty());
                }
            }
            property String ^RemoteDest
            {
                String ^get()
                {
                    return PDF_Page_getAnnotRemoteDest(m_page->m_page, m_annot);
                }
            }
            property int IndexInPage
            {
                int get()
                {
                    int cur = 0;
                    int cnt = m_page->AnnotCount;
                    while( cur < cnt )
                    {
                        PDF_ANNOT tmp = PDF_Page_getAnnot( m_page->m_page, cur );
                        if( tmp == m_annot ) return cur;
                        cur++;
                    }
                    return -1;
                }
            }
            Boolean MoveToPage( PDFPage ^page, RDRect rect )
            {
                if( !page || !m_page ) return false;
                return PDF_Page_moveAnnot( m_page->m_page, page->m_page, m_annot, (const PDF_RECT *)&rect );
            }
            Boolean RemoveFromPage()
            {
                bool ret = PDF_Page_removeAnnot( m_page->m_page, m_annot );
                if( ret )
                {
                    m_page = nullptr;
                    m_annot = NULL;
                }
                return ret;
            }
            Boolean FlateFromPage()
            {
                bool ret = PDF_Page_flateAnnot(m_page->m_page, m_annot);
                if (ret)
                {
                    m_page = nullptr;
                    m_annot = NULL;
                }
                return ret;
            }
            Boolean RenderToBmp(RDBmp ^bmp)
            {
                if (!bmp || !m_page) return false;
                return PDF_Page_renderAnnotToBmp(m_page->m_page, m_annot, bmp->m_bmp);
            }
            property bool IsMovie
            {
                bool get()
                {
                    String^ ret = PDF_Page_getAnnotMovie(m_page->m_page, m_annot);
                    return (ret != nullptr && !ret->IsEmpty());
                }
            }
            String ^GetMovieName()
            {
                return PDF_Page_getAnnotMovie(m_page->m_page, m_annot);
            }
            Boolean GetMovieData( String ^save_path )
            {
                char *tmp = cvt_str_cstr( save_path );
                bool ret = PDF_Page_getAnnotMovieData( m_page->m_page, m_annot, tmp );
                free( tmp );
                return ret;
            }
            property bool Is3D
            {
                bool get()
                {
                    String^ ret = PDF_Page_getAnnot3D(m_page->m_page, m_annot);
                    return (ret != nullptr && !ret->IsEmpty());
                }
            }
            String ^Get3DName()
            {
                return PDF_Page_getAnnot3D( m_page->m_page, m_annot);
            }
            Boolean Get3DData( String ^save_path )
            {
                char *tmp = cvt_str_cstr( save_path );
                bool ret = PDF_Page_getAnnot3DData( m_page->m_page, m_annot, tmp );
                free( tmp );
                return ret;
            }
            property bool IsAttachment
            {
                bool get()
                {
                    String^ ret = PDF_Page_getAnnotAttachment(m_page->m_page, m_annot);
                    return (ret != nullptr && !ret->IsEmpty());
                }
            }
            String ^GetAttachmentName()
            {
                return PDF_Page_getAnnotAttachment(m_page->m_page, m_annot);
            }
            Boolean GetAttachmentData( String ^save_path )
            {
                char *tmp = cvt_str_cstr( save_path );
                bool ret = PDF_Page_getAnnotAttachmentData( m_page->m_page, m_annot, tmp );
                free( tmp );
                return ret;
            }
            String^ GetRenditionName()
            {
                return PDF_Page_getAnnotRendition(m_page->m_page, m_annot);
            }
            Boolean GetRenditionData(String^ save_path)
            {
                char* tmp = cvt_str_cstr(save_path);
                bool ret = PDF_Page_getAnnotRenditionData(m_page->m_page, m_annot, tmp);
                free(tmp);
                return ret;
            }
            property bool IsSound
            {
                bool get()
                {
                    String^ ret = PDF_Page_getAnnotSound(m_page->m_page, m_annot);
                    return (ret != nullptr && !ret->IsEmpty());
                }
            }
            String ^GetSoundName()
            {
                return PDF_Page_getAnnotSound(m_page->m_page, m_annot);
            }
            Array<int> ^GetSoundData( String ^save_path )
            {
                int paras[6];
                char *tmp = cvt_str_cstr( save_path );
                bool ret = PDF_Page_getAnnotSoundData( m_page->m_page, m_annot, paras, tmp );
                free( tmp );
                if( !ret ) return nullptr;
                else
                {
                    Array<int> ^tmp = ref new Array<int>(6);
                    memcpy( tmp->Data, paras, sizeof(int) * 6 );
                    return tmp;
                }
            }
            property int RichMediaItemCount
            {
                int get()
                {
                    return PDF_Page_getAnnotRichMediaItemCount(m_page->m_page, m_annot);
                }
            }
            property int RichMediaItemActived
            {
                int get()
                {
                    return PDF_Page_getAnnotRichMediaItemActived(m_page->m_page, m_annot);
                }
            }
            int GetRichMediaItemType(int idx)
            {
                return PDF_Page_getAnnotRichMediaItemType(m_page->m_page, m_annot, idx);
            }
            String ^GetRichMediaItemAsset(int idx)
            {
                return PDF_Page_getAnnotRichMediaItemAsset(m_page->m_page, m_annot, idx);
            }
            String ^GetRichMediaItemPara(int idx)
            {
                return PDF_Page_getAnnotRichMediaItemPara(m_page->m_page, m_annot, idx);
            }
            String ^GetRichMediaItemSource(int idx)
            {
                return PDF_Page_getAnnotRichMediaItemSource(m_page->m_page, m_annot, idx);
            }
            Boolean GetRichMediaItemSourceData(int idx, String ^save_path)
            {
                return PDF_Page_getAnnotRichMediaItemSourceData(m_page->m_page, m_annot, idx, save_path);
            }
            Boolean GetRichMediaData(String ^name, String ^save_path)
            {
                return PDF_Page_getAnnotRichMediaData(m_page->m_page, m_annot, name, save_path);
            }
            property bool IsPopup
            {
                bool get()
                {
                    String^ ret = PDF_Page_getAnnotPopupSubject(m_page->m_page, m_annot);
                    return (ret != nullptr && !ret->IsEmpty());
                }
            }
            property PDFAnnot ^Popup
            {
                PDFAnnot ^get()
                {
                    PDFAnnot ^ret = ref new PDFAnnot();
                    ret->m_annot = PDF_Page_getAnnotPopup(m_page->m_page, m_annot);
                    ret->m_page = m_page;
                    return ret;
                }
            }
            property Boolean PopupOpen
            {
                Boolean get()
                {
                    return PDF_Page_getAnnotPopupOpen(m_page->m_page, m_annot);
                }
                void set(Boolean open)
                {
                    PDF_Page_setAnnotPopupOpen(m_page->m_page, m_annot, open);
                }
            }
            property int ReplyCount
            {
                int get()
                {
                    return PDF_Page_getAnnotReplyCount(m_page->m_page, m_annot);
                }
            }
            PDFAnnot^ GetReply(int idx)
            {
                PDF_ANNOT annot = PDF_Page_getAnnotReply(m_page->m_page, m_annot, idx);
                if (!annot) return nullptr;
                PDFAnnot^ ret = ref new PDFAnnot();
                ret->m_page = m_page;
                ret->m_annot = annot;
                return ret;
            }
            property String ^PopupSubject
            {
                String ^get()
                {
                    return PDF_Page_getAnnotPopupSubject(m_page->m_page, m_annot);
                }
                void set( String ^txt )
                {
                    PDF_Page_setAnnotPopupSubjectW( m_page->m_page, m_annot, txt->Data() );
                }
            }
            property String ^PopupText
            {
                String ^get()
                {
                    return PDF_Page_getAnnotPopupText(m_page->m_page, m_annot);
                }
                void set( String ^txt )
                {
                    PDF_Page_setAnnotPopupTextW( m_page->m_page, m_annot, txt->Data() );
                }
            }
            property String ^PopupLabel
            {
                String ^get()
                {
                    return PDF_Page_getAnnotPopupLabel(m_page->m_page, m_annot);
                }
                void set(String ^txt)
                {
                    PDF_Page_setAnnotPopupLabelW(m_page->m_page, m_annot, txt->Data());
                }
            }
            property String ^EditText
            {
                String ^get()
                {
                    return PDF_Page_getAnnotEditText(m_page->m_page, m_annot);
                }
                void set( String ^txt )
                {
                    bool ret = PDF_Page_setAnnotEditTextW( m_page->m_page, m_annot, txt->Data() );
                    ret = 0;
                }
            }
            bool SetEditFont(PDFDocFont ^font)
            {
                if (!font) return false;
                return PDF_Page_setAnnotEditFont(m_page->m_page, m_annot, font->m_font);
            }
            int SignField(PDFDocForm ^form, String ^cert_file, String ^pswd, String ^name, String ^reason, String ^location, String ^contact)
            {
                char *ccert_file = cvt_str_cstr(cert_file);
                char *cpswd = cvt_str_cstr(pswd);
                char *cname = cvt_str_cstr(name);
                char *creason = cvt_str_cstr(reason);
                char *clocation = cvt_str_cstr(location);
                char *ccontact = cvt_str_cstr(contact);
                return PDF_Page_signAnnotField(m_page->m_page, m_annot, form->m_form, ccert_file, cpswd, cname, creason, clocation, ccontact);
                free(ccontact);
                free(clocation);
                free(creason);
                free(cname);
                free(cpswd);
                free(ccert_file);
            }
            property int EditType
            {
                int get(){return PDF_Page_getAnnotEditType(m_page->m_page, m_annot);}
            }
            property RDRect EditTextRect
            {
                RDRect get()
                {
                    RDRect rect;
                    if( !PDF_Page_getAnnotEditTextRect( m_page->m_page, m_annot, (PDF_RECT *)&rect ) )
                    {
                        rect.left = 0;
                        rect.top = 0;
                        rect.right = 0;
                        rect.bottom = 0;
                    }
                    return rect;
                }
            }
            property float EditTextSize
            {
                float get(){return PDF_Page_getAnnotEditTextSize(m_page->m_page, m_annot);}
                void set(float val) { PDF_Page_setAnnotEditTextSize(m_page->m_page, m_annot, val);}
            }
            property int EditTextAlign
            {
                int get() { return PDF_Page_getAnnotEditTextAlign(m_page->m_page, m_annot); }
                void set(int val) { PDF_Page_setAnnotEditTextAlign(m_page->m_page, m_annot, val); }
            }
            property unsigned int EditTextColor
            {
                unsigned int get() {return PDF_Page_getAnnotEditTextColor(m_page->m_page, m_annot);}
                void set(unsigned int val) { PDF_Page_setAnnotEditTextColor(m_page->m_page, m_annot, val);}
            }
            property int ComboItemCount
            {
                int get(){return PDF_Page_getAnnotComboItemCount(m_page->m_page, m_annot);}
            }
            property int ComboItemSel
            {
                int get(){return PDF_Page_getAnnotComboItemSel(m_page->m_page, m_annot);}
                void set(int item){ PDF_Page_setAnnotComboItem(m_page->m_page, m_annot, item);}
            }
            String ^GetComboItem( int item )
            {
                return PDF_Page_getAnnotComboItem(m_page->m_page, m_annot, item);
            }
            property int ListItemCount
            {
                int get(){return PDF_Page_getAnnotListItemCount(m_page->m_page, m_annot);}
            }
            property Array<int> ^ListItemSel
            {
                Array<int> ^get()
                {
                    int sels[128];
                    int cnt = PDF_Page_getAnnotListSels( m_page->m_page, m_annot, sels, 128 );
                    Array<int> ^tmp = ref new Array<int>(cnt);
                    memcpy( tmp->Data, sels, cnt * sizeof(int) );
                    return tmp;
                }
                void set(const Array<int> ^sel)
                {
                    PDF_Page_setAnnotListSels(m_page->m_page, m_annot, sel->Data, sel->Length);
                }
            }
            String ^GetListItem( int item )
            {
                return PDF_Page_getAnnotListItem(m_page->m_page, m_annot, item);
            }

            int GetCheckStatus()
            {
                return PDF_Page_getAnnotCheckStatus( m_page->m_page, m_annot );
            }
            Boolean SetCheckValue(Boolean check)
            {
                return PDF_Page_setAnnotCheckValue( m_page->m_page, m_annot, check );
            }
            Boolean SetRadio()
            {
                return PDF_Page_setAnnotRadio( m_page->m_page, m_annot );
            }
            property Array<float> ^StrokeDash
            {
                Array<float>^ get() {
                    float stmp[128];
                    int cnt = PDF_Page_getAnnotStrokeDash(m_page->m_page, m_annot, stmp, 128);
                    if (cnt <= 0) return nullptr;
                    return ref new Array<float>(stmp, cnt);
                }
                void set(const Array<float>^ val)
                {
                    if (val && val->Length > 0)
                        PDF_Page_setAnnotStrokeDash(m_page->m_page, m_annot, val->Data, val->Length);
                    else
                        PDF_Page_setAnnotStrokeDash(m_page->m_page, m_annot, NULL, 0);
                }
            }
            Boolean IsResetButton()
            {
                return PDF_Page_getAnnotReset( m_page->m_page, m_annot );
            }
            Boolean DoReset()
            {
                return PDF_Page_setAnnotReset( m_page->m_page, m_annot );
            }
            property String ^SubmitTarget
            {
                String ^get()
                {
                    return PDF_Page_getAnnotSubmitTarget(m_page->m_page, m_annot);
                }
            }
            property String ^SubmitPara
            {
                String ^get()
                {
                    wchar_t uri[512];
                    if( !PDF_Page_getAnnotSubmitParaW( m_page->m_page, m_annot, uri, 511 ) ) return nullptr;
                    else return ref new String(uri);
                }
            }
            property int SignStatus
            {
                int get()
                {
                    return PDF_Page_getAnnotSignStatus(m_page->m_page, m_annot);
                }
            }
            property PDFSign ^Sign
            {
                PDFSign ^get()
                {
                    PDF_SIGN sign = PDF_Page_getAnnotSign(m_page->m_page, m_annot);
                    if (!sign) return nullptr;
                    PDFSign ^ret = ref new PDFSign;
                    ret->m_sign = sign;
                    return ret;
                }
            }
            property PDFObj^ SignLock
            {
                PDFObj^ get()
                {
                    PDF_OBJ obj = PDF_Page_getAnnotSignLock(m_page->m_page, m_annot);
                    if (!obj) return nullptr;
                    return ref new PDFObj(obj);
                }
                void set(PDFObj ^obj)
                {
                    if (obj) PDF_Page_setAnnotSignLock(m_page->m_page, m_annot, obj->m_obj);
                }
            }
            property PDFRef Ref
            {
                PDFRef get()
                {
                    PDFRef ref;
                    ref.ref = PDF_Page_getAnnotRef(m_page->m_page, m_annot);
                    return ref;
                }
            }
            PDFRef Advance_GetRef()
            {
                PDF_OBJ_REF ref = PDF_Page_advGetAnnotRef(m_page->m_page, m_annot);
                PDFRef ret;
                ret.ref = ref;
                return ret;
            }
            void Advance_Reload()
            {
                PDF_Page_advReloadAnnot(m_page->m_page, m_annot);
            }
            Array<BYTE> ^Export()
            {
                unsigned char *buf = (unsigned char *)malloc(8192);
                int len = PDF_Page_exportAnnot(m_page->m_page, m_annot, buf, 8192);
                Array<BYTE> ^ret = ref new Array<BYTE>(len);
                memcpy(ret->Data, buf, len);
                free(buf);
                return ret;
            }
            RDPoint GetLinePoint(int index)
            {
                PDF_POINT pt;
                pt.x = 0;
                pt.y = 0;
                PDF_Page_getAnnotLinePoint(m_page->m_page, m_annot, index, &pt);
                return *(RDPoint*)&pt;
            }
            bool SetLinePoint(float x1, float y1, float x2, float y2)
            {
                return PDF_Page_setAnnotLinePoint(m_page->m_page, m_annot, x1, y1, x2, y2);
            }
        private:
            PDFAnnot()
            {
                m_page = nullptr;
                m_annot = NULL;
            }
            friend PDFPage;
            PDFPage ^m_page;
            PDF_ANNOT m_annot;
        };
    }
}
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
