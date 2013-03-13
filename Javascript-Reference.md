## Javascript Reference

The ExpressionEngine Developer Toolbar (EEDT) loads a javascript library called `eedt.js`. The `eedt.js` library handles the entire EEDT lifecycle but also exposes an API that allows you to do the following:

* Listen for toolbar events, such as _init_ and _ready_
* Listen for panel events, such as _init_, _open_ and _close_
* Communicate via AJAX with server side PHP scripts
* Dynamically load CSS & JS assets

The library is available as the `eedt` JS global object.

***

## ready()

    eedt.ready(callback)

* __callback__ - Function to be invoked when `eedt` library is ready

Specify a function to be called when the `eedt` library is fully loaded. Callback recieves two arguments: jQuery object and the `eedt` object.

Since the eedt.js library depends on jQuery (and will load it dynamically if not present on the page) this method is useful for running code that depends on jQuery being present or that needs to communicate with PHP scripts using the `eedt.ajax()` method.

__Example__

```javascript
eedt.ready(function($, eedt){
	//Code
})
```

## ajax()

    eedt.ajax(class_name, method_name [, callback])

* __class_name__ - Name of PHP class to be loaded and instantiated
* __method_name__ - Name of PHP method to be called
* __callback__ - Optional, Function to be invoked on request finishes
* __returns__ - jQuery.Deferred

Perform an asynchronous HTTP (AJAX) request with a specified PHP class & method.

Callback receives a single argument: the returned data from the PHP script.

__NB:__ EEDT implements a security protocol whereby the class specified in the `class_name` argument must have a public array property called `$eedt_act` that contains a list of all method names that can be called by the `eedt` library. If the class specified does not contain the method name specified in the `method_name` argument, an error will be returned.

__Example__
```javascript

```
