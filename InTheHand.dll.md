
# InTheHand


## ApplicationModel.Calls.PhoneCallManager

Provides methods for launching the built-in phone call UI.


### M:InTheHand.ShowPhoneCallUI(phoneNumber, displayName)

Launches the built-in phone call UI with the specified phone number and display name.

| Name | Description |
| ---- | ----------- |
| phoneNumber | *System.String*<br>A phone number. This should be in international format e.g. +12345678901 |
| displayName | *System.String*<br>A display name. |

### M:InTheHand.ShowPhoneCallUI(phoneNumber, displayName, promptUser)

Launches the built-in phone call UI with the specified phone number and display name.

| Name | Description |
| ---- | ----------- |
| phoneNumber | *System.String*<br>A phone number. This should be in international format e.g. +12345678901 |
| displayName | *System.String*<br>A display name. |
| promptUser | *System.Boolean*<br>A value indicating whether to prompt the user first. Not supported on Windows platforms. |

## ApplicationModel.Capability

Application Capabilities


### F:InTheHand.Appointments

The Appointments capability provides access to the user’s appointment store. This capability allows read access to appointments obtained from the synced network accounts and to other apps that write to the appointment store With this capability, your app can create new calendars and write appointments to calendars that it creates.


### F:InTheHand.Contacts

The Contacts capability provides access to the aggregated view of the contacts from various contacts stores. This capability gives the app limited access (network permitting rules apply) to contacts that were synced from various networks and the local contact store.


### F:InTheHand.DocumentsLibrary

The DocumentsLibrary capability provides programmatic access to the user's Documents, filtered to the file type associations declared in the package manifest, to support offline access to OneDrive. For example, if a DOC reader app declared a .doc file type association, it can open .doc files in Documents, but not other types of files.


### F:InTheHand.EnterpriseAuthentication




### F:InTheHand.Internet

Application requires network access.


### F:InTheHand.Music

The MusicLibrary capability provides programmatic access to the user's Music, allowing the app to enumerate and access all files in the library without user interaction This capability is typically used in jukebox apps that need to access the entire Music library.


### F:InTheHand.PhoneDialer

Application requires the ability to make phone calls. Silverlight Only


### F:InTheHand.Pictures

The PicturesLibrary capability provides programmatic access to the user's Pictures, allowing the app to enumerate and access all files in the library without user interaction. This capability is typically used in photo playback apps that need to access the entire Pictures library.


### F:InTheHand.PushNotification

Application requires access to push notifications. Silverlight Only


### F:InTheHand.RemovableStorage

The RemovableStorage capability provides programmatic access to files on removable storage, such as USB keys and external hard drives, filtered to the file type associations declared in the package manifest. For example, if a DOC reader app declared a .doc file type association, it can open .doc files on the removable storage device, but not other types of files. Be careful when declaring this capability, because users may include a variety of info in their removable storage devices, and will expect the app to provide a valid justification for programmatic access to the removable storage for the entire file type.


### F:InTheHand.SharedUserCertificates




### F:InTheHand.SpeechRecognition

Silverlight Only


### F:InTheHand.Videos

The VideosLibrary capability provides programmatic access to the user's Videos, allowing the app to enumerate and access all files in the library without user interaction. This capability is typically used in movie playback apps that need access to the entire Videos library.


### F:InTheHand.Voip

Silverlight Only


### F:InTheHand.Wallet

Silverlight Only


## ApplicationModel.Chat.ChatMessage

Represents a chat message.


### M:InTheHand.#ctor

Creates a new instance of the class.


### .Body

Gets or sets the body of the chat message.


### .Recipients

Gets the list of recipients of the message.


## ApplicationModel.Chat.ChatMessageManager

Provides methods for managing chat messages.


### M:InTheHand.ShowComposeSmsMessageAsync(message)

Shows the compose SMS dialog, pre-populated with data from the supplied ChatMessage object, allowing the user to send an SMS message.

| Name | Description |
| ---- | ----------- |
| message | *InTheHand.ApplicationModel.Chat.ChatMessage*<br>The chat message. |


#### Returns

An asynchronous action.


## ApplicationModel.DataTransfer.Clipboard

Gets and sets information from the clipboard object.


### M:InTheHand.Clear

Removes all data from the Clipboard.


### E:InTheHand.ContentChanged

