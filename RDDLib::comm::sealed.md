# class `RDDLib::comm::sealed` {#classRDDLib_1_1comm_1_1sealed}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public property int `[`Width`](#classRDDLib_1_1comm_1_1sealed_1afb80acbf27129ea84c863a48516eb22b) | Get width of the RDDIB.
`public `[`PDF_DIB`](docs/wiki/PDF_DIB.md#UWPCom_8h_1ac7e4c167f70e4495d2d9ae6434b7114e)` `[`m_dib`](#classRDDLib_1_1comm_1_1sealed_1a63eb25cb3d1fe9e76f39d1c8707dd6ea) | 
`public WriteableBitmap `[`m_dib`](#classRDDLib_1_1comm_1_1sealed_1a29161f8005113f2ef0a92485f044fa0f) | 
`public `[`PDF_BMP`](docs/wiki/PDF_BMP.md#UWPCom_8h_1a8877c9edd9f771ab88577daada2a4792)` `[`m_bmp`](#classRDDLib_1_1comm_1_1sealed_1af83b29a8f269f9577e4079a02ad3420c) | 
`public int `[`m_w`](#classRDDLib_1_1comm_1_1sealed_1a074f79a49b82f56a1f9060d329db2966) | 
`public int `[`m_h`](#classRDDLib_1_1comm_1_1sealed_1a904e0d0b894f61056d816c25c16edb24) | 
`public SoftwareBitmap `[`m_dib`](#classRDDLib_1_1comm_1_1sealed_1af025c09fe837ff20dd6cd7ad583aefb3) | 
`public property int `[`NodesCnt`](#classRDDLib_1_1comm_1_1sealed_1a23ab0092a7d2c60d6d6c51fdf679a8aa) | Get node count of the path.
`public `[`PDF_PATH`](docs/wiki/PDF_PATH.md#UWPCom_8h_1a137129bcc035ecf5817a9f70fa6d532b)` `[`m_path`](#classRDDLib_1_1comm_1_1sealed_1a7f195dfacbe9baece5e08987adcd6492) | 
`public `[`PDF_INK`](docs/wiki/PDF_INK.md#UWPCom_8h_1a0a4a2d6dc43f52ec3ba8f44dad7b73fe)` `[`m_ink`](#classRDDLib_1_1comm_1_1sealed_1afdfe33f5936645cbb833920b3a6f76c3) | 
`public inline  `[`RDDIB`](#classRDDLib_1_1comm_1_1sealed_1a1e39bd62ca60d53555d8629d047b974a)`(int w,int h)` | 
`public inline void `[`Resize`](#classRDDLib_1_1comm_1_1sealed_1afbd0572ce7703526e3aebcc2af47aa67)`(int w,int h)` | Resize current RDDIB object.
`public inline Boolean `[`SaveJPG`](#classRDDLib_1_1comm_1_1sealed_1ac4b79bfe14d70f7b61975e6f5934a1b4)`(String^ path,int quality)` | Save RDDIB object to a local JPEG file.
`public inline void `[`Reset`](#classRDDLib_1_1comm_1_1sealed_1a528495fc85d731e94d8bdcb196e240b1)`(unsigned int color)` | Reset the RDDIB content with specified color.
`public inline void `[`DrawDIB`](#classRDDLib_1_1comm_1_1sealed_1a404a2e1a10cc876ae06c280f24b8d6bd)`(`[`RDDIB`](docs/wiki/RDDIB.md#classRDDLib_1_1comm_1_1sealed_1a1e39bd62ca60d53555d8629d047b974a)`^ src,int x,int y)` | Draw content from another RDDIB object.
`public inline  `[`RDBmp`](#classRDDLib_1_1comm_1_1sealed_1a048dd4cc5e74677a794d52b142f7d114)`(int w,int h)` | 
`public inline  `[`RDSoftBmp`](#classRDDLib_1_1comm_1_1sealed_1a6eee61685e1749a11efe0aef6db4021e)`(int w,int h)` | 
`public inline  `[`RDPath`](#classRDDLib_1_1comm_1_1sealed_1a26b8a66a352a7188b3f8efac9bef4a08)`()` | 
`public inline void `[`MoveTo`](#classRDDLib_1_1comm_1_1sealed_1a12bcf14c2c1dc78033da66c400d46764)`(float x,float y)` | Perform a move to operation, update current postion.
`public inline void `[`LineTo`](#classRDDLib_1_1comm_1_1sealed_1a4121e5c5ce12770cc033da4132babf29)`(float x,float y)` | Perform a line to operation from current postiion to specified postion.
`public inline void `[`CurveTo`](#classRDDLib_1_1comm_1_1sealed_1a51faa335f172d20b747d623def036d60)`(float x1,float y1,float x2,float y2,float x3,float y3)` | Draw a curve from start postiion to specified postion.
`public inline void `[`Close`](#classRDDLib_1_1comm_1_1sealed_1a2a8d7041bf9f82a34d07a158fecd1119)`()` | Perform a line to operation from current position to the start position of the path to close it.
`public inline  `[`~RDPath`](#classRDDLib_1_1comm_1_1sealed_1a0364e8b99fdb9558bce0b8b9b5d34298)`()` | 
`public inline  `[`RDInk`](#classRDDLib_1_1comm_1_1sealed_1acacacf73c0fd7198f5249eafd1d1825d)`(float width,unsigned int color)` | 
`public inline void `[`Down`](#classRDDLib_1_1comm_1_1sealed_1ab73fb8fbd8278733b5ae298851967461)`(float x,float y)` | Trigger a down event for ink.
`public inline void `[`Move`](#classRDDLib_1_1comm_1_1sealed_1a55e19541ed4adf8bc2d8bbb1ae3c25b4)`(float x,float y)` | Trigger a move event for ink.
`public inline void `[`Up`](#classRDDLib_1_1comm_1_1sealed_1a78bc6bbd988c1db080c151338dccb0ae)`(float x,float y)` | Trigger a up event for ink.
`public inline  `[`~RDInk`](#classRDDLib_1_1comm_1_1sealed_1a81723b06b230d8f76cc5120173230644)`()` | 
`public inline  `[`RDMatrix`](#classRDDLib_1_1comm_1_1sealed_1a5012aadeaba66fa8f3f8f61cf7c1affa)`(float scalex,float scaley,float x0,float y0)` | 
`public inline  `[`RDMatrix`](#classRDDLib_1_1comm_1_1sealed_1ac11d2897d9881633d9fa2a6aa0971e00)`(float xx,float yx,float xy,float yy,float x0,float y0)` | 
`public inline void `[`Invert`](#classRDDLib_1_1comm_1_1sealed_1abe9d1a62432633a2716455f6c02a293a)`()` | 
`public inline void `[`TransformPath`](#classRDDLib_1_1comm_1_1sealed_1aa848f9041149bb9a037ed5422781d329)`(`[`RDPath`](docs/wiki/RDPath.md#classRDDLib_1_1comm_1_1sealed_1a26b8a66a352a7188b3f8efac9bef4a08)`^ path)` | Transform a PDFPath object.
`public inline void `[`TransformInk`](#classRDDLib_1_1comm_1_1sealed_1a8ab58f06a5886718f7d1c92017c0909c)`(`[`RDInk`](docs/wiki/RDInk.md#classRDDLib_1_1comm_1_1sealed_1acacacf73c0fd7198f5249eafd1d1825d)`^ ink)` | Transform a PDFInk object.
`public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`TransformRect`](#classRDDLib_1_1comm_1_1sealed_1a60b624c44094df55e6f1db6ea4ba729c)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` | Transform a rectangle.
`public inline `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` `[`TransformPoint`](#classRDDLib_1_1comm_1_1sealed_1a6b6c6c33a4d1a3afb73fdc6e1c9e7ade)`(`[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` point)` | Transform a point.

## Members

#### `public property int `[`Width`](#classRDDLib_1_1comm_1_1sealed_1afb80acbf27129ea84c863a48516eb22b) {#classRDDLib_1_1comm_1_1sealed_1afb80acbf27129ea84c863a48516eb22b}

Get width of the RDDIB.

Get width of the bitmap.

Get width of the RDBmp.

#### `public `[`PDF_DIB`](docs/wiki/PDF_DIB.md#UWPCom_8h_1ac7e4c167f70e4495d2d9ae6434b7114e)` `[`m_dib`](#classRDDLib_1_1comm_1_1sealed_1a63eb25cb3d1fe9e76f39d1c8707dd6ea) {#classRDDLib_1_1comm_1_1sealed_1a63eb25cb3d1fe9e76f39d1c8707dd6ea}

#### `public WriteableBitmap `[`m_dib`](#classRDDLib_1_1comm_1_1sealed_1a29161f8005113f2ef0a92485f044fa0f) {#classRDDLib_1_1comm_1_1sealed_1a29161f8005113f2ef0a92485f044fa0f}

#### `public `[`PDF_BMP`](docs/wiki/PDF_BMP.md#UWPCom_8h_1a8877c9edd9f771ab88577daada2a4792)` `[`m_bmp`](#classRDDLib_1_1comm_1_1sealed_1af83b29a8f269f9577e4079a02ad3420c) {#classRDDLib_1_1comm_1_1sealed_1af83b29a8f269f9577e4079a02ad3420c}

#### `public int `[`m_w`](#classRDDLib_1_1comm_1_1sealed_1a074f79a49b82f56a1f9060d329db2966) {#classRDDLib_1_1comm_1_1sealed_1a074f79a49b82f56a1f9060d329db2966}

#### `public int `[`m_h`](#classRDDLib_1_1comm_1_1sealed_1a904e0d0b894f61056d816c25c16edb24) {#classRDDLib_1_1comm_1_1sealed_1a904e0d0b894f61056d816c25c16edb24}

#### `public SoftwareBitmap `[`m_dib`](#classRDDLib_1_1comm_1_1sealed_1af025c09fe837ff20dd6cd7ad583aefb3) {#classRDDLib_1_1comm_1_1sealed_1af025c09fe837ff20dd6cd7ad583aefb3}

#### `public property int `[`NodesCnt`](#classRDDLib_1_1comm_1_1sealed_1a23ab0092a7d2c60d6d6c51fdf679a8aa) {#classRDDLib_1_1comm_1_1sealed_1a23ab0092a7d2c60d6d6c51fdf679a8aa}

Get node count of the path.

Get node count in the ink.

#### `public `[`PDF_PATH`](docs/wiki/PDF_PATH.md#UWPCom_8h_1a137129bcc035ecf5817a9f70fa6d532b)` `[`m_path`](#classRDDLib_1_1comm_1_1sealed_1a7f195dfacbe9baece5e08987adcd6492) {#classRDDLib_1_1comm_1_1sealed_1a7f195dfacbe9baece5e08987adcd6492}

#### `public `[`PDF_INK`](docs/wiki/PDF_INK.md#UWPCom_8h_1a0a4a2d6dc43f52ec3ba8f44dad7b73fe)` `[`m_ink`](#classRDDLib_1_1comm_1_1sealed_1afdfe33f5936645cbb833920b3a6f76c3) {#classRDDLib_1_1comm_1_1sealed_1afdfe33f5936645cbb833920b3a6f76c3}

#### `public inline  `[`RDDIB`](#classRDDLib_1_1comm_1_1sealed_1a1e39bd62ca60d53555d8629d047b974a)`(int w,int h)` {#classRDDLib_1_1comm_1_1sealed_1a1e39bd62ca60d53555d8629d047b974a}

#### `public inline void `[`Resize`](#classRDDLib_1_1comm_1_1sealed_1afbd0572ce7703526e3aebcc2af47aa67)`(int w,int h)` {#classRDDLib_1_1comm_1_1sealed_1afbd0572ce7703526e3aebcc2af47aa67}

Resize current RDDIB object.

#### Parameters
* `w` New width of the RDDIB

* `h` New height of the RDDIB

#### `public inline Boolean `[`SaveJPG`](#classRDDLib_1_1comm_1_1sealed_1ac4b79bfe14d70f7b61975e6f5934a1b4)`(String^ path,int quality)` {#classRDDLib_1_1comm_1_1sealed_1ac4b79bfe14d70f7b61975e6f5934a1b4}

Save RDDIB object to a local JPEG file.

#### Parameters
* `path` Path of output file

* `quality` Render quality of output file

#### Returns
True if sccessed, otherwise false

#### `public inline void `[`Reset`](#classRDDLib_1_1comm_1_1sealed_1a528495fc85d731e94d8bdcb196e240b1)`(unsigned int color)` {#classRDDLib_1_1comm_1_1sealed_1a528495fc85d731e94d8bdcb196e240b1}

Reset the RDDIB content with specified color.

#### Parameters
* `color` Color to reset the RDDIB

#### `public inline void `[`DrawDIB`](#classRDDLib_1_1comm_1_1sealed_1a404a2e1a10cc876ae06c280f24b8d6bd)`(`[`RDDIB`](docs/wiki/RDDIB.md#classRDDLib_1_1comm_1_1sealed_1a1e39bd62ca60d53555d8629d047b974a)`^ src,int x,int y)` {#classRDDLib_1_1comm_1_1sealed_1a404a2e1a10cc876ae06c280f24b8d6bd}

Draw content from another RDDIB object.

#### Parameters
* `src` The RDDIB object holding the content

* `x` x coordinate of the position to draw

* `y` y coordinate of the position to draw

#### `public inline  `[`RDBmp`](#classRDDLib_1_1comm_1_1sealed_1a048dd4cc5e74677a794d52b142f7d114)`(int w,int h)` {#classRDDLib_1_1comm_1_1sealed_1a048dd4cc5e74677a794d52b142f7d114}

#### `public inline  `[`RDSoftBmp`](#classRDDLib_1_1comm_1_1sealed_1a6eee61685e1749a11efe0aef6db4021e)`(int w,int h)` {#classRDDLib_1_1comm_1_1sealed_1a6eee61685e1749a11efe0aef6db4021e}

#### `public inline  `[`RDPath`](#classRDDLib_1_1comm_1_1sealed_1a26b8a66a352a7188b3f8efac9bef4a08)`()` {#classRDDLib_1_1comm_1_1sealed_1a26b8a66a352a7188b3f8efac9bef4a08}

#### `public inline void `[`MoveTo`](#classRDDLib_1_1comm_1_1sealed_1a12bcf14c2c1dc78033da66c400d46764)`(float x,float y)` {#classRDDLib_1_1comm_1_1sealed_1a12bcf14c2c1dc78033da66c400d46764}

Perform a move to operation, update current postion.

#### Parameters
* `x` x coordinate of the postion to move to

* `y` y coordinate of the postion to move to

#### `public inline void `[`LineTo`](#classRDDLib_1_1comm_1_1sealed_1a4121e5c5ce12770cc033da4132babf29)`(float x,float y)` {#classRDDLib_1_1comm_1_1sealed_1a4121e5c5ce12770cc033da4132babf29}

Perform a line to operation from current postiion to specified postion.

#### Parameters
* `x` x coordinate of the end postion of the line

* `y` y coordinate of the end postion of the line

#### `public inline void `[`CurveTo`](#classRDDLib_1_1comm_1_1sealed_1a51faa335f172d20b747d623def036d60)`(float x1,float y1,float x2,float y2,float x3,float y3)` {#classRDDLib_1_1comm_1_1sealed_1a51faa335f172d20b747d623def036d60}

Draw a curve from start postiion to specified postion.

#### Parameters
* `x1` x coordinate of the start postion of the curve

* `y1` y coordinate of the start postion of the curve

* `x2` x coordinate of the end postion of the curve

* `y2` y coordinate of the end postion of the curve

* `x3` x coordinate of the peak postion of the curve

* `y4` y coordinate of the peak postion of the curve

#### `public inline void `[`Close`](#classRDDLib_1_1comm_1_1sealed_1a2a8d7041bf9f82a34d07a158fecd1119)`()` {#classRDDLib_1_1comm_1_1sealed_1a2a8d7041bf9f82a34d07a158fecd1119}

Perform a line to operation from current position to the start position of the path to close it.

#### `public inline  `[`~RDPath`](#classRDDLib_1_1comm_1_1sealed_1a0364e8b99fdb9558bce0b8b9b5d34298)`()` {#classRDDLib_1_1comm_1_1sealed_1a0364e8b99fdb9558bce0b8b9b5d34298}

#### `public inline  `[`RDInk`](#classRDDLib_1_1comm_1_1sealed_1acacacf73c0fd7198f5249eafd1d1825d)`(float width,unsigned int color)` {#classRDDLib_1_1comm_1_1sealed_1acacacf73c0fd7198f5249eafd1d1825d}

#### `public inline void `[`Down`](#classRDDLib_1_1comm_1_1sealed_1ab73fb8fbd8278733b5ae298851967461)`(float x,float y)` {#classRDDLib_1_1comm_1_1sealed_1ab73fb8fbd8278733b5ae298851967461}

Trigger a down event for ink.

#### Parameters
* `x` x coordinate of the postion of down event

* `y` y coordinate of the postion of down event

#### `public inline void `[`Move`](#classRDDLib_1_1comm_1_1sealed_1a55e19541ed4adf8bc2d8bbb1ae3c25b4)`(float x,float y)` {#classRDDLib_1_1comm_1_1sealed_1a55e19541ed4adf8bc2d8bbb1ae3c25b4}

Trigger a move event for ink.

#### Parameters
* `x` x coordinate of the postion of move event

* `y` y coordinate of the postion of move event

#### `public inline void `[`Up`](#classRDDLib_1_1comm_1_1sealed_1a78bc6bbd988c1db080c151338dccb0ae)`(float x,float y)` {#classRDDLib_1_1comm_1_1sealed_1a78bc6bbd988c1db080c151338dccb0ae}

Trigger a up event for ink.

#### Parameters
* `x` x coordinate of the postion of up event

* `y` y coordinate of the postion of up event

#### `public inline  `[`~RDInk`](#classRDDLib_1_1comm_1_1sealed_1a81723b06b230d8f76cc5120173230644)`()` {#classRDDLib_1_1comm_1_1sealed_1a81723b06b230d8f76cc5120173230644}

#### `public inline  `[`RDMatrix`](#classRDDLib_1_1comm_1_1sealed_1a5012aadeaba66fa8f3f8f61cf7c1affa)`(float scalex,float scaley,float x0,float y0)` {#classRDDLib_1_1comm_1_1sealed_1a5012aadeaba66fa8f3f8f61cf7c1affa}

#### `public inline  `[`RDMatrix`](#classRDDLib_1_1comm_1_1sealed_1ac11d2897d9881633d9fa2a6aa0971e00)`(float xx,float yx,float xy,float yy,float x0,float y0)` {#classRDDLib_1_1comm_1_1sealed_1ac11d2897d9881633d9fa2a6aa0971e00}

#### `public inline void `[`Invert`](#classRDDLib_1_1comm_1_1sealed_1abe9d1a62432633a2716455f6c02a293a)`()` {#classRDDLib_1_1comm_1_1sealed_1abe9d1a62432633a2716455f6c02a293a}

#### `public inline void `[`TransformPath`](#classRDDLib_1_1comm_1_1sealed_1aa848f9041149bb9a037ed5422781d329)`(`[`RDPath`](docs/wiki/RDPath.md#classRDDLib_1_1comm_1_1sealed_1a26b8a66a352a7188b3f8efac9bef4a08)`^ path)` {#classRDDLib_1_1comm_1_1sealed_1aa848f9041149bb9a037ed5422781d329}

Transform a PDFPath object.

#### Parameters
* `path` The PDFPath object to transform

#### `public inline void `[`TransformInk`](#classRDDLib_1_1comm_1_1sealed_1a8ab58f06a5886718f7d1c92017c0909c)`(`[`RDInk`](docs/wiki/RDInk.md#classRDDLib_1_1comm_1_1sealed_1acacacf73c0fd7198f5249eafd1d1825d)`^ ink)` {#classRDDLib_1_1comm_1_1sealed_1a8ab58f06a5886718f7d1c92017c0909c}

Transform a PDFInk object.

#### Parameters
* `path` The PDFInk object to transform

#### `public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`TransformRect`](#classRDDLib_1_1comm_1_1sealed_1a60b624c44094df55e6f1db6ea4ba729c)`(`[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` rect)` {#classRDDLib_1_1comm_1_1sealed_1a60b624c44094df55e6f1db6ea4ba729c}

Transform a rectangle.

#### Parameters
* `path` The PDFRect object to transform

#### `public inline `[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` `[`TransformPoint`](#classRDDLib_1_1comm_1_1sealed_1a6b6c6c33a4d1a3afb73fdc6e1c9e7ade)`(`[`RDPoint`](docs/wiki/RDDLib::comm::RDPoint.md#structRDDLib_1_1comm_1_1RDPoint)` point)` {#classRDDLib_1_1comm_1_1sealed_1a6b6c6c33a4d1a3afb73fdc6e1c9e7ade}

Transform a point.

#### Parameters
* `path` The PDFPoint object to transform

