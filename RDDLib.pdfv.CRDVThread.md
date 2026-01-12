---
title: RDDLib.pdfv.CRDVThread
summary: inner class 

---

# RDDLib::pdfv::CRDVThread



inner class 


`#include <RDPDFVThread.h>`

## Protected Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[QUEUE_NODE](RDDLib.pdfv.CRDVThread.QUEUE_NODE)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVThread](RDDLib.pdfv.CRDVThread#function-crdvthread)**() |
| | **[~CRDVThread](RDDLib.pdfv.CRDVThread#function-~crdvthread)**() |
| bool | **[is_run](RDDLib.pdfv.CRDVThread#function-is-run)**() |
| void | **[start](RDDLib.pdfv.CRDVThread#function-start)**() |
| void | **[destroy](RDDLib.pdfv.CRDVThread#function-destroy)**() |
| void | **[render_start](RDDLib.pdfv.CRDVThread#function-render-start)**([CRDVBlk](RDDLib.pdfv.CRDVBlk) * blk) |
| bool | **[render_end](RDDLib.pdfv.CRDVThread#function-render-end)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, [CRDVBlk](RDDLib.pdfv.CRDVBlk) * blk) |
| [CRDVBlk](RDDLib.pdfv.CRDVBlk) * | **[render_end2](RDDLib.pdfv.CRDVThread#function-render-end2)**([IVCallback](RDDLib.pdfv.IVCallback)^ canvas, [CRDVBlk](RDDLib.pdfv.CRDVBlk) * blk) |
| void | **[find_start](RDDLib.pdfv.CRDVThread#function-find-start)**([CRDVFinder](RDDLib.pdfv.CRDVFinder) * finder) |
| void | **[set_callback](RDDLib.pdfv.CRDVThread#function-set-callback)**(CoreDispatcher ^ disp, DispatchedHandler ^ render, DispatchedHandler ^ finder, DispatchedHandler ^ destroy) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| DWORD WINAPI | **[ProcWork](RDDLib.pdfv.CRDVThread#function-procwork)**(void * para) |
| void | **[post_msg](RDDLib.pdfv.CRDVThread#function-post-msg)**(unsigned int mid, void * para1) |
| bool | **[get_msg](RDDLib.pdfv.CRDVThread#function-get-msg)**([QUEUE_NODE](RDDLib.pdfv.CRDVThread.QUEUE_NODE) & ret) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| HANDLE | **[m_hThread](RDDLib.pdfv.CRDVThread#variable-m-hthread)**  |
| CoreDispatcher ^ | **[m_disp](RDDLib.pdfv.CRDVThread#variable-m-disp)**  |
| DispatchedHandler ^ | **[m_render](RDDLib.pdfv.CRDVThread#variable-m-render)**  |
| DispatchedHandler ^ | **[m_finder](RDDLib.pdfv.CRDVThread#variable-m-finder)**  |
| DispatchedHandler ^ | **[m_destroy](RDDLib.pdfv.CRDVThread#variable-m-destroy)**  |
| [QUEUE_NODE](RDDLib.pdfv.CRDVThread.QUEUE_NODE)[4096] | **[queue_items](RDDLib.pdfv.CRDVThread#variable-queue-items)**  |
| int | **[queue_cur](RDDLib.pdfv.CRDVThread#variable-queue-cur)**  |
| int | **[queue_next](RDDLib.pdfv.CRDVThread#variable-queue-next)**  |
| [CRDEvent](RDDLib.pdfv.CRDEvent) | **[queue_event](RDDLib.pdfv.CRDVThread#variable-queue-event)**  |
| [CRDLocker](RDDLib.pdfv.CRDLocker) | **[m_locker](RDDLib.pdfv.CRDVThread#variable-m-locker)**  |

## Public Functions Documentation

### function CRDVThread

```cpp
inline CRDVThread()
```


### function ~CRDVThread

```cpp
inline ~CRDVThread()
```


### function is_run

```cpp
inline bool is_run()
```


### function start

```cpp
inline void start()
```


### function destroy

```cpp
inline void destroy()
```


### function render_start

```cpp
void render_start(
    CRDVBlk * blk
)
```


### function render_end

```cpp
bool render_end(
    IVCallback^ canvas,
    CRDVBlk * blk
)
```


### function render_end2

```cpp
CRDVBlk * render_end2(
    IVCallback^ canvas,
    CRDVBlk * blk
)
```


### function find_start

```cpp
inline void find_start(
    CRDVFinder * finder
)
```


### function set_callback

```cpp
inline void set_callback(
    CoreDispatcher ^ disp,
    DispatchedHandler ^ render,
    DispatchedHandler ^ finder,
    DispatchedHandler ^ destroy
)
```


## Protected Functions Documentation

### function ProcWork

```cpp
static DWORD WINAPI ProcWork(
    void * para
)
```


### function post_msg

```cpp
inline void post_msg(
    unsigned int mid,
    void * para1
)
```


### function get_msg

```cpp
inline bool get_msg(
    QUEUE_NODE & ret
)
```


## Protected Attributes Documentation

### variable m_hThread

```cpp
HANDLE m_hThread;
```


### variable m_disp

```cpp
CoreDispatcher ^ m_disp;
```


### variable m_render

```cpp
DispatchedHandler ^ m_render;
```


### variable m_finder

```cpp
DispatchedHandler ^ m_finder;
```


### variable m_destroy

```cpp
DispatchedHandler ^ m_destroy;
```


### variable queue_items

```cpp
QUEUE_NODE[4096] queue_items;
```


### variable queue_cur

```cpp
int queue_cur;
```


### variable queue_next

```cpp
int queue_next;
```


### variable queue_event

```cpp
CRDEvent queue_event;
```


### variable m_locker

```cpp
CRDLocker m_locker;
```


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100