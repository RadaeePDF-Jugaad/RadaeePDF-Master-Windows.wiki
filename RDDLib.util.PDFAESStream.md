---
title: RDDLib.util.PDFAESStream

---

# RDDLib::util::PDFAESStream





Inherits from [RDDLib::comm::IRDStream](RDDLib.comm.IRDStream)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[Open](RDDLib.util.PDFAESStream#function-open)**(Stream stream, byte[] key)<br>open AES stream.  |
| virtual void | **[Close](RDDLib.util.PDFAESStream#function-close)**()<br>Close the stream.  |
| virtual void | **[Flush](RDDLib.util.PDFAESStream#function-flush)**()<br>Flush changes into stream.  |
| virtual long | **[GetLength](RDDLib.util.PDFAESStream#function-getlength)**()<br>Get available data length.  |
| virtual long | **[GetPosition](RDDLib.util.PDFAESStream#function-getposition)**()<br>Get current position in the stream.  |
| virtual int | **[Read](RDDLib.util.PDFAESStream#function-read)**(byte[] buf) |
| virtual bool | **[SetPosition](RDDLib.util.PDFAESStream#function-setposition)**(long pos) |
| virtual int | **[Write](RDDLib.util.PDFAESStream#function-write)**(byte[] buf) |
| virtual bool | **[Writeable](RDDLib.util.PDFAESStream#function-writeable)**()<br>Get if the stream writeable.  |

## Public Functions Documentation

### function Open

```csharp
bool Open(
    Stream stream,
    byte[] key
)
```

open AES stream. 

**Parameters**: 

  * **stream** 
  * **key** 16 bytes length bytes array for key


**Return**: true or false

if length of stream is zero, process it as create, and stream must be writeable. if length of stream is not zero: if stream is writeable, can read/write stream. if stream is readonly, can read from stream.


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