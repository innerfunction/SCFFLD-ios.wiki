This page describes the contents of the _uri_ code group. The code in this group provides the core implementation of SCFFLD's internal URI system.

# IFURIHandling
A number of protocols central to the internal URI system. These are:

* _IFURIHandler_: A protocol for dereferencing internal URIs.
* _IFSchemeHandler_: A protocol implemented by URI scheme handlers.

# IFCompoundURI
A class used to parse compound URI strings, and to represent the fields of a parsed URI.

# IFResource
A class used as a wrapper for values returned by some URI schemes when URIs are resolved. Provides methods for accessing the underlying value in a variety of formats.

# IFFileResource
A subclass of IFResource representing a value read from a file, i.e. a value returned by a file based URI scheme.

# IFStandardURIHandler
The standard implementation of the _IFURIHandler_ protocol.

# IFStringSchemeHandler
The handler for the _s:_ URI scheme; an example of one of the simplest possible URI handlers.

# IFFileBasedSchemeHandler
A handler for the different file based schemes (e.g. _app:_ or _cache:_).

# IFLocalSchemeHandler
The implementation of the _local:_ URI scheme.

# IFDirmapSchemeHandler
The implementation of the _dirmap:_ URI scheme.