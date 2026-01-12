---
title: RDDLib.pdfv.CRDEvent
summary: inner class 

---

# RDDLib::pdfv::CRDEvent



inner class 


`#include <RDPDFVThread.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDEvent](classRDDLib.pdfv.CRDEvent#function-crdevent)**() |
| | **[~CRDEvent](classRDDLib.pdfv.CRDEvent#function-~crdevent)**() |
| void | **[reset](classRDDLib.pdfv.CRDEvent#function-reset)**() |
| void | **[notify](classRDDLib.pdfv.CRDEvent#function-notify)**() |
| void | **[wait](classRDDLib.pdfv.CRDEvent#function-wait)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| HANDLE | **[m_event](classRDDLib.pdfv.CRDEvent#variable-m-event)**  |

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

Updated on 2026-01-12 at 11:46:16 +0100