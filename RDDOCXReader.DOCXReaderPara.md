---
title: RDDOCXReader.DOCXReaderPara

---

# RDDOCXReader::DOCXReaderPara





## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DOCXReaderPara](classRDDOCXReader.DOCXReaderPara#function-docxreaderpara)**(IRandomAccessStream stream, DOCXDoc doc, [OnDOCXPageCloseHandler](namespaceRDDOCXReader#function-ondocxpageclosehandler) close) |
| void | **[release](classRDDOCXReader.DOCXReaderPara#function-release)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| IRandomAccessStream | **[m_stream](classRDDOCXReader.DOCXReaderPara#variable-m-stream)**  |
| DOCXDoc | **[m_doc](classRDDOCXReader.DOCXReaderPara#variable-m-doc)**  |
| [OnDOCXPageCloseHandler](namespaceRDDOCXReader#function-ondocxpageclosehandler) | **[m_close](classRDDOCXReader.DOCXReaderPara#variable-m-close)**  |
| int | **[m_vmode](classRDDOCXReader.DOCXReaderPara#variable-m-vmode)**  |
| [DOCXPos](RDDLib.docxv.DOCXPos) | **[m_pos](classRDDOCXReader.DOCXReaderPara#variable-m-pos)**  |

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

Updated on 2026-01-12 at 11:46:16 +0100