The freedom.js Provider Interface is the complement to the [Client 
Interface](wiki/../freedom.js-structure:-Proxy-Interface), and describes how a module can provide a service and interface
to other modules. The interface is based around the concept that you have
a class that you want to export, and that the class implements the methods
defined in a [freedom.js JSON API specification].

There are two design points associated with this goal. The first is how to
specify the implementation of functions being exported. This is taken care of through
registering a class constructor with the provider Interface, which will then
construct instances of your implementation as consumer modules request them.
The second issue has to do with what
convention your implementation uses for returning values. Some code may be 
synchronous, other code uses callbacks to denote that it is finished, and
still other code returns promises or other deferred objects that can be used
to denote completion.


Defining an API
------

Asynchronous Methods
------

Registering your API
------
