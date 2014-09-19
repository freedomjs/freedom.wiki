This document discusses conventions for consuming freedom.js APIs. For conventions around exporting an API from your freedom module, see [Provider Interface](wiki/../freedom.js-structure:-Provider-Interface) documentation

The client interface for freedom.js is referred to in code as a [Proxy](https://github.com/freedomjs/freedom/blob/master/src/port-proxy.js). The
proxy takes an API definition from the [API Registry](wiki/../freedom.js-structure:-API-Registry), or as defined in a
module manifest, and instantiates an object accessible to module code
matching that template. The proxy interface does impose a set of conventions
and semantics which are not obvious from the template. This page attempts to
document those conventions.

The ```Null``` Interface
------
For simplicity, and to reflect the interface exposed across javascript
namespaces by browsers, freedom.js provides a default message passing
interface if no template is specified. The null interface provides the
following behavior.
```javascript
// Send a message.
proxy.emit('tag', 'json object');

// Listen for a message.
proxy.on('tag', function(msg) {
  // Do Something
});

// Stop listening.
proxy.off('tag', func);

// Listen for a single message.
proxy.once('tag', function(msg) {
  // Convience method that automatically deregisters itself.
});
```

Methods
------
Methods, as specified in an interface, are nessicarily asynchronous, and are
implemented using javascript promises. A method specified in json as
```javascript
'myMethod': {
    'type': 'method',
    'value': ['string', 'number'],  // The types and number of arguments.
    'ret': 'string' // The type of the return value.
}
```
Can subsequently be invoked as
```javascript
proxy.myMethod('myString', 12).then(function(str) {
  // Do something
});
```

Events
------
Many interfaces encode the concept that an alert will be raised by the
Provider, rather than the consumer. Such events are encoded in freedom.js
proxies by reusing the on/emit interface provided by the Null interface.
In order to promote reusability of interfaces, events must be explicitly
defined, as in the following example:
```javascript
'myEvent': {
    'type': 'event',
    'value': 'string'  // The data sent in the event.
}
```
The proxy exposes consumption of remotely generated events as in the null
interface, for example to consume raised 'myEvent's:
```javascript
proxy.on('myEvent', function(str) {
  // Do something
});
```

Proxy Lifetime
------
While in many cases modules can assume that proxies will exist for the
lifetime of the module, such as when a single instance is created, there
are also use cases where the lifetime of freedom.js modules must be
considered. To support this, the interface exposed by freedom.js allows
modules to explicitly close an instance of a proxy, and register for
notification if the proxy is closed either by the remote side or due to
a communication failure. Access to these lifetime properties is exposed
not on a proxy itself, in order not to conflict with methods defined by
the interface. Instead, lifetime methods are exposed on the user exposed
object from which proxies are instantiated.

Closing
----
Closing can be accomplished through the close method. Any subsequent methods
on the proxy will result in errors that it is not connected.
```javascript
proxy = iface();
// Deallocate the proxy.
iface.close(proxy);
```

Alternatively, if you will no longer use the interface, and want to tell
freedom.js that it is okay to fully stop the module providing that
interface, you can do so through a close call with no arguments:
```javascript
// Close the entire interface, and remote provider context.
iface.close();
```

Listening for Lifetime Events
----
In order to determine if the remote side of the interface has closed a
proxy, you can either reactively handle errors on subsequent methods, or
proactively register a handler to alert you when the proxy has been
deallocated.
```javascript
iface.onClose(proxy, function() {
  // Handle closure of a proxy.
});
```

You can likewise determine if the remote module has closed of its own accord
by registering a generic onClose handler.
```javascript
iface.onClose(function() {
  // Handle closure of the entire interface.
});
```

While closure events will be raised when access to the remote proxy is
disrupted, if you want to specifically be notified when there are
errors resulting in the issue - either communication problems, syntax
errors in the handler, or other abnormal conditions other than an explicit
```close()``` call which has resulted in the proxy failing, you can also
register an ```onError``` handler:
```javascript
iface.onError(function() {
  // Handle Errors associated with the interface.
});
```