Occurs when the data stored in the Clipboard changes.


### M:InTheHand.GetContent

Gets the current content that is stored in the clipboard object.


#### Returns

Contains the content of the Clipboard.


### M:InTheHand.SetContent(content)

Sets the current content that is stored in the clipboard object.

| Name | Description |
| ---- | ----------- |
| content | *InTheHand.ApplicationModel.DataTransfer.DataPackage*<br>Contains the content of the clipboard. If NULL, the clipboard is emptied. |

## ApplicationModel.DataTransfer.DataPackage

Contains the data that a user wants to exchange with another app.


### M:InTheHand.#ctor

Constructor that creates a new .


### M:InTheHand.GetView

Returns a object. This object is a read-only copy of the object.


#### Returns

The object that is a read-only copy of the object.


### .Properties

Allows you to get and set properties like the title of the content being shared.


### M:InTheHand.SetApplicationLink(value)

Sets the application link that a contains.

| Name | Description |
| ---- | ----------- |
| value | *System.Uri*<br>A URI with a scheme that isn't http or https that's handled by the source app.  |


#### Remarks

Whenever possible, you should set this property. This URI represents a deep link that takes the user back to the currently displayed content. A source app provides a value for this property, and a target app reads the value. Use this property to indicate the source of the shared content. The scheme of this URI must not be http or https. The app sharing this URI must be capable of being the default handler, although it may not be set as the default handler.


### M:InTheHand.SetData(formatId, value)

Sets the data contained in the DataPackage.

| Name | Description |
| ---- | ----------- |
| formatId | *System.String*<br>Specifies the format of the data. We recommend that you set this value by using the StandardDataFormats class. |
| value | *System.Object*<br>Specifies the content that the DataPackage contains. |

### M:InTheHand.SetDataProvider(formatId, delayRenderer)

Sets a delegate to handle requests from the target app.

| Name | Description |
| ---- | ----------- |
| formatId | *System.String*<br>Specifies the format of the data. We recommend that you set this value by using the StandardDataFormats class. |
| delayRenderer | *InTheHand.ApplicationModel.DataTransfer.DataProviderHandler*<br>A delegate that is responsible for processing requests from a target app. |

### M:InTheHand.SetText(value)

Sets the text that a contains.

| Name | Description |
| ---- | ----------- |
| value | *System.String*<br>The text. |

### M:InTheHand.SetWebLink(value)

Sets the web link that a contains.

| Name | Description |
| ---- | ----------- |
| value | *System.Uri*<br>A URI with an http or https scheme that corresponds to the content being displayed to the user. |


#### Remarks

Whenever possible, you should set this property. A source app provides a value for this property, and a target app reads the value. Use this property to indicate the source of the shared content.


## ApplicationModel.DataTransfer.DataPackagePropertySet

Defines a set of properties to use with a object.


### .Description

Gets or sets text that describes the contents of the .


#### Remarks

We recommend adding a description to a DataPackage object if you can. Target apps can use this description to help users identify what content they're sharing.


### .Title

Gets or sets the text that displays as a title for the contents of the object.


## ApplicationModel.DataTransfer.DataPackagePropertySetView

Gets the set of properties of a object.


### .Description

Gets the text that describes the contents of the .


### .Title

Gets the text that displays as a title for the contents of the object.


## ApplicationModel.DataTransfer.DataPackageView

A read-only version of a . Apps that receive shared content get this object when acquiring content.


### .AvailableFormats

Returns the formats the contains.


### M:InTheHand.Contains(formatId)

Checks to see if the contains a specific data format.

| Name | Description |
| ---- | ----------- |
| formatId | *System.String*<br>The name of the format. |


#### Returns

True if the contains the format; false otherwise.


### M:InTheHand.GetApplicationLinkAsync

Gets the application link in the object.


#### Returns




### M:InTheHand.GetDataAsync(formatId)

Gets the data contained in the .

| Name | Description |
| ---- | ----------- |
| formatId | *System.String*<br>The format of the data. |


#### Returns

The data.


### M:InTheHand.GetTextAsync

Gets the text in the object.


#### Returns




### M:InTheHand.GetWebLinkAsync

Gets the web link in the object.


#### Returns




### .Properties

Gets a object, which contains a read-only set of properties for the data in the object.


