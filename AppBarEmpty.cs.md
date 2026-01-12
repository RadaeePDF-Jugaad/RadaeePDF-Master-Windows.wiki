---
title: AppBarEmpty.cs

---

# PDFReaderPage/AppBarEmpty.cs



## Namespaces

| Name           |
| -------------- |
| **[RDPDFReader](RDPDFReader)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[RDPDFReader::AppBarEmpty](RDPDFReader.AppBarEmpty)**  |




## Source code

```csharp
using System;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;

namespace RDPDFReader
{
    class AppBarEmpty : FrameworkElement, ICommandBarElement
    {
        public AppBarEmpty() : base()
        {
        }
        public bool IsCompact { get; set; }
    }
}
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
