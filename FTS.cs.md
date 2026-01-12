---
title: FTS.cs

---

# Modules/FTS.cs



## Namespaces

| Name           |
| -------------- |
| **[RDPDFMaster](RDPDFMaster)**  |
| **[RDPDFMaster::Modules](RDPDFMaster.Modules)**  |
| **[RDPDFMaster::Modules::FTS](RDPDFMaster.Modules.FTS)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[RDPDFMaster::Modules::FTS::FTS](RDPDFMaster.Modules.FTS.FTS)**  |




## Source code

```csharp
namespace RDPDFMaster.Modules.FTS
{
    public class FTS
    {
        public int PageIndex { get; set; }
        public int PageNumber { get; set; }
        public int Occurrences { get; set; }

        public double RectTop { get; set; }
        public double RectLeft { get; set; }
        public double RectRight { get; set; }
        public double RectBottom { get; set; }

        public string Text { get; set; }
        public string Snippet { get; set; }
        public string Document { get; set; }
    }
}
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
