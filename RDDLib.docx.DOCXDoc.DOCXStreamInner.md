---
title: RDDLib.docx.DOCXDoc.DOCXStreamInner

---

# RDDLib::docx::DOCXDoc::DOCXStreamInner





Inherits from IPDFStream

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[Open](RDDLib.docx.DOCXDoc.DOCXStreamInner#function-open)**([IRDStream](RDDLib.comm.IRDStream)^ stream) |
| virtual bool | **[Writeable](RDDLib.docx.DOCXDoc.DOCXStreamInner#function-writeable)**() const |
| virtual unsigned long long | **[GetLen](RDDLib.docx.DOCXDoc.DOCXStreamInner#function-getlen)**() const |
| virtual unsigned long long | **[GetPos](RDDLib.docx.DOCXDoc.DOCXStreamInner#function-getpos)**() const |
| virtual bool | **[SetPos](RDDLib.docx.DOCXDoc.DOCXStreamInner#function-setpos)**(unsigned long long off) |
| virtual unsigned int | **[Read](RDDLib.docx.DOCXDoc.DOCXStreamInner#function-read)**(void * pBuf, unsigned int dwBuf) |
| virtual unsigned int | **[Write](RDDLib.docx.DOCXDoc.DOCXStreamInner#function-write)**(const void * pBuf, unsigned int dwBuf) |
| virtual void | **[Close](RDDLib.docx.DOCXDoc.DOCXStreamInner#function-close)**() |
| virtual void | **[Flush](RDDLib.docx.DOCXDoc.DOCXStreamInner#function-flush)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [IRDStream](RDDLib.comm.IRDStream) ^ | **[m_stream](RDDLib.docx.DOCXDoc.DOCXStreamInner#variable-m-stream)**  |

## Public Functions Documentation

### function Open

```cpp
inline void Open(
    IRDStream^ stream
)
```


### function Writeable

```cpp
inline virtual bool Writeable() const
```


### function GetLen

```cpp
inline virtual unsigned long long GetLen() const
```


### function GetPos

```cpp
inline virtual unsigned long long GetPos() const
```


### function SetPos

```cpp
inline virtual bool SetPos(
    unsigned long long off
)
```


### function Read

```cpp
inline virtual unsigned int Read(
    void * pBuf,
    unsigned int dwBuf
)
```


### function Write

```cpp
inline virtual unsigned int Write(
    const void * pBuf,
    unsigned int dwBuf
)
```


### function Close

```cpp
inline virtual void Close()
```


### function Flush

```cpp
inline virtual void Flush()
```


## Protected Attributes Documentation

### variable m_stream

```cpp
IRDStream ^ m_stream;
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100