# class `RDDLib::pdfv::CRDVFinder` {#classRDDLib_1_1pdfv_1_1CRDVFinder}

inner class

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CRDVFinder`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1af59ce0fadb39057e8defe46d920ad1b6)`()` | 
`public inline  `[`~CRDVFinder`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1ad8fbd123394ccc14470f136c5b737e05)`()` | 
`public inline void `[`find_start`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a40773a35addfdbf6b9b06b2d389a485b)`(PDFDoc ^ doc,int page_start,String^ str,bool match_case,bool whole)` | Set and activate text search mode.
`public inline void `[`find_start`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a20330d350943a64d24619d78bc27a823)`(PDFDoc^ doc,int page_start,String ^ str,bool match_case,bool whole,bool skipBlank)` | Set and activate text search mode.
`public inline int `[`find_prepare`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1aa59fe9e9dd42f9f91c7e324dee6719e0)`(int dir)` | Prepare for text search mode.
`public inline int `[`find`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a1410eee380a27e3d0d24f2c846a91b5d)`()` | Search for pre-set key word.
`public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`find_get_pos`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1ade804b8db98012d721249bbd551e82b6)`()` | get current found's bound.
`public inline void `[`find_draw_sel`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1aef38e097a5749d6d97f64c522888c9d2)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * page,int index,double scrollx,double scrolly)` | 
`public inline void `[`find_draw_mark`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a25eb87204a561ae1232ffa4ae89b6f61)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * page,int index,double scrollx,double scrolly)` | 
`public inline void `[`find_draw`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a035ea952c1b01053db73503cff0868e8)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * page,double scrollx,double scrolly)` | 
`public inline int `[`find_get_page`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1aca060203f03783725315fc94fc3c1fca)`()` | 
`public inline void `[`find_end`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a627ca2fcc15eb97118bc5de78043e7bb)`()` | 

## Members

#### `public inline  `[`CRDVFinder`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1af59ce0fadb39057e8defe46d920ad1b6)`()` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1af59ce0fadb39057e8defe46d920ad1b6}

#### `public inline  `[`~CRDVFinder`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1ad8fbd123394ccc14470f136c5b737e05)`()` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1ad8fbd123394ccc14470f136c5b737e05}

#### `public inline void `[`find_start`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a40773a35addfdbf6b9b06b2d389a485b)`(PDFDoc ^ doc,int page_start,String^ str,bool match_case,bool whole)` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1a40773a35addfdbf6b9b06b2d389a485b}

Set and activate text search mode.

#### Parameters
* `doc` PDF document to search

* `page_start` First page to start search

* `str` Key word to search

* `match_case` True if search with case sensitive, otherwise false

* `whole` True if search with match whole word, otherwise false

#### `public inline void `[`find_start`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a20330d350943a64d24619d78bc27a823)`(PDFDoc^ doc,int page_start,String ^ str,bool match_case,bool whole,bool skipBlank)` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1a20330d350943a64d24619d78bc27a823}

Set and activate text search mode.

#### Parameters
* `doc` PDF document to search

* `page_start` First page to start search

* `str` Key word to search

* `match_case` True if search with case sensitive, otherwise false

* `whole` True if search with match whole word, otherwise false

* `skipBlank` Line break will be taken as a blank symbol. Set this to true to search ignore the blank symbols, other wise false

#### `public inline int `[`find_prepare`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1aa59fe9e9dd42f9f91c7e324dee6719e0)`(int dir)` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1aa59fe9e9dd42f9f91c7e324dee6719e0}

Prepare for text search mode.

#### Parameters
* `dir` Search direction. dir <0: search backward else: search forward 

#### Returns
-1: canceled 0: search has reached end of document 1: ready

#### `public inline int `[`find`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a1410eee380a27e3d0d24f2c846a91b5d)`()` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1a1410eee380a27e3d0d24f2c846a91b5d}

Search for pre-set key word.

#### Returns
0: search error 1: search finished

#### `public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`find_get_pos`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1ade804b8db98012d721249bbd551e82b6)`()` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1ade804b8db98012d721249bbd551e82b6}

get current found's bound.

#### Returns
A PDFRect represent the bound

#### `public inline void `[`find_draw_sel`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1aef38e097a5749d6d97f64c522888c9d2)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * page,int index,double scrollx,double scrolly)` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1aef38e097a5749d6d97f64c522888c9d2}

#### `public inline void `[`find_draw_mark`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a25eb87204a561ae1232ffa4ae89b6f61)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * page,int index,double scrollx,double scrolly)` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1a25eb87204a561ae1232ffa4ae89b6f61}

#### `public inline void `[`find_draw`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a035ea952c1b01053db73503cff0868e8)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * page,double scrollx,double scrolly)` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1a035ea952c1b01053db73503cff0868e8}

#### `public inline int `[`find_get_page`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1aca060203f03783725315fc94fc3c1fca)`()` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1aca060203f03783725315fc94fc3c1fca}

#### `public inline void `[`find_end`](#classRDDLib_1_1pdfv_1_1CRDVFinder_1a627ca2fcc15eb97118bc5de78043e7bb)`()` {#classRDDLib_1_1pdfv_1_1CRDVFinder_1a627ca2fcc15eb97118bc5de78043e7bb}

