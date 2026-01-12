# class `RDDLib::pdfv::CRDVLayout` {#classRDDLib_1_1pdfv_1_1CRDVLayout}

inner class

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CRDVLayout`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ae82dd349ef723c4261562a1db3a3995b)`()` | 
`public inline virtual  `[`~CRDVLayout`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a7e8a2dea8c18c7e6a55e4057d0536d91)`()` | 
`public inline void `[`vOpen`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1af5bdae9c6b99cade889196d236ac8a42)`(PDFDoc ^ doc,`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)` ^ callback,int page_gap)` | 
`public inline void `[`vClose`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a9a5681a573c6bb52a74f255bc9901896)`()` | 
`public void `[`vLayout`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a9cd651ae8267434b159e48daf4df5dc7)`(double scale)` | 
`public int `[`vGetPage`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a132775e9bd8299896a6c25ecff88328b)`(double vx,double vy)` | 
`public inline void `[`vSetPos`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aab97f3d0d9e3a9939d805c804655ef41)`(double vx,double vy,const `[`PDFPos`](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos)` & pos)` | 
`public inline void `[`vGotoPage`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1acd4fe5bbd8262a1674353705dfa7847e)`(int pageno)` | 
`public inline `[`PDFPos`](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos)` `[`vGetPos`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a921f757a81e483f70d86ddc2f482969e)`(double vx,double vy)` | 
`public inline void `[`vResize`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad8d9ebbb1522f559e69d67810d36e8e0)`(double cx,double cy)` | 
`public inline void `[`vZoomStart`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ae66987242cd559fb52535a1e2dd9e48d)`()` | 
`public inline void `[`vZoomConfirm`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aaa3aa54da8e193171bf49ca91efb3dfe)`()` | 
`public inline void `[`vZoomSet`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a09f3c79141d6b7e09d21dc1abfa2204f)`(double zoom)` | 
`public inline virtual void `[`vDraw`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a06d2dbd3e99fc7134e70b45f4f63ae33)`()` | 
`public inline void `[`vDrawFind`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a08d80b0006463776cd32a7d562180cd2)`(double offx,double offy)` | 
`public inline double `[`vGetX`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a7be491e388410a2f7a824c37aaf89d6e)`()` | 
`public inline void `[`vSetX`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a7003a74aee5fe980e92ff95b08165813)`(double x)` | 
`public inline double `[`vGetY`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a6171504cea59d5b796510d9aa2b4dbaa)`()` | 
`public inline void `[`vSetY`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a76acc67f10d0b8f417a616046c9088bf)`(double y)` | 
`public inline bool `[`vGetAutoFit`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a201523f22fc90cb95d1dc4bc45d9df60)`()` | 
`public inline void `[`vSetAutoFit`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a138dd45cbc3a6e4a24e3f81a98eb8770)`(bool val)` | 
`public inline double `[`vGetScale`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a0fc2cf9fdef53aa50c020b84c7285ff0)`()` | 
`public inline `[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * `[`vGetPage`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a58bab8737d120e9e7ae0c934ed158e69)`(int pageno)` | 
`public inline void `[`vFindStart`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a852d317b0323305b4cc511189cb8dd19)`(String ^ key,bool match_case,bool whole_word)` | 
`public inline void `[`vFindGoto`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a0bc9d7d79c35a3d4cd334e92e1c78868)`()` | 
`public inline int `[`vFind`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aec97276e56b6c65b741c3d3c73e283aa)`(int dir)` | 
`public inline void `[`vFindEnd`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a88fd9653ca2d13155d26c7c50e3d81e6)`()` | 
`public inline bool `[`vHasFind`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aea1bd69872e0b16e799808d720727bb6)`()` | 
`public inline double `[`vGetLayW`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a013977fc417953fa711443d55ef318f3)`()` | 
`public inline double `[`vGetLayH`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a648e8eaa13ec61c12463dc5244b15a6a)`()` | 
`public inline double `[`vGetVW`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a59cbabeada9c1cbc520d25ceaaa10ccc)`()` | 
`public inline double `[`vGetVH`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aa59d8b47df14552a9a4dc09f85a56d59)`()` | 
`protected `[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)` `[`m_callback`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a42e8def10ee86e1e7242aae06762c842) | 
`protected PDFDoc `[`m_doc`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a408c77c1863d50e25a11173f4f5f153d) | 
`protected `[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * `[`m_pages`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a1c3448f544051596c1b358e98a7139b0) | 
`protected `[`CRDVFinder`](docs/wiki/RDDLib::pdfv::CRDVFinder.md#classRDDLib_1_1pdfv_1_1CRDVFinder)` `[`m_finder`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aa37a0403f9614446c13f8074d8c4050b) | 
`protected int `[`m_pages_cnt`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1af439d129ad6459fc0169a2da7c1befec) | 
`protected int `[`m_page_gap`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a34e7e4abe2718d7010faaf8211b58629) | 
`protected double `[`m_scale`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aab2496afe12c3bf2d653e91131b9cdca) | 
`protected double `[`m_vx`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a020d6f5be8d28e025edc2471534ca209) | 
`protected double `[`m_vy`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a98fd2c347ec96c1cda48663659b5d8c8) | 
`protected double `[`m_vw`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1acba9cbb6e5782bb193f91a300780342a) | 
`protected double `[`m_vh`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ae1eaa8154204eb1a829083946f047614) | 
`protected double `[`m_layw`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a2527c4e99c2b7f5f9d48ed5eccfb69bf) | 
`protected double `[`m_layh`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a60dd284c5a8a5b9a68884cde3755ddba) | 
`protected int `[`m_pageno1`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad2ab04b778931f45000512ba61b4e04f) | 
`protected int `[`m_pageno2`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad2f9d6410fe87d8f40375b466d34f7db) | 
`protected double `[`m_dpi`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a2c943fea4eafa1f108b89609af85bfe9) | 
`protected bool `[`m_auto_fit`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a36d48dfe2be396429ff8b7ad67e12695) | 
`protected bool `[`m_closing`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a8f0ba2f4a3ee4fbdd8f54e9df1ccf55f) | 
`protected `[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` `[`m_thread`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad147838dab11de4523e3be47af828576) | 
`protected inline virtual void `[`v_flush_range`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1abccba0c2df3bcbe2f7ecb3ca1f399d22)`()` | 

## Members

#### `public inline  `[`CRDVLayout`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ae82dd349ef723c4261562a1db3a3995b)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1ae82dd349ef723c4261562a1db3a3995b}

#### `public inline virtual  `[`~CRDVLayout`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a7e8a2dea8c18c7e6a55e4057d0536d91)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a7e8a2dea8c18c7e6a55e4057d0536d91}

#### `public inline void `[`vOpen`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1af5bdae9c6b99cade889196d236ac8a42)`(PDFDoc ^ doc,`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)` ^ callback,int page_gap)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1af5bdae9c6b99cade889196d236ac8a42}

