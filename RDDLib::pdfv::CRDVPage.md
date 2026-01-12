# class `RDDLib::pdfv::CRDVPage` {#classRDDLib_1_1pdfv_1_1CRDVPage}

inner class

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public PDFDoc `[`m_doc`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a69634baa66e14c481b921b6c5dc4065d) | 
`public int `[`m_pageno`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aa46df39ace1d04987c002f3787a6eb78) | 
`public double `[`m_left`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a7a5fd8483a9920dd0168f1f945a64e53) | 
`public double `[`m_top`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aeef7549ae52079b7121a66891338a7e8) | 
`public double `[`m_right`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a18bd70e5869eb315f9bf19b1b59bfe0a) | 
`public double `[`m_bottom`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aa5c0793bdba27396292d4096912df12a) | 
`public double `[`m_pw`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a8b1f337de50e06e90a571fffcd0807eb) | 
`public double `[`m_ph`](#classRDDLib_1_1pdfv_1_1CRDVPage_1abc2ce9aa19830d8de84e3b3cc4b0383f) | 
`public double `[`m_scale`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a7b6fcf7145de4904d462e92b9ed5e08d) | 
`public bool `[`m_dirty`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ae323ffcbab6561233ae5157a44e3fad7) | 
`public `[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` ** `[`m_blks`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a6de77f8464a55e4f758fe49fbb13808d) | 
`public int `[`m_blks_cnt`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a4d1cae4dd1762de7df790324148f21f3) | 
`public `[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` ** `[`m_blks_zoom`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aa25c9483ffe92d8a52276545fd2a13f5) | 
`public int `[`m_blks_zoom_cnt`](#classRDDLib_1_1pdfv_1_1CRDVPage_1adff271da47aed8b59de403c47b2ff5a9) | 
`public TextBlock `[`m_pno`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a1a10427a2f04ce6a750ea9d1da9db439) | 
`public inline void `[`free_blks`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ae8b5e10c5d905f7513f863b42d080ca0)`()` | 
`public inline void `[`free_blks_zoom`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a82c54e349a42b4f788e23b0b1f8114a1)`()` | 
`public inline  `[`CRDVPage`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a5b0a447c249ae7bc6ef92922555a13ad)`()` | 
`public inline void `[`init`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a449cad580f9c07fcffffced9a94a72cf)`(PDFDoc ^ doc,int pageno)` | 
`public inline void `[`ui_layout`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a4f8a859b2ebb85620e1da15c0ada710c)`(double x,double y,double scale)` | 
`public inline void `[`ui_alloc`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a3acff0d3144be02bae18028ab1609eb9)`()` | 
`public inline void `[`ui_set_dirty`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a3d134a48d9a37b169ff158e5c8fae84e)`()` | 
`public inline void `[`ui_draw_pno`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a332adb5820d2148df2aa91d1b620896c)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas)` | 
`public inline void `[`ui_end_pno`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ada8b3db7576a1a1495addaf4a98b21e7)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas)` | 
`public inline void `[`ui_draw`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a446a35812712dbecc0e514e8a8c9fcaa)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` & thread,int orgx,int orgy,int w,int h)` | 
`public inline void `[`ui_reset`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aed168c1af3effe6bef96e6220300da6d)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` & thread)` | 
`public inline void `[`ui_end`](#classRDDLib_1_1pdfv_1_1CRDVPage_1adabc0be9664cfebe66cb8aa1ea723a4b)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` & thread)` | 
`public inline void `[`ui_end_zoom`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a725728f4d4fb14c715c7c9b78969ea1d)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` & thread)` | 
`public inline void `[`ui_zoom_start`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a9d5c25196c062de47e6b5e2aa2835051)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` & thread)` | 
`public inline int `[`GetPageNo`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a517470198bd65f644e34cce720df0083)`()` | 
`public inline int `[`GetLeft`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a3cd38586d129c1713cabb198ececec4f)`()` | 
`public inline int `[`GetTop`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a7a86d64c9129cdf8bbc782db7ba84f99)`()` | 
`public inline int `[`GetRight`](#classRDDLib_1_1pdfv_1_1CRDVPage_1acfc68b8c1da7de7eab8c7085455afa51)`()` | 
`public inline int `[`GetBottom`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ab2e86a3e304a24da36fcec71bfbb4247)`()` | 
`public inline int `[`GetWidth`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a28aa27b493cddf5d05a0194d0e237814)`()` | 
`public inline int `[`GetHeight`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a9ddbbdb6bb06817c7632a91a15f2dbf2)`()` | 
`public inline double `[`GetPDFX`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ad74cca3d7850d66c23cc19979a8e3c1f)`(double vx)` | 
`public inline double `[`GetPDFY`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aadabd5e5fdaa3d9134bc3911591322ee)`(double vy)` | 
`public inline double `[`ToPDFX`](#classRDDLib_1_1pdfv_1_1CRDVPage_1abff06be248a9b3b06b5470e95298c2f9)`(double x,double scrollx)` | map x position in view to PDF coordinate
`public inline double `[`ToPDFY`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a0d07db51a0931208812c11025ff5c373)`(double y,double scrolly)` | map y position in view to PDF coordinate
`public inline double `[`ToDIBX`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a9d4ef11961b705476b833d4a6c196a95)`(double x)` | map x to DIB coordinate
`public inline double `[`ToDIBY`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ab390fc0d6a2258406748e50a6520d510)`(double y)` | map y to DIB coordinate
`public inline double `[`GetVX`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a033cc4091d6ca95f62c61a45eca9767a)`(double pdfx)` | 
`public inline double `[`GetVY`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ab52ab0195231592c61a6cbb78415ce74)`(double pdfy)` | 
`public inline double `[`GetScale`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a8e1e06152a3d7d18d80ea46c250948dd)`()` | 
`public inline double `[`ToPDFSize`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ad2217b03e69c02cb5e5898eef9146bab)`(double val)` | 
`public inline RDMatrix `[`CreateInvertMatrix`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a25b98c5db47f9620336d12377768ce19)`(double scrollx,double scrolly)` | 

## Members

#### `public PDFDoc `[`m_doc`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a69634baa66e14c481b921b6c5dc4065d) {#classRDDLib_1_1pdfv_1_1CRDVPage_1a69634baa66e14c481b921b6c5dc4065d}

#### `public int `[`m_pageno`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aa46df39ace1d04987c002f3787a6eb78) {#classRDDLib_1_1pdfv_1_1CRDVPage_1aa46df39ace1d04987c002f3787a6eb78}

#### `public double `[`m_left`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a7a5fd8483a9920dd0168f1f945a64e53) {#classRDDLib_1_1pdfv_1_1CRDVPage_1a7a5fd8483a9920dd0168f1f945a64e53}

#### `public double `[`m_top`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aeef7549ae52079b7121a66891338a7e8) {#classRDDLib_1_1pdfv_1_1CRDVPage_1aeef7549ae52079b7121a66891338a7e8}

#### `public double `[`m_right`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a18bd70e5869eb315f9bf19b1b59bfe0a) {#classRDDLib_1_1pdfv_1_1CRDVPage_1a18bd70e5869eb315f9bf19b1b59bfe0a}

#### `public double `[`m_bottom`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aa5c0793bdba27396292d4096912df12a) {#classRDDLib_1_1pdfv_1_1CRDVPage_1aa5c0793bdba27396292d4096912df12a}

#### `public double `[`m_pw`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a8b1f337de50e06e90a571fffcd0807eb) {#classRDDLib_1_1pdfv_1_1CRDVPage_1a8b1f337de50e06e90a571fffcd0807eb}

#### `public double `[`m_ph`](#classRDDLib_1_1pdfv_1_1CRDVPage_1abc2ce9aa19830d8de84e3b3cc4b0383f) {#classRDDLib_1_1pdfv_1_1CRDVPage_1abc2ce9aa19830d8de84e3b3cc4b0383f}

#### `public double `[`m_scale`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a7b6fcf7145de4904d462e92b9ed5e08d) {#classRDDLib_1_1pdfv_1_1CRDVPage_1a7b6fcf7145de4904d462e92b9ed5e08d}

#### `public bool `[`m_dirty`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ae323ffcbab6561233ae5157a44e3fad7) {#classRDDLib_1_1pdfv_1_1CRDVPage_1ae323ffcbab6561233ae5157a44e3fad7}

#### `public `[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` ** `[`m_blks`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a6de77f8464a55e4f758fe49fbb13808d) {#classRDDLib_1_1pdfv_1_1CRDVPage_1a6de77f8464a55e4f758fe49fbb13808d}

#### `public int `[`m_blks_cnt`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a4d1cae4dd1762de7df790324148f21f3) {#classRDDLib_1_1pdfv_1_1CRDVPage_1a4d1cae4dd1762de7df790324148f21f3}

#### `public `[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` ** `[`m_blks_zoom`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aa25c9483ffe92d8a52276545fd2a13f5) {#classRDDLib_1_1pdfv_1_1CRDVPage_1aa25c9483ffe92d8a52276545fd2a13f5}

#### `public int `[`m_blks_zoom_cnt`](#classRDDLib_1_1pdfv_1_1CRDVPage_1adff271da47aed8b59de403c47b2ff5a9) {#classRDDLib_1_1pdfv_1_1CRDVPage_1adff271da47aed8b59de403c47b2ff5a9}

#### `public TextBlock `[`m_pno`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a1a10427a2f04ce6a750ea9d1da9db439) {#classRDDLib_1_1pdfv_1_1CRDVPage_1a1a10427a2f04ce6a750ea9d1da9db439}

#### `public inline void `[`free_blks`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ae8b5e10c5d905f7513f863b42d080ca0)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1ae8b5e10c5d905f7513f863b42d080ca0}

#### `public inline void `[`free_blks_zoom`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a82c54e349a42b4f788e23b0b1f8114a1)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a82c54e349a42b4f788e23b0b1f8114a1}

#### `public inline  `[`CRDVPage`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a5b0a447c249ae7bc6ef92922555a13ad)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a5b0a447c249ae7bc6ef92922555a13ad}

#### `public inline void `[`init`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a449cad580f9c07fcffffced9a94a72cf)`(PDFDoc ^ doc,int pageno)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a449cad580f9c07fcffffced9a94a72cf}

