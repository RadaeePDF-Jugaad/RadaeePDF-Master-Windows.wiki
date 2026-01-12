---
title: RDDLib.pdf.PDFDoc.PDFStreamInner

---

# RDDLib::pdf::PDFDoc::PDFStreamInner





Inherits from IPDFStream

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[Open](RDDLib.pdf.PDFDoc.PDFStreamInner#function-open)**([IRDStream](RDDLib.comm.IRDStream)^ stream) |
| virtual bool | **[Writeable](RDDLib.pdf.PDFDoc.PDFStreamInner#function-writeable)**() const |
| virtual unsigned long long | **[GetLen](RDDLib.pdf.PDFDoc.PDFStreamInner#function-getlen)**() const |
| virtual unsigned long long | **[GetPos](RDDLib.pdf.PDFDoc.PDFStreamInner#function-getpos)**() const |
| virtual bool | **[SetPos](RDDLib.pdf.PDFDoc.PDFStreamInner#function-setpos)**(unsigned long long off) |
| virtual unsigned int | **[Read](RDDLib.pdf.PDFDoc.PDFStreamInner#function-read)**(void * pBuf, unsigned int dwBuf) |
| virtual unsigned int | **[Write](RDDLib.pdf.PDFDoc.PDFStreamInner#function-write)**(const void * pBuf, unsigned int dwBuf) |
| virtual void | **[Close](RDDLib.pdf.PDFDoc.PDFStreamInner#function-close)**() |
| virtual void | **[Flush](RDDLib.pdf.PDFDoc.PDFStreamInner#function-flush)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [IRDStream](RDDLib.comm.IRDStream) ^ | **[m_stream](RDDLib.pdf.PDFDoc.PDFStreamInner#variable-m-stream)**  |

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