---
title: RDDLib.pdf.PDFImportCtx
summary: Context handle for importing. 

---

# RDDLib::pdf::PDFImportCtx



Context handle for importing. 


`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Boolean | **[ImportPage](RDDLib.pdf.PDFImportCtx#function-importpage)**(int srcno, int dstno)<br>import a page to the document Do not forget to invoke ImportContext.Destroy() after all pages are imported.  |
| Boolean | **[ImportPage2Page](RDDLib.pdf.PDFImportCtx#function-importpage2page)**(int srcno, int dstno, [RDRect](RDDLib.comm.RDRect) rect)<br>import a page to another page.  |

## Public Functions Documentation

### function ImportPage

```cpp
inline Boolean ImportPage(
    int srcno,
    int dstno
)
```

import a page to the document Do not forget to invoke ImportContext.Destroy() after all pages are imported. 

**Parameters**: 

  * **srcno** 0 based page NO.from source Document that passed to ImportStart.
  * **dstno** 0 based page NO.to insert in this document object.


**Return**: True if successed, otherwise false

### function ImportPage2Page

```cpp
inline Boolean ImportPage2Page(
    int srcno,
    int dstno,
    RDRect rect
)
```

import a page to another page. 

**Parameters**: 

  * **srcno** 0 based page NO. from source Document that passed to ImportStart. 
  * **dstno** 0 based page NO. to insert in this document object. @rect rectangle in destno Page object, that srcno Page will display on. 


**Return**: true or false. 



 do not forget to invoke ImportContext.Destroy() after all pages are imported. 


-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100