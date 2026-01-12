---
title: RDPDFMaster.App
summary: Provides application-specific behavior to supplement the default Application class. 

---

# RDPDFMaster::App



Provides application-specific behavior to supplement the default Application class. 

Inherits from Application

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[App](RDPDFMaster.App#function-app)**()<br>Initializes the singleton application object.  |
| void | **[SetPage](RDPDFMaster.App#function-setpage)**([RDPDFReader.PDFReaderPage](RDPDFReader.PDFReaderPage) page) |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| override void | **[OnLaunched](RDPDFMaster.App#function-onlaunched)**(LaunchActivatedEventArgs e)<br>Invoked when the application is launched normally by the end user.  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [RDPDFReader.PDFReaderPage](RDPDFReader.PDFReaderPage) | **[mReaderPage](RDPDFMaster.App#variable-mreaderpage)**  |

## Public Functions Documentation

### function App

```csharp
App()
```

Initializes the singleton application object. 

This is the first line of authored code executed, and as such is the logical equivalent of main() or WinMain(). 


### function SetPage

```csharp
static void SetPage(
    RDPDFReader.PDFReaderPage page
)
```


## Protected Functions Documentation

### function OnLaunched

```csharp
override void OnLaunched(
    LaunchActivatedEventArgs e
)
```

Invoked when the application is launched normally by the end user. 

**Parameters**: 

  * **e** Details about the launch request and process.


Other entry points will be used such as when the application is launched to open a specific file.


## Public Attributes Documentation

### variable mReaderPage

```csharp
static RDPDFReader.PDFReaderPage mReaderPage = null;
```


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100