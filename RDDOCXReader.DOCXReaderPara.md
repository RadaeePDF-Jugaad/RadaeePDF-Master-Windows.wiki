---
title: RDDOCXReader.DOCXReaderPara

---

# RDDOCXReader::DOCXReaderPara





## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DOCXReaderPara](RDDOCXReader.DOCXReaderPara#function-docxreaderpara)**(IRandomAccessStream stream, [DOCXDoc](RDDLib.docx.DOCXDoc) doc, [OnDOCXPageCloseHandler](RDDOCXReader#function-ondocxpageclosehandler) close) |
| void | **[release](RDDOCXReader.DOCXReaderPara#function-release)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| IRandomAccessStream | **[m_stream](RDDOCXReader.DOCXReaderPara#variable-m-stream)**  |
| [DOCXDoc](RDDLib.docx.DOCXDoc) | **[m_doc](RDDOCXReader.DOCXReaderPara#variable-m-doc)**  |
| [OnDOCXPageCloseHandler](RDDOCXReader#function-ondocxpageclosehandler) | **[m_close](RDDOCXReader.DOCXReaderPara#variable-m-close)**  |
| int | **[m_vmode](RDDOCXReader.DOCXReaderPara#variable-m-vmode)**  |
| [DOCXPos](RDDLib.docxv.DOCXPos) | **[m_pos](RDDOCXReader.DOCXReaderPara#variable-m-pos)**  |

## Public Functions Documentation

### function DOCXReaderPara

```csharp
DOCXReaderPara(
    IRandomAccessStream stream,
    DOCXDoc doc,
    OnDOCXPageCloseHandler close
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
DOCXDoc m_doc;
```


### variable m_close

```csharp
OnDOCXPageCloseHandler m_close;
```


### variable m_vmode

```csharp
int m_vmode;
```


### variable m_pos

```csharp
DOCXPos m_pos;
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100