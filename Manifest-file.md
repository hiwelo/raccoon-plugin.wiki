To avoid multiple initialization functions in your Theme, **[Raccoon WordPress plugin](https://github.com/hiwelo/raccoon-plugin)** allows you to use a _JSON_ configuration file: `manifest.json`.

In this file, you can set a lot of themes features proposed by _WordPress_.

### Where to create the `manifest.json` file
This plugin checks if a `manifest.json` file is available in the theme's root directory.
If this file is available, it loads all asked features before the loading of your theme.

If you want to use a different name for the manifest file, you have to set a constant into your `functions.php` file to indicate the custom filename.
```php
// if the `manifest.json` file is renamed `raccoon.json`
define('RACCOON_MANIFEST_FILE', 'raccoon.json');
```