# class `RDDLib::pdfv::CRDVSel` {#classRDDLib_1_1pdfv_1_1CRDVSel}

inner class

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CRDVSel`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a7c014a05311dfc10c620f1f252df5603)`(PDFDoc ^ doc,int pageno,double offx,double offy)` | 
`public inline void `[`Clear`](#classRDDLib_1_1pdfv_1_1CRDVSel_1aeb9e2ba3f92e76ccada28c0e588acf74)`()` | 
`public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect1`](#classRDDLib_1_1pdfv_1_1CRDVSel_1ab800f40bc9750dcd1f3e30e7f54dd422)`(float scale,float page_height,float orgx,float orgy)` | 
`public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect2`](#classRDDLib_1_1pdfv_1_1CRDVSel_1aa8af978b9ce54588cf533758a773b03e)`(float scale,float page_height,float orgx,float orgy)` | 
`public inline int `[`GetPageNo`](#classRDDLib_1_1pdfv_1_1CRDVSel_1ae770db86ad6c1e933d7ef97d11756ece)`()` | 
`public inline void `[`SetSel`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a19c4f159fa6a05305ae83059e6d8b7ca)`(float x1,float y1,float x2,float y2)` | 
`public inline bool `[`SetSelMarkup`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a6c31c3c9db73fb834c6b3364ecf01678)`(unsigned int color,int type)` | 
`public inline bool `[`EsaseSel`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a08208bc2543a84596d9540c5f0495d17)`()` | 
`public inline String `[`GetSelString`](#classRDDLib_1_1pdfv_1_1CRDVSel_1ab7dc7de137bc3cb55fd226f24e1adca2)`()` | 
`public inline void `[`DrawSel`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a7d9b2494ac21d46b7d5243c2f9fcfe29)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)` ^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * page)` | 
`protected int `[`m_pageno`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a5aaffeab3d4fe0be5da721f6042b3fb9) | 
`protected double `[`m_offx`](#classRDDLib_1_1pdfv_1_1CRDVSel_1ae59569f7d1876105f7a3dad3c47082ba) | 
`protected double `[`m_offy`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a70aec31eee766f1e39d641395a36331c) | 
`protected PDFPage `[`m_page`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a337fb37c36c59816c6619defcd456ce1) | 
`protected int `[`m_index1`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a98ab48ef4b8024990c5a8e6c93f2f516) | 
`protected int `[`m_index2`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a777c22af3191680b8b6415bf8de6a381) | 
`protected bool `[`m_ok`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a3ee748a6cfdf2d57fc45dd9b92a7c9de) | 
`protected bool `[`m_swiped`](#classRDDLib_1_1pdfv_1_1CRDVSel_1ae731e05684ed510320f64bcfc293596a) | 

## Members

#### `public inline  `[`CRDVSel`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a7c014a05311dfc10c620f1f252df5603)`(PDFDoc ^ doc,int pageno,double offx,double offy)` {#classRDDLib_1_1pdfv_1_1CRDVSel_1a7c014a05311dfc10c620f1f252df5603}

#### `public inline void `[`Clear`](#classRDDLib_1_1pdfv_1_1CRDVSel_1aeb9e2ba3f92e76ccada28c0e588acf74)`()` {#classRDDLib_1_1pdfv_1_1CRDVSel_1aeb9e2ba3f92e76ccada28c0e588acf74}

#### `public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect1`](#classRDDLib_1_1pdfv_1_1CRDVSel_1ab800f40bc9750dcd1f3e30e7f54dd422)`(float scale,float page_height,float orgx,float orgy)` {#classRDDLib_1_1pdfv_1_1CRDVSel_1ab800f40bc9750dcd1f3e30e7f54dd422}

#### `public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect2`](#classRDDLib_1_1pdfv_1_1CRDVSel_1aa8af978b9ce54588cf533758a773b03e)`(float scale,float page_height,float orgx,float orgy)` {#classRDDLib_1_1pdfv_1_1CRDVSel_1aa8af978b9ce54588cf533758a773b03e}

#### `public inline int `[`GetPageNo`](#classRDDLib_1_1pdfv_1_1CRDVSel_1ae770db86ad6c1e933d7ef97d11756ece)`()` {#classRDDLib_1_1pdfv_1_1CRDVSel_1ae770db86ad6c1e933d7ef97d11756ece}

#### `public inline void `[`SetSel`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a19c4f159fa6a05305ae83059e6d8b7ca)`(float x1,float y1,float x2,float y2)` {#classRDDLib_1_1pdfv_1_1CRDVSel_1a19c4f159fa6a05305ae83059e6d8b7ca}

#### `public inline bool `[`SetSelMarkup`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a6c31c3c9db73fb834c6b3364ecf01678)`(unsigned int color,int type)` {#classRDDLib_1_1pdfv_1_1CRDVSel_1a6c31c3c9db73fb834c6b3364ecf01678}

#### `public inline bool `[`EsaseSel`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a08208bc2543a84596d9540c5f0495d17)`()` {#classRDDLib_1_1pdfv_1_1CRDVSel_1a08208bc2543a84596d9540c5f0495d17}

#### `public inline String `[`GetSelString`](#classRDDLib_1_1pdfv_1_1CRDVSel_1ab7dc7de137bc3cb55fd226f24e1adca2)`()` {#classRDDLib_1_1pdfv_1_1CRDVSel_1ab7dc7de137bc3cb55fd226f24e1adca2}

#### `public inline void `[`DrawSel`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a7d9b2494ac21d46b7d5243c2f9fcfe29)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)` ^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * page)` {#classRDDLib_1_1pdfv_1_1CRDVSel_1a7d9b2494ac21d46b7d5243c2f9fcfe29}

#### `protected int `[`m_pageno`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a5aaffeab3d4fe0be5da721f6042b3fb9) {#classRDDLib_1_1pdfv_1_1CRDVSel_1a5aaffeab3d4fe0be5da721f6042b3fb9}

#### `protected double `[`m_offx`](#classRDDLib_1_1pdfv_1_1CRDVSel_1ae59569f7d1876105f7a3dad3c47082ba) {#classRDDLib_1_1pdfv_1_1CRDVSel_1ae59569f7d1876105f7a3dad3c47082ba}

#### `protected double `[`m_offy`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a70aec31eee766f1e39d641395a36331c) {#classRDDLib_1_1pdfv_1_1CRDVSel_1a70aec31eee766f1e39d641395a36331c}

#### `protected PDFPage `[`m_page`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a337fb37c36c59816c6619defcd456ce1) {#classRDDLib_1_1pdfv_1_1CRDVSel_1a337fb37c36c59816c6619defcd456ce1}

#### `protected int `[`m_index1`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a98ab48ef4b8024990c5a8e6c93f2f516) {#classRDDLib_1_1pdfv_1_1CRDVSel_1a98ab48ef4b8024990c5a8e6c93f2f516}

#### `protected int `[`m_index2`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a777c22af3191680b8b6415bf8de6a381) {#classRDDLib_1_1pdfv_1_1CRDVSel_1a777c22af3191680b8b6415bf8de6a381}

#### `protected bool `[`m_ok`](#classRDDLib_1_1pdfv_1_1CRDVSel_1a3ee748a6cfdf2d57fc45dd9b92a7c9de) {#classRDDLib_1_1pdfv_1_1CRDVSel_1a3ee748a6cfdf2d57fc45dd9b92a7c9de}

#### `protected bool `[`m_swiped`](#classRDDLib_1_1pdfv_1_1CRDVSel_1ae731e05684ed510320f64bcfc293596a) {#classRDDLib_1_1pdfv_1_1CRDVSel_1ae731e05684ed510320f64bcfc293596a}

