---
title: PDFMainPage_2AboutPage.xaml.cs

---

# PDFMainPage/PDFMainPage/AboutPage.xaml.cs



## Namespaces

| Name           |
| -------------- |
| **[RDPDFMaster](RDPDFMaster)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[RDPDFMaster::AboutPage](RDPDFMaster.AboutPage)** <br>An empty page that can be used on its own or navigated to within a Frame.  |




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

// The Blank Page item template is documented at http://go.microsoft.com/fwlink/?LinkId=234238

namespace RDPDFMaster
{
    public sealed partial class AboutPage : Page
    {
        public AboutPage()
        {
            this.InitializeComponent();
        }

        protected override void OnNavigatedTo(NavigationEventArgs e)
        {
        }

        private void backBtnTapped(Object sender, TappedRoutedEventArgs e)
        {
            Frame.GoBack();
        }

        private void OnBtnGoBack(Object sender, RoutedEventArgs e)
        {
            Frame.GoBack();
        }
    }
}
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