## ApplicationModel.DataTransfer.DataProviderHandler

Provides data when the target app requests it, instead of including the data in the DataPackage ahead of time. DataProviderHandler is used when the source app wants to avoid unnecessary work that is resource intensive, such as performing format conversions.

| Name | Description |
| ---- | ----------- |
| request | *Unknown type*<br>Contains the data that the user wants to share. |

## ApplicationModel.DataTransfer.DataProviderRequest

An object of this type is passed to the delegate.


### .FormatId

Specifies the format id.


### M:InTheHand.SetData(value)

Sets the content of the DataPackage to be shared with a target app.

| Name | Description |
| ---- | ----------- |
| value | *System.Object*<br>The object associated with a particular format in the DataPackage. |

## ApplicationModel.DataTransfer.DataRequest

Lets your app supply the content the user wants to share or specify a message, if an error occurs.


### .Data

Sets or gets a DataPackage object that contains the content a user wants to share.


## ApplicationModel.DataTransfer.DataRequestedEventArgs

Contains information about the DataRequested event. The system fires this event when the user invokes the Share UI.


### .Request

Enables you to get the DataRequest object and either give it data or a failure message.


## ApplicationModel.DataTransfer.DataTransferManager

Programmatically initiates an exchange of content with other apps.


#### Remarks

The class is a static class that you use to initiate sharing operations. To use the class, first call the method. This method returns the object that is specific to the active window. Next, you need to add an event listener for the datarequested event to the object. This event is fired when your app starts a share operation programmatically. The DataTransferManager class includes a method, which you can use to programmatically start a share operation. In general, we recommend against using this method. Users expect to initiate share operations by using the Share charm—when you launch the operation programmatically, you can create an inconsistent user experience. We include the method because there are a few scenarios in which the user might not recognize opportunities to share. A good example is when the user achieves a high score in a game.The class also has a event. Use this event when you want to capture what applications a user selects when sharing content from your app.


### E:InTheHand.DataRequested

Occurs when a share operation starts.


#### Remarks

This event is fired when a sharing operation starts. To handle this event, you need to add an event listener to the object for the active window. You can get this object through the method. When handling a datarequested event, the most important property you need to be aware of is its request property. This property contains a object. Your app uses this object to provide the data that the user wants to share with a selected target app.


### M:InTheHand.GetForCurrentView

Returns the object associated with the current window.


#### Returns

The object associated with the current window.


### M:InTheHand.ShowShareUI

Programmatically initiates the user interface for sharing content with another app.


### E:InTheHand.TargetApplicationChosen

Occurs when the user chooses a target app in a Share operation.


#### Remarks

When the user chooses a target app to share content with, the system fires a TargetApplicationChosen event. The app receiving the event can use this event to record information about the target app for business intelligence. A common use of this event is to record which applications are used to complete different sharing actions, which in turn can help the source app create better experiences for the user.


## ApplicationModel.DataTransfer.StandardDataFormats

Contains static properties that return string values. Each string corresponds to a known format ID. Use this class to avoid errors in using string constants to specify data formats.


### .ApplicationLink

A read-only property that returns the format ID string value corresponding to the Uniform Resource Identifier (URI) format.


### .Text

A read-only property that returns the format ID string value corresponding to the Text format.


### .WebLink

A read-only property that returns the format ID string value corresponding to the Uniform Resource Identifier (URI) format.


## ApplicationModel.DataTransfer.TargetApplicationChosenEventArgs

Contains information about the target app the user chose to share content with. To get this object, you must handle the TargetApplicationChosen event.


### .ApplicationName

Contains the name of the app that the user chose to share content with.


## ApplicationModel.DesignMode

Enables you to detect whether your app is in design mode in a visual designer.


### .DesignModeEnabled

Gets a value that indicates whether the process is running in design mode.


## ApplicationModel.DeviceCapability

Device capabilities allow your app to access peripheral and internal devices. Device capabilities are specified with the DeviceCapability element in your app package manifest. This element may require additional child elements and some device capabilities need to be added to the package manifest manually


### F:InTheHand.Bluetooth

The bluetooth device capability enables access to APIs in the Windows.Devices.Bluetooth.GenericAttributeProfile and Windows.Devices.Bluetooth.Rfcomm namespaces.


### F:InTheHand.Camera

