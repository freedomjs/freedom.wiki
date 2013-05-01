This tutorial will guide you through building your first FreeDOM application.  We will make a simple application that takes any string we pass it and turns it into uppercase letters.

**Estimated Time:** 30 minutes.

# Design Plan
We plan to make the application so that the UI can send out a "makeUpper" request message with a string and receive a response from that is in uppercase letters.

# Writing the Application Script
This is the script that we will be importing as part of our FreeDOM App.  Let's create a new file called `myApplication.js`.  We need to write a [freedom.on] (/UWNetworksLab/freedom/wiki/FreeDOM-Code-Reference#freedomon) function call to set up a listener for the request from the UI.

    freedom.on("makeUpper", function(stringToUpper) {
      var result = stringToUpper.toUpperCase();
      // Return it back to the Main UI somehow
    });

Converting the string to uppercase letters is not hard, but how do we return it back to the Main UI.  This is where [freedom.emit] (/UWNetworksLab/freedom/wiki/FreeDOM-Code-Reference#freedomemit) comes in.  We can emit a call that we listen for from the Main UI.  Let's emit a "makeUpper_response" so we can send everything back over.  Our finished `myApplication.js` now looks like.

    freedom.on("makeUpper", function(stringToUpper) {
      var result = stringToUpper.toUpperCase();
      freedom.emit("makeUpper_response", result);
    });

We're now ready to move on to making our manifest file.

# Writing the Manifest File
In order for our script to be recognized and imported by FreeDOM, we need to write a [manifest file] (/UWNetworksLab/freedom/wiki/Manifest-Files) for it.  We don't need anything special for it, so we'll write a very basic one.  Save this file in myApplication.json.

    {
      "name": "My First App",
      "description": "Provides an interface for making strings uppercase."
      "app": {
        "script": "myApplication.js"
      }
    }

# Writing the Main UI
The Main UI is exactly like writing a normal website with HTML, Javascript, and CSS.  Our Main UI is in index.htm, the file looks like this.

    <!DOCTYPE html>
    <html>
      <head>
        <title>My First FreeDOM App</title>
        <!-- jQuery isn't required, but it's nice to use when writing Javascript code :) -->
        <script type="text/javascript" src="http://code.jquery.com/jquery.js"></script>
        <script type="text/javascript">
          $("#makeUppercaseBtn").click(function () {
            // Our FreeDOM code will go here
          });
        </script>
      </head>
      <body>
        <input type="text" id="userInput" />
        <button id="makeUppercaseBtn">Make Uppercase</button>
      </body>
    </html>

Right now, this code does nothing interesting.  It shows a textbox and button that says "Make Uppercase" and we've added in a button click event.  In order to make this work with our app, we need to include the FreeDOM Library, the call, and the callback.

Let's first include the FreeDOM library, first we need to get the library.  You can either download it from [here] (https://homes.cs.washington.edu/~wrs/freedom.js) or [compile it] (/UWNetworksLab/freedom/wiki/Compiling-FreeDOM) from this repository.  Second, we need to import it into our Main UI.  The script is imported like a normal Javascript file, but we have to specify the manifest that we made.

    <script type="text/javascript" src="freedom.js" data-manifest="myApplication.json"></script>

Now, we need to send the "makeUpper" message from the Main UI.  In our button click handler, we can add the following code

    $("#makeUppercaseBtn").click(function () {
      freedom.emit("makeUpper", $("#userInput").val());
    });

This will trigger the code in our application web worker which will trigger a callback.  However we haven't added a handle for the callback that we get.  After the click handler, add the following code.

    freedom.on("makeUpper_response", function(result) {
      $("#userInput").val(result);
    });

Now, we are listening for the response from the web worker.  Our completed index.htm looks like

    <!DOCTYPE html>
    <html>
      <head>
        <title>My First FreeDOM App</title>
        <!-- jQuery isn't required, but it's nice to use when writing Javascript code :) -->
        <script type="text/javascript" src="http://code.jquery.com/jquery.js"></script>
        <script type="text/javascript">
          $("#makeUppercaseBtn").click(function () {
            freedom.emit("makeUpper", $("#userInput").val());
          });
          freedom.on("makeUpper_response", function(result) {
            $("#userInput").val(result);
          });
        </script>
      </head>
      <body>
        <input type="text" id="userInput" />
        <button id="makeUppercaseBtn">Make Uppercase</button>
      </body>
    </html>

# Run the example
Running the example is a little more difficult than regular HTML/Javascript development.  You need to host these files on a server so that the code works properly.  If you don't have a server, download [Python] (http://www.python.org/) and run from the command line in the directory your code is in

    python -m SimpleHTTPServer

Open `http://localhost:8000` in Google Chrome and play around with your new app!