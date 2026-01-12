---
title: RDPDFMaster.Modules.FTS.TextBlockHelper

---

# RDPDFMaster::Modules::FTS::TextBlockHelper





## Public Functions

|                | Name           |
| -------------- | -------------- |
| string | **[GetFormattedText](RDPDFMaster.Modules.FTS.TextBlockHelper#function-getformattedtext)**(DependencyObject obj) |
| void | **[SetFormattedText](RDPDFMaster.Modules.FTS.TextBlockHelper#function-setformattedtext)**(DependencyObject obj, string value) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| readonly DependencyProperty | **[FormattedTextProperty](RDPDFMaster.Modules.FTS.TextBlockHelper#variable-formattedtextproperty)**  |

## Public Functions Documentation

### function GetFormattedText

```csharp
static string GetFormattedText(
    DependencyObject obj
)
```


### function SetFormattedText

```csharp
static void SetFormattedText(
    DependencyObject obj,
    string value
)
```


## Public Attributes Documentation

### variable FormattedTextProperty

```csharp
static readonly DependencyProperty FormattedTextProperty                                                             =
DependencyProperty.RegisterAttached("FormattedText", typeof(string), typeof(TextBlockHelper),
new PropertyMetadata(string.Empty, FormattedTextChanged));
```


-------------------------------

Updated on 2026-01-12 at 14:44:24 +0100