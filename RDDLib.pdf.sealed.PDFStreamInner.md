---
title: RDDLib.pdf.sealed.PDFStreamInner

---

# RDDLib::pdf::sealed::PDFStreamInner





Inherits from IPDFStream

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[Open](RDDLib.comm.IRDStream)^ stream) |
| virtual bool | **[Writeable](Classes/classRDDLib.pdf.sealed.PDFStreamInner.md#function-writeable)**() const |
| virtual unsigned long long | **[GetLen](Classes/classRDDLib.pdf.sealed.PDFStreamInner.md#function-getlen)**() const |
| virtual unsigned long long | **[GetPos](Classes/classRDDLib.pdf.sealed.PDFStreamInner.md#function-getpos)**() const |
| virtual bool | **[SetPos](Classes/classRDDLib.pdf.sealed.PDFStreamInner.md#function-setpos)**(unsigned long long off) |
| virtual unsigned int | **[Read](Classes/classRDDLib.pdf.sealed.PDFStreamInner.md#function-read)**(void * pBuf, unsigned int dwBuf) |
| virtual unsigned int | **[Write](Classes/classRDDLib.pdf.sealed.PDFStreamInner.md#function-write)**(const void * pBuf, unsigned int dwBuf) |
| virtual void | **[Close](Classes/classRDDLib.pdf.sealed.PDFStreamInner.md#function-close)**() |
| virtual void | **[Flush](Classes/classRDDLib.pdf.sealed.PDFStreamInner.md#function-flush)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [IRDStream](RDDLib.comm.IRDStream) | **[m_stream](Classes/classRDDLib.pdf.sealed.PDFStreamInner.md#variable-m-stream)**  |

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