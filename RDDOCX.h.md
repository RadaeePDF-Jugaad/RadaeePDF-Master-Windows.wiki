---
title: RDDOCX.h

---

# RDDLIb/RDDOCX.h



## Namespaces

| Name           |
| -------------- |
| **[RDDLib](RDDLib)**  |
| **[RDDLib::docx](RDDLib.docx)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[RDDLib::docx::sealed](RDDLib.docx.sealed)**  |




## Source code

```cpp
#pragma once
#include "UWPDOCX.h"
#include "RDCom.h"
#include "RDPDF.h"

using namespace RDDLib::comm;

namespace RDDLib
{
    namespace docx
    {
        ref class DOCXPage;
        ref class DOCXDoc;
        public ref class DOCXFinder sealed
        {
        public:
            int GetCount()
            {
                return DOCX_Page_findGetCount(m_finder);
            }
            int GetFirstChar(int index)
            {
                return DOCX_Page_findGetFirstChar(m_finder, index);
            }
            int GetLastChar(int index)
            {
                return DOCX_Page_findGetEndChar(m_finder, index);
            }
        private:
            DOCXFinder()
            {
                m_finder = 0;
            }
            ~DOCXFinder()
            {
                DOCX_Page_findClose(m_finder);
            }
            friend DOCXPage;
            DOCX_FINDER m_finder;
        };
        public ref class DOCXPage sealed
        {
        public:
            void RenderPrepare(RDDIB^ dib)
            {
                if (dib)
                    DOCX_Page_renderPrepare(m_page, dib->m_dib);
                else
                    DOCX_Page_renderPrepare(m_page, NULL);
            }
            void RenderPrepare()
            {
                DOCX_Page_renderPrepare(m_page, NULL);
            }
            Boolean Render(RDDIB^ dib, float scale, int orgx, int orgy, int quality)
            {
                return DOCX_Page_render(m_page, dib->m_dib, scale, orgx, orgy, quality);
            }
            void RenderCancel()
            {
                DOCX_Page_renderCancel(m_page);
            }
            Boolean RenderIsFinished()
            {
                return DOCX_Page_renderIsFinished(m_page);
            }
            void ObjsStart()
            {
                DOCX_Page_objsStart(m_page);
            }
            int ObjsGetCharCount()
            {
                return DOCX_Page_objsGetCharCount(m_page);
            }
            RDRect ObjsGetCharRect(int index)
            {
                RDRect rect;
                DOCX_Page_objsGetCharRect(m_page, index, (PDF_RECT*)&rect);
                return rect;
            }
            int ObjsGetCharIndex(float x, float y)
            {
                PDF_POINT pt;
                pt.x = x;
                pt.y = y;
                return DOCX_Page_objsGetCharIndex(m_page, &pt);
            }
            int ObjsAlignWord(int index, int dir)
            {
                return DOCX_Page_objsAlignWord(m_page, index, dir);
            }
            String^ ObjsGetString(int from, int to)
            {
                return DOCX_Page_objsGetString(m_page, from, to);
            }
            String^ GetHLink(float x, float y)
            {
                return DOCX_Page_getHLink(m_page, x, y);
            }
            DOCXFinder^ GetFinder(String^ key, Boolean match_case, Boolean whole_word)
            {
                DOCX_FINDER find = DOCX_Page_findOpen(m_page, key, match_case, whole_word);
                if (find)
                {
                    DOCXFinder^ finder = ref new DOCXFinder();
                    finder->m_finder = find;
                    return finder;
                }
                else return nullptr;
            }
            DOCXFinder^ GetFinder(String^ key, Boolean match_case, Boolean whole_word, Boolean skip_blanks)
            {
                DOCX_FINDER find = DOCX_Page_findOpen2(m_page, key, match_case, whole_word, skip_blanks);
                if (find)
                {
                    DOCXFinder^ finder = ref new DOCXFinder();
                    finder->m_finder = find;
                    return finder;
                }
                else return nullptr;
            }
            void Close()
            {
                if (!m_ref && m_page)
                    DOCX_Page_close(m_page);
                m_page = NULL;
                m_ref = false;
            }
        private:
            DOCXPage()
            {
                //m_doc = nullptr;
                m_page = NULL;
                m_ref = false;
            }
            ~DOCXPage()
            {
                Close();
            }
            friend DOCXDoc;
            bool m_ref;
            //DOCXDoc ^m_doc;
            DOCX_PAGE m_page;
        };
        public ref class DOCXDoc sealed
        {
        public:
            DOCXDoc()
            {
                m_doc = NULL;
                m_inner = NULL;
            }
            RD_ERROR Open(IRandomAccessStream^ stream, String^ password)
            {
                PDF_ERR err;
                m_doc = DOCX_Document_open(stream, password, &err);
                if (m_doc) return RD_ERROR::err_ok;
                else return (RD_ERROR)err;
            }
            RD_ERROR OpenStream(IRDStream^ stream, String^ password)
            {
                if (!stream) return RD_ERROR::err_invalid_para;
                PDF_ERR err;
                m_inner = new DOCXStreamInner;
                m_inner->Open(stream);
                m_doc = DOCX_Document_openStream(m_inner, password, &err);
                if (m_doc) return RD_ERROR::err_ok;
                else return (RD_ERROR)err;
            }
            RD_ERROR OpenPath(String^ path, String ^password)
            {
                PDF_ERR err;
                m_doc = DOCX_Document_openPath(path, password, &err);
                if (m_doc) return RD_ERROR::err_ok;
                else return (RD_ERROR)err;
            }
            void Close()
            {
                DOCX_Document_close(m_doc);
                m_doc = NULL;
                if (m_inner)
                {
                    m_inner->Close();
                    delete m_inner;
                }
                m_inner = NULL;
            }
            property RDPoint MaxPageSize
            {
                RDPoint get()
                {
                    PDF_POINT pt;
                    DOCX_Document_getPagesMaxSize(m_doc, &pt);
                    return *(RDPoint*)&pt;
                }
            }
            float GetPageWidth(int pageno)
            {
                return DOCX_Document_getPageWidth(m_doc, pageno);
            }
            float GetPageHeight(int pageno)
            {
                return DOCX_Document_getPageHeight(m_doc, pageno);
            }
            property unsigned long long Handler
            {
                unsigned long long get() { return (unsigned long long)m_doc; }
            }
            property int PageCount
            {
                int get() { return DOCX_Document_getPageCount(m_doc); }
            }
            DOCXPage^ GetPage(int pageno)
            {
                DOCX_PAGE page = DOCX_Document_getPage(m_doc, pageno);
                if (page)
                {
                    DOCXPage^ pg = ref new DOCXPage();
                    pg->m_page = page;
                    //pg->m_doc = this;
                    return pg;
                }
                else
                    return nullptr;
            }
            property Boolean IsOpened
            {
                Boolean get() { return m_doc != NULL; }
            }
            bool ExportPDF(pdf::PDFDoc^ pdf)
            {
                return DOCX_Document_exportPDF(m_doc, pdf->m_doc);
            }
        private:
            class DOCXStreamInner :public IPDFStream
            {
            public:
                void Open(IRDStream^ stream)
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
                virtual bool SetPos(unsigned long long off)
                {
                    return m_stream->SetPosition(off);
                }
                virtual unsigned int Read(void* pBuf, unsigned int dwBuf)
                {
                    ArrayReference<BYTE> tmp((BYTE*)pBuf, dwBuf);
                    return m_stream->Read(tmp);
                }
                virtual unsigned int Write(const void* pBuf, unsigned int dwBuf)
                {
                    ArrayReference<BYTE> tmp((BYTE*)pBuf, dwBuf);
                    return m_stream->Write(tmp);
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
                IRDStream^ m_stream;
            };
            ~DOCXDoc()
            {
                Close();
            }
            DOCX_DOC m_doc;
            DOCXStreamInner* m_inner;
        };
    }
}
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