#### `public inline void `[`ui_layout`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a4f8a859b2ebb85620e1da15c0ada710c)`(double x,double y,double scale)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a4f8a859b2ebb85620e1da15c0ada710c}

#### `public inline void `[`ui_alloc`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a3acff0d3144be02bae18028ab1609eb9)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a3acff0d3144be02bae18028ab1609eb9}

#### `public inline void `[`ui_set_dirty`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a3d134a48d9a37b169ff158e5c8fae84e)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a3d134a48d9a37b169ff158e5c8fae84e}

#### `public inline void `[`ui_draw_pno`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a332adb5820d2148df2aa91d1b620896c)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a332adb5820d2148df2aa91d1b620896c}

#### `public inline void `[`ui_end_pno`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ada8b3db7576a1a1495addaf4a98b21e7)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1ada8b3db7576a1a1495addaf4a98b21e7}

#### `public inline void `[`ui_draw`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a446a35812712dbecc0e514e8a8c9fcaa)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` & thread,int orgx,int orgy,int w,int h)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a446a35812712dbecc0e514e8a8c9fcaa}

#### `public inline void `[`ui_reset`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aed168c1af3effe6bef96e6220300da6d)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` & thread)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1aed168c1af3effe6bef96e6220300da6d}

#### `public inline void `[`ui_end`](#classRDDLib_1_1pdfv_1_1CRDVPage_1adabc0be9664cfebe66cb8aa1ea723a4b)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` & thread)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1adabc0be9664cfebe66cb8aa1ea723a4b}

