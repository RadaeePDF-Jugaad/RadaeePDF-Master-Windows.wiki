---
title: DlgError.xaml.cs

---

# PDFMainPage/DlgError.xaml.cs



## Namespaces

| Name           |
| -------------- |
| **[RDPDFReader](RDPDFReader)**  |
| **[RDPDFReader::Dialogs](RDPDFReader.Dialogs)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[RDPDFReader::Dialogs::DlgError](RDPDFReader.Dialogs.DlgError)**  |




## Source code

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Runtime.InteropServices.WindowsRuntime;
using Windows.Foundation;
using Windows.Foundation.Collections;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Data;
using Windows.UI.Xaml.Input;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Navigation;

// https://go.microsoft.com/fwlink/?LinkId=234238 上介绍了“内容对话框”项模板

namespace RDPDFReader.Dialogs
{
    public sealed partial class DlgError : ContentDialog
    {
        public String m_msg;
        public DlgError()
        {
            this.InitializeComponent();
        }

        private void ContentDialog_PrimaryButtonClick(ContentDialog sender, ContentDialogButtonClickEventArgs args)
        {
        }

        private void ContentDialog_SecondaryButtonClick(ContentDialog sender, ContentDialogButtonClickEventArgs args)
        {
        }

        private void ContentDialog_Loaded(object sender, RoutedEventArgs e)
        {
            mText.Text = m_msg;
        }
    }
}
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
