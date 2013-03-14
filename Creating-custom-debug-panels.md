The ExpressionEngine Debug Toolbar (EEDT) is fully extensible and adding your own debug panels can be done from any EE add-on extension.

A rough outline of the process:

1. Create an ExpressionEngine extension that hooks into our custom EEDT hooks.
2. When your extension is called, create an instance of the `Eedt_panel_model` class, customise it to your needs and return it.
3. Thats it!

If you want to provide more advanced functionality then EEDT provides a full PHP and JS API that will not only let you change the look and functionality of your debug panel, but also break out of the "panel" paradigm and create fully featured page widgets.

### A few important concepts

__Panel output caching__
By default, the EEDT tries to keep its page footprint as small as possible. As such, any HTML contents you provide for your panel will actually be loaded and inserted into the panel dynamically when a user clicks your panel's toolbar button.  Thankfully, this entire process is hidden from you, so you can focus on simply building your own custom debug panel.

__Ajax communication__
The `eedt` JS library provides convenience methods for communicating with your PHP scripts. It is important to remember that any performance measurements you make during the AJAX request will be for the __wrong__ page request, since the page load will have already occured.

## Create an ExpressionEngine extension
First step is to simply create your panel extension. If unsure, checkout the official [ExpressionEngine docs](http://ellislab.com/expressionengine/user-guide/development/extensions.html).

The extension hook used when creating the extension is called `ee_debug_toolbar_add_panel`.  Your activate extension method could look like this:

```php
<?php
public function activate_extension()
{
	$data = array();
	
	$data[] = array(
			'class'     => 'My_custom_panel_ext',
			'method'    => 'ee_debug_toolbar_add_panel',
			'hook'      => 'ee_debug_toolbar_add_panel',
			'settings'  => '',
			'priority'  => 500,
			'version'   => $this->version,
			'enabled'   => 'y'
	);

	foreach($data AS $ex)
	{
		$this->EE->db->insert('extensions', $ex);	
	}		
}
```

In this instance we specified for the hook to call a method called `ee_debug_toolbar_add_panel`. Here is what our method could look like:

```php
<?php
public function ee_debug_toolbar_add_panel(array $panels, array $view)
{
	$panels = ($this->EE->extensions->last_call != '' ? $this->EE->extensions->last_call : $panels);
	
	$panels['my_custom_panel'] = new Eedt_panel_model();
	$panels['my_custom_panel']->set_name('my_custom_panel');
	$panels['my_custom_panel']->set_button_icon(URL_THIRD_THEMES.'my_custom_panel/images/my_custom_panel.png');
	$panels['my_custom_panel']->set_button_label("Toolbar button label");
	$panels['my_custom_panel']->set_panel_contents($this->EE->load->view('custom_view', $vars, TRUE));
	
	return $panels;
}
```

As you can see, the `ee_debug_toolbar_add_panel` method is called with two arguments. The first argument is the panel array and the second is a collection of toolbar settings and values for use by our panel.

In order to create a panel, we simply need to instantiate a new `Eedt_panel_model`, set some properties such as name, labels etc, add it onto the `$panels` array and then return it.

We've also used the `$this->EE->load->view('custom_view', $vars, TRUE)` to fetch the panel contents from a PHP view file as a string.