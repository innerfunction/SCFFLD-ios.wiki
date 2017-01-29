In normal operation, objects are instantiated using their _init_ method and configured by performing dependency injection through their public, writable properties (e.g. as declared using the `@property` keyword).

Objects may take full responsibility for their own configuration by implementing the _IFIOCConfigurationInitable_ protocol. This protocol declares a single initialization method, `initWithConfiguration:`. Classes which implement the protocol will be instantiated via this method and be passed the object's configuration; further dependency injection will not then be performed on the object instance.

# Lifecycle methods
Objects may be notified of the configuration lifecycle by implementing the _IFIOCConfigurationAware_ protocol. This declares a couple of methods:

* `beforeIOCConfiguration:`: Called immediately before dependency injection is performed on an object.
* `afterIOCConfiguration:`: Called immediately after dependency injection has been completed on an object.

# Container references
Objects requiring a reference to their container may implement the _IFIOCContainerAware_ protocol. This declares a single property, _iocContainer_, which will be set with a reference to the container.

# Configuration proxies
One of SCFFLD's aims is to allow object configurations to be shared across platforms. This requires object implementations across platforms to share a common configuration interface, which can be achieved easily when classes are developed with SCFFLD usage in mind, but becomes a problem if pre-existing classes need to be configured. (For example, it can be useful to describe standard UI widgets such as text labels and inputs through a configuration; both iOS and Android provide broadly equivalent implementations of these widgets, but with quite different APIs).

Configuration proxies provide a solution to this problem. A configuration proxy is an implementation of a standard configuration interface which is instantiated by the container in place of another type. The proxy is configured by the container, and then used by the container to build an actual instance of the required type.

Configuration proxies are implemented using the _IFIOCProxy_ protocol. This declares two methods:

* `initWithValue:`: Used to initialize the proxy with a pre-existing value.
* `unwrapValue`: Called by the container when the configuration cycle is completed. The proxy should return a fully configured instance of the required type.

A concrete implementation of the protocol is provided by the _IFIOCProxyObject_ class. This can be subclassed by actual implementations, and also shows how proxy classes are registered with the container.

The core project contains a couple of implemented proxies for UI classes:

* _IFUILabelProxy_
* _IFUITextFieldProxy_

# Type inference
The container will perform type inference for configurations that don't declare specific type information (e.g. using `-type` or `-ios:class` keywords). For non-collection properties, the container can interrogate the object's property at runtime for its type and use this as an indication of the type of object to instantiate for the property. For collection properties, the container needs to know the type of the collection's members, and this information is not available to it at runtime. As a workaround, objects may implement the _IFIOCTypeInspectable_ protocol. The protocol declares a single method, `memberClassForCollection:`, which is called by the container when it wants to know the type of members of a collection property of the object. The method is passed the name of the container property and should return the default class (as a _Class_ instance) of the members of the collection.

# JSON data
SCFFLD uses this term to refer to data that is read from a JSON configuration but is used as data, and not to build and configure an object. So for example, a list object configuration may contain a _data_ property containing the list data which should be injected into the list object as it is read from the configuration, rather than having the container attempt to instantiate objects from the data and inject that into the list. To cover this kind of case, SCFFLD provides a couple of special collection types; these are:

* _IFJSONObject_: A sub-class of _NSDictionary_.
* _IFJSONArray_: A sub-class of _NSArray_.

These types are used as marker classes only, and don't otherwise modify the behaviour of their parent classes. When the container encounters a property with one of these types then it knows to inject the configuration data unchanged.
