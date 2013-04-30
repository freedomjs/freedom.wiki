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