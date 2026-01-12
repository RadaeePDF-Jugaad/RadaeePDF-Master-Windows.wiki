# class `com::radaee::master::DOCXThumb` {#classcom_1_1radaee_1_1master_1_1DOCXThumb}

```
class com::radaee::master::DOCXThumb
  : public RDDLib::reader::IContentListener
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DOCXThumb`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a8f67985637da43f7239c37c7b9005085)`()` | 
`public inline bool `[`DOCXOpen`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a1851cdaa45f52dbffc999eacb9532d7f)`(RelativePanel parent,DOCXDoc doc,`[`IThumbListener`](docs/wiki/RDDLib::reader::IThumbListener.md#interfaceRDDLib_1_1reader_1_1IThumbListener)` listener)` | 
`public inline void `[`DOCXSetSelPage`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1ae00bba0ab53d5225b652e85686ef0492)`(int pageno)` | 
`public inline void `[`DOCXUpdatePage`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a8cba463463de1109b9dfd3c3ab0256b8)`(int pageno)` | 
`public inline void `[`DOCXClose`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a54bf98cccdb93d74c2cca70c630cf2c2)`()` | 
`public inline void `[`cFillRect`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1ac1ff2d3d758c8d8db299dde6c723375b)`(ref `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,Windows.UI.Color clr)` | 
`public inline void `[`cSetPos`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a58495657aba3843cfab3df179cfb8fff)`(double vx,double vy)` | 
`public inline void `[`cDetachBmp`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1abf183e22eceb7db8fb2c9985811cd166)`(WriteableBitmap bmp)` | 
`public inline void `[`cAttachBmp`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1ae3664f77e48e07d4cd45420bb2691422)`(WriteableBitmap bmp,byte[] data)` | 
`public inline void `[`cFound`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a64a234410709e8fb2487331f6dc7f913)`(bool found)` | 

## Members

#### `public inline  `[`DOCXThumb`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a8f67985637da43f7239c37c7b9005085)`()` {#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a8f67985637da43f7239c37c7b9005085}

#### `public inline bool `[`DOCXOpen`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a1851cdaa45f52dbffc999eacb9532d7f)`(RelativePanel parent,DOCXDoc doc,`[`IThumbListener`](docs/wiki/RDDLib::reader::IThumbListener.md#interfaceRDDLib_1_1reader_1_1IThumbListener)` listener)` {#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a1851cdaa45f52dbffc999eacb9532d7f}

#### `public inline void `[`DOCXSetSelPage`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1ae00bba0ab53d5225b652e85686ef0492)`(int pageno)` {#classcom_1_1radaee_1_1master_1_1DOCXThumb_1ae00bba0ab53d5225b652e85686ef0492}

#### `public inline void `[`DOCXUpdatePage`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a8cba463463de1109b9dfd3c3ab0256b8)`(int pageno)` {#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a8cba463463de1109b9dfd3c3ab0256b8}

#### `public inline void `[`DOCXClose`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a54bf98cccdb93d74c2cca70c630cf2c2)`()` {#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a54bf98cccdb93d74c2cca70c630cf2c2}

#### `public inline void `[`cFillRect`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1ac1ff2d3d758c8d8db299dde6c723375b)`(ref `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,Windows.UI.Color clr)` {#classcom_1_1radaee_1_1master_1_1DOCXThumb_1ac1ff2d3d758c8d8db299dde6c723375b}

#### `public inline void `[`cSetPos`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a58495657aba3843cfab3df179cfb8fff)`(double vx,double vy)` {#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a58495657aba3843cfab3df179cfb8fff}

#### `public inline void `[`cDetachBmp`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1abf183e22eceb7db8fb2c9985811cd166)`(WriteableBitmap bmp)` {#classcom_1_1radaee_1_1master_1_1DOCXThumb_1abf183e22eceb7db8fb2c9985811cd166}

#### `public inline void `[`cAttachBmp`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1ae3664f77e48e07d4cd45420bb2691422)`(WriteableBitmap bmp,byte[] data)` {#classcom_1_1radaee_1_1master_1_1DOCXThumb_1ae3664f77e48e07d4cd45420bb2691422}

#### `public inline void `[`cFound`](#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a64a234410709e8fb2487331f6dc7f913)`(bool found)` {#classcom_1_1radaee_1_1master_1_1DOCXThumb_1a64a234410709e8fb2487331f6dc7f913}

