---
title: RDPDFReader.PDFReaderPara

---

# RDPDFReader::PDFReaderPara





## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFReaderPara](RDPDFReader.PDFReaderPara#function-pdfreaderpara)**(IRandomAccessStream stream, [PDFDoc](RDDLib.pdf.PDFDoc) doc, [OnPDFPageCloseHandler](RDPDFReader#function-onpdfpageclosehandler) close) |
| void | **[release](RDPDFReader.PDFReaderPara#function-release)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| IRandomAccessStream | **[m_stream](RDPDFReader.PDFReaderPara#variable-m-stream)**  |
| [PDFDoc](RDDLib.pdf.PDFDoc) | **[m_doc](RDPDFReader.PDFReaderPara#variable-m-doc)**  |
| [OnPDFPageCloseHandler](RDPDFReader#function-onpdfpageclosehandler) | **[m_close](RDPDFReader.PDFReaderPara#variable-m-close)**  |
| int | **[m_vmode](RDPDFReader.PDFReaderPara#variable-m-vmode)**  |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[m_pos](RDPDFReader.PDFReaderPara#variable-m-pos)**  |

## Public Functions Documentation

### function PDFReaderPara

```csharp
PDFReaderPara(
    IRandomAccessStream stream,
    PDFDoc doc,
    OnPDFPageCloseHandler close
)
```


### function release

```csharp
void release()
```


## Public Attributes Documentation

### variable m_stream

```csharp
IRandomAccessStream m_stream;
```


### variable m_doc

```csharp
PDFDoc m_doc;
```


### variable m_close

```csharp
OnPDFPageCloseHandler m_close;
```


### variable m_vmode

```csharp
int m_vmode;
```


### variable m_pos

```csharp
PDFPos m_pos;
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100