# class `RDDLib::docxv::CRDVBlk` {#classRDDLib_1_1docxv_1_1CRDVBlk}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`m_x`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a4c3ae51473ac29abfce5d2980456924b) | 
`public int `[`m_y`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a0d4abec7f10cd3955e5248989764f0e8) | 
`public int `[`m_w`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a9cd6d53169b149230ca739c3bc8ddf65) | 
`public int `[`m_h`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a576a5b843fc52f8bd57eaad7de430059) | 
`public double `[`m_ph`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aeade8eecb538ea527eec2d0653be0d9c) | 
`public int `[`m_status`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aad0025cc117d4ec18583f291f5e26fb7) | 
`public int `[`m_pageno`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aafe9ae5864354ac53841a13721234cee) | 
`public double `[`m_scale`](#classRDDLib_1_1docxv_1_1CRDVBlk_1ab158b93903f99e0a844c31467ee4dde1) | 
`public `[`DOCX_DOC`](docs/wiki/DOCX_DOC.md#UWPDOCX_8h_1a26f900c7b368ed2c0c46007d7e640057)` `[`m_doc`](#classRDDLib_1_1docxv_1_1CRDVBlk_1af6aaa6513e53c61217d58e0e2e1e6e66) | 
`public `[`DOCX_PAGE`](docs/wiki/DOCX_PAGE.md#UWPDOCX_8h_1a91b125c63060cb4f7d2f8bd1a1c0f5e2)` `[`m_page`](#classRDDLib_1_1docxv_1_1CRDVBlk_1add0903b77c203729985b41c4826d870e) | 
`public `[`PDF_DIB`](docs/wiki/PDF_DIB.md#UWPCom_8h_1ac7e4c167f70e4495d2d9ae6434b7114e)` `[`m_dib`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a09a8c5c7dccc1ee3ed3c3d651b9a1d0b) | 
`public Image `[`m_img`](#classRDDLib_1_1docxv_1_1CRDVBlk_1ae8ccba7c48f805d45fb60946fa6b2ffe) | 
`public WriteableBitmap `[`m_bmp`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a47b6499b3906b59950eeb40508fc1fae) | 
`public bool `[`m_attached`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a51d3214716b0c0ead88238b56a84bcd0) | 
`public inline  `[`CRDVBlk`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a0217a41e82ca26fcba5b245eb7451fbe)`(DOCXDoc^ doc,int pageno,double scale,int x,int y,int w,int h,double ph)` | 
`public inline  `[`CRDVBlk`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a941d026dff42a712d9a42b911f79e629)`(const CRDVBlk * src)` | 
`public inline  `[`~CRDVBlk`](#classRDDLib_1_1docxv_1_1CRDVBlk_1ae06f3aea44349f23d5f957faae608597)`()` | 
`public inline void `[`bk_render`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a2d550276392d0ac693114f09aff50283)`()` | 
`public inline bool `[`ui_start`](#classRDDLib_1_1docxv_1_1CRDVBlk_1ab1bc8c55ba7d4fcd7c75f5fcf042fa0d)`()` | 
`public inline bool `[`ui_end`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a73ca3a9dd690657504685cbd940b4651)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas)` | 
`public inline void `[`ui_cancel`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a6f4a2958784623d122f14c308406cec5)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas)` | 
`public inline bool `[`ui_is_cancel`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a8770668bb866a2d4a91fdbcc714b275a)`()` | 
`public inline void `[`ui_draw`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aa1015a176f837863805777d84434ef5b)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,double orgx,double orgy)` | 
`public inline void `[`ui_draw`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a5c899333784f13eaf942643ea1258cd1)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,int orgx,int orgy)` | 
`public inline bool `[`isCross`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a3c12d55eeb037966ab729a799b5401ee)`(double left,double top,double right,double bottom)` | 
`public inline bool `[`isRender`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a97cbdd93e4bcc553605f984a9556d2b1)`()` | 
`public inline bool `[`isFinished`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a4a51a1cde0b18768f8fbf5f897aa349b)`()` | 
`public inline double `[`GetX`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a36e9346b250882540a8111e7b585c256)`()` | 
`public inline double `[`GetY`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a49e2e6e3158b88568dac3c181d1f366e)`()` | 
`public inline double `[`GetRight`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a82ed01b9629544aec2b90f468d27f73c)`()` | 
`public inline double `[`GetBottom`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aec423def9bfe10af75b08be408f41ab5)`()` | 
`public inline double `[`GetW`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aaec0ccb82ffdcc642b2730934e4fdcb8)`()` | 
`public inline double `[`GetH`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a49eaf6bf416739f93b2062e1f46dd936)`()` | 
`public inline int `[`GetPageNo`](#classRDDLib_1_1docxv_1_1CRDVBlk_1affb564bbf50b13ff8b6b9066aa7d7dae)`()` | 

## Members

#### `public int `[`m_x`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a4c3ae51473ac29abfce5d2980456924b) {#classRDDLib_1_1docxv_1_1CRDVBlk_1a4c3ae51473ac29abfce5d2980456924b}

#### `public int `[`m_y`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a0d4abec7f10cd3955e5248989764f0e8) {#classRDDLib_1_1docxv_1_1CRDVBlk_1a0d4abec7f10cd3955e5248989764f0e8}

#### `public int `[`m_w`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a9cd6d53169b149230ca739c3bc8ddf65) {#classRDDLib_1_1docxv_1_1CRDVBlk_1a9cd6d53169b149230ca739c3bc8ddf65}

#### `public int `[`m_h`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a576a5b843fc52f8bd57eaad7de430059) {#classRDDLib_1_1docxv_1_1CRDVBlk_1a576a5b843fc52f8bd57eaad7de430059}

#### `public double `[`m_ph`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aeade8eecb538ea527eec2d0653be0d9c) {#classRDDLib_1_1docxv_1_1CRDVBlk_1aeade8eecb538ea527eec2d0653be0d9c}

#### `public int `[`m_status`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aad0025cc117d4ec18583f291f5e26fb7) {#classRDDLib_1_1docxv_1_1CRDVBlk_1aad0025cc117d4ec18583f291f5e26fb7}

#### `public int `[`m_pageno`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aafe9ae5864354ac53841a13721234cee) {#classRDDLib_1_1docxv_1_1CRDVBlk_1aafe9ae5864354ac53841a13721234cee}

#### `public double `[`m_scale`](#classRDDLib_1_1docxv_1_1CRDVBlk_1ab158b93903f99e0a844c31467ee4dde1) {#classRDDLib_1_1docxv_1_1CRDVBlk_1ab158b93903f99e0a844c31467ee4dde1}

#### `public `[`DOCX_DOC`](docs/wiki/DOCX_DOC.md#UWPDOCX_8h_1a26f900c7b368ed2c0c46007d7e640057)` `[`m_doc`](#classRDDLib_1_1docxv_1_1CRDVBlk_1af6aaa6513e53c61217d58e0e2e1e6e66) {#classRDDLib_1_1docxv_1_1CRDVBlk_1af6aaa6513e53c61217d58e0e2e1e6e66}

#### `public `[`DOCX_PAGE`](docs/wiki/DOCX_PAGE.md#UWPDOCX_8h_1a91b125c63060cb4f7d2f8bd1a1c0f5e2)` `[`m_page`](#classRDDLib_1_1docxv_1_1CRDVBlk_1add0903b77c203729985b41c4826d870e) {#classRDDLib_1_1docxv_1_1CRDVBlk_1add0903b77c203729985b41c4826d870e}

#### `public `[`PDF_DIB`](docs/wiki/PDF_DIB.md#UWPCom_8h_1ac7e4c167f70e4495d2d9ae6434b7114e)` `[`m_dib`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a09a8c5c7dccc1ee3ed3c3d651b9a1d0b) {#classRDDLib_1_1docxv_1_1CRDVBlk_1a09a8c5c7dccc1ee3ed3c3d651b9a1d0b}

#### `public Image `[`m_img`](#classRDDLib_1_1docxv_1_1CRDVBlk_1ae8ccba7c48f805d45fb60946fa6b2ffe) {#classRDDLib_1_1docxv_1_1CRDVBlk_1ae8ccba7c48f805d45fb60946fa6b2ffe}

#### `public WriteableBitmap `[`m_bmp`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a47b6499b3906b59950eeb40508fc1fae) {#classRDDLib_1_1docxv_1_1CRDVBlk_1a47b6499b3906b59950eeb40508fc1fae}

#### `public bool `[`m_attached`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a51d3214716b0c0ead88238b56a84bcd0) {#classRDDLib_1_1docxv_1_1CRDVBlk_1a51d3214716b0c0ead88238b56a84bcd0}

#### `public inline  `[`CRDVBlk`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a0217a41e82ca26fcba5b245eb7451fbe)`(DOCXDoc^ doc,int pageno,double scale,int x,int y,int w,int h,double ph)` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a0217a41e82ca26fcba5b245eb7451fbe}

#### `public inline  `[`CRDVBlk`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a941d026dff42a712d9a42b911f79e629)`(const CRDVBlk * src)` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a941d026dff42a712d9a42b911f79e629}

#### `public inline  `[`~CRDVBlk`](#classRDDLib_1_1docxv_1_1CRDVBlk_1ae06f3aea44349f23d5f957faae608597)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1ae06f3aea44349f23d5f957faae608597}

#### `public inline void `[`bk_render`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a2d550276392d0ac693114f09aff50283)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a2d550276392d0ac693114f09aff50283}

#### `public inline bool `[`ui_start`](#classRDDLib_1_1docxv_1_1CRDVBlk_1ab1bc8c55ba7d4fcd7c75f5fcf042fa0d)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1ab1bc8c55ba7d4fcd7c75f5fcf042fa0d}

#### `public inline bool `[`ui_end`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a73ca3a9dd690657504685cbd940b4651)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas)` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a73ca3a9dd690657504685cbd940b4651}

#### `public inline void `[`ui_cancel`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a6f4a2958784623d122f14c308406cec5)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas)` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a6f4a2958784623d122f14c308406cec5}

#### `public inline bool `[`ui_is_cancel`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a8770668bb866a2d4a91fdbcc714b275a)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a8770668bb866a2d4a91fdbcc714b275a}

#### `public inline void `[`ui_draw`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aa1015a176f837863805777d84434ef5b)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,double orgx,double orgy)` {#classRDDLib_1_1docxv_1_1CRDVBlk_1aa1015a176f837863805777d84434ef5b}

#### `public inline void `[`ui_draw`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a5c899333784f13eaf942643ea1258cd1)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,int orgx,int orgy)` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a5c899333784f13eaf942643ea1258cd1}

#### `public inline bool `[`isCross`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a3c12d55eeb037966ab729a799b5401ee)`(double left,double top,double right,double bottom)` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a3c12d55eeb037966ab729a799b5401ee}

#### `public inline bool `[`isRender`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a97cbdd93e4bcc553605f984a9556d2b1)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a97cbdd93e4bcc553605f984a9556d2b1}

#### `public inline bool `[`isFinished`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a4a51a1cde0b18768f8fbf5f897aa349b)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a4a51a1cde0b18768f8fbf5f897aa349b}

#### `public inline double `[`GetX`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a36e9346b250882540a8111e7b585c256)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a36e9346b250882540a8111e7b585c256}

#### `public inline double `[`GetY`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a49e2e6e3158b88568dac3c181d1f366e)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a49e2e6e3158b88568dac3c181d1f366e}

#### `public inline double `[`GetRight`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a82ed01b9629544aec2b90f468d27f73c)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a82ed01b9629544aec2b90f468d27f73c}

#### `public inline double `[`GetBottom`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aec423def9bfe10af75b08be408f41ab5)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1aec423def9bfe10af75b08be408f41ab5}

#### `public inline double `[`GetW`](#classRDDLib_1_1docxv_1_1CRDVBlk_1aaec0ccb82ffdcc642b2730934e4fdcb8)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1aaec0ccb82ffdcc642b2730934e4fdcb8}

#### `public inline double `[`GetH`](#classRDDLib_1_1docxv_1_1CRDVBlk_1a49eaf6bf416739f93b2062e1f46dd936)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1a49eaf6bf416739f93b2062e1f46dd936}

#### `public inline int `[`GetPageNo`](#classRDDLib_1_1docxv_1_1CRDVBlk_1affb564bbf50b13ff8b6b9066aa7d7dae)`()` {#classRDDLib_1_1docxv_1_1CRDVBlk_1affb564bbf50b13ff8b6b9066aa7d7dae}

