*freedom.js* lets you build powerful portable web app backends without worrying about the complex distributed systems problems in a typical web framework. You can write your entire application using core client-side technologies you're already familiar with: HTML, JavaScript, and MVC frameworks. Ship the code using a static web server and we'll do the rest! This tutorial will walk through writing a collaborative document editor

## Declare your Backend Module
The very first thing we'll need to write is a *[manifest file](/UWNetworksLab/freedom/wiki/Manifest-Files)*, which we will name `manifest.json`. The manifest file is just a JSON-formatted table that describes the backend module's name, description, version number, etc. At a high-level, it tells *freedom.js* where the code for the module is and what permissions it requires.
    {
      "name": "My First App",
      "description": "Provides an interface for making strings uppercase."
      "app": {
        "script": "myApplication.js"
      }
    }