This provides a list of functions that FreeDOM provides for your use in your Main UI and application script.

# freedom.emit
This sends out a message to all FreeDOM Web Workers with the specified data.  Any [freedom.on] (#freedomon) calls with the same message will respond to this.

## Parameters
* `message`: String - A message to send out to web workers.
* `data`: Any data to send along with the message, note that this can not be a function otherwise an error will be thrown and the call canceled.

## Example Usage

    data = ["a", "new", "idea"];
    freedom.emit("combineWords", data);

# freedom.on
This listens for any FreeDOM messages sent out by [freedom.emit] (#freedomemit) calls.  Once a call is made with the same listen message, the attached function runs in response.

## Parameters
* `triggerMessage`: String - The message to listen for.
* `result`: A function taking in 0 or 1 argument to run in response.

## Example Usage

    freedom.on("combineWords", function(words) {
      // Do stuff
    });

# freedom.reflectEvents
This boolean property will determine the behavior of the FreeDOM object.  By default reflectEvents is is `true`, which means that handlers set by [freedom.on](#freedomon) will be triggered if they match your own calls to [freedom.emit](#freedomemit).  By setting reflectEvents to `false`, these handlers will only be triggered by matching events emitted by the remote module.

## Example Usage

    freedom.reflectEvents = false;
    freedom.on("message", function(m) { console.log(m); });
    freedom.emit("message", "example"); // Won't trigger a log message.