The Output Helpers are a collection of functions in the standard CodeIgniter helper format to help you in creating a consistent output with the main Toolbar and other EEDT extensions. You load the helpers just like any other CodeIgniter helper:

### Example
	$this->EE->load->helpers('eedt_output');

## Functions 
Below are the available functions

### eedt_output_array()

	eedt_output_array($arr, $default = 'nothing_found', $pair_delim = ' =&gt; ', $tail_delim = '<br />')

* __$arr__ - The array() you want to output
* __$default__ - The language key to use as the default if the array is empty
* __$pair_delim__ - String to input between `$key` and `$value` of the array
* __$tail_delim__ - String to output at the end of each array item
* __return__ - String

Converts `$arr` into a string for display in panels.

### eedt_theme_url()

	eedt_theme_url()

* __return__ - String

Abstracts the creation of the third_party theme URL

### eedt_theme_path()

	eedt_theme_path()

* __return__ - String

Abstracts the creation of the third_party theme path on the server

### eedt_third_party_path()

	eedt_third_party_path()

* __return__ - String

Abstracts the creation of the third party add-ons path