The `DebugToolbar\Panels\Model` API is your gateway for creating a fully customizable debugging front end.

## DebugToolbar\Panels\Model

### Example

	$panel = new DebugToolbar\Panels\Model;
	$pane->setName('my_panel_name');


## Methods
Below are the available methods to you. 

### setName()

	setName($name)

* __$name__ - Panel name. Toolbar short name (used in CSS and JS targeting)
* __return__ - Null

Set panel short name

### getName()

	getName()

* __return__ - String

Get panel short name

### getTarget()

	getTarget()

* __return__ - String

Returns the auto-generated data-target used in DOM targeting

### setButtonLabel()

	setButtonLabel($label)

* __$label__ - Panel label
* __return__ - Null

Set panel short name

### getButtonLabel()

	getButtonLabel()

* __return__ - String

### setButtonIcon()

	setButtonIcon($filename)

* __$filename__ - Panel label
* __return__ - Null

The URL to the panel icon image

### getButtonIcon()

	getButtonIcon()

* __return__ - String

### setButtonIconAltText()

	setButtonIconAltText($text="")

* __$text__ - Panel Icon Alt attribute
* __return__ - Null

Set panel short name

### getButtonIconAltText()

	getButtonIconAltText()

* __return__ - String

### setPanelContents()
	setPanelContents($html = "")

* __$html__ - The panel content
* __return__ - Null

The content to appear in your panel. 

### getPanelContents()
	getPanelContents()

* __return__ - String

### setPanelCssClass()
	setPanelCssClass($css)

* __$css__ - Valid CSS Class 
* __return__ - Null

The CSS Class to attach to the panel button wrapper 

### getPanelCssClass()

	getPanelCssClass()

* __return__ - String

### addJs()

	addJs($filename, $page_load = FALSE)

* __$filename__ - URL to JS file 
* __$page_load__ - Flag to have JS executed on page load 
* __return__ - Null

Any JS files the panel should load

### getJs()

	getJs()

* __return__ - Array

The array contains the "ondemand" loading JS

### getPageLoadJs()

	getPageLoadJs()

* __return__ - Array

The array contains the page load JS

### addCss()

	addCss($filename, $page_load = FALSE)

* __$filename__ - URL to CSS file 
* __$page_load__ - Flag to have CSS executed on page load 
* __return__ - Null

Any CSS files the panel should load

### getCss()

	getCss()

* __return__ - Array

The array contains the "ondemand" loading CSS

### getPageLoadCss()

	getPageLoadCss()

* __return__ - Array

The array contains the page load CSS

### setInjectionPoint()

	setInjectionPoint($injection_point = Model::PANEL_IN_TOOLBAR)

* __$injection\_point__ - Placement of your HTML
* __return__ - Null

Where in the Toolbar HTML should your output be placed. Should use constant of:

* Model::PANEL_IN_TOOLBAR
* Model::PANEL_BEFORE_TOOLBAR
* Model::PANEL_AFTER_TOOLBAR

	//example
	$panel->setInjectionPoint(Model::PANEL_IN_TOOLBAR);


### getInjectionPoint()

	getInjectionPoint()

* __return__ - int

### setShowButton()

	setShowButton($enabled = true)

* __$enabled__ -  Flag to enable/disable the panel button
* __return__ - Null

Should the Toolbar have a button for the panel?

### showButton()

	showButton()

* __return__ - Bool

### setPanelFetchUrl()

	setPanelFetchUrl($panel_fetch_url)

* __$panel\_fetch\_url__ -  URL to fetch Panel Content
* __return__ - Null

Where to get the panel contents if the panel doesn't execute on initial page load.

### getPanelFetchUrl()

	getPanelFetchUrl()

* __return__ - String