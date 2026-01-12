---
title: RDDLib.pdf.sealed.PDFStreamInner

---

# RDDLib::pdf::sealed::PDFStreamInner





Inherits from IPDFStream

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[Open](RDDLib.comm.IRDStream)^ stream) |
| virtual bool | **[Writeable](classRDDLib.pdf.sealed.PDFStreamInner#function-writeable)**() const |
| virtual unsigned long long | **[GetLen](classRDDLib.pdf.sealed.PDFStreamInner#function-getlen)**() const |
| virtual unsigned long long | **[GetPos](classRDDLib.pdf.sealed.PDFStreamInner#function-getpos)**() const |
| virtual bool | **[SetPos](classRDDLib.pdf.sealed.PDFStreamInner#function-setpos)**(unsigned long long off) |
| virtual unsigned int | **[Read](classRDDLib.pdf.sealed.PDFStreamInner#function-read)**(void * pBuf, unsigned int dwBuf) |
| virtual unsigned int | **[Write](classRDDLib.pdf.sealed.PDFStreamInner#function-write)**(const void * pBuf, unsigned int dwBuf) |
| virtual void | **[Close](classRDDLib.pdf.sealed.PDFStreamInner#function-close)**() |
| virtual void | **[Flush](classRDDLib.pdf.sealed.PDFStreamInner#function-flush)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [IRDStream](RDDLib.comm.IRDStream) | **[m_stream](classRDDLib.pdf.sealed.PDFStreamInner#variable-m-stream)**  |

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
IRDStream m_stream;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100