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
| | **[CRDLocker](RDDLib.pdfv.CRDLocker#function-crdlocker)**() |
| | **[~CRDLocker](RDDLib.pdfv.CRDLocker#function-~crdlocker)**() |
| void | **[lock](RDDLib.pdfv.CRDLocker#function-lock)**() |
| void | **[unlock](RDDLib.pdfv.CRDLocker#function-unlock)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| CRITICAL_SECTION | **[csLocker](RDDLib.pdfv.CRDLocker#variable-cslocker)**  |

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

Updated on 2026-01-12 at 14:44:24 +0100