---
title: App.xaml.cs

---

# RDPDFMaster/App.xaml.cs



## Namespaces

| Name           |
| -------------- |
| **[RDPDFMaster](RDPDFMaster)**  |
| **[Windows::ApplicationModel](Windows.ApplicationModel)**  |
| **[Windows::ApplicationModel::Activation](Windows.ApplicationModel.Activation)**  |
| **[Windows::UI::Core::Preview](Windows.UI.Core.Preview)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[RDPDFMaster::App](RDPDFMaster.App)** <br>Provides application-specific behavior to supplement the default Application class.  |




## Source code

```csharp
using com.radaee.master;
using RDPDFReader;
using System;
using Windows.ApplicationModel;
using Windows.ApplicationModel.Activation;
using Windows.Foundation;
using Windows.UI.Core.Preview;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Navigation;

namespace RDPDFMaster
{
    sealed partial class App : Application
    {
        public static RDPDFReader.PDFReaderPage mReaderPage = null;
        public App()
        {
            Microsoft.ApplicationInsights.WindowsAppInitializer.InitializeAsync(
                Microsoft.ApplicationInsights.WindowsCollectors.Metadata |
                Microsoft.ApplicationInsights.WindowsCollectors.Session);
            this.InitializeComponent();
            this.Suspending += OnSuspending;
        }

        protected override void OnLaunched(LaunchActivatedEventArgs e)
        {

#if DEBUG
            if (System.Diagnostics.Debugger.IsAttached)
            {
                this.DebugSettings.EnableFrameRateCounter = true;
            }
#endif
            Frame rootFrame = Window.Current.Content as Frame;

            // Do not repeat app initialization when the Window already has content,
            // just ensure that the window is active
            if (rootFrame == null)
            {
                // Create a Frame to act as the navigation context and navigate to the first page
                rootFrame = new Frame();

                rootFrame.NavigationFailed += OnNavigationFailed;

                if (e.PreviousExecutionState == ApplicationExecutionState.Terminated)
                {
                    //TODO: Load state from previously suspended application
                }

                // Place the frame in the current Window
                Window.Current.Content = rootFrame;
            }

            if (rootFrame.Content == null)
            {
                // When the navigation stack isn't restored navigate to the first page,
                // configuring the new page by passing required information as a navigation
                // parameter
                rootFrame.Navigate(typeof(PDFMainPage), e.Arguments);
            }
            // Ensure the current window is active
            Window.Current.Activate();
            PDFGlobal.init();
            Windows.UI.Core.Preview.SystemNavigationManagerPreview.GetForCurrentView().CloseRequested += CloseRequested;
        }
        private void CloseRequested(object sender, SystemNavigationCloseRequestedPreviewEventArgs e)
        {
            if (mReaderPage != null)
            {
                mReaderPage.OnAppClose(e);
            }
            else
            {
                Deferral deferral = e.GetDeferral();
                deferral.Complete();
            }
        }

        void OnNavigationFailed(object sender, NavigationFailedEventArgs e)
        {
            throw new Exception("Failed to load Page " + e.SourcePageType.FullName);
        }

        private void OnSuspending(object sender, SuspendingEventArgs e)
        {
            if (mReaderPage != null)
            {
                mReaderPage.vClose(true);
                mReaderPage = null;
            }
            var deferral = e.SuspendingOperation.GetDeferral();
            //TODO: Save application state and stop any background activity
            deferral.Complete();
        }

        public static void SetPage(RDPDFReader.PDFReaderPage page) {
            mReaderPage = page;
        }
    }
}
```


-------------------------------

Updated on 2026-01-12 at 11:46:17 +0100
