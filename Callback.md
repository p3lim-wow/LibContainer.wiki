The Callback mixin allows for simple callback triggers throughout the entirety of LibContainer,
and is the primary method for layouts to hook into and modify many aspects of the framework.

***

### Callback:Fire(event[, ...])

Triggers a callback with the given event and optional parameters.

* event - name of the event to trigger (string)
* ...   - additional parameter(s) to pass to the callback(s) (optional)

***

### Callback:On(event, callback)

Registers a callback for the given event.

* event    - name of the event to register callback for (string)
* callback - function to trigger (function)

***

### Callback:HasCallback(event)

Returns true/false if the given event has any callbacks registered.
