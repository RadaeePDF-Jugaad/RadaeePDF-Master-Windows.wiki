# class `RDDLib::docxv::CRDVFinder` {#classRDDLib_1_1docxv_1_1CRDVFinder}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CRDVFinder`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a89176c1c4fdec62628e5bfaf309b04e2)`()` | 
`public inline  `[`~CRDVFinder`](#classRDDLib_1_1docxv_1_1CRDVFinder_1ae49575f3335b49b19a0e2b27cd068b74)`()` | 
`public inline void `[`find_start`](#classRDDLib_1_1docxv_1_1CRDVFinder_1af4ad649efc2e22f9fbe3bc9cfa1bb236)`(DOCXDoc ^ doc,int page_start,String^ str,bool match_case,bool whole)` | Set and activate text search mode.
`public inline void `[`find_start`](#classRDDLib_1_1docxv_1_1CRDVFinder_1ab8e97b0ed2bb5813f9bf5a5e82378a6d)`(DOCXDoc^ doc,int page_start,String ^ str,bool match_case,bool whole,bool skipBlank)` | Set and activate text search mode.
`public inline int `[`find_prepare`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a351e48bd38bb2a7fc4e2d1f2b58bf463)`(int dir)` | 
`public inline int `[`find`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a789e9129c2a78abec037369d5e09a093)`()` | Start searching.
`public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`find_get_pos`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a2b70fa6fe69c372302dac9c9902e9489)`()` | get current found's bound.
`public inline void `[`find_draw_sel`](#classRDDLib_1_1docxv_1_1CRDVFinder_1ad6c7c82b231d25a3aad545877caa8170)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * page,int index,double scrollx,double scrolly)` | 
`public inline void `[`find_draw_mark`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a875b822db510915103d9650f5b3a76e8)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * page,int index,double scrollx,double scrolly)` | 
`public inline void `[`find_draw`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a4bcc34a20a44a5baaa54b5423353f49f)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * page,double scrollx,double scrolly)` | 
`public inline int `[`find_get_page`](#classRDDLib_1_1docxv_1_1CRDVFinder_1abdae7804059962002634ffb1f6b3c840)`()` | 
`public inline void `[`find_end`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a3d198e8924e25595a334612cb5f6e0ca)`()` | 

## Members

#### `public inline  `[`CRDVFinder`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a89176c1c4fdec62628e5bfaf309b04e2)`()` {#classRDDLib_1_1docxv_1_1CRDVFinder_1a89176c1c4fdec62628e5bfaf309b04e2}

#### `public inline  `[`~CRDVFinder`](#classRDDLib_1_1docxv_1_1CRDVFinder_1ae49575f3335b49b19a0e2b27cd068b74)`()` {#classRDDLib_1_1docxv_1_1CRDVFinder_1ae49575f3335b49b19a0e2b27cd068b74}

#### `public inline void `[`find_start`](#classRDDLib_1_1docxv_1_1CRDVFinder_1af4ad649efc2e22f9fbe3bc9cfa1bb236)`(DOCXDoc ^ doc,int page_start,String^ str,bool match_case,bool whole)` {#classRDDLib_1_1docxv_1_1CRDVFinder_1af4ad649efc2e22f9fbe3bc9cfa1bb236}

Set and activate text search mode.

#### Parameters
* `doc` Document to search

* `page_start` First page to start search

* `str` Key word to search

* `match_case` True if search with case sensitive, otherwise false

* `whole` True if search with match whole word, otherwise false

#### `public inline void `[`find_start`](#classRDDLib_1_1docxv_1_1CRDVFinder_1ab8e97b0ed2bb5813f9bf5a5e82378a6d)`(DOCXDoc^ doc,int page_start,String ^ str,bool match_case,bool whole,bool skipBlank)` {#classRDDLib_1_1docxv_1_1CRDVFinder_1ab8e97b0ed2bb5813f9bf5a5e82378a6d}

Set and activate text search mode.

#### Parameters
* `doc` Document to search

* `page_start` First page to start search

* `str` Key word to search

* `match_case` True if search with case sensitive, otherwise false

* `whole` True if search with match whole word, otherwise false

* `skipBlank` Line break will be taken as a blank symbol. Set this to true to search ignore the blank symbols, other wise false

#### `public inline int `[`find_prepare`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a351e48bd38bb2a7fc4e2d1f2b58bf463)`(int dir)` {#classRDDLib_1_1docxv_1_1CRDVFinder_1a351e48bd38bb2a7fc4e2d1f2b58bf463}

#### `public inline int `[`find`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a789e9129c2a78abec037369d5e09a093)`()` {#classRDDLib_1_1docxv_1_1CRDVFinder_1a789e9129c2a78abec037369d5e09a093}

Start searching.

#### Returns
0: Searching error 1: Searching finished

#### `public inline `[`RDRect`](docs/wiki/RDDLib::comm::RDRect.md#structRDDLib_1_1comm_1_1RDRect)` `[`find_get_pos`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a2b70fa6fe69c372302dac9c9902e9489)`()` {#classRDDLib_1_1docxv_1_1CRDVFinder_1a2b70fa6fe69c372302dac9c9902e9489}

get current found's bound.

#### Returns
A PDFRect represent the bound

#### `public inline void `[`find_draw_sel`](#classRDDLib_1_1docxv_1_1CRDVFinder_1ad6c7c82b231d25a3aad545877caa8170)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * page,int index,double scrollx,double scrolly)` {#classRDDLib_1_1docxv_1_1CRDVFinder_1ad6c7c82b231d25a3aad545877caa8170}

#### `public inline void `[`find_draw_mark`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a875b822db510915103d9650f5b3a76e8)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * page,int index,double scrollx,double scrolly)` {#classRDDLib_1_1docxv_1_1CRDVFinder_1a875b822db510915103d9650f5b3a76e8}

#### `public inline void `[`find_draw`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a4bcc34a20a44a5baaa54b5423353f49f)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * page,double scrollx,double scrolly)` {#classRDDLib_1_1docxv_1_1CRDVFinder_1a4bcc34a20a44a5baaa54b5423353f49f}

#### `public inline int `[`find_get_page`](#classRDDLib_1_1docxv_1_1CRDVFinder_1abdae7804059962002634ffb1f6b3c840)`()` {#classRDDLib_1_1docxv_1_1CRDVFinder_1abdae7804059962002634ffb1f6b3c840}

#### `public inline void `[`find_end`](#classRDDLib_1_1docxv_1_1CRDVFinder_1a3d198e8924e25595a334612cb5f6e0ca)`()` {#classRDDLib_1_1docxv_1_1CRDVFinder_1a3d198e8924e25595a334612cb5f6e0ca}

