---
title: dllmain.cpp

---

# RDDLIb/dllmain.cpp



## Functions

|                | Name           |
| -------------- | -------------- |
| BOOL APIENTRY | **[DllMain](Files/dllmain_8cpp.md#function-dllmain)**(HMODULE , DWORD ul_reason_for_call, LPVOID ) |


## Functions Documentation

### function DllMain

```cpp
BOOL APIENTRY DllMain(
    HMODULE ,
    DWORD ul_reason_for_call,
    LPVOID 
)
```




## Source code

```cpp
#include "pch.h"

BOOL APIENTRY DllMain(HMODULE /* hModule */, DWORD ul_reason_for_call, LPVOID /* lpReserved */)
{
    switch (ul_reason_for_call)
    {
    case DLL_PROCESS_ATTACH:
    case DLL_THREAD_ATTACH:
        break;
    case DLL_THREAD_DETACH:
    case DLL_PROCESS_DETACH:
        break;
    }
    return TRUE;
}
```


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100
