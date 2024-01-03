The Toolbar Service is a traditional ExpressionEngine Service to help you in manipulating the Toolbar. 

## Toolbar
The Toolbar library is loaded just like any other CodeIgniter library.

### Example

	$toolbar =  ee('ee_debug_toolbar:ToolbarService');
	$toolbar->getSettings();


## Methods
Below are the available methods to you. 

### getSettings()

	getSettings()

* __return__ - Array

Returns the EEDT Settings

### setupFiles()

	setupFiles(array $files)

* __$files__ - The files for the Files Toolbar
* __return__ - Array

Takes the included files and breaks up into mutli arrays for use in EEDT view

### setupQueries()

	setupQueries()

* __return__ - Array

Sets up the ExpressionEngine SQL output for use in EEDT view

### setupBenchmarks()

	setupBenchmarks()

* __return__ - Array

Sets up the ExpressionEngine Benchmark output for use in EEDT view

### formatTmplLog()

	formatTmplLog(array $log)

* __$log__ - The ExpressionEngine Template Log
* __return__ - Array

Takes the ExpressionEngine Template Log and breaks it up for use in EEDT view and Graph JSON

### formatTmplChartJson()

	formatTmplChartJson(array $data)

* __$data__ - The ExpressionEngine Template Log data
* __return__ - Array

Creates the specialized array for the Template Graph and returns the JSON

### filesizeFormat()

	filesizeFormat($val, $digits = 3, $mode = "SI", $bB = "B")

* __$val__ - The number, in bytes, you want to format
* __$digits__ - The amount of decimal points to contain
* __return__ - String

Formats the given `$val` to a filesize

### getThemes()

	getThemes()

* __return__ - Array

Checks the system for the available themes and sets up as `$key => $value` array

### createThemeUrl

	createThemeUrl($theme, $sub_dir = '')

* __$theme__ - The theme directory name you want
* __$sub\_dir__ - Any sub directory to append
* __return__ - String

Creates the Theme asset URLs

### fetchActionId

	fetchActionId($class, $method)

* __$class__ - Module class name
* __$method__ - Class method
* __return__ - Int

Returns the ACT for the given params

### getActionUrl

	getActionUrl($method, $class = 'Ee_debug_toolbar')

* __$method__ - Module method name
* __$class__ - Class name
* __return__ - string

Returns the action URL for the given parameters 

### createActUrl

	createActUrl($act_method, $act_class = 'Ee_debug_toolbar_ext')

* __$act_method__ - Module method name
* __$act_class__ - Class name
* __return__ - string

Creates the URL for the EEDT ACT router for use by extensions

### cachePanels

	cachePanels(array $panels, $path)

* __$panels__ - Array of the complete panel data
* __$path__ - Path to save the XML file
* __return__ - Null

Takes the panel data and writes them to $path

### makeCacheFilename

	makeCacheFilename()

* __return__ - String

Creates the Toolbar panel cache filename

### jsConfig

	jsConfig($vars = array())

* __$vars__ - The JS object used for creating the graph
* __return__ - String

Builds the JS Config to be output as JSON