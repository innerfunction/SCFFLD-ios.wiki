This page describes the contents of the _ioc_ code group. The code in this group implements SCFFLD's dependency injection and inversion of control containers.

# IFContainer
The base container implementation. Provides methods for loading configurations, building objects and components, and for accessing named objects.

# IFConfiguration
A class for loading configuration data from JSON. Handles configuration value prefix modifiers and resolution of configuration templates.

# IFObjectConfigurer
This class is responsible for configuring newly instantiated objects by mapping a configuration to the object's properties.

# IFIOCConfigurationAware
A protocol which allows component objects to be notified of key points in the configuration life cycle.

# IFIOCConfigurationInitable
A protocol which allows a component object to be instantiated with its own configuration; the object then takes responsibility for its own configuration.

# IFIOCContainerAware
A protocol which allows a component object to receive a reference to its container.

# IFIOCObjectAware
A protocol which allows a component object to be notified when it is about to be injected into a parent object (i.e. as a property value of the parent).

# IFIOCObjectFactory
A protocol to be implemented by classes which can act as factories for container objects.

# IFIOCProxy
A protocol to be implemented by classes which act as configuration proxies for other classes.

# IFIOCProxyObject
A standard implementation of the _IFIOCProxy_ protocol.

# IFIOCSingleton
A protocol to be implemented by classes which implement the singleton pattern; tells the container to use the singleton instance instead of instantiating a new member of the class.

# IFIOCTypeInspectable
A protocol providing the container with a mechanism for interrogating an object about the default member type of its collection properties. This is used for type inference on collections, and is needed because of the lack of generic type information available to Objective-C code at runtime.

# IFJSONData
Sub-classes of the NSDictionary and NSArray. Used to mark data-only properties on classes (i.e. properties used to load data from configurations, rather than instantiated object graphs).

# IFMessage
A class used to represent messages sent between SCFFLD components.

# IFMessageReceiver
A protocol implemented by components that are able to receive SCFFLD messages.

# IFMessageRouter
A protocol implemented by components that are able to route SCFFLD messages to sub-components contained by the component.

# IFService
A protocol implemented by service components. Services are started by the container once added to the container, and are stopped when removed from the container or when the container itself is stopped.
