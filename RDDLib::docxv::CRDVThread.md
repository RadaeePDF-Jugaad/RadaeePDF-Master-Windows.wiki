# class `RDDLib::docxv::CRDVThread` {#classRDDLib_1_1docxv_1_1CRDVThread}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CRDVThread`](#classRDDLib_1_1docxv_1_1CRDVThread_1aa92a160a32ae2cead08d609319b72c73)`()` | 
`public inline  `[`~CRDVThread`](#classRDDLib_1_1docxv_1_1CRDVThread_1a68ebf62d93ff9f4b0f57678411bc3238)`()` | 
`public inline bool `[`is_run`](#classRDDLib_1_1docxv_1_1CRDVThread_1ad106dc10b84a53c3fb43d46cc8f4a9dd)`()` | 
`public inline void `[`start`](#classRDDLib_1_1docxv_1_1CRDVThread_1abf903951b56ee77accab3f759b939d78)`()` | 
`public inline void `[`destroy`](#classRDDLib_1_1docxv_1_1CRDVThread_1af71d77df84cc1e522def5adf728b8325)`()` | 
`public void `[`render_start`](#classRDDLib_1_1docxv_1_1CRDVThread_1a8e374f546e2ec72b85af489615ed0de2)`(`[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` * blk)` | 
`public bool `[`render_end`](#classRDDLib_1_1docxv_1_1CRDVThread_1a5093abf8da5bdd906c22cbfbf4827551)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` * blk)` | 
`public `[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` * `[`render_end2`](#classRDDLib_1_1docxv_1_1CRDVThread_1a40f76a18ab5e0f18e6389214542ab078)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` * blk)` | 
`public inline void `[`find_start`](#classRDDLib_1_1docxv_1_1CRDVThread_1a1062355cdc1e2397094ba07da879b952)`(`[`CRDVFinder`](docs/wiki/RDDLib::docxv::CRDVFinder.md#classRDDLib_1_1docxv_1_1CRDVFinder)` * finder)` | 
`public inline void `[`set_callback`](#classRDDLib_1_1docxv_1_1CRDVThread_1a61fea84682900cd23a29e1433b78832c)`(CoreDispatcher ^ disp,DispatchedHandler ^ render,DispatchedHandler ^ finder,DispatchedHandler ^ destroy)` | 
`protected HANDLE `[`m_hThread`](#classRDDLib_1_1docxv_1_1CRDVThread_1a4c8e89897d456904f7d06630007fb8cd) | 
`protected CoreDispatcher `[`m_disp`](#classRDDLib_1_1docxv_1_1CRDVThread_1ab8146cb8ca69aab8f6ad914cae6ddb93) | 
`protected DispatchedHandler `[`m_render`](#classRDDLib_1_1docxv_1_1CRDVThread_1affdc94e142f7391f3bd8ed895a6608c8) | 
`protected DispatchedHandler `[`m_finder`](#classRDDLib_1_1docxv_1_1CRDVThread_1acb04e48be7df51dcc35c26a02386dadd) | 
`protected DispatchedHandler `[`m_destroy`](#classRDDLib_1_1docxv_1_1CRDVThread_1ae132a35137e776f633fe4c75266e1534) | 
`protected `[`QUEUE_NODE`](docs/wiki/RDDLib::docxv::CRDVThread::QUEUE_NODE.md#structRDDLib_1_1docxv_1_1CRDVThread_1_1QUEUE__NODE)` `[`queue_items`](#classRDDLib_1_1docxv_1_1CRDVThread_1a66302be305f68c61f74ffb17ff6e51e5) | 
`protected int `[`queue_cur`](#classRDDLib_1_1docxv_1_1CRDVThread_1a0fabf2bb7dfc5400379c1cb5dcb21873) | 
`protected int `[`queue_next`](#classRDDLib_1_1docxv_1_1CRDVThread_1a80036a37eeadf18f9db451d58fe59424) | 
`protected `[`CRDEvent`](docs/wiki/RDDLib::docxv::CRDEvent.md#classRDDLib_1_1docxv_1_1CRDEvent)` `[`queue_event`](#classRDDLib_1_1docxv_1_1CRDVThread_1a7584314d4b41ec42756fe9b19434dbdb) | 
`protected `[`CRDLocker`](docs/wiki/RDDLib::docxv::CRDLocker.md#classRDDLib_1_1docxv_1_1CRDLocker)` `[`m_locker`](#classRDDLib_1_1docxv_1_1CRDVThread_1a6a0ff7b6d67d88ad13a3e89500878b50) | 
`protected inline void `[`post_msg`](#classRDDLib_1_1docxv_1_1CRDVThread_1aa5a5ef8c24dd573b0327120197e2c902)`(unsigned int mid,void * para1)` | 
`protected inline bool `[`get_msg`](#classRDDLib_1_1docxv_1_1CRDVThread_1ad1e6fb61692bc36c3fbe1b52e523b646)`(`[`QUEUE_NODE`](docs/wiki/RDDLib::docxv::CRDVThread::QUEUE_NODE.md#structRDDLib_1_1docxv_1_1CRDVThread_1_1QUEUE__NODE)` & ret)` | 

## Members

#### `public inline  `[`CRDVThread`](#classRDDLib_1_1docxv_1_1CRDVThread_1aa92a160a32ae2cead08d609319b72c73)`()` {#classRDDLib_1_1docxv_1_1CRDVThread_1aa92a160a32ae2cead08d609319b72c73}

#### `public inline  `[`~CRDVThread`](#classRDDLib_1_1docxv_1_1CRDVThread_1a68ebf62d93ff9f4b0f57678411bc3238)`()` {#classRDDLib_1_1docxv_1_1CRDVThread_1a68ebf62d93ff9f4b0f57678411bc3238}

#### `public inline bool `[`is_run`](#classRDDLib_1_1docxv_1_1CRDVThread_1ad106dc10b84a53c3fb43d46cc8f4a9dd)`()` {#classRDDLib_1_1docxv_1_1CRDVThread_1ad106dc10b84a53c3fb43d46cc8f4a9dd}

#### `public inline void `[`start`](#classRDDLib_1_1docxv_1_1CRDVThread_1abf903951b56ee77accab3f759b939d78)`()` {#classRDDLib_1_1docxv_1_1CRDVThread_1abf903951b56ee77accab3f759b939d78}

#### `public inline void `[`destroy`](#classRDDLib_1_1docxv_1_1CRDVThread_1af71d77df84cc1e522def5adf728b8325)`()` {#classRDDLib_1_1docxv_1_1CRDVThread_1af71d77df84cc1e522def5adf728b8325}

#### `public void `[`render_start`](#classRDDLib_1_1docxv_1_1CRDVThread_1a8e374f546e2ec72b85af489615ed0de2)`(`[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` * blk)` {#classRDDLib_1_1docxv_1_1CRDVThread_1a8e374f546e2ec72b85af489615ed0de2}

#### `public bool `[`render_end`](#classRDDLib_1_1docxv_1_1CRDVThread_1a5093abf8da5bdd906c22cbfbf4827551)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` * blk)` {#classRDDLib_1_1docxv_1_1CRDVThread_1a5093abf8da5bdd906c22cbfbf4827551}

#### `public `[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` * `[`render_end2`](#classRDDLib_1_1docxv_1_1CRDVThread_1a40f76a18ab5e0f18e6389214542ab078)`(`[`IVCallback`](docs/wiki/RDDLib::docxv::IVCallback.md#interfaceRDDLib_1_1docxv_1_1IVCallback)`^ canvas,`[`CRDVBlk`](docs/wiki/RDDLib::docxv::CRDVBlk.md#classRDDLib_1_1docxv_1_1CRDVBlk)` * blk)` {#classRDDLib_1_1docxv_1_1CRDVThread_1a40f76a18ab5e0f18e6389214542ab078}

#### `public inline void `[`find_start`](#classRDDLib_1_1docxv_1_1CRDVThread_1a1062355cdc1e2397094ba07da879b952)`(`[`CRDVFinder`](docs/wiki/RDDLib::docxv::CRDVFinder.md#classRDDLib_1_1docxv_1_1CRDVFinder)` * finder)` {#classRDDLib_1_1docxv_1_1CRDVThread_1a1062355cdc1e2397094ba07da879b952}

#### `public inline void `[`set_callback`](#classRDDLib_1_1docxv_1_1CRDVThread_1a61fea84682900cd23a29e1433b78832c)`(CoreDispatcher ^ disp,DispatchedHandler ^ render,DispatchedHandler ^ finder,DispatchedHandler ^ destroy)` {#classRDDLib_1_1docxv_1_1CRDVThread_1a61fea84682900cd23a29e1433b78832c}

#### `protected HANDLE `[`m_hThread`](#classRDDLib_1_1docxv_1_1CRDVThread_1a4c8e89897d456904f7d06630007fb8cd) {#classRDDLib_1_1docxv_1_1CRDVThread_1a4c8e89897d456904f7d06630007fb8cd}

#### `protected CoreDispatcher `[`m_disp`](#classRDDLib_1_1docxv_1_1CRDVThread_1ab8146cb8ca69aab8f6ad914cae6ddb93) {#classRDDLib_1_1docxv_1_1CRDVThread_1ab8146cb8ca69aab8f6ad914cae6ddb93}

#### `protected DispatchedHandler `[`m_render`](#classRDDLib_1_1docxv_1_1CRDVThread_1affdc94e142f7391f3bd8ed895a6608c8) {#classRDDLib_1_1docxv_1_1CRDVThread_1affdc94e142f7391f3bd8ed895a6608c8}

#### `protected DispatchedHandler `[`m_finder`](#classRDDLib_1_1docxv_1_1CRDVThread_1acb04e48be7df51dcc35c26a02386dadd) {#classRDDLib_1_1docxv_1_1CRDVThread_1acb04e48be7df51dcc35c26a02386dadd}

#### `protected DispatchedHandler `[`m_destroy`](#classRDDLib_1_1docxv_1_1CRDVThread_1ae132a35137e776f633fe4c75266e1534) {#classRDDLib_1_1docxv_1_1CRDVThread_1ae132a35137e776f633fe4c75266e1534}

#### `protected `[`QUEUE_NODE`](docs/wiki/RDDLib::docxv::CRDVThread::QUEUE_NODE.md#structRDDLib_1_1docxv_1_1CRDVThread_1_1QUEUE__NODE)` `[`queue_items`](#classRDDLib_1_1docxv_1_1CRDVThread_1a66302be305f68c61f74ffb17ff6e51e5) {#classRDDLib_1_1docxv_1_1CRDVThread_1a66302be305f68c61f74ffb17ff6e51e5}

#### `protected int `[`queue_cur`](#classRDDLib_1_1docxv_1_1CRDVThread_1a0fabf2bb7dfc5400379c1cb5dcb21873) {#classRDDLib_1_1docxv_1_1CRDVThread_1a0fabf2bb7dfc5400379c1cb5dcb21873}

#### `protected int `[`queue_next`](#classRDDLib_1_1docxv_1_1CRDVThread_1a80036a37eeadf18f9db451d58fe59424) {#classRDDLib_1_1docxv_1_1CRDVThread_1a80036a37eeadf18f9db451d58fe59424}

#### `protected `[`CRDEvent`](docs/wiki/RDDLib::docxv::CRDEvent.md#classRDDLib_1_1docxv_1_1CRDEvent)` `[`queue_event`](#classRDDLib_1_1docxv_1_1CRDVThread_1a7584314d4b41ec42756fe9b19434dbdb) {#classRDDLib_1_1docxv_1_1CRDVThread_1a7584314d4b41ec42756fe9b19434dbdb}

#### `protected `[`CRDLocker`](docs/wiki/RDDLib::docxv::CRDLocker.md#classRDDLib_1_1docxv_1_1CRDLocker)` `[`m_locker`](#classRDDLib_1_1docxv_1_1CRDVThread_1a6a0ff7b6d67d88ad13a3e89500878b50) {#classRDDLib_1_1docxv_1_1CRDVThread_1a6a0ff7b6d67d88ad13a3e89500878b50}

#### `protected inline void `[`post_msg`](#classRDDLib_1_1docxv_1_1CRDVThread_1aa5a5ef8c24dd573b0327120197e2c902)`(unsigned int mid,void * para1)` {#classRDDLib_1_1docxv_1_1CRDVThread_1aa5a5ef8c24dd573b0327120197e2c902}

#### `protected inline bool `[`get_msg`](#classRDDLib_1_1docxv_1_1CRDVThread_1ad1e6fb61692bc36c3fbe1b52e523b646)`(`[`QUEUE_NODE`](docs/wiki/RDDLib::docxv::CRDVThread::QUEUE_NODE.md#structRDDLib_1_1docxv_1_1CRDVThread_1_1QUEUE__NODE)` & ret)` {#classRDDLib_1_1docxv_1_1CRDVThread_1ad1e6fb61692bc36c3fbe1b52e523b646}