#### `public inline void `[`ui_end_zoom`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a725728f4d4fb14c715c7c9b78969ea1d)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` & thread)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a725728f4d4fb14c715c7c9b78969ea1d}

#### `public inline void `[`ui_zoom_start`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a9d5c25196c062de47e6b5e2aa2835051)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` & thread)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a9d5c25196c062de47e6b5e2aa2835051}

#### `public inline int `[`GetPageNo`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a517470198bd65f644e34cce720df0083)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a517470198bd65f644e34cce720df0083}

#### `public inline int `[`GetLeft`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a3cd38586d129c1713cabb198ececec4f)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a3cd38586d129c1713cabb198ececec4f}

#### `public inline int `[`GetTop`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a7a86d64c9129cdf8bbc782db7ba84f99)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a7a86d64c9129cdf8bbc782db7ba84f99}

#### `public inline int `[`GetRight`](#classRDDLib_1_1pdfv_1_1CRDVPage_1acfc68b8c1da7de7eab8c7085455afa51)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1acfc68b8c1da7de7eab8c7085455afa51}

#### `public inline int `[`GetBottom`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ab2e86a3e304a24da36fcec71bfbb4247)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1ab2e86a3e304a24da36fcec71bfbb4247}

#### `public inline int `[`GetWidth`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a28aa27b493cddf5d05a0194d0e237814)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a28aa27b493cddf5d05a0194d0e237814}

