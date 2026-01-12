# class `com::radaee::master::DOCXReader` {#classcom_1_1radaee_1_1master_1_1DOCXReader}

```
class com::radaee::master::DOCXReader
  : public RDDLib::reader::IContentListener
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`{property} `[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` `[`viewMode`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1ad5faa59b09a21665e65bd6cbf905c32f) | 
`{property} Boolean `[`DOCXAutoFit`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1ae7fd8bffc50b6979a56c512e6978d664) | 
`{property} `[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` `[`DOCXViewMode`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a0b044912b4c9487592d7248a2e7dd41d) | 
`public inline void `[`cFillRect`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a3cd6a47fbcb3fa1f8fdf71a8327f6c32)`(ref `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,Color clr)` | 
`public inline void `[`cSetPos`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a593752a7f14cfe7281dc37741da65ad9)`(double vx,double vy)` | 
`public inline void `[`cDetachBmp`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a97c37cf95f5e0eaa8af316e558816021)`(WriteableBitmap bmp)` | 
`public inline void `[`cAttachBmp`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a336d0ffec7ac27b8dc8f6f9c62a5e215)`(WriteableBitmap bmp,byte[] data)` | 
`public inline void `[`cFound`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a92bf9938556de293ae733f20a9ed8c39)`(bool found)` | 
`public inline  `[`DOCXReader`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a674bf92384910ab7a4e838644b4e7b4d)`()` | 
`public inline bool `[`DOCXOpen`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1af6c6a3f408317b4cec62d36e125f6dde)`(RelativePanel parent,DOCXDoc doc,`[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` lmode,`[`IDOCXViewListener`](docs/wiki/RDDLib::reader::IDOCXViewListener.md#interfaceRDDLib_1_1reader_1_1IDOCXViewListener)` listener)` | 
`public inline void `[`DOCXClose`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a8c98634135a342819d0217d9c83f140b)`()` | 
`public inline int `[`DOCXGetCurPageNo`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a7a929ee09e8b6431bec702ac0b4ad88c)`()` | 
`public inline `[`DOCXPos`](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos)` `[`DOCXGetCurPos`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a60b6db29259bbe460491635e17b8d36c)`()` | 
`public inline float `[`DOCXGetScale`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1ab1399fe6e109c5f63e80a1facfc501e2)`()` | 
`public inline void `[`DOCXGotoPage`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a833709c10d0b3ddea081f23f3d8f7061)`(int pageno)` | 
`public inline void `[`DOCXRenderPage`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a4961d16573024dbed598a5a8b7bce437)`(int pageno)` | 
`public inline void `[`DOCXSelStart`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a8d3538a6e6b41a628a6c6652dab58623)`()` | 
`public inline void `[`DOCXSelEnd`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a31737e1472a5776d266ba56ed6e2df17)`()` | 
`public inline void `[`DOCXSelCancel`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a1ac75da1f710d54308d6757ecbe2d0db)`()` | 
`public inline String `[`DOCXSelGetText`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a08434adc24ec62bb9ee06d99841b7ba6)`()` | 
`public inline void `[`DOCXFindStart`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1af3f462b1d538770cb3987a28e84720d6)`(String pat,bool match_case,bool whole_word)` | 
`public inline void `[`DOCXFind`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1af4c453314efceafbc3ed16ab1cc8ed0e)`(int dir)` | 
`public inline void `[`DOCXFindEnd`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a3ffb0c43deb37a1bbe13c266b5ed2435)`()` | 

## Members

#### `{property} `[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` `[`viewMode`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1ad5faa59b09a21665e65bd6cbf905c32f) {#classcom_1_1radaee_1_1master_1_1DOCXReader_1ad5faa59b09a21665e65bd6cbf905c32f}

#### `{property} Boolean `[`DOCXAutoFit`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1ae7fd8bffc50b6979a56c512e6978d664) {#classcom_1_1radaee_1_1master_1_1DOCXReader_1ae7fd8bffc50b6979a56c512e6978d664}

#### `{property} `[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` `[`DOCXViewMode`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a0b044912b4c9487592d7248a2e7dd41d) {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a0b044912b4c9487592d7248a2e7dd41d}

#### `public inline void `[`cFillRect`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a3cd6a47fbcb3fa1f8fdf71a8327f6c32)`(ref `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect,Color clr)` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a3cd6a47fbcb3fa1f8fdf71a8327f6c32}

#### `public inline void `[`cSetPos`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a593752a7f14cfe7281dc37741da65ad9)`(double vx,double vy)` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a593752a7f14cfe7281dc37741da65ad9}

#### `public inline void `[`cDetachBmp`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a97c37cf95f5e0eaa8af316e558816021)`(WriteableBitmap bmp)` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a97c37cf95f5e0eaa8af316e558816021}

#### `public inline void `[`cAttachBmp`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a336d0ffec7ac27b8dc8f6f9c62a5e215)`(WriteableBitmap bmp,byte[] data)` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a336d0ffec7ac27b8dc8f6f9c62a5e215}

#### `public inline void `[`cFound`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a92bf9938556de293ae733f20a9ed8c39)`(bool found)` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a92bf9938556de293ae733f20a9ed8c39}

#### `public inline  `[`DOCXReader`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a674bf92384910ab7a4e838644b4e7b4d)`()` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a674bf92384910ab7a4e838644b4e7b4d}

#### `public inline bool `[`DOCXOpen`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1af6c6a3f408317b4cec62d36e125f6dde)`(RelativePanel parent,DOCXDoc doc,`[`RDLAYOUT_MODE`](docs/wiki/RDLAYOUT_MODE.md#namespaceRDDLib_1_1reader_1a80e9ec8bbe44788bb732e1f20963cc37)` lmode,`[`IDOCXViewListener`](docs/wiki/RDDLib::reader::IDOCXViewListener.md#interfaceRDDLib_1_1reader_1_1IDOCXViewListener)` listener)` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1af6c6a3f408317b4cec62d36e125f6dde}

#### `public inline void `[`DOCXClose`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a8c98634135a342819d0217d9c83f140b)`()` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a8c98634135a342819d0217d9c83f140b}

#### `public inline int `[`DOCXGetCurPageNo`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a7a929ee09e8b6431bec702ac0b4ad88c)`()` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a7a929ee09e8b6431bec702ac0b4ad88c}

#### `public inline `[`DOCXPos`](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos)` `[`DOCXGetCurPos`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a60b6db29259bbe460491635e17b8d36c)`()` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a60b6db29259bbe460491635e17b8d36c}

#### `public inline float `[`DOCXGetScale`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1ab1399fe6e109c5f63e80a1facfc501e2)`()` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1ab1399fe6e109c5f63e80a1facfc501e2}

#### `public inline void `[`DOCXGotoPage`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a833709c10d0b3ddea081f23f3d8f7061)`(int pageno)` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a833709c10d0b3ddea081f23f3d8f7061}

#### `public inline void `[`DOCXRenderPage`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a4961d16573024dbed598a5a8b7bce437)`(int pageno)` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a4961d16573024dbed598a5a8b7bce437}

#### `public inline void `[`DOCXSelStart`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a8d3538a6e6b41a628a6c6652dab58623)`()` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a8d3538a6e6b41a628a6c6652dab58623}

#### `public inline void `[`DOCXSelEnd`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a31737e1472a5776d266ba56ed6e2df17)`()` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a31737e1472a5776d266ba56ed6e2df17}

#### `public inline void `[`DOCXSelCancel`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a1ac75da1f710d54308d6757ecbe2d0db)`()` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a1ac75da1f710d54308d6757ecbe2d0db}

#### `public inline String `[`DOCXSelGetText`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a08434adc24ec62bb9ee06d99841b7ba6)`()` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a08434adc24ec62bb9ee06d99841b7ba6}

#### `public inline void `[`DOCXFindStart`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1af3f462b1d538770cb3987a28e84720d6)`(String pat,bool match_case,bool whole_word)` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1af3f462b1d538770cb3987a28e84720d6}

#### `public inline void `[`DOCXFind`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1af4c453314efceafbc3ed16ab1cc8ed0e)`(int dir)` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1af4c453314efceafbc3ed16ab1cc8ed0e}

#### `public inline void `[`DOCXFindEnd`](#classcom_1_1radaee_1_1master_1_1DOCXReader_1a3ffb0c43deb37a1bbe13c266b5ed2435)`()` {#classcom_1_1radaee_1_1master_1_1DOCXReader_1a3ffb0c43deb37a1bbe13c266b5ed2435}

