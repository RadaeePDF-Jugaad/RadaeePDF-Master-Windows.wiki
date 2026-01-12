# class `RDDLib::docxv::CRDVSel` {#classRDDLib_1_1docxv_1_1CRDVSel}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CRDVSel`](#classRDDLib_1_1docxv_1_1CRDVSel_1a49e6f848c8b21ac1e798d3d4d89eac9a)`(DOCXDoc ^ doc,int pageno,double offx,double offy)` | 
`public inline void `[`Clear`](#classRDDLib_1_1docxv_1_1CRDVSel_1a19403120db069c7e2bb6aa30bbfdcb83)`()` | 
`public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect1`](#classRDDLib_1_1docxv_1_1CRDVSel_1a280f3e9450e876bd2ba1aaf2a41a63a3)`(float scale,float page_height,float orgx,float orgy)` | 
`public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect2`](#classRDDLib_1_1docxv_1_1CRDVSel_1a7d4e99c58e2ff0302109ad4cd59b7ea1)`(float scale,float page_height,float orgx,float orgy)` | 
`public inline int `[`GetPageNo`](#classRDDLib_1_1docxv_1_1CRDVSel_1a06391da5b47d2fcbee500b10e6555e57)`()` | 
`public inline void `[`SetSel`](#classRDDLib_1_1docxv_1_1CRDVSel_1a307d63b5c48718f372a2ccc567309d90)`(float x1,float y1,float x2,float y2)` | 
`public inline String `[`GetSelString`](#classRDDLib_1_1docxv_1_1CRDVSel_1a3bc0e8306dcf4506a34837c279c71070)`()` | 
`public inline void `[`DrawSel`](#classRDDLib_1_1docxv_1_1CRDVSel_1a522b20fc595545506c17c3ad1403d718)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)` ^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * page)` | 
`protected int `[`m_pageno`](#classRDDLib_1_1docxv_1_1CRDVSel_1a713458820ffe6262ba08222cba65496c) | 
`protected double `[`m_offx`](#classRDDLib_1_1docxv_1_1CRDVSel_1a26622413017992c1eb31d78e2518a8a3) | 
`protected double `[`m_offy`](#classRDDLib_1_1docxv_1_1CRDVSel_1a4889af1b3b40340daccabd5130126b3e) | 
`protected DOCXPage `[`m_page`](#classRDDLib_1_1docxv_1_1CRDVSel_1a4030839d2b1fe54b0daa3e4ece2d26ba) | 
`protected int `[`m_index1`](#classRDDLib_1_1docxv_1_1CRDVSel_1a00c6579e39c3ea4fd0fccd8e68844d2f) | 
`protected int `[`m_index2`](#classRDDLib_1_1docxv_1_1CRDVSel_1a721d78cb2590cf75e773337b1fb837d4) | 
`protected bool `[`m_ok`](#classRDDLib_1_1docxv_1_1CRDVSel_1ae069a846b4846882fbb518acbf81f517) | 
`protected bool `[`m_swiped`](#classRDDLib_1_1docxv_1_1CRDVSel_1adb19013d16f785c2c23a6dc6fde1f709) | 

## Members

#### `public inline  `[`CRDVSel`](#classRDDLib_1_1docxv_1_1CRDVSel_1a49e6f848c8b21ac1e798d3d4d89eac9a)`(DOCXDoc ^ doc,int pageno,double offx,double offy)` {#classRDDLib_1_1docxv_1_1CRDVSel_1a49e6f848c8b21ac1e798d3d4d89eac9a}

#### `public inline void `[`Clear`](#classRDDLib_1_1docxv_1_1CRDVSel_1a19403120db069c7e2bb6aa30bbfdcb83)`()` {#classRDDLib_1_1docxv_1_1CRDVSel_1a19403120db069c7e2bb6aa30bbfdcb83}

#### `public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect1`](#classRDDLib_1_1docxv_1_1CRDVSel_1a280f3e9450e876bd2ba1aaf2a41a63a3)`(float scale,float page_height,float orgx,float orgy)` {#classRDDLib_1_1docxv_1_1CRDVSel_1a280f3e9450e876bd2ba1aaf2a41a63a3}

#### `public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect2`](#classRDDLib_1_1docxv_1_1CRDVSel_1a7d4e99c58e2ff0302109ad4cd59b7ea1)`(float scale,float page_height,float orgx,float orgy)` {#classRDDLib_1_1docxv_1_1CRDVSel_1a7d4e99c58e2ff0302109ad4cd59b7ea1}

#### `public inline int `[`GetPageNo`](#classRDDLib_1_1docxv_1_1CRDVSel_1a06391da5b47d2fcbee500b10e6555e57)`()` {#classRDDLib_1_1docxv_1_1CRDVSel_1a06391da5b47d2fcbee500b10e6555e57}

#### `public inline void `[`SetSel`](#classRDDLib_1_1docxv_1_1CRDVSel_1a307d63b5c48718f372a2ccc567309d90)`(float x1,float y1,float x2,float y2)` {#classRDDLib_1_1docxv_1_1CRDVSel_1a307d63b5c48718f372a2ccc567309d90}

#### `public inline String `[`GetSelString`](#classRDDLib_1_1docxv_1_1CRDVSel_1a3bc0e8306dcf4506a34837c279c71070)`()` {#classRDDLib_1_1docxv_1_1CRDVSel_1a3bc0e8306dcf4506a34837c279c71070}

#### `public inline void `[`DrawSel`](#classRDDLib_1_1docxv_1_1CRDVSel_1a522b20fc595545506c17c3ad1403d718)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)` ^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * page)` {#classRDDLib_1_1docxv_1_1CRDVSel_1a522b20fc595545506c17c3ad1403d718}

#### `protected int `[`m_pageno`](#classRDDLib_1_1docxv_1_1CRDVSel_1a713458820ffe6262ba08222cba65496c) {#classRDDLib_1_1docxv_1_1CRDVSel_1a713458820ffe6262ba08222cba65496c}

#### `protected double `[`m_offx`](#classRDDLib_1_1docxv_1_1CRDVSel_1a26622413017992c1eb31d78e2518a8a3) {#classRDDLib_1_1docxv_1_1CRDVSel_1a26622413017992c1eb31d78e2518a8a3}

#### `protected double `[`m_offy`](#classRDDLib_1_1docxv_1_1CRDVSel_1a4889af1b3b40340daccabd5130126b3e) {#classRDDLib_1_1docxv_1_1CRDVSel_1a4889af1b3b40340daccabd5130126b3e}

#### `protected DOCXPage `[`m_page`](#classRDDLib_1_1docxv_1_1CRDVSel_1a4030839d2b1fe54b0daa3e4ece2d26ba) {#classRDDLib_1_1docxv_1_1CRDVSel_1a4030839d2b1fe54b0daa3e4ece2d26ba}

#### `protected int `[`m_index1`](#classRDDLib_1_1docxv_1_1CRDVSel_1a00c6579e39c3ea4fd0fccd8e68844d2f) {#classRDDLib_1_1docxv_1_1CRDVSel_1a00c6579e39c3ea4fd0fccd8e68844d2f}

#### `protected int `[`m_index2`](#classRDDLib_1_1docxv_1_1CRDVSel_1a721d78cb2590cf75e773337b1fb837d4) {#classRDDLib_1_1docxv_1_1CRDVSel_1a721d78cb2590cf75e773337b1fb837d4}

#### `protected bool `[`m_ok`](#classRDDLib_1_1docxv_1_1CRDVSel_1ae069a846b4846882fbb518acbf81f517) {#classRDDLib_1_1docxv_1_1CRDVSel_1ae069a846b4846882fbb518acbf81f517}

#### `protected bool `[`m_swiped`](#classRDDLib_1_1docxv_1_1CRDVSel_1adb19013d16f785c2c23a6dc6fde1f709) {#classRDDLib_1_1docxv_1_1CRDVSel_1adb19013d16f785c2c23a6dc6fde1f709}

