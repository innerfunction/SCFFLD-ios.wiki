This wiki describes some of the specifics of the iOS version of SCFFLD; a complete description of the framework is available on the SCFFLD homepage at [https://innerfunction.com/SCFFLD/](https://innerfunction.com/SCFFLD/).

# Using
See [getting started](Getting-started) for a quick introduction to using SCFFLD in a new XCode project.

# Code structure
The iOS source code is organized into a number of folder groupings. These groups loosely follow the package structure used in the Android version of the project, and aid code comparison across platforms.

These code groups are:

* [ioc](IoC-classes): The core inversion of control (IoC) container classes and protocols. 
* [app](App-classes): App container specific classes.
* [ui](UI-classes): Core UI components.
* [uri](URI-classes): Internal URI system code.
* [util](Util-classes): Utility classes.

# Operation
The following pages give details of different aspects of the code operation:

* [Object instantiation and configuration](Object-instantiation-and-configuration)
* [Collection member types](Collection-member-types)
* [URI schemes](URI-schemes)
* [Layouts](Layouts)

# CocoaPods
The iOS SDK is distributed as a CocoaPod.
