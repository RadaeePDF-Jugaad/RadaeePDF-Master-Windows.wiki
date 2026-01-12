---
title: RDPDFReader.annotui.PopSearch

---

# RDPDFReader::annotui::PopSearch





Inherits from UserControl

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PopSearch](RDPDFReader.annotui.PopSearch#function-popsearch)**() |
| void | **[init](RDPDFReader.annotui.PopSearch#function-init)**(RoutedEventHandler callback) |
| bool | **[IsCase](RDPDFReader.annotui.PopSearch#function-iscase)**() |
| bool | **[IsWhole](RDPDFReader.annotui.PopSearch#function-iswhole)**() |
| String | **[getKey](RDPDFReader.annotui.PopSearch#function-getkey)**() |
| void | **[SwitchFTSMode](RDPDFReader.annotui.PopSearch#function-switchftsmode)**(bool activate, RoutedEventHandler searchEventHandler, RoutedEventHandler closeEventHandler) |
| void | **[EnableFTSMode](RDPDFReader.annotui.PopSearch#function-enableftsmode)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [FTSClickCallback](RDPDFReader.annotui#function-ftsclickcallback) | **[mFTSClicked](RDPDFReader.annotui.PopSearch#variable-mftsclicked)**  |

## Public Functions Documentation

### function PopSearch

```csharp
PopSearch()
```


### function init

```csharp
void init(
    RoutedEventHandler callback
)
```


### function IsCase

```csharp
bool IsCase()
```


### function IsWhole

```csharp
bool IsWhole()
```


### function getKey

```csharp
String getKey()
```


### function SwitchFTSMode

```csharp
void SwitchFTSMode(
    bool activate,
    RoutedEventHandler searchEventHandler,
    RoutedEventHandler closeEventHandler
)
```


### function EnableFTSMode

```csharp
void EnableFTSMode()
```


## Public Attributes Documentation

### variable mFTSClicked

```csharp
FTSClickCallback mFTSClicked;
```


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100