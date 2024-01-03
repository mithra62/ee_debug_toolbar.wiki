The Toolbar Library is a traditional CodeIgniter library to help you in manipulating the Toolbar. 

## Toolbar
The Toolbar library is loaded just like any other CodeIgniter library.

### Example

	$this->EE->load->library('toolbar');
	$this->EE->toolbar->get_settings();


## Methods
Below are the available methods to you. 

### get_settings()

	get_settings()

* __return__ - Array

Returns the EEDT Settings

### setup_files()

	setup_files(array $files)

* __$files__ - The files for the Files Toolbar
* __return__ - Array

Takes the included files and breaks up into mutli arrays for use in EEDT view

### setup_queries()

	setup_queries()

* __return__ - Array

Sets up the CodeIgniter SQL output for use in EEDT view

### setup_benchmarks()

	setup_benchmarks()

* __return__ - Array

Sets up the CodeIgniter Benchmark output for use in EEDT view

### format\_tmpl\_log()

	format_tmpl_log(array $log)

* __$log__ - The ExpressionEngine Template Log
* __return__ - Array

Takes the ExpressionEngine Template Log and breaks it up for use in EEDT view and Graph JSON

### format\_tmpl\_chart\_json()

	format_tmpl_chart_json(array $data)

* __$data__ - The ExpressionEngine Template Log data
* __return__ - Array

Creates the specialized array for the Template Graph and returns the JSON

### filesize_format()

	filesize_format($val, $digits = 3, $mode = "SI", $bB = "B")

* __$val__ - The number, in bytes, you want to format
* __$digits__ - The amount of decimal points to contain
* __return__ - String

Formats the given `$val` to a filesize

### get_themes()

	get_themes()

* __return__ - Array

Checks the system for the available themes and sets up as `$key => $value` array

### create\_theme\_url

	create_theme_url($theme, $sub_dir = '')

* __$theme__ - The theme directory name you want
* __$sub\_dir__ - Any sub directory to append
* __return__ - String

Creates the Theme asset URLs

### fetch\_action\_id

	fetch_action_id($class, $method)

* __$class__ - Module class name
* __$method__ - Class method
* __return__ - Int

Returns the ACT for the given params

### get\_action\_url

	get_action_url($method, $class = 'Ee_debug_toolbar')

* __$method__ - Module method name
* __$class__ - Class name
* __return__ - string

Returns the action URL for the given parameters 

### create\_act\_url

	create_act_url($act_method, $act_class = 'Ee_debug_toolbar_ext')

* __$act_method__ - Module method name
* __$act_class__ - Class name
* __return__ - string

Creates the URL for the EEDT ACT router for use by extensions

### cache\_panels

	cache_panels(array $panels, $path)

* __$panels__ - Array of the complete panel data
* __$path__ - Path to save the XML file
* __return__ - Null

Takes the panel data and writes them to $path

### make\_cache\_filename

	make_cache_filename()

* __return__ - String

Creates the Toolbar panel cache filename

### js_config

	js_config($vars = array())

* __$vars__ - The JS object used for creating the graph
* __return__ - String

Builds the JS Config to be output as JSON