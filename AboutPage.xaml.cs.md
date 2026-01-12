---
title: AboutPage.xaml.cs

---

# RDPDFMaster/AboutPage.xaml.cs



## Namespaces

| Name           |
| -------------- |
| **[PDFViewerSDK_Win10](PDFViewerSDK_Win10)**  |
| **[System](System)**  |
| **[System::Collections::Generic](System.Collections.Generic)**  |
| **[System::IO](System.IO)**  |
| **[System::Linq](System.Linq)**  |
| **[System::Runtime::InteropServices::WindowsRuntime](System.Runtime.InteropServices.WindowsRuntime)**  |
| **[Windows::Foundation::Collections](Windows.Foundation.Collections)**  |
| **[Windows::UI::Xaml::Controls::Primitives](Windows.UI.Xaml.Controls.Primitives)**  |
| **[Windows::UI::Xaml::Data](Windows.UI.Xaml.Data)**  |
| **[Windows::UI::Xaml::Navigation](Windows.UI.Xaml.Navigation)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[PDFViewerSDK_Win10::AboutPage](PDFViewerSDK_Win10.AboutPage)** <br>An empty page that can be used on its own or navigated to within a Frame.  |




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

namespace PDFViewerSDK_Win10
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
