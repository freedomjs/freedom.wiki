#### The code in my root module isn't be loaded
- Are you loading your app using file://? Due to various security policies, freedom.js apps cannot be loaded as files. Try running a local web server (e.g. python -m SimpleHTTPServer) and accessing your app through that.