#### `public inline int `[`GetHeight`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a9ddbbdb6bb06817c7632a91a15f2dbf2)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a9ddbbdb6bb06817c7632a91a15f2dbf2}

#### `public inline double `[`GetPDFX`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ad74cca3d7850d66c23cc19979a8e3c1f)`(double vx)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1ad74cca3d7850d66c23cc19979a8e3c1f}

#### `public inline double `[`GetPDFY`](#classRDDLib_1_1pdfv_1_1CRDVPage_1aadabd5e5fdaa3d9134bc3911591322ee)`(double vy)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1aadabd5e5fdaa3d9134bc3911591322ee}

#### `public inline double `[`ToPDFX`](#classRDDLib_1_1pdfv_1_1CRDVPage_1abff06be248a9b3b06b5470e95298c2f9)`(double x,double scrollx)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1abff06be248a9b3b06b5470e95298c2f9}

map x position in view to PDF coordinate

#### Parameters
* `x` x position in view 

* `scrollx` x scroll position 

#### Returns

#### `public inline double `[`ToPDFY`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a0d07db51a0931208812c11025ff5c373)`(double y,double scrolly)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a0d07db51a0931208812c11025ff5c373}

map y position in view to PDF coordinate

#### Parameters
* `y` y position in view 

* `scrolly` y scroll position 

#### Returns

#### `public inline double `[`ToDIBX`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a9d4ef11961b705476b833d4a6c196a95)`(double x)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a9d4ef11961b705476b833d4a6c196a95}

map x to DIB coordinate

#### Parameters
* `x` x position in PDF coordinate 

#### Returns

#### `public inline double `[`ToDIBY`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ab390fc0d6a2258406748e50a6520d510)`(double y)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1ab390fc0d6a2258406748e50a6520d510}

map y to DIB coordinate

#### Parameters
* `y` y position in PDF coordinate 

#### Returns

#### `public inline double `[`GetVX`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a033cc4091d6ca95f62c61a45eca9767a)`(double pdfx)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a033cc4091d6ca95f62c61a45eca9767a}

#### `public inline double `[`GetVY`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ab52ab0195231592c61a6cbb78415ce74)`(double pdfy)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1ab52ab0195231592c61a6cbb78415ce74}

#### `public inline double `[`GetScale`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a8e1e06152a3d7d18d80ea46c250948dd)`()` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a8e1e06152a3d7d18d80ea46c250948dd}

#### `public inline double `[`ToPDFSize`](#classRDDLib_1_1pdfv_1_1CRDVPage_1ad2217b03e69c02cb5e5898eef9146bab)`(double val)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1ad2217b03e69c02cb5e5898eef9146bab}

#### `public inline RDMatrix `[`CreateInvertMatrix`](#classRDDLib_1_1pdfv_1_1CRDVPage_1a25b98c5db47f9620336d12377768ce19)`(double scrollx,double scrolly)` {#classRDDLib_1_1pdfv_1_1CRDVPage_1a25b98c5db47f9620336d12377768ce19}

