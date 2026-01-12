# class `com::radaee::master::PDFThumb` {#classcom_1_1radaee_1_1master_1_1PDFThumb}

```
class com::radaee::master::PDFThumb
  : public RDDLib::reader::IContentListener
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`PDFThumb`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1acfb461c83a0ef847bd15432b8f393929)`()` | 
`public inline void `[`PDFSaveView`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1affd37a040b7c1a80e24ccf3c05272a1d)`()` | 
`public inline void `[`PDFRestoreView`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a943746a4e8caa40536177a361b753097)`()` | 
`public inline bool `[`PDFOpen`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1afa7c8f096d67b611f46773eb8e188c7a)`(RelativePanel parent,PDFDoc doc,`[`IThumbListener`](docs/wiki/RDDLib::reader::IThumbListener.md#interfaceRDDLib_1_1reader_1_1IThumbListener)` listener)` | 
`public inline void `[`PDFSetSelPage`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1ab76015f41d6a572dd2193bfa35603938)`(int pageno)` | 
`public inline void `[`PDFUpdatePage`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a068ce4d2da5f2960fbc9a4feba3a1577)`(int pageno)` | 
`public inline void `[`PDFClose`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a97c4ec5acdeb15d0a8fa8f86233827c7)`()` | 
`public inline void `[`cFillRect`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1aed8037189e887f229e17058c02b30c6b)`(ref `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,Windows.UI.Color clr)` | 
`public inline void `[`cSetPos`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a46aa514b5ba2aa31315ba3436075ab79)`(double vx,double vy)` | 
`public inline void `[`cDetachBmp`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a5be57acb312449d223968da526364561)`(WriteableBitmap bmp)` | 
`public inline void `[`cAttachBmp`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a8758e5c5b0202d6f0954d31e6c194eb5)`(WriteableBitmap bmp,byte[] data)` | 
`public inline void `[`cFound`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a5af9a964d0968a7ad5afd36b2ec51672)`(bool found)` | 

## Members

#### `public inline  `[`PDFThumb`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1acfb461c83a0ef847bd15432b8f393929)`()` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1acfb461c83a0ef847bd15432b8f393929}

#### `public inline void `[`PDFSaveView`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1affd37a040b7c1a80e24ccf3c05272a1d)`()` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1affd37a040b7c1a80e24ccf3c05272a1d}

#### `public inline void `[`PDFRestoreView`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a943746a4e8caa40536177a361b753097)`()` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1a943746a4e8caa40536177a361b753097}

#### `public inline bool `[`PDFOpen`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1afa7c8f096d67b611f46773eb8e188c7a)`(RelativePanel parent,PDFDoc doc,`[`IThumbListener`](docs/wiki/RDDLib::reader::IThumbListener.md#interfaceRDDLib_1_1reader_1_1IThumbListener)` listener)` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1afa7c8f096d67b611f46773eb8e188c7a}

#### `public inline void `[`PDFSetSelPage`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1ab76015f41d6a572dd2193bfa35603938)`(int pageno)` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1ab76015f41d6a572dd2193bfa35603938}

#### `public inline void `[`PDFUpdatePage`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a068ce4d2da5f2960fbc9a4feba3a1577)`(int pageno)` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1a068ce4d2da5f2960fbc9a4feba3a1577}

#### `public inline void `[`PDFClose`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a97c4ec5acdeb15d0a8fa8f86233827c7)`()` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1a97c4ec5acdeb15d0a8fa8f86233827c7}

#### `public inline void `[`cFillRect`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1aed8037189e887f229e17058c02b30c6b)`(ref `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,Windows.UI.Color clr)` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1aed8037189e887f229e17058c02b30c6b}

#### `public inline void `[`cSetPos`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a46aa514b5ba2aa31315ba3436075ab79)`(double vx,double vy)` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1a46aa514b5ba2aa31315ba3436075ab79}

#### `public inline void `[`cDetachBmp`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a5be57acb312449d223968da526364561)`(WriteableBitmap bmp)` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1a5be57acb312449d223968da526364561}

#### `public inline void `[`cAttachBmp`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a8758e5c5b0202d6f0954d31e6c194eb5)`(WriteableBitmap bmp,byte[] data)` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1a8758e5c5b0202d6f0954d31e6c194eb5}

#### `public inline void `[`cFound`](#classcom_1_1radaee_1_1master_1_1PDFThumb_1a5af9a964d0968a7ad5afd36b2ec51672)`(bool found)` {#classcom_1_1radaee_1_1master_1_1PDFThumb_1a5af9a964d0968a7ad5afd36b2ec51672}

