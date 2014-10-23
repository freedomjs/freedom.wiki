# Views & User Interaction

## The Players:
* freedom.js library
* Website owner
* Module developer

## The Goals:
* A module developer should be able to show UX to a user without worrying the the website owner using their module can mess with it.
  * This becomes an unreasonable expectation when included in an extension or server-side app, since those environments act with full user permissions.
* A website owner wants to integrate 3rd party UX into their website, like comments or a login screen and have control over placement.
* A freedom.js can be fully fetched from reading its module, allowing for automatic redistribution / offline / distribute use.
* A website owner who hasn't forseen use of a specific implementation shouldn't result in loss of functionality. (e.g. a new social provider that needs to show login when the site has only implemented oauth... should still work)

## Proposal:
### Internal (within freedom module) API:
```javascript
view.show('name').then(...)
view.isSecure('name').then(...)
view.close('name').then(...)
```
Where the view is named in the manifest:
```javascript
{
  ...
  "views": {
    "myView": {
      "main": "mypage.html",
      "files": ["mypage.html", "mypage.css", ...]
    }
  }
}
```

### External (outside of module) API:
When instantiating freedom.js, a view handler can be provided:
```javascript
var myViewHandler = {
  onOpen: function(id, page, resources, postMessage) {
    ...
  },
  onMessage: function(id, message) {
    ...
  }
  onClose: function(id) {
    ...
  }
}.

freedom('manifest.json', {
  viewHandler: myViewHandler
}).then(...)
```

Messages posted to the handler must be relayed to the window of the page (via postMessage), and messages from the page must be passed to the postMessage function received in the open call.

Messages will be opaque to the page - the view library will wrap messages from the module such that actual content is not passed through this channel, but instead only signalling messages will be used to establish direct communication. If freedom.js assesses that these guarantees cannot be met, the return form of the ```isSecure``` function will be false, allowing the module to communicate to the user that it has not been loaded in a safe environment for sensitive data entry that should not be shared with the page.

If no handler is provided, freedom will use a built-in handler appropriate for the runtime.

TODO - Describe the existing external view API (`<div id='name'>`)