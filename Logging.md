# Logging

## Logging from your module
A logger can be retrieved as
```js
var logger;
freedom.core().getLogger('My Logger').then(function(log) {
  logger = log;
});
```
The getLogger function is a promise which is guaranteed to resolve immediately, which means it will be active on the next tick, since promises are always scheduled on the next run of the main event loop.

Once the logger exists, logging can be performed by calling
```js
logger.log('My message', objects_are_okay_too);
```

Supported levels include ```debug```,```info```,```log```,```warn```, and ```error```.

The [Chat demo](https://github.com/freedomjs/freedom/blob/master/demo/chat/main.js) provides an example of custom logging.

## Filtering logging output

Can be done by specifying a debug level at the point of freedom inclusion. This is done via the ```debug``` key in the configuration json object, and looks something like:

```html
<script type='text/javascript' src='freedom.js' data-manifest='manifest.json'>
{
  'debug': 'log'
}
</script>
```

Valid values are 'debug', 'info', 'log', 'warn', and 'error'.

## Custom Logging providers

To change the behavior of logging, for instance to send logs back to your server for storage, to write custom filtering, or to otherwise modify the logging behavior of freedom.js, you will write a custom logging provider.

Loggers implement the ```core.logger``` [interface](https://github.com/freedomjs/freedom/blob/18709455cc0af7063d704cd94df2ba4c494e734e/interface/core.js#L417), which specifies the debug, info, log, warn, and error methods for handling different severity of log messages. In addition, each of these methods is provided a source argument, specifying where within the application the message originated.

To install a new logger, you can override the built-in core.logger through the privileged ```freedomcfg``` operation.

The provided [console logger](https://github.com/freedomjs/freedom/blob/master/providers/core/logger.console.js) is a reasonable starting point for most logging implementations.