## Basic Theme

To create a theme you basically have to do the following:

1. Create a folder in the `third_party/ee_debug_toolbar/themes` directory. Give it the same name as your theme.
2. Create a directory in your theme folder called `css`. For example, `themes/your_theme_name`.
3. Create a file called `ee_debug_toolbar.css` in the css directory. 

Be sure to take a look at an existing theme to get an overview of what classes are available. The Bootstrap theme is a good example of a basic theme. 

## Advanced Themes

In addition to the above, you can also create more advanced functionality and have full control over the presentation of your theme. You can override the main theme JavaScript, Graph, and images (as well as the CSS).

**Be aware:** if any of the below directories exist the Toolbar will assume you have the appropriate resources available. 

1. images
2. css
3. js

To start, you should really just copy/paste the "default" theme into it's own folder. This theme has all the resources used and the folder hierarchy will match perfectly if you do this. Name it whatever you like. 

Start customizing away. You have 100% complete control over all the theme options. You can change all the theme JavsScript, the template graph, as well as all the icon graphics.

## Theme Credits 
Theme designers have the option of including a special config.php file with their theme to include details about their theme. For example, you can include copy to credit icon designers (to comply with licensing) or whatever you want. 

To start, just create a file called `config.php` in your main theme directory. For example, in the Hot Dog Stand theme the file is located at `/themes/third_party/ee_debug_toolbar/themes/hot_dog_stand/config.php`.

Inside the config file just include an array like the below and modify as desired:
```
<?php  if (!defined('BASEPATH')) exit('No direct script access allowed');

$theme_credits = array(
		'credit_blurb' => 'Here is my credit!',
);
```