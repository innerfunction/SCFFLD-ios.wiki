This page gives brief instructions on how to use SCFFLD in a new XCode project.

## 1. Create the project
Open XCode, select _Create a new project_, and then _Single View Application_. Enter a product name and other identifiers, then select a location for the project and click _Create_.

## 2. Install SCFFLD via CocoaPods
Make sure that you have CocoaPods installed; see the [CocooPods guides](https://guides.cocoapods.org/using/getting-started.html) for full instructions.

Create a file named _Podfile_ in the root folder of the newly created project (i.e. the folder containing the project's _xcodeproj_ file) and add the following:
```ruby
target 'MyApp' do
    pod 'SCFFLD'
end
```
(Note that the name of the target should be whatever name you gave your app in the first step).

Save the file and open a terminal; change to the directory containing the Podfile and run `pod install`. If everything is successful then you should see something like the following:
```
Analyzing dependencies
Downloading dependencies
Installing SCFFLD (0.9.4)
Installing ZipArchive (1.4.0)
Generating Pods project
Integrating client project

[!] Please close any current Xcode sessions and use `MyApp.xcworkspace` for this project from now on.
Sending stats
Pod installation complete! There is 1 dependency from the Podfile and 2 total
pods installed.
```

## 3. Create a root view configuration
From the same location in the terminal, cd into the main project folder (i.e. the folder with the same name as the app) and run the command `mkdir -p SCFFLD/patterns`. This will create a folder named _SCFFLD_ and, within that, another folder named _patterns_.

Open the project workspace file in Xcode (e.g. _MyApp.xcworkspace_; this will have been created by _pod install_ in the previous step). In the project finder, right click and choose _Add files to..._ and then select the _SCFFLD_ folder in the file dialog that opens. (Make sure to select the _Make folder references_ radio button in the _Added folders_ section at the bottom of the dialog). This will add the _SCFFLD_ folder and its contents to the app project.

Right click on the _patterns_ folder in the project finder and select _New file_. Name the new file _RootView.json_ and enter the following JSON into it:
```json
{
    "-type": "WebView",
    "content": "<h1>Hello World!</h1>"
}
```
 
## 4. Edit the app delegate
Open the file _AppDelegate.m_ (this should have been created by XCode when creating the project). In this file, add the following import to the top of the file:
```objective-c
#import "IFAppContainer.h"
```

Then, edit the app delegate's `application:didFinishLaunchingWithOptions:` method to look like the following:
```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    _window = [IFAppContainer window];
    [_window makeKeyAndVisible];
    return YES;
}
```

This code fetches the app window from SCFFLD's app container. SCFFLD will configure the window to display the root view defined in the previous step.

## 5. Build and run the app
Build and run the app as normal. When the app loads it should display a blank white screen with the text *Hello World!* displayed at the top.
