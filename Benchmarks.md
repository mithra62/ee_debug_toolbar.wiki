This being ExpressionEngine, your benchmarking tool is the [benchmarks](http://codeigniter.com/user_guide/libraries/benchmark.html "CodeIgniter Benchmarks") library. 

To have your benchmark names readable within the Toolbar you have to follow a couple conventions. 

1. Your benchmark names should end in either the string "_start" or "_end".
2. Ensure the names are logical enoughed to be parsed using the below PHP: 

	`ucwords(str_replace(array('_', '-'), ' ', $key))`

Examples
'debug\_toolbar\_start' and 'debug\_toolbar\_end'