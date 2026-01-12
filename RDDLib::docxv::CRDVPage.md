# class `RDDLib::docxv::CRDVPage` {#classRDDLib_1_1docxv_1_1CRDVPage}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public DOCXDoc `[`m_doc`](#classRDDLib_1_1docxv_1_1CRDVPage_1acc479e40f67748ca82f90b83060a82e6) | 
`public int `[`m_pageno`](#classRDDLib_1_1docxv_1_1CRDVPage_1a34333413da27c87d32c3f70fb421ea42) | 
`public double `[`m_left`](#classRDDLib_1_1docxv_1_1CRDVPage_1a8d0682a9d2c6e32451c84fb6b7467991) | 
`public double `[`m_top`](#classRDDLib_1_1docxv_1_1CRDVPage_1ad0dcf1e49fc4a7e0402e3c8cd7bf4728) | 
`public double `[`m_right`](#classRDDLib_1_1docxv_1_1CRDVPage_1a8817bc96b566400e8b9b8a59e58f09f8) | 
`public double `[`m_bottom`](#classRDDLib_1_1docxv_1_1CRDVPage_1a14a042465628e3dde05f690637c9a102) | 
`public double `[`m_pw`](#classRDDLib_1_1docxv_1_1CRDVPage_1a192df74c3539630c77183b71ec98e7ab) | 
`public double `[`m_ph`](#classRDDLib_1_1docxv_1_1CRDVPage_1a826e0010b4efcbebf5fbae33595c8dfa) | 
`public double `[`m_scale`](#classRDDLib_1_1docxv_1_1CRDVPage_1a97e54bc47a8577ba8a15251a4d5ae37e) | 
`public bool `[`m_dirty`](#classRDDLib_1_1docxv_1_1CRDVPage_1a221b29595a7f0f96d46c9a967fef9c33) | 
`public `[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` ** `[`m_blks`](#classRDDLib_1_1docxv_1_1CRDVPage_1a524a5aae827fefe89d64f9c36f633d7d) | 
`public int `[`m_blks_cnt`](#classRDDLib_1_1docxv_1_1CRDVPage_1a98e6bc3a5d1cd2bf8b508e1fbcbd41b5) | 
`public `[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` ** `[`m_blks_zoom`](#classRDDLib_1_1docxv_1_1CRDVPage_1a62a89f8d2bd3f924563d38b56a56d62f) | 
`public int `[`m_blks_zoom_cnt`](#classRDDLib_1_1docxv_1_1CRDVPage_1ab3f8441ee09d1fd07875dcc0f04eb85e) | 
`public TextBlock `[`m_pno`](#classRDDLib_1_1docxv_1_1CRDVPage_1a6b3340e0d61d1aa57b9d712b23c6d71f) | 
`public inline void `[`free_blks`](#classRDDLib_1_1docxv_1_1CRDVPage_1ade1c6aab6e7d5cf864ff48a8773b7458)`()` | 
`public inline void `[`free_blks_zoom`](#classRDDLib_1_1docxv_1_1CRDVPage_1ad341fb8eac413e846249de0f3d3e1936)`()` | 
`public inline  `[`CRDVPage`](#classRDDLib_1_1docxv_1_1CRDVPage_1a4dc6c9a94793072e2c57e2b827a1d81d)`()` | 
`public inline void `[`init`](#classRDDLib_1_1docxv_1_1CRDVPage_1a36cd33acc19d264da00daec27f9ac1ca)`(DOCXDoc ^ doc,int pageno)` | 
`public inline void `[`ui_layout`](#classRDDLib_1_1docxv_1_1CRDVPage_1ab2dbdf7c488fc2bad5b0e74beeab0a76)`(double x,double y,double scale)` | 
`public inline void `[`ui_alloc`](#classRDDLib_1_1docxv_1_1CRDVPage_1a8af8a4a4c2425ebbb092dd6e2143bef9)`()` | 
`public inline void `[`ui_set_dirty`](#classRDDLib_1_1docxv_1_1CRDVPage_1a5a95817665a8ec3558799c0f09ebbcd1)`()` | 
`public inline void `[`ui_draw_pno`](#classRDDLib_1_1docxv_1_1CRDVPage_1ab442fdb92ae9f3188990462b22f39bde)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas)` | 
`public inline void `[`ui_end_pno`](#classRDDLib_1_1docxv_1_1CRDVPage_1a5a9aa0c7fa4f7438394b0d5a195916b6)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas)` | 
`public inline void `[`ui_draw`](#classRDDLib_1_1docxv_1_1CRDVPage_1a6f79335101849f2b6a38e48d5fd3fdee)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` & thread,int orgx,int orgy,int w,int h)` | 
`public inline void `[`ui_reset`](#classRDDLib_1_1docxv_1_1CRDVPage_1a486dd757a50924433fb9fd969bf68b74)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` & thread)` | 
`public inline void `[`ui_end`](#classRDDLib_1_1docxv_1_1CRDVPage_1afb3067c985a4f5cc6091a0af7e5586d2)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` & thread)` | 
`public inline void `[`ui_end_zoom`](#classRDDLib_1_1docxv_1_1CRDVPage_1a4e2fa68f6404784f50edd6926885de2d)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` & thread)` | 
`public inline void `[`ui_zoom_start`](#classRDDLib_1_1docxv_1_1CRDVPage_1a148710f5d0dd9c2347db89d67a2456d5)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` & thread)` | 
`public inline int `[`GetPageNo`](#classRDDLib_1_1docxv_1_1CRDVPage_1a8d41e1f31c93c8adcc48464262634f0d)`()` | 
`public inline int `[`GetLeft`](#classRDDLib_1_1docxv_1_1CRDVPage_1affd208b3e50ac79e4d6e2869b6e6f282)`()` | 
`public inline int `[`GetTop`](#classRDDLib_1_1docxv_1_1CRDVPage_1a82c98cbea916f601809d93748f46cfd9)`()` | 
`public inline int `[`GetRight`](#classRDDLib_1_1docxv_1_1CRDVPage_1a81d11f4923df34418ce712519eed513c)`()` | 
`public inline int `[`GetBottom`](#classRDDLib_1_1docxv_1_1CRDVPage_1a14551e1c938a38ded9987ce942aa4fd6)`()` | 
`public inline int `[`GetWidth`](#classRDDLib_1_1docxv_1_1CRDVPage_1aa91c75b687904cf2b6db0b88380410ef)`()` | 
`public inline int `[`GetHeight`](#classRDDLib_1_1docxv_1_1CRDVPage_1ae7b1efeb353bca943edfe110e42c6481)`()` | 
`public inline double `[`GetPDFX`](#classRDDLib_1_1docxv_1_1CRDVPage_1aa84767040e012d7381dab90c5d065674)`(double vx)` | 
`public inline double `[`GetPDFY`](#classRDDLib_1_1docxv_1_1CRDVPage_1ae75c9a89fba5cfdd5c88b84e4e0372ba)`(double vy)` | 
`public inline double `[`ToPDFX`](#classRDDLib_1_1docxv_1_1CRDVPage_1a31a1e04eac90391ae2d72101e7d36be1)`(double x,double scrollx)` | map x position in view to PDF coordinate
`public inline double `[`ToPDFY`](#classRDDLib_1_1docxv_1_1CRDVPage_1a8b280a8ba0ba7ca97d43f25f28a0a88c)`(double y,double scrolly)` | map y position in view to PDF coordinate
`public inline double `[`ToDIBX`](#classRDDLib_1_1docxv_1_1CRDVPage_1a812fac2b99f28a1bf33472fbff78da62)`(double x)` | map x to DIB coordinate
`public inline double `[`ToDIBY`](#classRDDLib_1_1docxv_1_1CRDVPage_1ad948ea640e3175c89b17abc4da261745)`(double y)` | map y to DIB coordinate
`public inline double `[`GetVX`](#classRDDLib_1_1docxv_1_1CRDVPage_1ac6402c77c514bbd2236efd2a84154e4e)`(double pdfx)` | 
`public inline double `[`GetVY`](#classRDDLib_1_1docxv_1_1CRDVPage_1a037864a91704e0ac4a291499def21471)`(double pdfy)` | 
`public inline double `[`GetScale`](#classRDDLib_1_1docxv_1_1CRDVPage_1a6bdd77654dc087cf536a0d6b23f576b2)`()` | 
`public inline double `[`ToPDFSize`](#classRDDLib_1_1docxv_1_1CRDVPage_1a58ef55d81f67e8773c03842f5156bd83)`(double val)` | 
`public inline RDMatrix `[`CreateInvertMatrix`](#classRDDLib_1_1docxv_1_1CRDVPage_1afa49646e161fdba63fca6ec3e778e486)`(double scrollx,double scrolly)` | 

## Members

#### `public DOCXDoc `[`m_doc`](#classRDDLib_1_1docxv_1_1CRDVPage_1acc479e40f67748ca82f90b83060a82e6) {#classRDDLib_1_1docxv_1_1CRDVPage_1acc479e40f67748ca82f90b83060a82e6}

#### `public int `[`m_pageno`](#classRDDLib_1_1docxv_1_1CRDVPage_1a34333413da27c87d32c3f70fb421ea42) {#classRDDLib_1_1docxv_1_1CRDVPage_1a34333413da27c87d32c3f70fb421ea42}

#### `public double `[`m_left`](#classRDDLib_1_1docxv_1_1CRDVPage_1a8d0682a9d2c6e32451c84fb6b7467991) {#classRDDLib_1_1docxv_1_1CRDVPage_1a8d0682a9d2c6e32451c84fb6b7467991}

#### `public double `[`m_top`](#classRDDLib_1_1docxv_1_1CRDVPage_1ad0dcf1e49fc4a7e0402e3c8cd7bf4728) {#classRDDLib_1_1docxv_1_1CRDVPage_1ad0dcf1e49fc4a7e0402e3c8cd7bf4728}

#### `public double `[`m_right`](#classRDDLib_1_1docxv_1_1CRDVPage_1a8817bc96b566400e8b9b8a59e58f09f8) {#classRDDLib_1_1docxv_1_1CRDVPage_1a8817bc96b566400e8b9b8a59e58f09f8}

#### `public double `[`m_bottom`](#classRDDLib_1_1docxv_1_1CRDVPage_1a14a042465628e3dde05f690637c9a102) {#classRDDLib_1_1docxv_1_1CRDVPage_1a14a042465628e3dde05f690637c9a102}

#### `public double `[`m_pw`](#classRDDLib_1_1docxv_1_1CRDVPage_1a192df74c3539630c77183b71ec98e7ab) {#classRDDLib_1_1docxv_1_1CRDVPage_1a192df74c3539630c77183b71ec98e7ab}

#### `public double `[`m_ph`](#classRDDLib_1_1docxv_1_1CRDVPage_1a826e0010b4efcbebf5fbae33595c8dfa) {#classRDDLib_1_1docxv_1_1CRDVPage_1a826e0010b4efcbebf5fbae33595c8dfa}

#### `public double `[`m_scale`](#classRDDLib_1_1docxv_1_1CRDVPage_1a97e54bc47a8577ba8a15251a4d5ae37e) {#classRDDLib_1_1docxv_1_1CRDVPage_1a97e54bc47a8577ba8a15251a4d5ae37e}

#### `public bool `[`m_dirty`](#classRDDLib_1_1docxv_1_1CRDVPage_1a221b29595a7f0f96d46c9a967fef9c33) {#classRDDLib_1_1docxv_1_1CRDVPage_1a221b29595a7f0f96d46c9a967fef9c33}

#### `public `[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` ** `[`m_blks`](#classRDDLib_1_1docxv_1_1CRDVPage_1a524a5aae827fefe89d64f9c36f633d7d) {#classRDDLib_1_1docxv_1_1CRDVPage_1a524a5aae827fefe89d64f9c36f633d7d}

#### `public int `[`m_blks_cnt`](#classRDDLib_1_1docxv_1_1CRDVPage_1a98e6bc3a5d1cd2bf8b508e1fbcbd41b5) {#classRDDLib_1_1docxv_1_1CRDVPage_1a98e6bc3a5d1cd2bf8b508e1fbcbd41b5}

#### `public `[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` ** `[`m_blks_zoom`](#classRDDLib_1_1docxv_1_1CRDVPage_1a62a89f8d2bd3f924563d38b56a56d62f) {#classRDDLib_1_1docxv_1_1CRDVPage_1a62a89f8d2bd3f924563d38b56a56d62f}

#### `public int `[`m_blks_zoom_cnt`](#classRDDLib_1_1docxv_1_1CRDVPage_1ab3f8441ee09d1fd07875dcc0f04eb85e) {#classRDDLib_1_1docxv_1_1CRDVPage_1ab3f8441ee09d1fd07875dcc0f04eb85e}

#### `public TextBlock `[`m_pno`](#classRDDLib_1_1docxv_1_1CRDVPage_1a6b3340e0d61d1aa57b9d712b23c6d71f) {#classRDDLib_1_1docxv_1_1CRDVPage_1a6b3340e0d61d1aa57b9d712b23c6d71f}

#### `public inline void `[`free_blks`](#classRDDLib_1_1docxv_1_1CRDVPage_1ade1c6aab6e7d5cf864ff48a8773b7458)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1ade1c6aab6e7d5cf864ff48a8773b7458}

#### `public inline void `[`free_blks_zoom`](#classRDDLib_1_1docxv_1_1CRDVPage_1ad341fb8eac413e846249de0f3d3e1936)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1ad341fb8eac413e846249de0f3d3e1936}

#### `public inline  `[`CRDVPage`](#classRDDLib_1_1docxv_1_1CRDVPage_1a4dc6c9a94793072e2c57e2b827a1d81d)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1a4dc6c9a94793072e2c57e2b827a1d81d}

#### `public inline void `[`init`](#classRDDLib_1_1docxv_1_1CRDVPage_1a36cd33acc19d264da00daec27f9ac1ca)`(DOCXDoc ^ doc,int pageno)` {#classRDDLib_1_1docxv_1_1CRDVPage_1a36cd33acc19d264da00daec27f9ac1ca}

#### `public inline void `[`ui_layout`](#classRDDLib_1_1docxv_1_1CRDVPage_1ab2dbdf7c488fc2bad5b0e74beeab0a76)`(double x,double y,double scale)` {#classRDDLib_1_1docxv_1_1CRDVPage_1ab2dbdf7c488fc2bad5b0e74beeab0a76}

#### `public inline void `[`ui_alloc`](#classRDDLib_1_1docxv_1_1CRDVPage_1a8af8a4a4c2425ebbb092dd6e2143bef9)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1a8af8a4a4c2425ebbb092dd6e2143bef9}

#### `public inline void `[`ui_set_dirty`](#classRDDLib_1_1docxv_1_1CRDVPage_1a5a95817665a8ec3558799c0f09ebbcd1)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1a5a95817665a8ec3558799c0f09ebbcd1}

#### `public inline void `[`ui_draw_pno`](#classRDDLib_1_1docxv_1_1CRDVPage_1ab442fdb92ae9f3188990462b22f39bde)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas)` {#classRDDLib_1_1docxv_1_1CRDVPage_1ab442fdb92ae9f3188990462b22f39bde}

#### `public inline void `[`ui_end_pno`](#classRDDLib_1_1docxv_1_1CRDVPage_1a5a9aa0c7fa4f7438394b0d5a195916b6)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas)` {#classRDDLib_1_1docxv_1_1CRDVPage_1a5a9aa0c7fa4f7438394b0d5a195916b6}

#### `public inline void `[`ui_draw`](#classRDDLib_1_1docxv_1_1CRDVPage_1a6f79335101849f2b6a38e48d5fd3fdee)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` & thread,int orgx,int orgy,int w,int h)` {#classRDDLib_1_1docxv_1_1CRDVPage_1a6f79335101849f2b6a38e48d5fd3fdee}

#### `public inline void `[`ui_reset`](#classRDDLib_1_1docxv_1_1CRDVPage_1a486dd757a50924433fb9fd969bf68b74)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` & thread)` {#classRDDLib_1_1docxv_1_1CRDVPage_1a486dd757a50924433fb9fd969bf68b74}

#### `public inline void `[`ui_end`](#classRDDLib_1_1docxv_1_1CRDVPage_1afb3067c985a4f5cc6091a0af7e5586d2)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` & thread)` {#classRDDLib_1_1docxv_1_1CRDVPage_1afb3067c985a4f5cc6091a0af7e5586d2}

#### `public inline void `[`ui_end_zoom`](#classRDDLib_1_1docxv_1_1CRDVPage_1a4e2fa68f6404784f50edd6926885de2d)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` & thread)` {#classRDDLib_1_1docxv_1_1CRDVPage_1a4e2fa68f6404784f50edd6926885de2d}

#### `public inline void `[`ui_zoom_start`](#classRDDLib_1_1docxv_1_1CRDVPage_1a148710f5d0dd9c2347db89d67a2456d5)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` & thread)` {#classRDDLib_1_1docxv_1_1CRDVPage_1a148710f5d0dd9c2347db89d67a2456d5}

#### `public inline int `[`GetPageNo`](#classRDDLib_1_1docxv_1_1CRDVPage_1a8d41e1f31c93c8adcc48464262634f0d)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1a8d41e1f31c93c8adcc48464262634f0d}

#### `public inline int `[`GetLeft`](#classRDDLib_1_1docxv_1_1CRDVPage_1affd208b3e50ac79e4d6e2869b6e6f282)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1affd208b3e50ac79e4d6e2869b6e6f282}

#### `public inline int `[`GetTop`](#classRDDLib_1_1docxv_1_1CRDVPage_1a82c98cbea916f601809d93748f46cfd9)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1a82c98cbea916f601809d93748f46cfd9}

#### `public inline int `[`GetRight`](#classRDDLib_1_1docxv_1_1CRDVPage_1a81d11f4923df34418ce712519eed513c)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1a81d11f4923df34418ce712519eed513c}

#### `public inline int `[`GetBottom`](#classRDDLib_1_1docxv_1_1CRDVPage_1a14551e1c938a38ded9987ce942aa4fd6)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1a14551e1c938a38ded9987ce942aa4fd6}

#### `public inline int `[`GetWidth`](#classRDDLib_1_1docxv_1_1CRDVPage_1aa91c75b687904cf2b6db0b88380410ef)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1aa91c75b687904cf2b6db0b88380410ef}

#### `public inline int `[`GetHeight`](#classRDDLib_1_1docxv_1_1CRDVPage_1ae7b1efeb353bca943edfe110e42c6481)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1ae7b1efeb353bca943edfe110e42c6481}

#### `public inline double `[`GetPDFX`](#classRDDLib_1_1docxv_1_1CRDVPage_1aa84767040e012d7381dab90c5d065674)`(double vx)` {#classRDDLib_1_1docxv_1_1CRDVPage_1aa84767040e012d7381dab90c5d065674}

#### `public inline double `[`GetPDFY`](#classRDDLib_1_1docxv_1_1CRDVPage_1ae75c9a89fba5cfdd5c88b84e4e0372ba)`(double vy)` {#classRDDLib_1_1docxv_1_1CRDVPage_1ae75c9a89fba5cfdd5c88b84e4e0372ba}

#### `public inline double `[`ToPDFX`](#classRDDLib_1_1docxv_1_1CRDVPage_1a31a1e04eac90391ae2d72101e7d36be1)`(double x,double scrollx)` {#classRDDLib_1_1docxv_1_1CRDVPage_1a31a1e04eac90391ae2d72101e7d36be1}

map x position in view to PDF coordinate

#### Parameters
* `x` x position in view 

* `scrollx` x scroll position 

#### Returns

#### `public inline double `[`ToPDFY`](#classRDDLib_1_1docxv_1_1CRDVPage_1a8b280a8ba0ba7ca97d43f25f28a0a88c)`(double y,double scrolly)` {#classRDDLib_1_1docxv_1_1CRDVPage_1a8b280a8ba0ba7ca97d43f25f28a0a88c}

map y position in view to PDF coordinate

#### Parameters
* `y` y position in view 

* `scrolly` y scroll position 

#### Returns

#### `public inline double `[`ToDIBX`](#classRDDLib_1_1docxv_1_1CRDVPage_1a812fac2b99f28a1bf33472fbff78da62)`(double x)` {#classRDDLib_1_1docxv_1_1CRDVPage_1a812fac2b99f28a1bf33472fbff78da62}

map x to DIB coordinate

#### Parameters
* `x` x position in PDF coordinate 

#### Returns

#### `public inline double `[`ToDIBY`](#classRDDLib_1_1docxv_1_1CRDVPage_1ad948ea640e3175c89b17abc4da261745)`(double y)` {#classRDDLib_1_1docxv_1_1CRDVPage_1ad948ea640e3175c89b17abc4da261745}

map y to DIB coordinate

#### Parameters
* `y` y position in PDF coordinate 

#### Returns

#### `public inline double `[`GetVX`](#classRDDLib_1_1docxv_1_1CRDVPage_1ac6402c77c514bbd2236efd2a84154e4e)`(double pdfx)` {#classRDDLib_1_1docxv_1_1CRDVPage_1ac6402c77c514bbd2236efd2a84154e4e}

#### `public inline double `[`GetVY`](#classRDDLib_1_1docxv_1_1CRDVPage_1a037864a91704e0ac4a291499def21471)`(double pdfy)` {#classRDDLib_1_1docxv_1_1CRDVPage_1a037864a91704e0ac4a291499def21471}

#### `public inline double `[`GetScale`](#classRDDLib_1_1docxv_1_1CRDVPage_1a6bdd77654dc087cf536a0d6b23f576b2)`()` {#classRDDLib_1_1docxv_1_1CRDVPage_1a6bdd77654dc087cf536a0d6b23f576b2}

#### `public inline double `[`ToPDFSize`](#classRDDLib_1_1docxv_1_1CRDVPage_1a58ef55d81f67e8773c03842f5156bd83)`(double val)` {#classRDDLib_1_1docxv_1_1CRDVPage_1a58ef55d81f67e8773c03842f5156bd83}

#### `public inline RDMatrix `[`CreateInvertMatrix`](#classRDDLib_1_1docxv_1_1CRDVPage_1afa49646e161fdba63fca6ec3e778e486)`(double scrollx,double scrolly)` {#classRDDLib_1_1docxv_1_1CRDVPage_1afa49646e161fdba63fca6ec3e778e486}

