# Build Charming Mobile Apps

These libraries exist to simplify building mobile apps across Windows and Xamarin platforms. We provide a consistent API based on the Universal Windows Platform which uses the platform specific implementations of each function.
Currently functionality is split into two libraries:-
* [[InTheHand.dll]] - Package information, DisplayInformation, PowerManager, Sharing and running native tasks - Phone, SMS, Email etc
* [[InTheHand.UI.dll]] - Contains UI specific functionality such as MessageDialog, StatusBar and SettingsPane

Each NuGet package contains a PCL containing the shared API and specific implementations for Windows Phone 8.0, Windows Phone 8.1, Windows Phone Silverlight 8.1, Windows 8.1, Windows UWP, Xamarin iOS and Xamarin Android