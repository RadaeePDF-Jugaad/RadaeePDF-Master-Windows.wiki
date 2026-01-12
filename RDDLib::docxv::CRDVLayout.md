# class `RDDLib::docxv::CRDVLayout` {#classRDDLib_1_1docxv_1_1CRDVLayout}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CRDVLayout`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad02e1cbee524eae3b87fa7d42c8ecc82)`()` | 
`public inline virtual  `[`~CRDVLayout`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad8614d284ac79b8468d7b9ba776b948b)`()` | 
`public inline void `[`vOpen`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a7f78a2a2f8e0123dba393cfcf6bd2e2a)`(DOCXDoc ^ doc,`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)` ^ callback,int page_gap)` | 
`public inline void `[`vClose`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad1ba0f1ca2685d514023de313683b4aa)`()` | 
`public void `[`vLayout`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ab67b6e79b898b3ebe2742efd7a394fa3)`(double scale)` | 
`public int `[`vGetPage`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a78ec2a95bf3899887ecc21741af9c3fc)`(double vx,double vy)` | 
`public inline void `[`vSetPos`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a500d8155396193817b43b79a42a4b5a2)`(double vx,double vy,const `[`DOCXPos`](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos)` & pos)` | 
`public inline void `[`vGotoPage`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a0ae5c092ec7bef91f495bf43a61ab13b)`(int pageno)` | 
`public inline `[`DOCXPos`](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos)` `[`vGetPos`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a9ae08895af08c0c394611da9557084a2)`(double vx,double vy)` | 
`public inline void `[`vResize`](#classRDDLib_1_1docxv_1_1CRDVLayout_1adf96c2480c72745254bf2677efb28d47)`(double cx,double cy)` | 
`public inline void `[`vZoomStart`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ac3273a1611122f66148a60cada579f48)`()` | 
`public inline void `[`vZoomConfirm`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad234a29fa6ff6a4957445734ee3a86c1)`()` | 
`public inline void `[`vZoomSet`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a2decd0539b94714c07f0729504b73533)`(double zoom)` | 
`public inline virtual void `[`vDraw`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad1d0c7927fccdc8e40f58b64fe11b2e5)`()` | 
`public inline void `[`vDrawFind`](#classRDDLib_1_1docxv_1_1CRDVLayout_1aaf6d4e150f249bb87764ba87c511b08d)`(double offx,double offy)` | 
`public inline double `[`vGetX`](#classRDDLib_1_1docxv_1_1CRDVLayout_1aabcc9411c71b4ee4bca8e50a308eb480)`()` | 
`public inline void `[`vSetX`](#classRDDLib_1_1docxv_1_1CRDVLayout_1acf9112285e5f09d8e97105d15c71ac34)`(double x)` | 
`public inline double `[`vGetY`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a8b47561cd4a1ac269b3af18b9b964aba)`()` | 
`public inline void `[`vSetY`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a6128ecea27327442ca1da20b5de81d95)`(double y)` | 
`public inline bool `[`vGetAutoFit`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad9effa9c9fbbfaa6e2ccf8645792a6c3)`()` | 
`public inline void `[`vSetAutoFit`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ac4b9b8ca33e7c8e44e17c3c0caf1262b)`(bool val)` | 
`public inline double `[`vGetScale`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a4f4aed945e45bb63b9883fda31c66bd0)`()` | 
`public inline `[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * `[`vGetPage`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ac9c0f75bfc4a0ea339734a5a5a981b13)`(int pageno)` | 
`public inline void `[`vFindStart`](#classRDDLib_1_1docxv_1_1CRDVLayout_1af2719721f85d9e68e234a415048b1561)`(String ^ key,bool match_case,bool whole_word)` | 
`public inline void `[`vFindGoto`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a0c1aa5b4dbb3ae5a906617c2ff4600bc)`()` | 
`public inline int `[`vFind`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a85ae19fad4d32f434124337e747a3cc8)`(int dir)` | 
`public inline void `[`vFindEnd`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad99e233614cef0f9d330c5845533e93c)`()` | 
`public inline bool `[`vHasFind`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a814e9cf52f4a23af3436b2f88f8ab672)`()` | 
`public inline double `[`vGetLayW`](#classRDDLib_1_1docxv_1_1CRDVLayout_1afbc1bd0fc37d50674515e9643f24d6da)`()` | 
`public inline double `[`vGetLayH`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a92a76f83ba7bfc5240625f5649912f30)`()` | 
`public inline double `[`vGetVW`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ac7b3d1686c6a3313eca11ee8b7981097)`()` | 
`public inline double `[`vGetVH`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a482ab5f230b3e28c8732190aef8c919a)`()` | 
`protected `[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)` `[`m_callback`](#classRDDLib_1_1docxv_1_1CRDVLayout_1aefbd1ab05932460d1bf1c95e763880e6) | 
`protected DOCXDoc `[`m_doc`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a6d15e280f29ca9389a61e3787e0f588a) | 
`protected `[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * `[`m_pages`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ae52bf1e2b20655e6a8f07a137fcdf758) | 
`protected `[`CRDVFinder`](docs/wiki/RDDLib::docxv::CRDVFinder.md#classRDDLib_1_1docxv_1_1CRDVFinder)` `[`m_finder`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a2d27ebde2aed0254d45d7c9bf45e2e24) | 
`protected int `[`m_pages_cnt`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ac68d4d214abf3a0f9dab7e22f350e111) | 
`protected int `[`m_page_gap`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a1392036cb2b1fe41847f4f2001555ee8) | 
`protected double `[`m_scale`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a239f797c55cb78b6bdb53c5130b4bfd6) | 
`protected double `[`m_vx`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a3c0057bd220e97fc59237392d37ed014) | 
`protected double `[`m_vy`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a92d5154c8a33e7ea2219d6767a9d023a) | 
`protected double `[`m_vw`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a739c8366cd10c5651b0c3a964aa6fed0) | 
`protected double `[`m_vh`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a2782480781e06217999468b46ae737ec) | 
`protected double `[`m_layw`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a4da78e1cb610f72230307014fa0e7085) | 
`protected double `[`m_layh`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a86e711aa0e5d708088dcce63ca5c41cd) | 
`protected int `[`m_pageno1`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a54cd7920a8c1544a1cf0d3ba29a82c4d) | 
`protected int `[`m_pageno2`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a3170099fbc12c63eb40a1b142541d036) | 
`protected double `[`m_dpi`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a5d90604a6b48dc44112f8b95dfc18e0b) | 
`protected bool `[`m_auto_fit`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a0e6d7d6e8eb8c11cf297a35caf44d99d) | 
`protected bool `[`m_closing`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a22a82ed2906d214eea44352f41ba207d) | 
`protected `[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` `[`m_thread`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a7c257af85248f56b68ca4d6f59506b37) | 
`protected inline virtual void `[`v_flush_range`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a7b4308e7e8db0093561853452cc4bb02)`()` | 

## Members

#### `public inline  `[`CRDVLayout`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad02e1cbee524eae3b87fa7d42c8ecc82)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ad02e1cbee524eae3b87fa7d42c8ecc82}

#### `public inline virtual  `[`~CRDVLayout`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad8614d284ac79b8468d7b9ba776b948b)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ad8614d284ac79b8468d7b9ba776b948b}

#### `public inline void `[`vOpen`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a7f78a2a2f8e0123dba393cfcf6bd2e2a)`(DOCXDoc ^ doc,`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)` ^ callback,int page_gap)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a7f78a2a2f8e0123dba393cfcf6bd2e2a}

#### `public inline void `[`vClose`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad1ba0f1ca2685d514023de313683b4aa)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ad1ba0f1ca2685d514023de313683b4aa}

#### `public void `[`vLayout`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ab67b6e79b898b3ebe2742efd7a394fa3)`(double scale)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ab67b6e79b898b3ebe2742efd7a394fa3}

#### `public int `[`vGetPage`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a78ec2a95bf3899887ecc21741af9c3fc)`(double vx,double vy)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a78ec2a95bf3899887ecc21741af9c3fc}

#### `public inline void `[`vSetPos`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a500d8155396193817b43b79a42a4b5a2)`(double vx,double vy,const `[`DOCXPos`](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos)` & pos)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a500d8155396193817b43b79a42a4b5a2}

#### `public inline void `[`vGotoPage`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a0ae5c092ec7bef91f495bf43a61ab13b)`(int pageno)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a0ae5c092ec7bef91f495bf43a61ab13b}

#### `public inline `[`DOCXPos`](docs/wiki/RDDLib::docxv::DOCXPos.md#structRDDLib_1_1docxv_1_1DOCXPos)` `[`vGetPos`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a9ae08895af08c0c394611da9557084a2)`(double vx,double vy)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a9ae08895af08c0c394611da9557084a2}

#### `public inline void `[`vResize`](#classRDDLib_1_1docxv_1_1CRDVLayout_1adf96c2480c72745254bf2677efb28d47)`(double cx,double cy)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1adf96c2480c72745254bf2677efb28d47}

#### `public inline void `[`vZoomStart`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ac3273a1611122f66148a60cada579f48)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ac3273a1611122f66148a60cada579f48}

#### `public inline void `[`vZoomConfirm`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad234a29fa6ff6a4957445734ee3a86c1)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ad234a29fa6ff6a4957445734ee3a86c1}

#### `public inline void `[`vZoomSet`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a2decd0539b94714c07f0729504b73533)`(double zoom)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a2decd0539b94714c07f0729504b73533}

#### `public inline virtual void `[`vDraw`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad1d0c7927fccdc8e40f58b64fe11b2e5)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ad1d0c7927fccdc8e40f58b64fe11b2e5}

#### `public inline void `[`vDrawFind`](#classRDDLib_1_1docxv_1_1CRDVLayout_1aaf6d4e150f249bb87764ba87c511b08d)`(double offx,double offy)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1aaf6d4e150f249bb87764ba87c511b08d}

#### `public inline double `[`vGetX`](#classRDDLib_1_1docxv_1_1CRDVLayout_1aabcc9411c71b4ee4bca8e50a308eb480)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1aabcc9411c71b4ee4bca8e50a308eb480}

#### `public inline void `[`vSetX`](#classRDDLib_1_1docxv_1_1CRDVLayout_1acf9112285e5f09d8e97105d15c71ac34)`(double x)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1acf9112285e5f09d8e97105d15c71ac34}

#### `public inline double `[`vGetY`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a8b47561cd4a1ac269b3af18b9b964aba)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a8b47561cd4a1ac269b3af18b9b964aba}

#### `public inline void `[`vSetY`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a6128ecea27327442ca1da20b5de81d95)`(double y)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a6128ecea27327442ca1da20b5de81d95}

#### `public inline bool `[`vGetAutoFit`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad9effa9c9fbbfaa6e2ccf8645792a6c3)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ad9effa9c9fbbfaa6e2ccf8645792a6c3}

#### `public inline void `[`vSetAutoFit`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ac4b9b8ca33e7c8e44e17c3c0caf1262b)`(bool val)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ac4b9b8ca33e7c8e44e17c3c0caf1262b}

#### `public inline double `[`vGetScale`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a4f4aed945e45bb63b9883fda31c66bd0)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a4f4aed945e45bb63b9883fda31c66bd0}

#### `public inline `[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * `[`vGetPage`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ac9c0f75bfc4a0ea339734a5a5a981b13)`(int pageno)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ac9c0f75bfc4a0ea339734a5a5a981b13}

#### `public inline void `[`vFindStart`](#classRDDLib_1_1docxv_1_1CRDVLayout_1af2719721f85d9e68e234a415048b1561)`(String ^ key,bool match_case,bool whole_word)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1af2719721f85d9e68e234a415048b1561}

#### `public inline void `[`vFindGoto`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a0c1aa5b4dbb3ae5a906617c2ff4600bc)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a0c1aa5b4dbb3ae5a906617c2ff4600bc}

#### `public inline int `[`vFind`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a85ae19fad4d32f434124337e747a3cc8)`(int dir)` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a85ae19fad4d32f434124337e747a3cc8}

#### `public inline void `[`vFindEnd`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ad99e233614cef0f9d330c5845533e93c)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ad99e233614cef0f9d330c5845533e93c}

#### `public inline bool `[`vHasFind`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a814e9cf52f4a23af3436b2f88f8ab672)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a814e9cf52f4a23af3436b2f88f8ab672}

#### `public inline double `[`vGetLayW`](#classRDDLib_1_1docxv_1_1CRDVLayout_1afbc1bd0fc37d50674515e9643f24d6da)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1afbc1bd0fc37d50674515e9643f24d6da}

#### `public inline double `[`vGetLayH`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a92a76f83ba7bfc5240625f5649912f30)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a92a76f83ba7bfc5240625f5649912f30}

#### `public inline double `[`vGetVW`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ac7b3d1686c6a3313eca11ee8b7981097)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1ac7b3d1686c6a3313eca11ee8b7981097}

#### `public inline double `[`vGetVH`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a482ab5f230b3e28c8732190aef8c919a)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a482ab5f230b3e28c8732190aef8c919a}

#### `protected `[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)` `[`m_callback`](#classRDDLib_1_1docxv_1_1CRDVLayout_1aefbd1ab05932460d1bf1c95e763880e6) {#classRDDLib_1_1docxv_1_1CRDVLayout_1aefbd1ab05932460d1bf1c95e763880e6}

#### `protected DOCXDoc `[`m_doc`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a6d15e280f29ca9389a61e3787e0f588a) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a6d15e280f29ca9389a61e3787e0f588a}

#### `protected `[`CRDVPage`](docs/wiki/RDDLib::docxv::CRDVPage.md#classRDDLib_1_1docxv_1_1CRDVPage)` * `[`m_pages`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ae52bf1e2b20655e6a8f07a137fcdf758) {#classRDDLib_1_1docxv_1_1CRDVLayout_1ae52bf1e2b20655e6a8f07a137fcdf758}

#### `protected `[`CRDVFinder`](docs/wiki/RDDLib::docxv::CRDVFinder.md#classRDDLib_1_1docxv_1_1CRDVFinder)` `[`m_finder`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a2d27ebde2aed0254d45d7c9bf45e2e24) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a2d27ebde2aed0254d45d7c9bf45e2e24}

#### `protected int `[`m_pages_cnt`](#classRDDLib_1_1docxv_1_1CRDVLayout_1ac68d4d214abf3a0f9dab7e22f350e111) {#classRDDLib_1_1docxv_1_1CRDVLayout_1ac68d4d214abf3a0f9dab7e22f350e111}

#### `protected int `[`m_page_gap`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a1392036cb2b1fe41847f4f2001555ee8) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a1392036cb2b1fe41847f4f2001555ee8}

#### `protected double `[`m_scale`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a239f797c55cb78b6bdb53c5130b4bfd6) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a239f797c55cb78b6bdb53c5130b4bfd6}

#### `protected double `[`m_vx`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a3c0057bd220e97fc59237392d37ed014) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a3c0057bd220e97fc59237392d37ed014}

#### `protected double `[`m_vy`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a92d5154c8a33e7ea2219d6767a9d023a) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a92d5154c8a33e7ea2219d6767a9d023a}

#### `protected double `[`m_vw`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a739c8366cd10c5651b0c3a964aa6fed0) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a739c8366cd10c5651b0c3a964aa6fed0}

#### `protected double `[`m_vh`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a2782480781e06217999468b46ae737ec) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a2782480781e06217999468b46ae737ec}

#### `protected double `[`m_layw`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a4da78e1cb610f72230307014fa0e7085) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a4da78e1cb610f72230307014fa0e7085}

#### `protected double `[`m_layh`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a86e711aa0e5d708088dcce63ca5c41cd) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a86e711aa0e5d708088dcce63ca5c41cd}

#### `protected int `[`m_pageno1`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a54cd7920a8c1544a1cf0d3ba29a82c4d) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a54cd7920a8c1544a1cf0d3ba29a82c4d}

#### `protected int `[`m_pageno2`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a3170099fbc12c63eb40a1b142541d036) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a3170099fbc12c63eb40a1b142541d036}

#### `protected double `[`m_dpi`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a5d90604a6b48dc44112f8b95dfc18e0b) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a5d90604a6b48dc44112f8b95dfc18e0b}

#### `protected bool `[`m_auto_fit`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a0e6d7d6e8eb8c11cf297a35caf44d99d) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a0e6d7d6e8eb8c11cf297a35caf44d99d}

#### `protected bool `[`m_closing`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a22a82ed2906d214eea44352f41ba207d) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a22a82ed2906d214eea44352f41ba207d}

#### `protected `[`CRDVThread`](docs/wiki/RDDLib::docxv::CRDVThread.md#classRDDLib_1_1docxv_1_1CRDVThread)` `[`m_thread`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a7c257af85248f56b68ca4d6f59506b37) {#classRDDLib_1_1docxv_1_1CRDVLayout_1a7c257af85248f56b68ca4d6f59506b37}

#### `protected inline virtual void `[`v_flush_range`](#classRDDLib_1_1docxv_1_1CRDVLayout_1a7b4308e7e8db0093561853452cc4bb02)`()` {#classRDDLib_1_1docxv_1_1CRDVLayout_1a7b4308e7e8db0093561853452cc4bb02}

