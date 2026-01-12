---
title: RDDLib.comm.IRDStream

---

# RDDLib::comm::IRDStream






`#include <RDCom.h>`

Inherited by [RDDLib.util.PDFAESStream](RDDLib.util.PDFStreamWrap)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[Writeable](interfaceRDDLib.comm.IRDStream#function-writeable)**()<br>Get if the stream writeable.  |
| long long | **[GetLength](interfaceRDDLib.comm.IRDStream#function-getlength)**()<br>Get available data length.  |
| long long | **[GetPosition](interfaceRDDLib.comm.IRDStream#function-getposition)**()<br>Get current position in the stream.  |
| bool | **[SetPosition](interfaceRDDLib.comm.IRDStream#function-setposition)**(long long pos)<br>Set and jump to specified postion in the stream.  |
| int | **[Read](interfaceRDDLib.comm.IRDStream#function-read)**(WriteOnlyArray< BYTE >^ buf)<br>Read data from stream into buffer.  |
| int | **[Write](interfaceRDDLib.comm.IRDStream#function-write)**(const Array< BYTE >^ buf)<br>Write data into stream from buffer.  |
| void | **[Close](interfaceRDDLib.comm.IRDStream#function-close)**()<br>Close the stream.  |
| void | **[Flush](interfaceRDDLib.comm.IRDStream#function-flush)**()<br>Flush changes into stream.  |

## Public Functions Documentation

### function Writeable

```cpp
bool Writeable()
```

Get if the stream writeable. 

**Return**: True or false

**Reimplemented by**: [RDDLib::util::PDFAESStream::Writeable](classRDDLib.util.PDFAESStream#function-writeable), [RDDLib::util::PDFStreamWrap::Writeable](classRDDLib.util.PDFStreamWrap#function-writeable)


### function GetLength

```cpp
long long GetLength()
```

Get available data length. 

**Return**: Length of the data

**Reimplemented by**: [RDDLib::util::PDFAESStream::GetLength](classRDDLib.util.PDFAESStream#function-getlength), [RDDLib::util::PDFStreamWrap::GetLength](classRDDLib.util.PDFStreamWrap#function-getlength)


### function GetPosition

```cpp
long long GetPosition()
```

Get current position in the stream. 

**Return**: Index of the position

**Reimplemented by**: [RDDLib::util::PDFAESStream::GetPosition](classRDDLib.util.PDFAESStream#function-getposition), [RDDLib::util::PDFStreamWrap::GetPosition](classRDDLib.util.PDFStreamWrap#function-getposition)


### function SetPosition

```cpp
bool SetPosition(
    long long pos
)
```

Set and jump to specified postion in the stream. 

**Parameters**: 

  * **pos** Position in the stream


**Return**: True if successed, otherwise false

### function Read

```cpp
int Read(
    WriteOnlyArray< BYTE >^ buf
)
```

Read data from stream into buffer. 

**Parameters**: 

  * **buf** buffer to receive the data


**Return**: Length of bytes read

### function Write

```cpp
int Write(
    const Array< BYTE >^ buf
)
```

Write data into stream from buffer. 

**Parameters**: 

  * **buf** Buffer holding the data


**Return**: Length of bytes written

### function Close

```cpp
void Close()
```

Close the stream. 

**Reimplemented by**: [RDDLib::util::PDFAESStream::Close](classRDDLib.util.PDFAESStream#function-close), [RDDLib::util::PDFStreamWrap::Close](classRDDLib.util.PDFStreamWrap#function-close)


### function Flush

```cpp
void Flush()
```

Flush changes into stream. 

**Reimplemented by**: [RDDLib::util::PDFAESStream::Flush](classRDDLib.util.PDFAESStream#function-flush), [RDDLib::util::PDFStreamWrap::Flush](classRDDLib.util.PDFStreamWrap#function-flush)


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100