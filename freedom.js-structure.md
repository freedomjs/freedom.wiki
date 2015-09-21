freedom.js provides several distinct services to applications, including managing isolation, delivery, and lifetime. To manage this complexity, the internal structure of freedom.js is broken up into distinct classes. Here we explain the purpose and implementation of the distinct pieces which are combined to form freedom.js

* [Resource Manager](wiki/../freedom.js-structure:-Resource-Manager) - File Resolution and Loading
* [Consumer API](wiki/../freedom.js-structure:-Consumer-Interface) - The API exposed to modules
* [Provider API](wiki/../freedom.js-structure:-Provider-Interface) - Exposing a class as a module
* [Module Environment](freedom-structure-environment) - Prepares a new module for user code
* [Module Interface](freedom-structure-module) - Handles Message passing and linking between modules
* [Module Policy](freedom-structure-policy) - Decides when to reuse or create module instances
* [Debugger](freedom-structure-debug) - Internal logging structure with customization
* [Module Implementations](freedom-structure-links) - The construction WebWorker, Node, and other types of modules.
* [Message Hub](freedom-structure-hub) - The Message router between freedom.js components
* [API Registry](freedom-structure-api) - Registration and lookup of APIs and providers
* [Packaging](freedom-structure-packaging) - Creation of freedom.js from these classes.
* [Module cleanup](wiki/../freedom.js-structure:-module-cleanup) - clean teardown of freedom.js modules