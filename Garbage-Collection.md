The Garbage Collection Library contains the necessary functionality to keep the cache mechanism in check.  

## Ee_toolbar_gc
The Garbage Collection library is loaded just like any other CodeIgniter library.

### Example

	$this->EE->load->library('ee_toolbar_gc', null, 'garbage_collection');
	$this->EE->garbage_collection->run();


## Methods
Below are the available methods to you. 

### expired()

	expired($file)

* __$file__ - The full path to the cached file
* __return__ - Bool

Determines whether a given `$file` is past the `$expires` property

### delete()

	delete($file)

* __$file__ - The full path to the cached file
* __return__ - Bool

Deletes the given `$file`

### run()

	run()

* __return__ - Null

Executes the cache mechanism