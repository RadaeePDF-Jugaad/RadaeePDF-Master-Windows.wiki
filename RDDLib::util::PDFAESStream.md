# class `RDDLib::util::PDFAESStream` {#classRDDLib_1_1util_1_1PDFAESStream}

```
class RDDLib::util::PDFAESStream
  : public RDDLib::comm::IRDStream
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline bool `[`Open`](#classRDDLib_1_1util_1_1PDFAESStream_1a06ca91b0aaae32ccf6f0c109ec408174)`(Stream stream,byte[] key)` | open AES stream.
`public inline virtual void `[`Close`](#classRDDLib_1_1util_1_1PDFAESStream_1ae1b0c9dc12e1ac24ddb1e1e29b6fac5b)`()` | Close the stream.
`public inline virtual void `[`Flush`](#classRDDLib_1_1util_1_1PDFAESStream_1a48f35e117e47723764673e4287f2b51f)`()` | Flush changes into stream.
`public inline virtual long `[`GetLength`](#classRDDLib_1_1util_1_1PDFAESStream_1a5f682731cea3c46686a408f8bdf8a001)`()` | Get available data length.
`public inline virtual long `[`GetPosition`](#classRDDLib_1_1util_1_1PDFAESStream_1a9100993e1a15c6184c097b601f674367)`()` | Get current position in the stream.
`public inline virtual int `[`Read`](#classRDDLib_1_1util_1_1PDFAESStream_1aeda3c4d830194a056f308147c886df0d)`(byte[] buf)` | 
`public inline virtual bool `[`SetPosition`](#classRDDLib_1_1util_1_1PDFAESStream_1a55e5c293575b38d8dc4e34d83b5e8146)`(long pos)` | 
`public inline virtual int `[`Write`](#classRDDLib_1_1util_1_1PDFAESStream_1a73c0dc40eca4c6a9391a0b3cf2566fcc)`(byte[] buf)` | 
`public inline virtual bool `[`Writeable`](#classRDDLib_1_1util_1_1PDFAESStream_1a316d76f01e1d13c7549f28511f55152e)`()` | Get if the stream writeable.

## Members

#### `public inline bool `[`Open`](#classRDDLib_1_1util_1_1PDFAESStream_1a06ca91b0aaae32ccf6f0c109ec408174)`(Stream stream,byte[] key)` {#classRDDLib_1_1util_1_1PDFAESStream_1a06ca91b0aaae32ccf6f0c109ec408174}

open AES stream.

if length of stream is zero, process it as create, and stream must be writeable. if length of stream is not zero: if stream is writeable, can read/write stream. if stream is readonly, can read from stream.

#### Parameters
* `stream` 
* `key` 16 bytes length bytes array for key

#### Returns
true or false

#### `public inline virtual void `[`Close`](#classRDDLib_1_1util_1_1PDFAESStream_1ae1b0c9dc12e1ac24ddb1e1e29b6fac5b)`()` {#classRDDLib_1_1util_1_1PDFAESStream_1ae1b0c9dc12e1ac24ddb1e1e29b6fac5b}

Close the stream.

#### `public inline virtual void `[`Flush`](#classRDDLib_1_1util_1_1PDFAESStream_1a48f35e117e47723764673e4287f2b51f)`()` {#classRDDLib_1_1util_1_1PDFAESStream_1a48f35e117e47723764673e4287f2b51f}

Flush changes into stream.

#### `public inline virtual long `[`GetLength`](#classRDDLib_1_1util_1_1PDFAESStream_1a5f682731cea3c46686a408f8bdf8a001)`()` {#classRDDLib_1_1util_1_1PDFAESStream_1a5f682731cea3c46686a408f8bdf8a001}

Get available data length.

#### Returns
Length of the data

#### `public inline virtual long `[`GetPosition`](#classRDDLib_1_1util_1_1PDFAESStream_1a9100993e1a15c6184c097b601f674367)`()` {#classRDDLib_1_1util_1_1PDFAESStream_1a9100993e1a15c6184c097b601f674367}

Get current position in the stream.

#### Returns
Index of the position

#### `public inline virtual int `[`Read`](#classRDDLib_1_1util_1_1PDFAESStream_1aeda3c4d830194a056f308147c886df0d)`(byte[] buf)` {#classRDDLib_1_1util_1_1PDFAESStream_1aeda3c4d830194a056f308147c886df0d}

#### `public inline virtual bool `[`SetPosition`](#classRDDLib_1_1util_1_1PDFAESStream_1a55e5c293575b38d8dc4e34d83b5e8146)`(long pos)` {#classRDDLib_1_1util_1_1PDFAESStream_1a55e5c293575b38d8dc4e34d83b5e8146}

#### `public inline virtual int `[`Write`](#classRDDLib_1_1util_1_1PDFAESStream_1a73c0dc40eca4c6a9391a0b3cf2566fcc)`(byte[] buf)` {#classRDDLib_1_1util_1_1PDFAESStream_1a73c0dc40eca4c6a9391a0b3cf2566fcc}

#### `public inline virtual bool `[`Writeable`](#classRDDLib_1_1util_1_1PDFAESStream_1a316d76f01e1d13c7549f28511f55152e)`()` {#classRDDLib_1_1util_1_1PDFAESStream_1a316d76f01e1d13c7549f28511f55152e}

Get if the stream writeable.

#### Returns
True or false