The Camera capability provides access to the video feed of a built-in camera or external webcam, which allows the app to capture photos and videos. On Windows, apps must handle the case where the user has disabled the camera from the Settings charm.


### F:InTheHand.HumanInterfaceDevice

The HumanInterfaceDevice device capability enables access to APIs in the Windows.Devices.HumanInterfaceDevice namespace. This namespace lets your app access devices that support the Human Interface Device (HID) protocol.


### F:InTheHand.Location

The Location capability provides access to location functionality, which you get from dedicated hardware like a GPS sensor in the PC or is derived from available network info. Apps must handle the case where the user has disabled location services from settings.


### F:InTheHand.Microphone

The Microphone capability provides access to the microphone’s audio feed, which allows the app to record audio from connected microphones.


### F:InTheHand.PointOfService

The PointOfService device capability enables access to APIs in the Windows.Devices.PointOfService namespace. This namespace lets your Windows Store app access Point of Service (POS) barcode scanners and magnetic stripe readers. The namespace provides a vendor-neutral interface for accessing POS devices from various manufacturers from a Windows Store app.


### F:InTheHand.Proximity

The Proximity capability enables multiple devices in close proximity to communicate with one another. This capability is typically used in casual multi-player games and in apps that exchange information. Devices attempt to use the communication technology that provides the best possible connection, including Bluetooth, WiFi, and the internet. This capability is used only to initiate communication between the devices.


### F:InTheHand.Sensors

Application requires access to the accelerometer. Silverlight Only


### F:InTheHand.Usb

The Usb device capability enables access to APIs in the Windows.Devices.Usb namespace. By using the namespace, you can write an app that talks to a custom USB device. "Custom" in this context means, a peripheral device for which Microsoft does not provide an in-box class driver.


## ApplicationModel.Email.EmailManager

Allows an application to launch the email application with a new message displayed. Use this to allow users to send email from your application.


### M:InTheHand.ShowComposeNewEmailAsync(message)

Launches the email application with a new message displayed.

| Name | Description |
| ---- | ----------- |
| message | *InTheHand.ApplicationModel.Email.EmailMessage*<br> |


#### Returns




## ApplicationModel.Email.EmailMessage

Represents an email message.


### M:InTheHand.#ctor

Creates an instance of the class.


### .Bcc

Gets the recipients BCC'd to the email message.


### .Body

Gets or sets the body of the email message.


### .CC

Gets the recipients CC'd to the email message.


### .Subject

Gets or sets the subject of the email message.


### .To

Gets the direct recipients of the email message.


## ApplicationModel.Email.EmailRecipient

Represents an email recipient.


### M:InTheHand.#ctor

Initializes an instance of the EmailRecipient class.


### M:InTheHand.#ctor(address)

Initializes an instance of the EmailRecipient class.

| Name | Description |
| ---- | ----------- |
| address | *System.String*<br>The address of the recipient. |

### M:InTheHand.#ctor(address, name)

Initializes an instance of the EmailRecipient class.

| Name | Description |
| ---- | ----------- |
| address | *System.String*<br>The address of the recipient. |
| name | *System.String*<br>The name of the recipient. |

### .Address

Gets or sets the address of the email recipient.


### .Name

Gets or sets the name of the email recipient.


## ApplicationModel.Package

Provides information about a package.


### .Capabilities

Application capabilities requested by the package.


### .Current

Gets the package for the current app.


### .DeviceCapabilities

Device capabilities requested by the package.


### .DisplayName

Gets the display name of the package.


### .Id

Gets the package identity of the current package.


### .InstalledDate

Gets the date the application package was installed on the user's phone.


### .IsDevelopmentMode

Indicates whether the package is installed in development mode.


#### Remarks

A Boolean value that indicates whether the package is installed in development mode. TRUE indicates that the package is installed in development mode; otherwise FALSE.


### .Logo

Gets the logo of the package.


### .ApplicationModel.PackageId.FullName

Gets the name of the package.


### .ApplicationModel.PackageId.Name

Gets the name of the package.


### .ApplicationModel.PackageId.Version

Gets the package version info.


## ApplicationModel.PackageVersionExtensions

Provides interoperability between Windows Runtime and .NET types.


## ApplicationModel.Store.CurrentApp

Defines methods and properties you can use to get license and listing info about the current app and perform in-app purchases.


