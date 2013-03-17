## Basic Configuration
You can choose a different theme from the Extension Settings area. Go to the Extensions page and click on Settings for EE Debug Toolbar.

### Theme
Select the theme you want the Toolbar to use. EEDT ships with 3 themes (Default, Bootstrap, and Hot Dog Stand).

### Toolbar Position
Where do you want the toolbar to appear on the page? (Top Left, Bottom Left, Top Right, Bottom Right)

## Config Overrides
You can also use Config Overrides to set the settings for the toolbar. 

The convention for [Focus Lab LLC Master Config](https://github.com/focuslabllc/ee-master-config):

```php
<?php
$env_config['ee_debug_toolbar']['theme'] = 'default';
```

or

```php
<?php
$env_config['ee_debug_toolbar']['theme'] = 'bootstrap';
```

The convention for EE Config:

```php
<?php
$config['ee_debug_toolbar']['theme'] = 'default';
```

or

```php
<?php
$config['ee_debug_toolbar']['theme'] = 'bootstrap';
```