#### `public inline void `[`vClose`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a9a5681a573c6bb52a74f255bc9901896)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a9a5681a573c6bb52a74f255bc9901896}

#### `public void `[`vLayout`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a9cd651ae8267434b159e48daf4df5dc7)`(double scale)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a9cd651ae8267434b159e48daf4df5dc7}

#### `public int `[`vGetPage`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a132775e9bd8299896a6c25ecff88328b)`(double vx,double vy)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a132775e9bd8299896a6c25ecff88328b}

#### `public inline void `[`vSetPos`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aab97f3d0d9e3a9939d805c804655ef41)`(double vx,double vy,const `[`PDFPos`](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos)` & pos)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1aab97f3d0d9e3a9939d805c804655ef41}

#### `public inline void `[`vGotoPage`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1acd4fe5bbd8262a1674353705dfa7847e)`(int pageno)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1acd4fe5bbd8262a1674353705dfa7847e}

#### `public inline `[`PDFPos`](docs/wiki/RDDLib::pdfv::PDFPos.md#structRDDLib_1_1pdfv_1_1PDFPos)` `[`vGetPos`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a921f757a81e483f70d86ddc2f482969e)`(double vx,double vy)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a921f757a81e483f70d86ddc2f482969e}

#### `public inline void `[`vResize`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad8d9ebbb1522f559e69d67810d36e8e0)`(double cx,double cy)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad8d9ebbb1522f559e69d67810d36e8e0}

