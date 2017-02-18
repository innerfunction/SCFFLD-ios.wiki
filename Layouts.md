SCFFLD can be used to configure sub-views displayed within a layout described by a XIB file. The following section describes how to do this using a layout composed of a banner view (e.g. containing an ad) above a main view.

# View controller
First, a view controller class needs to be defined for the layout. This class should be a subclass of `IFViewController` and declare two properties, one for each sub-view:

```objective-c
#import <UIKit/UIKit.h>
#import "IFViewController.h"

@interface BannerLayoutViewController : IFViewController

@property (nonatomic, strong) IBOutlet id bannerView;
@property (nonatomic, strong) IBOutlet id mainView;

@end
```

Note that both view component properties are marked with the _IBOutlet_ keyword.  The `IFViewController` class provides functionality allowing it to replace sub-views loading from a XIB file with matched _IBOutlet_ properties of the class. For this to work, the view controller needs to be told the names of the layout view components. This can be done by overriding the view property setter methods, as shown in the following code:

```objective-c
#import "BannerLayoutViewController.h"

@implementation BannerLayoutViewController

- (void)setBannerView:(id)bannerView {
    _bannerView = bannerView;
    [self addViewComponent:bannerView forName:@"bannerView"];
}

- (void)setMainView:(id)mainView {
    _mainView = mainView;
    [self addViewComponent:mainView forName:@"mainView"];
}

@end
```

# XIB Layout
Next, the layout is defined using a XIB file. A file named _BannerLayout.xib_ is created and placeholder views are added for each sub-view component. Any view type can be used for the placeholders but an empty _UIView_ is sufficient. Each view should be positioned in the parent layout view using the interface builder. (If using empty UIViews as the placeholders then it can be useful to give each view a different background colour, to aid identifying views in the builder).

The placeholder views then need to be connected to the corresponding property in the view controller class. Do this by first setting the file owner's _Custom Class_ property to the name of the view controller class; and then by matching the class' outlets to each view placeholder by dragging from the outlet to the corresponding view.

# Configuration
A SCFFLD configuration can now be defined that specifies the views to be displayed in the layout.

The view controller class first needs to be mapped to a named type; create or open a file named `types.json` in the app's _SCFFLD_ folder and insert the following:

```json
{
    "BannerLayout": "BannerLayoutViewController"
}
```

Then create a new pattern configuration by adding a new file to the app's _SCFFLD/patterns_ folder:

```json
{
    "-type": "BannerLayout",
    "layoutName": "BannerLayout",
    "bannerView": "@make:WebView+content@app:banner.html",
    "mainView": "@make:ListView+rows@app:list-data.json"
}
```

This configuration loads the layout defined above, and then replaces the banner view placeholder with a web view and the main view with a list view. Note how the _layoutName_ property is used to specify the name of the XIB file to load (without the _xib_ file extension); it can also make sense to hardcode this value in the custom view controller class.

# Parameterized configuration
It can be useful to have define a standard layout to be used on multiple different screens within an app, for example to display the same banner above different content. This can be done by defining the layout pattern as a parameterized configuration which is then extended by the configurations for specific screens.

The configuration defined in the previous section can be redefined using a parameter for the main view:

```json
{
    "-type": "BannerLayout",
    "layoutName": "BannerLayout",
    "bannerView": "@make:WebView+content@app:banner.html",
    "mainView": "$mainView"
}
```

This pattern can then be extended to define the configuration for a specific screen (assuming that the pattern was saved to a file named `SCFFLD/patterns/WebBannerLayout.json`):


```json
{
    "-extends": "@pattern:WebBannerLayout",
    "$mainView": "@make:ListView+rows@app:list-data.json"
}
```
