---
title: RDDLib.util.PDFStreamWrap

---

# RDDLib::util::PDFStreamWrap





Inherits from [RDDLib::comm::IRDStream](RDDLib.comm.IRDStream)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[Open](RDDLib.util.PDFStreamWrap#function-open)**(Stream stream) |
| virtual void | **[Close](RDDLib.util.PDFStreamWrap#function-close)**()<br>Close the stream.  |
| virtual void | **[Flush](RDDLib.util.PDFStreamWrap#function-flush)**()<br>Flush changes into stream.  |
| virtual long | **[GetLength](RDDLib.util.PDFStreamWrap#function-getlength)**()<br>Get available data length.  |
| virtual long | **[GetPosition](RDDLib.util.PDFStreamWrap#function-getposition)**()<br>Get current position in the stream.  |
| virtual int | **[Read](RDDLib.util.PDFStreamWrap#function-read)**(byte[] buf) |
| virtual bool | **[SetPosition](RDDLib.util.PDFStreamWrap#function-setposition)**(long pos) |
| virtual int | **[Write](RDDLib.util.PDFStreamWrap#function-write)**(byte[] buf) |
| virtual bool | **[Writeable](RDDLib.util.PDFStreamWrap#function-writeable)**()<br>Get if the stream writeable.  |

## Public Functions Documentation

### function Open

```csharp
void Open(
    Stream stream
)
```


### function Close

```csharp
virtual void Close()
```

Close the stream. 

**Reimplements**: [RDDLib::comm::IRDStream::Close](RDDLib.comm.IRDStream#function-close)


### function Flush

```csharp
virtual void Flush()
```

Flush changes into stream. 

**Reimplements**: [RDDLib::comm::IRDStream::Flush](RDDLib.comm.IRDStream#function-flush)


### function GetLength

```csharp
virtual long GetLength()
```

Get available data length. 

**Return**: Length of the data

**Reimplements**: [RDDLib::comm::IRDStream::GetLength](RDDLib.comm.IRDStream#function-getlength)


### function GetPosition

```csharp
virtual long GetPosition()
```

Get current position in the stream. 

**Return**: Index of the position

**Reimplements**: [RDDLib::comm::IRDStream::GetPosition](RDDLib.comm.IRDStream#function-getposition)


### function Read

```csharp
virtual int Read(
    byte[] buf
)
```


### function SetPosition

```csharp
virtual bool SetPosition(
    long pos
)
```


### function Write

```csharp
virtual int Write(
    byte[] buf
)
```


### function Writeable

```csharp
virtual bool Writeable()
```

Get if the stream writeable. 

**Return**: True or false

**Reimplements**: [RDDLib::comm::IRDStream::Writeable](RDDLib.comm.IRDStream#function-writeable)


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100