#### `public inline void `[`vZoomStart`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ae66987242cd559fb52535a1e2dd9e48d)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1ae66987242cd559fb52535a1e2dd9e48d}

#### `public inline void `[`vZoomConfirm`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aaa3aa54da8e193171bf49ca91efb3dfe)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1aaa3aa54da8e193171bf49ca91efb3dfe}

#### `public inline void `[`vZoomSet`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a09f3c79141d6b7e09d21dc1abfa2204f)`(double zoom)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a09f3c79141d6b7e09d21dc1abfa2204f}

#### `public inline virtual void `[`vDraw`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a06d2dbd3e99fc7134e70b45f4f63ae33)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a06d2dbd3e99fc7134e70b45f4f63ae33}

#### `public inline void `[`vDrawFind`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a08d80b0006463776cd32a7d562180cd2)`(double offx,double offy)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a08d80b0006463776cd32a7d562180cd2}

#### `public inline double `[`vGetX`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a7be491e388410a2f7a824c37aaf89d6e)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a7be491e388410a2f7a824c37aaf89d6e}

#### `public inline void `[`vSetX`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a7003a74aee5fe980e92ff95b08165813)`(double x)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a7003a74aee5fe980e92ff95b08165813}

#### `public inline double `[`vGetY`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a6171504cea59d5b796510d9aa2b4dbaa)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a6171504cea59d5b796510d9aa2b4dbaa}

#### `public inline void `[`vSetY`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a76acc67f10d0b8f417a616046c9088bf)`(double y)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a76acc67f10d0b8f417a616046c9088bf}

#### `public inline bool `[`vGetAutoFit`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a201523f22fc90cb95d1dc4bc45d9df60)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a201523f22fc90cb95d1dc4bc45d9df60}

#### `public inline void `[`vSetAutoFit`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a138dd45cbc3a6e4a24e3f81a98eb8770)`(bool val)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a138dd45cbc3a6e4a24e3f81a98eb8770}

#### `public inline double `[`vGetScale`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a0fc2cf9fdef53aa50c020b84c7285ff0)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a0fc2cf9fdef53aa50c020b84c7285ff0}

#### `public inline `[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * `[`vGetPage`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a58bab8737d120e9e7ae0c934ed158e69)`(int pageno)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a58bab8737d120e9e7ae0c934ed158e69}

#### `public inline void `[`vFindStart`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a852d317b0323305b4cc511189cb8dd19)`(String ^ key,bool match_case,bool whole_word)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a852d317b0323305b4cc511189cb8dd19}

#### `public inline void `[`vFindGoto`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a0bc9d7d79c35a3d4cd334e92e1c78868)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a0bc9d7d79c35a3d4cd334e92e1c78868}

#### `public inline int `[`vFind`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aec97276e56b6c65b741c3d3c73e283aa)`(int dir)` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1aec97276e56b6c65b741c3d3c73e283aa}

#### `public inline void `[`vFindEnd`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a88fd9653ca2d13155d26c7c50e3d81e6)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a88fd9653ca2d13155d26c7c50e3d81e6}

#### `public inline bool `[`vHasFind`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aea1bd69872e0b16e799808d720727bb6)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1aea1bd69872e0b16e799808d720727bb6}

#### `public inline double `[`vGetLayW`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a013977fc417953fa711443d55ef318f3)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a013977fc417953fa711443d55ef318f3}

#### `public inline double `[`vGetLayH`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a648e8eaa13ec61c12463dc5244b15a6a)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a648e8eaa13ec61c12463dc5244b15a6a}

#### `public inline double `[`vGetVW`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a59cbabeada9c1cbc520d25ceaaa10ccc)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a59cbabeada9c1cbc520d25ceaaa10ccc}

