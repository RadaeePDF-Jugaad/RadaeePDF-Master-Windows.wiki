---
title: RDDLib.pdf.sealed.PDFJSDelegateInner

---

# RDDLib::pdf::sealed::PDFJSDelegateInner





Inherits from IPDFJSDelegate

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PDFJSDelegateInner](RDDLib.pdf.sealed.PDFJSDelegateInner#function-pdfjsdelegateinner)**([PDFJSDelegate](RDDLib.pdf.PDFJSDelegate) ^ del) |
| virtual void | **[OnConsole](RDDLib.pdf.sealed.PDFJSDelegateInner#function-onconsole)**(int cmd, const char * para) |
| virtual int | **[OnAlert](RDDLib.pdf.sealed.PDFJSDelegateInner#function-onalert)**(int btn, const char * msg, const char * title) |
| virtual bool | **[OnDocClose](RDDLib.pdf.sealed.PDFJSDelegateInner#function-ondocclose)**() |
| virtual char * | **[OnTmpFile](RDDLib.pdf.sealed.PDFJSDelegateInner#function-ontmpfile)**() |
| virtual void | **[OnUncaughtException](RDDLib.pdf.sealed.PDFJSDelegateInner#function-onuncaughtexception)**(int code, const char * msg) |

## Public Functions Documentation

### function PDFJSDelegateInner

```cpp
inline PDFJSDelegateInner(
    PDFJSDelegate ^ del
)
```


### function OnConsole

```cpp
inline virtual void OnConsole(
    int cmd,
    const char * para
)
```


### function OnAlert

```cpp
inline virtual int OnAlert(
    int btn,
    const char * msg,
    const char * title
)
```


### function OnDocClose

```cpp
inline virtual bool OnDocClose()
```


### function OnTmpFile

```cpp
inline virtual char * OnTmpFile()
```


### function OnUncaughtException

```cpp
inline virtual void OnUncaughtException(
    int code,
    const char * msg
)
```


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100