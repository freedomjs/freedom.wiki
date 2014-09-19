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

Some APIs are defined by freedom.js itself, namely [Social](https://github.com/freedomjs/freedom/blob/master/interface/social.js), [Transport](https://github.com/freedomjs/freedom/blob/master/interface/transport.js), and [Storage](https://github.com/freedomjs/freedom/blob/master/interface/storage.js) - common concepts that we have found to provide useful abstractions across many implementations.

Other modules may have an interface that is specific to the logic of your application. For these, you will define a custom API declaratively in your module's [manifest file](Manifest-Files).

Asynchronous Methods
------

freedom.js currently requires all methods in your implementation to use the same return style, and allows you to choose one of three options:

* Synchronous
* Callback Asynchronous
* Promise Asynchronous

Registering your API
------
