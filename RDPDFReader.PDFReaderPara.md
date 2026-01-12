---
title: RDPDFReader.PDFReaderPara

---

# RDPDFReader::PDFReaderPara





## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFReaderPara](classRDPDFReader.PDFReaderPara#function-pdfreaderpara)**(IRandomAccessStream stream, PDFDoc doc, [OnPDFPageCloseHandler](namespaceRDPDFReader#function-onpdfpageclosehandler) close) |
| void | **[release](classRDPDFReader.PDFReaderPara#function-release)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| IRandomAccessStream | **[m_stream](classRDPDFReader.PDFReaderPara#variable-m-stream)**  |
| PDFDoc | **[m_doc](classRDPDFReader.PDFReaderPara#variable-m-doc)**  |
| [OnPDFPageCloseHandler](namespaceRDPDFReader#function-onpdfpageclosehandler) | **[m_close](classRDPDFReader.PDFReaderPara#variable-m-close)**  |
| int | **[m_vmode](classRDPDFReader.PDFReaderPara#variable-m-vmode)**  |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[m_pos](classRDPDFReader.PDFReaderPara#variable-m-pos)**  |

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

Updated on 2026-01-12 at 11:46:16 +0100