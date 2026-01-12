---
title: RDDLib.docx.DOCXDoc

---

# RDDLib::docx::DOCXDoc






`#include <RDDOCX.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DOCXDoc](RDDLib.docx.DOCXDoc#function-docxdoc)**() |
| [RD_ERROR](RDDLib.comm#enum-rd-error) | **[Open](RDDLib.docx.DOCXDoc#function-open)**(IRandomAccessStream^ stream, String^ password)<br>open document.  |
| [RD_ERROR](RDDLib.comm#enum-rd-error) | **[OpenStream](RDDLib.docx.DOCXDoc#function-openstream)**([IRDStream](RDDLib.comm.IRDStream)^ stream, String^ password)<br>Open a document in stream mode.  |
| [RD_ERROR](RDDLib.comm#enum-rd-error) | **[OpenPath](RDDLib.docx.DOCXDoc#function-openpath)**(String^ path, String ^ password)<br>open document.  |
| void | **[Close](RDDLib.docx.DOCXDoc#function-close)**()<br>Close opened document.  |
| float | **[GetPageWidth](RDDLib.docx.DOCXDoc#function-getpagewidth)**(int pageno)<br>get page width by page NO.  |
| float | **[GetPageHeight](RDDLib.docx.DOCXDoc#function-getpageheight)**(int pageno)<br>get page height by page NO.  |
| [DOCXPage](RDDLib.docx.DOCXPage) ^ | **[GetPage](RDDLib.docx.DOCXDoc#function-getpage)**(int pageno)<br>Get a [DOCXPage](RDDLib.docx.DOCXPage) object with specified page number.  |
| bool | **[ExportPDF](RDDLib.docx.DOCXDoc#function-exportpdf)**([pdf::PDFDoc](RDDLib.pdf.PDFDoc)^ pdf)<br>Export docx file to PDF file.  |

## Public Properties

|                | Name           |
| -------------- | -------------- |
| [RDPoint](RDDLib.comm.RDPoint) | **[MaxPageSize](RDDLib.docx.DOCXDoc#property-maxpagesize)** <br>max width and max height of all pages.  |
| unsigned long long | **[Handler](RDDLib.docx.DOCXDoc#property-handler)**  |
| int | **[PageCount](RDDLib.docx.DOCXDoc#property-pagecount)** <br>Get page count of the document.  |
| Boolean | **[IsOpened](RDDLib.docx.DOCXDoc#property-isopened)** <br>Get if the file is opened.  |

## Public Functions Documentation

### function DOCXDoc

```cpp
inline DOCXDoc()
```


### function Open

```cpp
inline RD_ERROR Open(
    IRandomAccessStream^ stream,
    String^ password
)
```

open document. 

**Parameters**: 

  * **stream** IRandomAccessStream object. 
  * **password** password or null. 


**Return**: error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error 



 first time, SDK try password as user password, and then try password as owner password. 


### function OpenStream

```cpp
inline RD_ERROR OpenStream(
    IRDStream^ stream,
    String^ password
)
```

Open a document in stream mode. 

**Parameters**: 

  * **stream** A [IRDStream](RDDLib.comm.IRDStream) which provides the document content
  * **password** Password if the document is a password protected document


**Return**: A [RD_ERROR](RDDLib.comm#enum-rd-error) which indicate the result of opening the document. Please refer to definition of [RD_ERROR](RDDLib.comm#enum-rd-error) class for more details

### function OpenPath

```cpp
inline RD_ERROR OpenPath(
    String^ path,
    String ^ password
)
```

open document. 

**Parameters**: 

  * **path** PDF file to be open. 
  * **password** password or null. 


**Return**: error code:

 0:succeeded, and continue

 -1:need input password

 -2:unknown encryption

 -3:damaged or invalid format

 -10:access denied or invalid file path

 others:unknown error 



 first time, SDK try password as user password, and then try password as owner password. 


### function Close

```cpp
inline void Close()
```

Close opened document. 

### function GetPageWidth

```cpp
inline float GetPageWidth(
    int pageno
)
```

get page width by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, GetPageCount()-1] 


**Return**: width value. 

### function GetPageHeight

```cpp
inline float GetPageHeight(
    int pageno
)
```

get page height by page NO. 

**Parameters**: 

  * **pageno** 0 based page NO. range:[0, GetPageCount()-1] 


**Return**: height value. 

### function GetPage

```cpp
inline DOCXPage ^ GetPage(
    int pageno
)
```

Get a [DOCXPage](RDDLib.docx.DOCXPage) object with specified page number. 

**Parameters**: 

  * **pageno** Page number of target page


**Return**: [DOCXPage](RDDLib.docx.DOCXPage) object of the docx page

### function ExportPDF

```cpp
inline bool ExportPDF(
    pdf::PDFDoc^ pdf
)
```

Export docx file to PDF file. 

**Parameters**: 

  * **doc** PDF document object. 


**Return**: true or false. 



 this function require premium license. and can only export 3 pages if demo package actived.

 docx pages will append to tail of PDF file, if PDF file is not empty.

 export to no premium license or readonly PDF Object will return false. 


## Public Property Documentation

### property MaxPageSize

```cpp
RDPoint MaxPageSize;
```

max width and max height of all pages. 

### property Handler

```cpp
unsigned long long Handler;
```


### property PageCount

```cpp
int PageCount;
```

Get page count of the document. 

### property IsOpened

```cpp
Boolean IsOpened;
```

Get if the file is opened. 

-------------------------------

Updated on 2026-01-12 at 15:52:22 +0100