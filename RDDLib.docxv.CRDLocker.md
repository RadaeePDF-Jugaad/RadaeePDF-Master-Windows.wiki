---
title: RDDLib.docxv.CRDLocker

---

# RDDLib::docxv::CRDLocker






`#include <RDDOCXVThread.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDLocker](RDDLib.docxv.CRDLocker#function-crdlocker)**() |
| | **[~CRDLocker](RDDLib.docxv.CRDLocker#function-~crdlocker)**() |
| void | **[lock](RDDLib.docxv.CRDLocker#function-lock)**() |
| void | **[unlock](RDDLib.docxv.CRDLocker#function-unlock)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| CRITICAL_SECTION | **[csLocker](RDDLib.docxv.CRDLocker#variable-cslocker)**  |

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

Updated on 2026-01-12 at 15:52:22 +0100