SCFFLD allows an object to publish the default types of members of named collection properties of the object; that is, if an object has a collection property (i.e. of an _NSArray_ or _NSDictionary_ type) then it can publish the expect type of members of that collection. It does this by implementing the `IFIOCTypeInspectable` protocol. The protocol declares a single method, `memberPropertyInfoForCollection:`, which is passed the name of a collection property and should return an `IFPropertyInfo` instance providing information on the expected type of members of that collection.

The `IFIOCTypeInspectable` protocol is provided to fill a perceived gap in capability between iOS/Objective-C and Android/Java. In Java, it is possible using generics to declare member type information as part of a collection variable's declaration. This information is preserved at runtime and is available to SCFFLD as it performs dependency injection on an object. Whilst Objective-C also provides some generics capability, the type information is not available at runtime and so SCFFLD is unable to access the information when it configures an object. The `IFIOCTypeInspectable` protocol provides an optional mechanism that can be used instead to provide the missing information.

When the `IFIOCTypeInspectable` protocol is implemented and provides type information on an object's collection members then SCFFLD can use this information in a couple of ways:

* Firstly, SCFFLD can use the type information to perform _type inference_ on a collection's members. This means that the configuration for each member of a collection doesn't need to declare a type hint in the form of a `-type` or `-ios:class` property (although these can still be used to specify specific sub-classes of the required type).
* Secondly, SCFFLD can use the type information to ensure that the collection is only populated with instances of a compatible type. By doing this, SCFFLD is able at runtime to perform the role expected of generics, i.e. to control and limit the types of object that can be inserted into a collection.

## The memberPropertyInfoForCollection: method
The `memberPropertyInfoForCollection:` method is called by SCFFLD when it is configuring an object, and is passed the name of a collection property. The method may return either an `IFPropertyInfo` instance (see below) encapsulating information on the expected member type, or may return `nil` if no restrictions are to be applied.

## IFPropertyInfo
This is a class used by SCFFLD to store information on property types. It can be used to specify either class or protocol conformance.

To specify that a collection member should conform to a specific class, use:
```objective-c
[[IFPropertyInfo alloc] initAsWriteableWithClass:[MySpecialClass class]];
```

To specify that a collection member should conform to a specific protocol, use:
```objective-c
[[IFPropertyInfo alloc] initAsWriteableWithProtocol:@protocol(MySpecialProtocol)];
```

Note that the class is declared in _IFTypeInfo.h_.
