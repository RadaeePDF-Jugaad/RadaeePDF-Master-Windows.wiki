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
| | **[CRDEvent](RDDLib.pdfv.CRDEvent#function-crdevent)**() |
| | **[~CRDEvent](RDDLib.pdfv.CRDEvent#function-~crdevent)**() |
| void | **[reset](RDDLib.pdfv.CRDEvent#function-reset)**() |
| void | **[notify](RDDLib.pdfv.CRDEvent#function-notify)**() |
| void | **[wait](RDDLib.pdfv.CRDEvent#function-wait)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| HANDLE | **[m_event](RDDLib.pdfv.CRDEvent#variable-m-event)**  |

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

Updated on 2026-01-12 at 15:52:22 +0100