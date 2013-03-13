## Javascript Reference

The ExpressionEngine Developer Toolbar (EEDT) loads a javascript library called `eedt.js`. The `eedt.js` library handles the entire EEDT lifecycle but also exposes an API that allows you to do the following:

* Listen for toolbar events, such as _init_ and _ready_
* Listen for panel events, such as _init_, _open_ and _close_
* Communicate via AJAX with server side PHP scripts
* Dynamically load CSS & JS assets

The library is available as the `eedt` JS global object.

## EEDT.js API

### ready()

`eedt.ready(callback)`

Specify a function to be called when the `eedt` library is fully loaded. Callback recieves two arguments: jQuery object and the `eedt` object.

Since the eedt.js library depends on jQuery (and will load it dynamically if not present on the page) this method is very useful for running code that depends on jQuery being present or that needs to communicate with PHP scripts using the `eedt.ajax()` method.

__Example__

```javascript
eedt.ready(function($, eedt){
	//Code
})
```
