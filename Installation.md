To avoid multiple initialization functions in your Theme, **[Raccoon WordPress plugin](https://github.com/hiwelo/raccoon-plugin)** allows you to use a _JSON_ or a _YAML_ configuration file: the manifest.

In this file, you can set a lot of themes features proposed by _WordPress_.


### Plugin install
To install the **[Raccoon Plugin](https://github.com/hiwelo/raccoon-plugin)** in your
WordPress project, you can :

1. Clone the repository in your _WordPress_ plugin directory :
`git clone https://github.com/hiwelo/raccoon-plugin.git`

2. If your using _Composer_ and an environment like _[Bedrock](https://roots.io/bedrock)_ : `composer require hiwelo/raccoon-plugin`


If you want to install this plugin directly in your WordPress without Composer, I suggest you to install it in the *Must-Use Plugins* `mu-plugins/` directory.

If you want to install this plugin with _Composer_, note that this package has a specific type (`wordpress-muplugin`) for a direct installation into the `mu-plugins/` directory (like in _[Bedrock](https://roots.io/bedrock)_).


### Where to create the manifest file
This plugin checks if a manifest file is available in the theme's root directory.
If this file is available, it loads all asked features before the loading of your theme.

By default, the plugin check for a `manifest.json` file.


### Use a different manifest filename
If you want to use a different name for the manifest file, you have to set a constant into your `functions.php` file to indicate the custom filename.
```php
// by example if the `manifest.json` file is here named `raccoon.yaml`
define('RACCOON_MANIFEST_FILE', 'raccoon.yaml');
```