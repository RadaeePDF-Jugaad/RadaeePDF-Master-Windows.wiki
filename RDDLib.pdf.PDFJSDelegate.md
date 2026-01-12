---
title: RDDLib.pdf.PDFJSDelegate

---

# RDDLib::pdf::PDFJSDelegate






`#include <RDPDF.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[OnConsole](interfaceRDDLib.pdf.PDFJSDelegate#function-onconsole)**(int cmd, String ^ para)<br>Console command.  |
| int | **[OnAlert](interfaceRDDLib.pdf.PDFJSDelegate#function-onalert)**(int btn, String ^ msg, String ^ title)<br>Show a alert dialog on screen.  |
| bool | **[OnDocClose](interfaceRDDLib.pdf.PDFJSDelegate#function-ondocclose)**()<br>Callback when document closed.  |
| String | **[OnTmpFile](interfaceRDDLib.pdf.PDFJSDelegate#function-ontmpfile)**()<br>Generate a tmp file name that JS needed in background.  |
| void | **[OnUncaughtException](interfaceRDDLib.pdf.PDFJSDelegate#function-onuncaughtexception)**(int code, String^ msg)<br>Callback when an Uncaught exception appears.  |

## Public Functions Documentation

### function OnConsole

```cpp
void OnConsole(
    int cmd,
    String ^ para
)
```

Console command. 

**Parameters**: 

  * **cmd** *0: clear console. *1: hide console. *2: print line on sonsole. *3: show console.
  * **para** Only valid when cmd == 2;


### function OnAlert

```cpp
int OnAlert(
    int btn,
    String ^ msg,
    String ^ title
)
```

Show a alert dialog on screen. 

**Parameters**: 

  * **btn** uttons show on dialog. *0: OK *1: OK, Cancel *2: Yes, No *3: Yes, No, Cancel
  * **msg** Message to be show.
  * **title** Title to be show.


**Return**: Tbutton user clicked. Values as below: *1: OK *2: Cancel *3: No *4: Yes

### function OnDocClose

```cpp
bool OnDocClose()
```

Callback when document closed. 

**Return**: True is the Document object need save, otherwise false.

### function OnTmpFile

```cpp
String OnTmpFile()
```

Generate a tmp file name that JS needed in background. 

**Return**: Absolute path to temp path generated.

### function OnUncaughtException

```cpp
void OnUncaughtException(
    int code,
    String^ msg
)
```

Callback when an Uncaught exception appears. 

**Parameters**: 

  * **code** Error code.
  * **msg** Error message.


-------------------------------

Updated on 2026-01-12 at 11:46:16 +0100