# class `RDDLib::util::PDFStreamWrap` {#classRDDLib_1_1util_1_1PDFStreamWrap}

```
class RDDLib::util::PDFStreamWrap
  : public RDDLib::comm::IRDStream
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline void `[`Open`](#classRDDLib_1_1util_1_1PDFStreamWrap_1a1b2d5afc3bc24cfe454c1a22f0bd6d1c)`(Stream stream)` | 
`public inline virtual void `[`Close`](#classRDDLib_1_1util_1_1PDFStreamWrap_1aac37221ae4999cedf85bf65c899837fa)`()` | Close the stream.
`public inline virtual void `[`Flush`](#classRDDLib_1_1util_1_1PDFStreamWrap_1aa0ca65cdf57bf743239f69ca0e2f5862)`()` | Flush changes into stream.
`public inline virtual long `[`GetLength`](#classRDDLib_1_1util_1_1PDFStreamWrap_1ac33472c4b5c9c1d74049eed3285fedfc)`()` | Get available data length.
`public inline virtual long `[`GetPosition`](#classRDDLib_1_1util_1_1PDFStreamWrap_1ab2175009f33475d5cb08a2124e3036ca)`()` | Get current position in the stream.
`public inline virtual int `[`Read`](#classRDDLib_1_1util_1_1PDFStreamWrap_1a7e70eb7898fa21eaeac6870efcb87f6e)`(byte[] buf)` | 
`public inline virtual bool `[`SetPosition`](#classRDDLib_1_1util_1_1PDFStreamWrap_1acb2472dbcb6b1a049513bc54c0fcfe77)`(long pos)` | 
`public inline virtual int `[`Write`](#classRDDLib_1_1util_1_1PDFStreamWrap_1a52470f7a0105a005ce99f9c7cb0da2d5)`(byte[] buf)` | 
`public inline virtual bool `[`Writeable`](#classRDDLib_1_1util_1_1PDFStreamWrap_1a780ed1d3b7f011fb6ca67602bd159aab)`()` | Get if the stream writeable.

## Members

#### `public inline void `[`Open`](#classRDDLib_1_1util_1_1PDFStreamWrap_1a1b2d5afc3bc24cfe454c1a22f0bd6d1c)`(Stream stream)` {#classRDDLib_1_1util_1_1PDFStreamWrap_1a1b2d5afc3bc24cfe454c1a22f0bd6d1c}

#### `public inline virtual void `[`Close`](#classRDDLib_1_1util_1_1PDFStreamWrap_1aac37221ae4999cedf85bf65c899837fa)`()` {#classRDDLib_1_1util_1_1PDFStreamWrap_1aac37221ae4999cedf85bf65c899837fa}

Close the stream.

#### `public inline virtual void `[`Flush`](#classRDDLib_1_1util_1_1PDFStreamWrap_1aa0ca65cdf57bf743239f69ca0e2f5862)`()` {#classRDDLib_1_1util_1_1PDFStreamWrap_1aa0ca65cdf57bf743239f69ca0e2f5862}

Flush changes into stream.

#### `public inline virtual long `[`GetLength`](#classRDDLib_1_1util_1_1PDFStreamWrap_1ac33472c4b5c9c1d74049eed3285fedfc)`()` {#classRDDLib_1_1util_1_1PDFStreamWrap_1ac33472c4b5c9c1d74049eed3285fedfc}

Get available data length.

#### Returns
Length of the data

#### `public inline virtual long `[`GetPosition`](#classRDDLib_1_1util_1_1PDFStreamWrap_1ab2175009f33475d5cb08a2124e3036ca)`()` {#classRDDLib_1_1util_1_1PDFStreamWrap_1ab2175009f33475d5cb08a2124e3036ca}

Get current position in the stream.

#### Returns
Index of the position

#### `public inline virtual int `[`Read`](#classRDDLib_1_1util_1_1PDFStreamWrap_1a7e70eb7898fa21eaeac6870efcb87f6e)`(byte[] buf)` {#classRDDLib_1_1util_1_1PDFStreamWrap_1a7e70eb7898fa21eaeac6870efcb87f6e}

#### `public inline virtual bool `[`SetPosition`](#classRDDLib_1_1util_1_1PDFStreamWrap_1acb2472dbcb6b1a049513bc54c0fcfe77)`(long pos)` {#classRDDLib_1_1util_1_1PDFStreamWrap_1acb2472dbcb6b1a049513bc54c0fcfe77}

#### `public inline virtual int `[`Write`](#classRDDLib_1_1util_1_1PDFStreamWrap_1a52470f7a0105a005ce99f9c7cb0da2d5)`(byte[] buf)` {#classRDDLib_1_1util_1_1PDFStreamWrap_1a52470f7a0105a005ce99f9c7cb0da2d5}

#### `public inline virtual bool `[`Writeable`](#classRDDLib_1_1util_1_1PDFStreamWrap_1a780ed1d3b7f011fb6ca67602bd159aab)`()` {#classRDDLib_1_1util_1_1PDFStreamWrap_1a780ed1d3b7f011fb6ca67602bd159aab}

Get if the stream writeable.

#### Returns
True or false

