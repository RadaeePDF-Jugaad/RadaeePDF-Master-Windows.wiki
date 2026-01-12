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
| struct | **[QUEUE_NODE](Classes/structRDDLib.pdfv.CRDVThread.QUEUE__NODE.md)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDVThread](Classes/classRDDLib.pdfv.CRDVThread.md#function-crdvthread)**() |
| | **[~CRDVThread](Classes/classRDDLib.pdfv.CRDVThread.md#function-~crdvthread)**() |
| bool | **[is_run](Classes/classRDDLib.pdfv.CRDVThread.md#function-is-run)**() |
| void | **[start](Classes/classRDDLib.pdfv.CRDVThread.md#function-start)**() |
| void | **[destroy](Classes/classRDDLib.pdfv.CRDVThread.md#function-destroy)**() |
| void | **[render_start](RDDLib.pdfv.CRDVBlk) * blk) |
| bool | **[render_end](RDDLib.pdfv.CRDVBlk) * blk) |
| [CRDVBlk](RDDLib.pdfv.CRDVBlk) * blk) |
| void | **[find_start](RDDLib.pdfv.CRDVFinder) * finder) |
| void | **[set_callback](Classes/classRDDLib.pdfv.CRDVThread.md#function-set-callback)**(CoreDispatcher ^ disp, DispatchedHandler ^ render, DispatchedHandler ^ finder, DispatchedHandler ^ destroy) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| DWORD WINAPI | **[ProcWork](Classes/classRDDLib.pdfv.CRDVThread.md#function-procwork)**(void * para) |
| void | **[post_msg](Classes/classRDDLib.pdfv.CRDVThread.md#function-post-msg)**(unsigned int mid, void * para1) |
| bool | **[get_msg](Classes/classRDDLib.pdfv.CRDVThread.md#function-get-msg)**([QUEUE_NODE](Classes/structRDDLib.pdfv.CRDVThread.QUEUE__NODE.md) & ret) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| HANDLE | **[m_hThread](Classes/classRDDLib.pdfv.CRDVThread.md#variable-m-hthread)**  |
| CoreDispatcher | **[m_disp](Classes/classRDDLib.pdfv.CRDVThread.md#variable-m-disp)**  |
| DispatchedHandler | **[m_render](Classes/classRDDLib.pdfv.CRDVThread.md#variable-m-render)**  |
| DispatchedHandler | **[m_finder](Classes/classRDDLib.pdfv.CRDVThread.md#variable-m-finder)**  |
| DispatchedHandler | **[m_destroy](Classes/classRDDLib.pdfv.CRDVThread.md#variable-m-destroy)**  |
| [QUEUE_NODE](Classes/structRDDLib.pdfv.CRDVThread.QUEUE__NODE.md)[4096] | **[queue_items](Classes/classRDDLib.pdfv.CRDVThread.md#variable-queue-items)**  |
| int | **[queue_cur](Classes/classRDDLib.pdfv.CRDVThread.md#variable-queue-cur)**  |
| int | **[queue_next](Classes/classRDDLib.pdfv.CRDVThread.md#variable-queue-next)**  |
| [CRDEvent](RDDLib.pdfv.CRDEvent) | **[queue_event](Classes/classRDDLib.pdfv.CRDVThread.md#variable-queue-event)**  |
| [CRDLocker](RDDLib.pdfv.CRDLocker) | **[m_locker](Classes/classRDDLib.pdfv.CRDVThread.md#variable-m-locker)**  |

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
CoreDispatcher m_disp;
```


### variable m_render

```cpp
DispatchedHandler m_render;
```


### variable m_finder

```cpp
DispatchedHandler m_finder;
```


### variable m_destroy

```cpp
DispatchedHandler m_destroy;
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

Updated on 2026-01-12 at 11:46:16 +0100