#### `public inline double `[`vGetVH`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aa59d8b47df14552a9a4dc09f85a56d59)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1aa59d8b47df14552a9a4dc09f85a56d59}

#### `protected `[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)` `[`m_callback`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a42e8def10ee86e1e7242aae06762c842) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a42e8def10ee86e1e7242aae06762c842}

#### `protected PDFDoc `[`m_doc`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a408c77c1863d50e25a11173f4f5f153d) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a408c77c1863d50e25a11173f4f5f153d}

#### `protected `[`CRDVPage`](docs/wiki/RDDLib::pdfv::CRDVPage.md#classRDDLib_1_1pdfv_1_1CRDVPage)` * `[`m_pages`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a1c3448f544051596c1b358e98a7139b0) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a1c3448f544051596c1b358e98a7139b0}

#### `protected `[`CRDVFinder`](docs/wiki/RDDLib::pdfv::CRDVFinder.md#classRDDLib_1_1pdfv_1_1CRDVFinder)` `[`m_finder`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aa37a0403f9614446c13f8074d8c4050b) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1aa37a0403f9614446c13f8074d8c4050b}

#### `protected int `[`m_pages_cnt`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1af439d129ad6459fc0169a2da7c1befec) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1af439d129ad6459fc0169a2da7c1befec}

#### `protected int `[`m_page_gap`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a34e7e4abe2718d7010faaf8211b58629) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a34e7e4abe2718d7010faaf8211b58629}

#### `protected double `[`m_scale`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1aab2496afe12c3bf2d653e91131b9cdca) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1aab2496afe12c3bf2d653e91131b9cdca}

#### `protected double `[`m_vx`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a020d6f5be8d28e025edc2471534ca209) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a020d6f5be8d28e025edc2471534ca209}

#### `protected double `[`m_vy`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a98fd2c347ec96c1cda48663659b5d8c8) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a98fd2c347ec96c1cda48663659b5d8c8}

#### `protected double `[`m_vw`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1acba9cbb6e5782bb193f91a300780342a) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1acba9cbb6e5782bb193f91a300780342a}

#### `protected double `[`m_vh`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ae1eaa8154204eb1a829083946f047614) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1ae1eaa8154204eb1a829083946f047614}

#### `protected double `[`m_layw`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a2527c4e99c2b7f5f9d48ed5eccfb69bf) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a2527c4e99c2b7f5f9d48ed5eccfb69bf}

#### `protected double `[`m_layh`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a60dd284c5a8a5b9a68884cde3755ddba) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a60dd284c5a8a5b9a68884cde3755ddba}

#### `protected int `[`m_pageno1`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad2ab04b778931f45000512ba61b4e04f) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad2ab04b778931f45000512ba61b4e04f}

#### `protected int `[`m_pageno2`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad2f9d6410fe87d8f40375b466d34f7db) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad2f9d6410fe87d8f40375b466d34f7db}

#### `protected double `[`m_dpi`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a2c943fea4eafa1f108b89609af85bfe9) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a2c943fea4eafa1f108b89609af85bfe9}

#### `protected bool `[`m_auto_fit`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a36d48dfe2be396429ff8b7ad67e12695) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a36d48dfe2be396429ff8b7ad67e12695}

#### `protected bool `[`m_closing`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1a8f0ba2f4a3ee4fbdd8f54e9df1ccf55f) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1a8f0ba2f4a3ee4fbdd8f54e9df1ccf55f}

#### `protected `[`CRDVThread`](docs/wiki/RDDLib::pdfv::CRDVThread.md#classRDDLib_1_1pdfv_1_1CRDVThread)` `[`m_thread`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad147838dab11de4523e3be47af828576) {#classRDDLib_1_1pdfv_1_1CRDVLayout_1ad147838dab11de4523e3be47af828576}

#### `protected inline virtual void `[`v_flush_range`](#classRDDLib_1_1pdfv_1_1CRDVLayout_1abccba0c2df3bcbe2f7ecb3ca1f399d22)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayout_1abccba0c2df3bcbe2f7ecb3ca1f399d22}

