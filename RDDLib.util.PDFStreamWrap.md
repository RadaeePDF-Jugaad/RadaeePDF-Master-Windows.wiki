---
title: RDDLib.util.PDFStreamWrap

---

# RDDLib::util::PDFStreamWrap





Inherits from [RDDLib::comm::IRDStream](RDDLib.comm.IRDStream)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[Open](classRDDLib.util.PDFStreamWrap#function-open)**(Stream stream) |
| virtual void | **[Close](classRDDLib.util.PDFStreamWrap#function-close)**()<br>Close the stream.  |
| virtual void | **[Flush](classRDDLib.util.PDFStreamWrap#function-flush)**()<br>Flush changes into stream.  |
| virtual long | **[GetLength](classRDDLib.util.PDFStreamWrap#function-getlength)**()<br>Get available data length.  |
| virtual long | **[GetPosition](classRDDLib.util.PDFStreamWrap#function-getposition)**()<br>Get current position in the stream.  |
| virtual int | **[Read](classRDDLib.util.PDFStreamWrap#function-read)**(byte[] buf) |
| virtual bool | **[SetPosition](classRDDLib.util.PDFStreamWrap#function-setposition)**(long pos) |
| virtual int | **[Write](classRDDLib.util.PDFStreamWrap#function-write)**(byte[] buf) |
| virtual bool | **[Writeable](classRDDLib.util.PDFStreamWrap#function-writeable)**()<br>Get if the stream writeable.  |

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

**Reimplements**: [RDDLib::comm::IRDStream::Close](interfaceRDDLib.comm.IRDStream#function-close)


### function Flush

```csharp
virtual void Flush()
```

Flush changes into stream. 

**Reimplements**: [RDDLib::comm::IRDStream::Flush](interfaceRDDLib.comm.IRDStream#function-flush)


### function GetLength

```csharp
virtual long GetLength()
```

Get available data length. 

**Return**: Length of the data

**Reimplements**: [RDDLib::comm::IRDStream::GetLength](interfaceRDDLib.comm.IRDStream#function-getlength)


### function GetPosition

```csharp
virtual long GetPosition()
```

Get current position in the stream. 

**Return**: Index of the position

**Reimplements**: [RDDLib::comm::IRDStream::GetPosition](interfaceRDDLib.comm.IRDStream#function-getposition)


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

**Reimplements**: [RDDLib::comm::IRDStream::Writeable](interfaceRDDLib.comm.IRDStream#function-writeable)


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100