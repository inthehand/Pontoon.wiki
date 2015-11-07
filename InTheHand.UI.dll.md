
# InTheHand.UI


## ApplicationSettings.SettingsCommand

Creates a settings command object that represents a settings entry. This settings command can be appended to the ApplicationCommands collection.


### Constructor(settingsCommandId, label, handler)

Creates a new settings command.

| Name | Description |
| ---- | ----------- |
| settingsCommandId | *System.Object*<br>The ID of the command. |
| label | *System.String*<br>The label for the command, which is displayed in the settings pane. |
| handler | *InTheHand.UI.Popups.UICommandInvokedHandler*<br>The event handler that is called when the user selects this command in the settings pane. |

### .Id

Gets or sets the command ID.


### .Invoked

Gets or sets the handler for the event that is raised when the user selects the command.


### .Label

Gets or sets the label for the command.


## ApplicationSettings.SettingsPage

An empty page that can be used on its own or navigated to within a Frame.


### Connect(System.Int32,System.Object)

Connect()


### InitializeComponent

InitializeComponent()


## ApplicationSettings.SettingsPane

A static class that enables the app to control the Settings page. The app can add or remove commands, receive a notification when the user opens the pane, or open the page programmatically.


### E:InTheHand.UI.CommandsRequested

Occurs when the user opens the settings pane. Listening for this event lets the app initialize the setting commands and pause its UI until the user closes the pane. During this event, append your SettingsCommand objects to the available ApplicationCommands vector to make them available to the SettingsPane UI.


### GetForCurrentView

Gets a object that is associated with the current app.


#### Returns




### Show

Displays the Settings page to the user.


## ApplicationSettings.SettingsPaneCommandsRequest

Contains properties that are only available during the event.


### .ApplicationCommands

A vector that is available during the event. Append SettingsCommand objects to it to make them available to the SettingsPane UI.


## ApplicationSettings.SettingsPaneCommandsRequestedEventArgs

Contains arguments that are available from the event object during the event.


### .Request

An instance of that is made available during the event.


## Popups.IUICommand

ts a command in a context menu or message dialog box.


### .Id

Gets or sets the identifier of the command.


### .Invoked

Ges or sets the handler for the event that is fired when the user invokes the command.


### .Label

Gets or sets the label for the command.


## Popups.MessageDialog

Represents a dialog.


#### Remarks

 The dialog has a command bar that can support up to three commands. If you don't specify any commands, then a default command is added to close the dialog. The dialog dims the screen behind it and blocks touch events from passing to the app's canvas until the user responds.Message dialogs should be used sparingly, and only for critical messages or simple questions that must block the user's flow.


### Constructor(content)

Initializes a new instance of the class to display an untitled message dialog box that can be used to ask your user simple questions.

| Name | Description |
| ---- | ----------- |
| content | *System.String*<br>The message you want displayed to the user. |

### Constructor(content, title)

Initializes a new instance of the class to display a titled message dialog box that can be used to ask your user simple questions.

| Name | Description |
| ---- | ----------- |
| content | *System.String*<br>The message you want displayed to the user. |
| title | *System.String*<br>The title you want displayed on the dialog box. |

### .Commands

Gets the set of commands that appear in the command bar of the message dialog.


#### Remarks

This is the array of commands that makes the dialog actionable. Get this array and add your dialog commands to it.


### .Content

Gets or sets the message to be displayed to the user.


#### Remarks

Use the content to convey the objective of the dialog. Present the message, error or blocking question as simply as possible without extraneous information. When a title is used, use the content to present additional information helpful to understanding or using the dialog. You can use this area to provide more detail or define terminology. Don't repeat the title with slightly different wording.


### .DefaultCommandIndex

Gets or sets the index of the command you want to use as the default. This is the command that fires by default when users press the ENTER key instead of a specific command, for example.


#### Remarks

Add the commands before you set the index.


### ShowAsync

Begins an asynchronous operation showing a dialog.


#### Returns

An object that represents the asynchronous operation. For more on the async pattern, see Asynchronous programming in the Windows Runtime.


#### Remarks

In some cases, such as when the dialog is closed by the system out of your control, your result can be an empty command. returns either the command selected which destroyed the dialog, or an empty command. For example, a dialog hosted in a charms window will return an empty command if the charms window has been dismissed.


### .Title

Gets or sets the title to display on the dialog box, if any.


#### Remarks

Use the title as a concise main instruction to convey the objective of the dialog. Long titles do not wrap and will be truncated.If you're using the dialog to deliver a simple message, error or question, omit the title. Rely on the to deliver that core information.


## Popups.UICommand

Represents a command in a context menu.


### Constructor

Initializes a new instance of the class.


### Constructor(label, action)

Initializes a new instance of the UICommand class, using the specified label and event handler.

| Name | Description |
| ---- | ----------- |
| label | *System.String*<br>The label for the new command. |
| action | *InTheHand.UI.Popups.UICommandInvokedHandler*<br>The event handler for the new command.  |

### Constructor(label, action, commandId)

Initializes a new instance of the UICommand class, using the specified label, event handler, and command identifier.

| Name | Description |
| ---- | ----------- |
| label | *System.String*<br>The label for the new command. |
| action | *InTheHand.UI.Popups.UICommandInvokedHandler*<br>The event handler for the new command. |
| commandId | *System.Object*<br>The command identifier for the new command. |

### .Id

Gets or sets the identifier of the command.


### .Invoked

Gets or sets the handler for the event that is raised when the user selects the command.


### .Label

Gets or sets the label for the command.


## Popups.UICommandInvokedHandler

Represents a callback function that handles the event that is fired when the user invokes a context menu command.

| Name | Description |
| ---- | ----------- |
| command | *Unknown type*<br>Represents the invoked command. |

### .ViewManagement.StatusBar.ProgressIndicator

Gets the progress indicator for the status bar.


## ViewManagement.StatusBarProgressIndicator

Provides methods and properties for interacting with the progress indicator on the status bar on a window (app view).


### HideAsync

Hides the progress indicator.


#### Returns




### ShowAsync

Shows the progress indicator.


#### Returns




### M:InTheHandUI.InTheHand_UI_uwp10_XamlTypeInfo.XamlMetaDataProvider.GetXamlType(System.String)

GetXamlType(String)


### M:InTheHandUI.InTheHand_UI_uwp10_XamlTypeInfo.XamlMetaDataProvider.GetXamlType(System.Type)

GetXamlType(Type)


### M:InTheHandUI.InTheHand_UI_uwp10_XamlTypeInfo.XamlMetaDataProvider.GetXmlnsDefinitions

GetXmlnsDefinitions()

