---
title: RDPDFReader.PDFReaderPara

---

# RDPDFReader::PDFReaderPara





## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFReaderPara](Classes/classRDPDFReader.PDFReaderPara.md#function-pdfreaderpara)**(IRandomAccessStream stream, PDFDoc doc, [OnPDFPageCloseHandler](Namespaces/namespaceRDPDFReader.md#function-onpdfpageclosehandler) close) |
| void | **[release](Classes/classRDPDFReader.PDFReaderPara.md#function-release)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| IRandomAccessStream | **[m_stream](Classes/classRDPDFReader.PDFReaderPara.md#variable-m-stream)**  |
| PDFDoc | **[m_doc](Classes/classRDPDFReader.PDFReaderPara.md#variable-m-doc)**  |
| [OnPDFPageCloseHandler](Namespaces/namespaceRDPDFReader.md#function-onpdfpageclosehandler) | **[m_close](Classes/classRDPDFReader.PDFReaderPara.md#variable-m-close)**  |
| int | **[m_vmode](Classes/classRDPDFReader.PDFReaderPara.md#variable-m-vmode)**  |
| [PDFPos](RDDLib.pdfv.PDFPos) | **[m_pos](Classes/classRDPDFReader.PDFReaderPara.md#variable-m-pos)**  |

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