### .AppId

Gets the GUID generated by the Windows Store when your app has been certified for listing in the Windows Store.


### M:InTheHand.RequestDetailsAsync

Creates the async operation that enables the user to view the app details.


#### Returns




### M:InTheHand.RequestReviewAsync

Creates the async operation that enables the user to review the current app.


#### Returns




## Graphics.Display.DisplayInformation

Monitors and controls physical display information. The class provides events to allow clients to monitor for changes in the display.


### M:InTheHand.GetForCurrentView

Gets the current physical display information.


#### Returns




### .RawDpiX

Gets the raw dots per inch (DPI) along the x axis of the display monitor.


### .RawDpiY

Gets the raw dots per inch (DPI) along the y axis of the display monitor.


### .RawPixelsPerViewPixel

Gets a value representing the number of raw (physical) pixels for each view (layout) pixel.


### .ResolutionScale

Gets the scale factor of the immersive environment.


## Graphics.Display.ResolutionScale

Describes the scale factor of the immersive environment. The scale factor is determined by the operating system in response to high pixel density screens.


### F:InTheHand.Invalid

Specifies the scale of a display is invalid.


### F:InTheHand.Scale100Percent

Specifies the scale of a display as 100 percent. This percentage indicates a screen resolution of 480x800.


### F:InTheHand.Scale150Percent

Specifies the scale of a display as 150 percent. This percentage indicates a screen resolution of 720x1280.


### F:InTheHand.Scale160Percent

Specifies the scale of a display as 160 percent. This percentage indicates a screen resolution of 768x1280.


### F:InTheHand.Scale225Percent

Specifies the scale of a display as 225 percent. This percentage indicates a screen resolution of 1080x1920.


## Storage.StorageFolderExtensions

Provides additional methods for .


### M:InTheHand.GetFolderSizeAsync(folder)

Returns the size, in bytes, of the folder and all of its contents.

| Name | Description |
| ---- | ----------- |
| folder | *Windows.Storage.IStorageFolder*<br>The folder to measure |


#### Returns

The size, in bytes, of the folder and all of its contents.


## System.Launcher

Starts the default app associated with the specified file or URI.


### M:InTheHand.LaunchUriAsync(uri)

Starts the default app associated with the URI scheme name for the specified URI.

| Name | Description |
| ---- | ----------- |
| uri | *System.Uri*<br>The URI. |


#### Returns

The launch operation.


### M:InTheHand.LaunchUriAsync(uri, options)

Starts the default app associated with the URI scheme name for the specified URI.

| Name | Description |
| ---- | ----------- |
| uri | *System.Uri*<br>The URI. |
| options | *InTheHand.System.LauncherOptions*<br>Ignored on Android and iOS. |


#### Returns

The launch operation.


## System.LauncherOptions

Placeholder to supply attributes for starting a task.


## System.Power.BatteryStatus

Indicates the status of the battery.


### F:InTheHand.Charging

The battery is charging.


### F:InTheHand.Discharging

The battery is discharging.


### F:InTheHand.Idle

The battery is idle.


### F:InTheHand.NotPresent

The battery or battery controller is not present.


## System.Power.EnergySaverStatus

Specifies the status of battery saver.


### F:InTheHand.Disabled

Battery saver is off permanently or the device is plugged in.


### F:InTheHand.Off

Battery saver is off now, but ready to turn on automatically.


### F:InTheHand.On

Battery saver is on. Save energy where possible.


## System.Power.PowerManager

Provides information about the status of the device's battery. Not supported for apps deployed via the public Windows Store to Windows 8.1.


### .BatteryStatus

Gets the device's battery status.


### .RemainingChargePercent

Gets the total percentage of charge remaining from all batteries connected to the device. Not supported for Windows 8.1 apps deployed via the public Windows Store.


### E:InTheHand.RemainingChargePercentChanged

Occurs when changes.


## System.Power.PowerSupplyStatus

Represents the device's power supply status.


#### Remarks

An Inadequate status occurs when the power supply is present, but the charge rate is negative. For example, the device is plugged in, but it’s losing charge.


### F:InTheHand.Adequate

The device has an adequate power supply.


### F:InTheHand.Inadequate

The device has an inadequate power supply.


### F:InTheHand.NotPresent

The device has no power supply.

