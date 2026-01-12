---
title: RDDLib.docxv.CRDEvent

---

# RDDLib::docxv::CRDEvent






`#include <RDDOCXVThread.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDEvent](RDDLib.docxv.CRDEvent#function-crdevent)**() |
| | **[~CRDEvent](RDDLib.docxv.CRDEvent#function-~crdevent)**() |
| void | **[reset](RDDLib.docxv.CRDEvent#function-reset)**() |
| void | **[notify](RDDLib.docxv.CRDEvent#function-notify)**() |
| void | **[wait](RDDLib.docxv.CRDEvent#function-wait)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| HANDLE | **[m_event](RDDLib.docxv.CRDEvent#variable-m-event)**  |

## Public Functions Documentation

### function CRDEvent

```cpp
inline CRDEvent()
```


### function ~CRDEvent

```cpp
inline ~CRDEvent()
```


### function reset

```cpp
inline void reset()
```


### function notify

```cpp
inline void notify()
```


### function wait

```cpp
inline void wait()
```


## Protected Attributes Documentation

### variable m_event

```cpp
HANDLE m_event;
```


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100