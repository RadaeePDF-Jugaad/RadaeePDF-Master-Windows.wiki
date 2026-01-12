---
title: RDDLib.pdfv.CRDLocker
summary: inner class 

---

# RDDLib::pdfv::CRDLocker



inner class 


`#include <RDPDFVThread.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDLocker](classRDDLib.pdfv.CRDLocker#function-crdlocker)**() |
| | **[~CRDLocker](classRDDLib.pdfv.CRDLocker#function-~crdlocker)**() |
| void | **[lock](classRDDLib.pdfv.CRDLocker#function-lock)**() |
| void | **[unlock](classRDDLib.pdfv.CRDLocker#function-unlock)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| CRITICAL_SECTION | **[csLocker](classRDDLib.pdfv.CRDLocker#variable-cslocker)**  |

## Public Functions Documentation

### function CRDLocker

```cpp
inline CRDLocker()
```


### function ~CRDLocker

```cpp
inline ~CRDLocker()
```


### function lock

```cpp
inline void lock()
```


### function unlock

```cpp
inline void unlock()
```


## Protected Attributes Documentation

### variable csLocker

```cpp
CRITICAL_SECTION csLocker;
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100