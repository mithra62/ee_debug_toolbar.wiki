The DebugToolbar\Panels\Model API is your gateway for creating a fully customizable debugging front end.

## Eedt\_panel_model

> You can *not* instantiate this class using the CI load mechanism. It has to be instantiated directly like the example.

### Example

	$panel = new Eedt_panel_model;
	$pane->set_name('my_panel_name');


## Methods
Below are the available methods to you. 

### set_name()

	set_name($name)

* __$name__ - Panel name. Toolbar short name (used in CSS and JS targeting)
* __return__ - Null

Set panel short name

### get_name()

	get_name()

* __return__ - String

Get panel short name

### get_target()

	get_target()

* __return__ - String

Returns the auto-generated data-target used in DOM targeting

### set\_button\_label()

	set_button_label($label)

* __$label__ - Panel label
* __return__ - Null

Set panel short name

### get\_button\_label()

	get_button_label()

* __return__ - String

### set\_button\_icon()

	set_button_icon($filename)

* __$filename__ - Panel label
* __return__ - Null

The URL to the panel icon image

### get\_button\_icon()

	get_button_icon()

* __return__ - String

### set\_button\_icon\_alt\_text()

	set_button_icon_alt_text($text="")

* __$text__ - Panel Icon Alt attribute
* __return__ - Null

Set panel short name

### get\_button\_icon\_alt\_text()

	get_button_icon_alt_text()

* __return__ - String

### set\_panel_contents()
	set_panel_contents($html = "")

* __$html__ - The panel content
* __return__ - Null

The content to appear in your panel. 

### get\_panel_contents()
	get_panel_contents()

* __return__ - String

### set\_panel\_css_class()
	set_panel_css_class($css)

* __$css__ - Valid CSS Class 
* __return__ - Null

The CSS Class to attach to the panel button wrapper 

### get\_panel\_css\_class()

	get_panel_css_class()

* __return__ - String

### add\_js()

	add_js($filename, $page_load = FALSE)

* __$filename__ - URL to JS file 
* __$page_load__ - Flag to have JS executed on page load 
* __return__ - Null

Any JS files the panel should load

### get\_js()

	get_js()

* __return__ - Array

The array contains the "ondemand" loading JS

### get\_page\_load\_js()

	get_page_load_js()

* __return__ - Array

The array contains the page load JS

### add\_css()

	add_css($filename, $page_load = FALSE)

* __$filename__ - URL to CSS file 
* __$page_load__ - Flag to have CSS executed on page load 
* __return__ - Null

Any CSS files the panel should load

### get\_css()

	get_css()

* __return__ - Array

The array contains the "ondemand" loading CSS

### get\_page\_load_css()

	get_page_load_css()

* __return__ - Array

The array contains the page load CSS

### set\_injection_point()

	set_injection_point($injection_point = Eedt_panel_model::PANEL_IN_TOOLBAR)

* __$injection\_point__ - Placement of your HTML
* __return__ - Null

Where in the Toolbar HTML should your output be placed. Should use constant of:

* Eedt_panel_model::PANEL_IN_TOOLBAR
* Eedt_panel_model::PANEL_BEFORE_TOOLBAR
* Eedt_panel_model::PANEL_AFTER_TOOLBAR

	//example
	$panel->set_injection_point(Eedt_panel_model::PANEL_IN_TOOLBAR);


### get\_injection_point()

	get_injection_point()

* __return__ - int

### set\_show_button()

	set_show_button($enabled = true)

* __$enabled__ -  Flag to enable/disable the panel button
* __return__ - Null

Should the Toolbar have a button for the panel?

### show_button()

	show_button()

* __return__ - Bool

### set\_panel\_fetch_url()

	set_panel_fetch_url($panel_fetch_url)

* __$panel\_fetch\_url__ -  URL to fetch Panel Content
* __return__ - Null

Where to get the panel contents if the panel doesn't execute on initial page load.

### get\_panel\_fetch_url()

	get_panel_fetch_url()

* __return__ - String