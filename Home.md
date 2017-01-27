This wiki describes some of the specifics of the iOS version of SCFFLD; a complete description of the framework is available on the SCFFLD homepage at [http://innerfunction.com/SCFFLD/](http://innerfunction.com/SCFFLD/).

# Code structure
The iOS source code is organized into a number of folder groupings. These groups loosely follow the package structure used in the Android version of the project, and aid code comparison across platforms.

These code groups are:

* [ioc](ioc-classes): The core inversion of control (IoC) container classes and protocols. 
* [app](app-classes): App container specific classes.
* [ui](ui-classes): Core UI components.
* [uri](uri-classes): Internal URI system code.
* [util](util-classes): Utility classes.

# CocoaPods
The iOS SDK is distributed as a CocoaPod.
