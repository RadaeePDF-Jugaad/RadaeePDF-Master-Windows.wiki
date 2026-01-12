---
title: RDPDFMaster.Modules.FTS.TextBlockHelper

---

# RDPDFMaster::Modules::FTS::TextBlockHelper





## Public Functions

|                | Name           |
| -------------- | -------------- |
| string | **[GetFormattedText](classRDPDFMaster.Modules.FTS.TextBlockHelper#function-getformattedtext)**(DependencyObject obj) |
| void | **[SetFormattedText](classRDPDFMaster.Modules.FTS.TextBlockHelper#function-setformattedtext)**(DependencyObject obj, string value) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| readonly DependencyProperty | **[FormattedTextProperty](classRDPDFMaster.Modules.FTS.TextBlockHelper#variable-formattedtextproperty)**  |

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

Updated on 2026-01-12 at 11:46:16 +0100