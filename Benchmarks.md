To have your [benchmarks](http://codeigniter.com/user_guide/libraries/benchmark.html "benchmarks") used within the Toolbar you have to follow a couple conventions. 

1. Your benchmark names should end in either the string "_start" or "_end".
2. Ensure the names are logical enoughed to be parsed using: 

	`ucwords(str_replace(array('_', '-'), ' ', $key))`

## Examples #
'debug\_toolbar\_start' and 'debug\_toolbar\_end'