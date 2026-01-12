# class `RDDLib::pdfv::CRDVBlk` {#classRDDLib_1_1pdfv_1_1CRDVBlk}

inner class

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`m_x`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1af6c9e0b77ab7cee26b387a7c13a9c513) | 
`public int `[`m_y`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a41140d89c924747ce67656425e3e47dc) | 
`public int `[`m_w`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a7fd4d85e2d2fe4b00d1c55646f04ca3c) | 
`public int `[`m_h`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1aaa5c4bddfa0147e4a069104f135d8cd6) | 
`public double `[`m_ph`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1ac369c1b464344b15f1eda81c8a924f89) | 
`public int `[`m_status`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a8c38335cdea6792f18cd4b497b9aaf67) | 
`public int `[`m_pageno`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1afa2e5484bef04fefe24f361dd445f9c2) | 
`public double `[`m_scale`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1af60ab79cbe38d43b48981166a75712fa) | 
`public `[`PDF_DOC`](docs/wiki/PDF_DOC.md#UWPCom_8h_1a954646029129458daa4f9e4f2de928f6)` `[`m_doc`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1aca7baf427c00dddb082b4316d92304ed) | 
`public `[`PDF_PAGE`](docs/wiki/PDF_PAGE.md#UWPPDF_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`m_page`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a924441796a6d5c938478203a7f6cbd5d) | 
`public `[`PDF_DIB`](docs/wiki/PDF_DIB.md#UWPCom_8h_1ac7e4c167f70e4495d2d9ae6434b7114e)` `[`m_dib`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1ad52cf3d145226e66e91da7a7af8973c9) | 
`public Image `[`m_img`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a5d57e03ef10cdd07977f70e88f1db093) | 
`public WriteableBitmap `[`m_bmp`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1ae50612d065a455e6877fd84fa322b753) | 
`public bool `[`m_attached`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a1ec719b4ece7f3edcea0d054a71523e4) | 
`public inline  `[`CRDVBlk`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a7078e07351c9a91bcf7be8cd3d738be7)`(PDFDoc^ doc,int pageno,double scale,int x,int y,int w,int h,double ph)` | 
`public inline  `[`CRDVBlk`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a65fe6f7b431c267a077ea13ae219ad50)`(const CRDVBlk * src)` | 
`public inline  `[`~CRDVBlk`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a414c17fe3fc03f86dbc0a67ff6b8afa1)`()` | 
`public inline void `[`bk_render`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1aacf5e9659ba08932ff5d8b0cd1e280af)`()` | 
`public inline bool `[`ui_start`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a4ff930c168219b56687126f17c441754)`()` | 
`public inline bool `[`ui_end`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a8e17d37e90211e52677667c498f1c710)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas)` | 
`public inline void `[`ui_cancel`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a1e362292f721e67b5c386b6883be2c11)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas)` | 
`public inline bool `[`ui_is_cancel`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1afd2398ee02ed79830d14f2e3464b4994)`()` | 
`public inline void `[`ui_draw`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a262868e330b148fd72791edc52e590cd)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,double orgx,double orgy)` | 
`public inline void `[`ui_draw`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1ab4ea0a3133a78e9aa4f926b88687cf61)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,int orgx,int orgy)` | 
`public inline bool `[`isCross`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a96eb332fc6dc502ea75b8ad3c0e9a289)`(double left,double top,double right,double bottom)` | 
`public inline bool `[`isRender`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a4c814fb9ca806ac110da726c66ce17a0)`()` | 
`public inline bool `[`isFinished`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a83c13508d1c5e4f20d64309814886132)`()` | 
`public inline double `[`GetX`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a16cf49af1b4cbcc43cb07c3ea4afe806)`()` | 
`public inline double `[`GetY`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1ab7b43308e250424726cece59dfaa1401)`()` | 
`public inline double `[`GetRight`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1afc6aba6f42e40ae2af3a573a7fb33f3b)`()` | 
`public inline double `[`GetBottom`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a3880aa95a1515d381c5b4cba1caa8a65)`()` | 
`public inline double `[`GetW`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1aea7dcdb2a73738319e5f7db4bef0f9fe)`()` | 
`public inline double `[`GetH`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1aaeaaf00469bc807ef6a8412cab45a89e)`()` | 
`public inline int `[`GetPageNo`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a4c2b80a96b3cd512a706c5f91a96a70d)`()` | 

## Members

#### `public int `[`m_x`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1af6c9e0b77ab7cee26b387a7c13a9c513) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1af6c9e0b77ab7cee26b387a7c13a9c513}

#### `public int `[`m_y`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a41140d89c924747ce67656425e3e47dc) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a41140d89c924747ce67656425e3e47dc}

#### `public int `[`m_w`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a7fd4d85e2d2fe4b00d1c55646f04ca3c) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a7fd4d85e2d2fe4b00d1c55646f04ca3c}

#### `public int `[`m_h`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1aaa5c4bddfa0147e4a069104f135d8cd6) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1aaa5c4bddfa0147e4a069104f135d8cd6}

#### `public double `[`m_ph`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1ac369c1b464344b15f1eda81c8a924f89) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1ac369c1b464344b15f1eda81c8a924f89}

#### `public int `[`m_status`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a8c38335cdea6792f18cd4b497b9aaf67) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a8c38335cdea6792f18cd4b497b9aaf67}

#### `public int `[`m_pageno`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1afa2e5484bef04fefe24f361dd445f9c2) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1afa2e5484bef04fefe24f361dd445f9c2}

#### `public double `[`m_scale`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1af60ab79cbe38d43b48981166a75712fa) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1af60ab79cbe38d43b48981166a75712fa}

#### `public `[`PDF_DOC`](docs/wiki/PDF_DOC.md#UWPCom_8h_1a954646029129458daa4f9e4f2de928f6)` `[`m_doc`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1aca7baf427c00dddb082b4316d92304ed) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1aca7baf427c00dddb082b4316d92304ed}

#### `public `[`PDF_PAGE`](docs/wiki/PDF_PAGE.md#UWPPDF_8h_1ae2c24a0461fe31c64fff6033b43b3222)` `[`m_page`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a924441796a6d5c938478203a7f6cbd5d) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a924441796a6d5c938478203a7f6cbd5d}

#### `public `[`PDF_DIB`](docs/wiki/PDF_DIB.md#UWPCom_8h_1ac7e4c167f70e4495d2d9ae6434b7114e)` `[`m_dib`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1ad52cf3d145226e66e91da7a7af8973c9) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1ad52cf3d145226e66e91da7a7af8973c9}

#### `public Image `[`m_img`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a5d57e03ef10cdd07977f70e88f1db093) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a5d57e03ef10cdd07977f70e88f1db093}

#### `public WriteableBitmap `[`m_bmp`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1ae50612d065a455e6877fd84fa322b753) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1ae50612d065a455e6877fd84fa322b753}

#### `public bool `[`m_attached`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a1ec719b4ece7f3edcea0d054a71523e4) {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a1ec719b4ece7f3edcea0d054a71523e4}

#### `public inline  `[`CRDVBlk`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a7078e07351c9a91bcf7be8cd3d738be7)`(PDFDoc^ doc,int pageno,double scale,int x,int y,int w,int h,double ph)` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a7078e07351c9a91bcf7be8cd3d738be7}

#### `public inline  `[`CRDVBlk`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a65fe6f7b431c267a077ea13ae219ad50)`(const CRDVBlk * src)` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a65fe6f7b431c267a077ea13ae219ad50}

#### `public inline  `[`~CRDVBlk`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a414c17fe3fc03f86dbc0a67ff6b8afa1)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a414c17fe3fc03f86dbc0a67ff6b8afa1}

#### `public inline void `[`bk_render`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1aacf5e9659ba08932ff5d8b0cd1e280af)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1aacf5e9659ba08932ff5d8b0cd1e280af}

#### `public inline bool `[`ui_start`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a4ff930c168219b56687126f17c441754)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a4ff930c168219b56687126f17c441754}

#### `public inline bool `[`ui_end`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a8e17d37e90211e52677667c498f1c710)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas)` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a8e17d37e90211e52677667c498f1c710}

#### `public inline void `[`ui_cancel`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a1e362292f721e67b5c386b6883be2c11)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas)` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a1e362292f721e67b5c386b6883be2c11}

#### `public inline bool `[`ui_is_cancel`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1afd2398ee02ed79830d14f2e3464b4994)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1afd2398ee02ed79830d14f2e3464b4994}

#### `public inline void `[`ui_draw`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a262868e330b148fd72791edc52e590cd)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,double orgx,double orgy)` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a262868e330b148fd72791edc52e590cd}

#### `public inline void `[`ui_draw`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1ab4ea0a3133a78e9aa4f926b88687cf61)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,int orgx,int orgy)` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1ab4ea0a3133a78e9aa4f926b88687cf61}

#### `public inline bool `[`isCross`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a96eb332fc6dc502ea75b8ad3c0e9a289)`(double left,double top,double right,double bottom)` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a96eb332fc6dc502ea75b8ad3c0e9a289}

#### `public inline bool `[`isRender`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a4c814fb9ca806ac110da726c66ce17a0)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a4c814fb9ca806ac110da726c66ce17a0}

#### `public inline bool `[`isFinished`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a83c13508d1c5e4f20d64309814886132)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a83c13508d1c5e4f20d64309814886132}

#### `public inline double `[`GetX`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a16cf49af1b4cbcc43cb07c3ea4afe806)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a16cf49af1b4cbcc43cb07c3ea4afe806}

#### `public inline double `[`GetY`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1ab7b43308e250424726cece59dfaa1401)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1ab7b43308e250424726cece59dfaa1401}

#### `public inline double `[`GetRight`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1afc6aba6f42e40ae2af3a573a7fb33f3b)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1afc6aba6f42e40ae2af3a573a7fb33f3b}

#### `public inline double `[`GetBottom`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a3880aa95a1515d381c5b4cba1caa8a65)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a3880aa95a1515d381c5b4cba1caa8a65}

#### `public inline double `[`GetW`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1aea7dcdb2a73738319e5f7db4bef0f9fe)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1aea7dcdb2a73738319e5f7db4bef0f9fe}

#### `public inline double `[`GetH`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1aaeaaf00469bc807ef6a8412cab45a89e)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1aaeaaf00469bc807ef6a8412cab45a89e}

#### `public inline int `[`GetPageNo`](#classRDDLib_1_1pdfv_1_1CRDVBlk_1a4c2b80a96b3cd512a706c5f91a96a70d)`()` {#classRDDLib_1_1pdfv_1_1CRDVBlk_1a4c2b80a96b3cd512a706c5f91a96a70d}

