# class `RDDLib::pdfv::CRDVThread` {#classRDDLib_1_1pdfv_1_1CRDVThread}

inner class

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CRDVThread`](#classRDDLib_1_1pdfv_1_1CRDVThread_1af6093032577177b08cfac4bef0812e81)`()` | 
`public inline  `[`~CRDVThread`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a0e2361da0d9292f570dd0c958ef048d7)`()` | 
`public inline bool `[`is_run`](#classRDDLib_1_1pdfv_1_1CRDVThread_1aba10c7aa9db46f1bd78d895a0a1492b1)`()` | 
`public inline void `[`start`](#classRDDLib_1_1pdfv_1_1CRDVThread_1ab33addfb94eb3630296329f970044f56)`()` | 
`public inline void `[`destroy`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a5adbce8267dc636ae929806f615d95e7)`()` | 
`public void `[`render_start`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a8e374f546e2ec72b85af489615ed0de2)`(`[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` * blk)` | 
`public bool `[`render_end`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a5093abf8da5bdd906c22cbfbf4827551)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` * blk)` | 
`public `[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` * `[`render_end2`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a40f76a18ab5e0f18e6389214542ab078)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` * blk)` | 
`public inline void `[`find_start`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a421fe1d99dfb0eed1e5fdc752fe40b29)`(`[`CRDVFinder`](docs/wiki/RDDLib::pdfv::CRDVFinder.md#classRDDLib_1_1pdfv_1_1CRDVFinder)` * finder)` | 
`public inline void `[`set_callback`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a7cae40d8da589903ee8cbf885f8fd294)`(CoreDispatcher ^ disp,DispatchedHandler ^ render,DispatchedHandler ^ finder,DispatchedHandler ^ destroy)` | 
`protected HANDLE `[`m_hThread`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a5131dd8816d86d1c8aafec597f79eb9e) | 
`protected CoreDispatcher `[`m_disp`](#classRDDLib_1_1pdfv_1_1CRDVThread_1aace63a754b7ea24f5dcc9a5ba926848a) | 
`protected DispatchedHandler `[`m_render`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a3911ebb18f958073754e9d561b083b25) | 
`protected DispatchedHandler `[`m_finder`](#classRDDLib_1_1pdfv_1_1CRDVThread_1aacd90d88e6e14410192be12ddd9900a0) | 
`protected DispatchedHandler `[`m_destroy`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a8621d9e5c876f94d9ddaa7e83bd4689a) | 
`protected `[`QUEUE_NODE`](docs/wiki/RDDLib::pdfv::CRDVThread::QUEUE_NODE.md#structRDDLib_1_1pdfv_1_1CRDVThread_1_1QUEUE__NODE)` `[`queue_items`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a0e3f2655f99ad2f17e562d859e6a9240) | 
`protected int `[`queue_cur`](#classRDDLib_1_1pdfv_1_1CRDVThread_1ab61b72aed906233002a847ef6d714453) | 
`protected int `[`queue_next`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a46a44fb07369ba963d88747d0cf01b5f) | 
`protected `[`CRDEvent`](docs/wiki/RDDLib::pdfv::CRDEvent.md#classRDDLib_1_1pdfv_1_1CRDEvent)` `[`queue_event`](#classRDDLib_1_1pdfv_1_1CRDVThread_1ad346cbca7abe795c58f914d8af33ce37) | 
`protected `[`CRDLocker`](docs/wiki/RDDLib::pdfv::CRDLocker.md#classRDDLib_1_1pdfv_1_1CRDLocker)` `[`m_locker`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a49f2e8e3a01b84d1353c52faa6e176cf) | 
`protected inline void `[`post_msg`](#classRDDLib_1_1pdfv_1_1CRDVThread_1adbfca988cf7194882b6185397da590e3)`(unsigned int mid,void * para1)` | 
`protected inline bool `[`get_msg`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a2ad108425a33a221ef396ecf6ba57f32)`(`[`QUEUE_NODE`](docs/wiki/RDDLib::pdfv::CRDVThread::QUEUE_NODE.md#structRDDLib_1_1pdfv_1_1CRDVThread_1_1QUEUE__NODE)` & ret)` | 

## Members

#### `public inline  `[`CRDVThread`](#classRDDLib_1_1pdfv_1_1CRDVThread_1af6093032577177b08cfac4bef0812e81)`()` {#classRDDLib_1_1pdfv_1_1CRDVThread_1af6093032577177b08cfac4bef0812e81}

#### `public inline  `[`~CRDVThread`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a0e2361da0d9292f570dd0c958ef048d7)`()` {#classRDDLib_1_1pdfv_1_1CRDVThread_1a0e2361da0d9292f570dd0c958ef048d7}

#### `public inline bool `[`is_run`](#classRDDLib_1_1pdfv_1_1CRDVThread_1aba10c7aa9db46f1bd78d895a0a1492b1)`()` {#classRDDLib_1_1pdfv_1_1CRDVThread_1aba10c7aa9db46f1bd78d895a0a1492b1}

#### `public inline void `[`start`](#classRDDLib_1_1pdfv_1_1CRDVThread_1ab33addfb94eb3630296329f970044f56)`()` {#classRDDLib_1_1pdfv_1_1CRDVThread_1ab33addfb94eb3630296329f970044f56}

#### `public inline void `[`destroy`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a5adbce8267dc636ae929806f615d95e7)`()` {#classRDDLib_1_1pdfv_1_1CRDVThread_1a5adbce8267dc636ae929806f615d95e7}

#### `public void `[`render_start`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a8e374f546e2ec72b85af489615ed0de2)`(`[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` * blk)` {#classRDDLib_1_1pdfv_1_1CRDVThread_1a8e374f546e2ec72b85af489615ed0de2}

#### `public bool `[`render_end`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a5093abf8da5bdd906c22cbfbf4827551)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` * blk)` {#classRDDLib_1_1pdfv_1_1CRDVThread_1a5093abf8da5bdd906c22cbfbf4827551}

#### `public `[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` * `[`render_end2`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a40f76a18ab5e0f18e6389214542ab078)`(`[`IVCallback`](docs/wiki/RDDLib::pdfv::IVCallback.md#interfaceRDDLib_1_1pdfv_1_1IVCallback)`^ canvas,`[`CRDVBlk`](docs/wiki/RDDLib::pdfv::CRDVBlk.md#classRDDLib_1_1pdfv_1_1CRDVBlk)` * blk)` {#classRDDLib_1_1pdfv_1_1CRDVThread_1a40f76a18ab5e0f18e6389214542ab078}

#### `public inline void `[`find_start`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a421fe1d99dfb0eed1e5fdc752fe40b29)`(`[`CRDVFinder`](docs/wiki/RDDLib::pdfv::CRDVFinder.md#classRDDLib_1_1pdfv_1_1CRDVFinder)` * finder)` {#classRDDLib_1_1pdfv_1_1CRDVThread_1a421fe1d99dfb0eed1e5fdc752fe40b29}

#### `public inline void `[`set_callback`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a7cae40d8da589903ee8cbf885f8fd294)`(CoreDispatcher ^ disp,DispatchedHandler ^ render,DispatchedHandler ^ finder,DispatchedHandler ^ destroy)` {#classRDDLib_1_1pdfv_1_1CRDVThread_1a7cae40d8da589903ee8cbf885f8fd294}

#### `protected HANDLE `[`m_hThread`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a5131dd8816d86d1c8aafec597f79eb9e) {#classRDDLib_1_1pdfv_1_1CRDVThread_1a5131dd8816d86d1c8aafec597f79eb9e}

#### `protected CoreDispatcher `[`m_disp`](#classRDDLib_1_1pdfv_1_1CRDVThread_1aace63a754b7ea24f5dcc9a5ba926848a) {#classRDDLib_1_1pdfv_1_1CRDVThread_1aace63a754b7ea24f5dcc9a5ba926848a}

#### `protected DispatchedHandler `[`m_render`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a3911ebb18f958073754e9d561b083b25) {#classRDDLib_1_1pdfv_1_1CRDVThread_1a3911ebb18f958073754e9d561b083b25}

#### `protected DispatchedHandler `[`m_finder`](#classRDDLib_1_1pdfv_1_1CRDVThread_1aacd90d88e6e14410192be12ddd9900a0) {#classRDDLib_1_1pdfv_1_1CRDVThread_1aacd90d88e6e14410192be12ddd9900a0}

#### `protected DispatchedHandler `[`m_destroy`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a8621d9e5c876f94d9ddaa7e83bd4689a) {#classRDDLib_1_1pdfv_1_1CRDVThread_1a8621d9e5c876f94d9ddaa7e83bd4689a}

#### `protected `[`QUEUE_NODE`](docs/wiki/RDDLib::pdfv::CRDVThread::QUEUE_NODE.md#structRDDLib_1_1pdfv_1_1CRDVThread_1_1QUEUE__NODE)` `[`queue_items`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a0e3f2655f99ad2f17e562d859e6a9240) {#classRDDLib_1_1pdfv_1_1CRDVThread_1a0e3f2655f99ad2f17e562d859e6a9240}

#### `protected int `[`queue_cur`](#classRDDLib_1_1pdfv_1_1CRDVThread_1ab61b72aed906233002a847ef6d714453) {#classRDDLib_1_1pdfv_1_1CRDVThread_1ab61b72aed906233002a847ef6d714453}

#### `protected int `[`queue_next`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a46a44fb07369ba963d88747d0cf01b5f) {#classRDDLib_1_1pdfv_1_1CRDVThread_1a46a44fb07369ba963d88747d0cf01b5f}

#### `protected `[`CRDEvent`](docs/wiki/RDDLib::pdfv::CRDEvent.md#classRDDLib_1_1pdfv_1_1CRDEvent)` `[`queue_event`](#classRDDLib_1_1pdfv_1_1CRDVThread_1ad346cbca7abe795c58f914d8af33ce37) {#classRDDLib_1_1pdfv_1_1CRDVThread_1ad346cbca7abe795c58f914d8af33ce37}

#### `protected `[`CRDLocker`](docs/wiki/RDDLib::pdfv::CRDLocker.md#classRDDLib_1_1pdfv_1_1CRDLocker)` `[`m_locker`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a49f2e8e3a01b84d1353c52faa6e176cf) {#classRDDLib_1_1pdfv_1_1CRDVThread_1a49f2e8e3a01b84d1353c52faa6e176cf}

#### `protected inline void `[`post_msg`](#classRDDLib_1_1pdfv_1_1CRDVThread_1adbfca988cf7194882b6185397da590e3)`(unsigned int mid,void * para1)` {#classRDDLib_1_1pdfv_1_1CRDVThread_1adbfca988cf7194882b6185397da590e3}

#### `protected inline bool `[`get_msg`](#classRDDLib_1_1pdfv_1_1CRDVThread_1a2ad108425a33a221ef396ecf6ba57f32)`(`[`QUEUE_NODE`](docs/wiki/RDDLib::pdfv::CRDVThread::QUEUE_NODE.md#structRDDLib_1_1pdfv_1_1CRDVThread_1_1QUEUE__NODE)` & ret)` {#classRDDLib_1_1pdfv_1_1CRDVThread_1a2ad108425a33a221ef396ecf6ba57f32}

