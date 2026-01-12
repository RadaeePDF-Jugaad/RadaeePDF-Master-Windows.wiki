# class `RDDLib::pdfv::sealed` {#classRDDLib_1_1pdfv_1_1sealed}

inner class

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`RDVSel`](#classRDDLib_1_1pdfv_1_1sealed_1afa4bbbb96c68fec5a013f0633c9eb8ca)`(PDFDoc^ doc,int pageno,double offx,double offy)` | 
`public inline void `[`Clear`](#classRDDLib_1_1pdfv_1_1sealed_1a8a1c9da4d2481fbc9720d51cdbdb6a84)`()` | 
`public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect1`](#classRDDLib_1_1pdfv_1_1sealed_1a0e2ea80a4bac5a2dd3db113e28ec6319)`(float scale,float page_height,float orgx,float orgy)` | 
`public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect2`](#classRDDLib_1_1pdfv_1_1sealed_1a1d93c4add558237e64818666cc82d6be)`(float scale,float page_height,float orgx,float orgy)` | 
`public inline int `[`GetPageNo`](#classRDDLib_1_1pdfv_1_1sealed_1ae08b3b9be9a16b271288bc9eb6c28dc6)`()` | 
`public inline PDFPage `[`GetPage`](#classRDDLib_1_1pdfv_1_1sealed_1a24d5be3220961fa3a84279ab90f37348)`()` | 
`public inline void `[`SetSel`](#classRDDLib_1_1pdfv_1_1sealed_1ade75bb7182ed1fc257c1c7ef7aa5f4fa)`(float x1,float y1,float x2,float y2)` | 
`public inline bool `[`SetSelMarkup`](#classRDDLib_1_1pdfv_1_1sealed_1a70f01db18a950795cad2ec5ed07871d4)`(unsigned int color,int type)` | 
`public inline bool `[`EraseSel`](#classRDDLib_1_1pdfv_1_1sealed_1a96643c2af380bd36c178f7bd37db6fe3)`()` | 
`public inline String `[`GetSelString`](#classRDDLib_1_1pdfv_1_1sealed_1a07a027eb63e57ea5f4191b3853aea3e3)`()` | 
`public inline void `[`DrawSel`](#classRDDLib_1_1pdfv_1_1sealed_1aa8c6b32a91da072adb65d6916dfe16d9)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,long long vpage)` | 

## Members

#### `public inline  `[`RDVSel`](#classRDDLib_1_1pdfv_1_1sealed_1afa4bbbb96c68fec5a013f0633c9eb8ca)`(PDFDoc^ doc,int pageno,double offx,double offy)` {#classRDDLib_1_1pdfv_1_1sealed_1afa4bbbb96c68fec5a013f0633c9eb8ca}

#### `public inline void `[`Clear`](#classRDDLib_1_1pdfv_1_1sealed_1a8a1c9da4d2481fbc9720d51cdbdb6a84)`()` {#classRDDLib_1_1pdfv_1_1sealed_1a8a1c9da4d2481fbc9720d51cdbdb6a84}

#### `public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect1`](#classRDDLib_1_1pdfv_1_1sealed_1a0e2ea80a4bac5a2dd3db113e28ec6319)`(float scale,float page_height,float orgx,float orgy)` {#classRDDLib_1_1pdfv_1_1sealed_1a0e2ea80a4bac5a2dd3db113e28ec6319}

#### `public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`GetRect2`](#classRDDLib_1_1pdfv_1_1sealed_1a1d93c4add558237e64818666cc82d6be)`(float scale,float page_height,float orgx,float orgy)` {#classRDDLib_1_1pdfv_1_1sealed_1a1d93c4add558237e64818666cc82d6be}

#### `public inline int `[`GetPageNo`](#classRDDLib_1_1pdfv_1_1sealed_1ae08b3b9be9a16b271288bc9eb6c28dc6)`()` {#classRDDLib_1_1pdfv_1_1sealed_1ae08b3b9be9a16b271288bc9eb6c28dc6}

#### `public inline PDFPage `[`GetPage`](#classRDDLib_1_1pdfv_1_1sealed_1a24d5be3220961fa3a84279ab90f37348)`()` {#classRDDLib_1_1pdfv_1_1sealed_1a24d5be3220961fa3a84279ab90f37348}

#### `public inline void `[`SetSel`](#classRDDLib_1_1pdfv_1_1sealed_1ade75bb7182ed1fc257c1c7ef7aa5f4fa)`(float x1,float y1,float x2,float y2)` {#classRDDLib_1_1pdfv_1_1sealed_1ade75bb7182ed1fc257c1c7ef7aa5f4fa}

#### `public inline bool `[`SetSelMarkup`](#classRDDLib_1_1pdfv_1_1sealed_1a70f01db18a950795cad2ec5ed07871d4)`(unsigned int color,int type)` {#classRDDLib_1_1pdfv_1_1sealed_1a70f01db18a950795cad2ec5ed07871d4}

#### `public inline bool `[`EraseSel`](#classRDDLib_1_1pdfv_1_1sealed_1a96643c2af380bd36c178f7bd37db6fe3)`()` {#classRDDLib_1_1pdfv_1_1sealed_1a96643c2af380bd36c178f7bd37db6fe3}

#### `public inline String `[`GetSelString`](#classRDDLib_1_1pdfv_1_1sealed_1a07a027eb63e57ea5f4191b3853aea3e3)`()` {#classRDDLib_1_1pdfv_1_1sealed_1a07a027eb63e57ea5f4191b3853aea3e3}

#### `public inline void `[`DrawSel`](#classRDDLib_1_1pdfv_1_1sealed_1aa8c6b32a91da072adb65d6916dfe16d9)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,long long vpage)` {#classRDDLib_1_1pdfv_1_1sealed_1aa8c6b32a91da072adb65d6916dfe16d9}

