The page describes the contents of the _app_ code group. This code group implements the app container and its supporting functions.

# IFAppContainer
A sub-class of _IFContainer_ providing some additional functionality needed to run a configuration within an app, including:

* Mappings for additional URI schemes (see following sections);
* Methods for loading the app configuration;
* Methods for setting up the app's window;
* Methods for adding device and platform information to the configuration context;
* Message handling and routing.

# IFPostScheme
A handler for the _post:_ URI scheme, used for posting messages to named components.

# IFMakeScheme
A handler for the _make:_ URI scheme, used to instantiate objects from configuration patterns.

# IFNamedScheme
A handler for the _named:_ URI scheme, used to resolved named components within the container.

# IFNewScheme
A handler for the _new:_ URI scheme, used to instantiate objects by type or class name.
