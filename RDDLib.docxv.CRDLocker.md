---
title: RDDLib.docxv.CRDLocker

---

# RDDLib::docxv::CRDLocker






`#include <RDDOCXVThread.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRDLocker](classRDDLib.docxv.CRDLocker#function-crdlocker)**() |
| | **[~CRDLocker](classRDDLib.docxv.CRDLocker#function-~crdlocker)**() |
| void | **[lock](classRDDLib.docxv.CRDLocker#function-lock)**() |
| void | **[unlock](classRDDLib.docxv.CRDLocker#function-unlock)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| CRITICAL_SECTION | **[csLocker](classRDDLib.docxv.CRDLocker#variable-cslocker)**  |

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