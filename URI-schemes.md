This page describes how to implement a custom URI scheme and register it with a container.

# Operation
URI dereferencing is the act of resolving the value or resource referenced by a compound URI. It is performed by a URI handler, typically _IFStandardURIHandler_, which performs the following procedure when dereferencing a URI:

* First, the URI's scheme name is read and the URI handler checks that it has a specific handler for the scheme;
* Next, the URI handler iterates over each of the URI's parameters and dereferences them. This requires the URI handler to recursively resolve the value referenced by the URI the parameter is bound to.
* The URI handler then asks the scheme handler to dereference the URI, passing both the URI and the resolved parameter values.

# IFSchemeHandler
Custom URI schemes need to implement the _IFSchemeHandler_ protocol (defined in _IFURIHandling.h_). The protocol declares two methods:

* _dereference: parameters:_: This is the method called by the URI handler when delegating to the scheme handler. It is passed the URI being dereferenced (as an _IFCompoundURI_ instance) and a dictionary mapping named parameters to the resolved values. The method should return the value referenced by the URI. It may return an instance of _IFURIResource_, or a bare value. The method may return _nil_ if the URI cannot be resolved to a value.
* _resolve: against:_: This is an optional protocol method, used to convert a relative URI to an absolute one. The concept of a relative URI only makes sense for some URI schemes (e.g. schemes with hierarchal names, such as file based schemes); schemes without relative URIs can leave this method out. Schemes that do support relative URIs should return an absolute version of the first argument, as resolved against the second argument. The second argument will always be an absolute URI.

# Registering schemes
Scheme handlers can be registered with a URI handler by calling its _addHandler: forScheme:_ method, which allows the scheme handler to be associated with a specified scheme name.

Scheme handlers can also be registered through the app container by creating a configuration file for the scheme handler class, and saving the file in the XCode project under _SCFFLD/schemes_, using the name of the scheme as the filename (e.g. _SCFFLD/schemes/temp.json_ for a scheme named _temp:_).

# IFURIResource vs bare values
Schemes may return bare values (i.e. objects of any type) or may wrap their result in an _IFURIResource_ instance. A resource return type is useful when the underlying data either (i) can be converted between, and has useful representations in different types (e.g. as a string, number or boolean); (ii) when the data has been read from a file (in which case an instance of _IFFileResource_ should be used); or (iii) when it is useful for the result to have the URI it has been fetched from available.


