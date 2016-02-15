You can find in this article all features supported by the **[Raccoon _WordPress_ plugin](https://github.com/hiwelo/raccoon-plugin)** and some manifest.json content examples.

### Summary

1. [_WordPress_ theme namespace](#wordpress-theme-namespace)
2. [Theme supports](#theme-supports)
3. [Raccoon theme features](#raccoon-theme-features)
4. [Navigations](#navigations)


### _WordPress_ theme namespace
With the **[Raccoon _WordPress_ plugin](https://github.com/hiwelo/raccoon-plugin)**, you can define a specific namespace for your _WordPress_ theme.
This namespace will be mainly used by string translation methods like `__()` or `_e()` or `_x()` or `_n()`.

To define a specific namespace, you have to update `manifest.json` like that:
```json
{
  "namespace": "raccoon"
}
```
If empty or undefined, the default namespace will be `raccoon`.

If you want to use this namespace in your theme's files, you have to get the global variable `$namespace` and use it:
```php
global $namespace; // in the first lines of your current file
_e('Hello World!', $namespace);
```

### Theme supports
With the **[Raccoon _WordPress_ plugin](https://github.com/hiwelo/raccoon-plugin)**, you can easily set up all theme features with the `manifest.json` file.

All features described in the [_WordPress_ documentation](https://codex.wordpress.org/Function_Reference/add_theme_support) can be registered with or without arguments.
Considering the JSON format, a feature requires a least a boolean.

Here is the kind of statements that you can set up in your manifest:
```json
{
  "theme-support": {
    "title-tag": true,
    "post-thumbnail": true,
    "automatic-feed-links": true,
    "post-formats": [
      "link",
      "quote",
      "audio",
      "video"
    ],
    "html5": [
      "caption",
      "comment-form",
      "comment-list",
      "gallery",
      "search-form"
    ]
  }
}
```

### Raccoon theme features
The **[Raccoon _WordPress_ plugin](https://github.com/hiwelo/raccoon-plugin)** has a feature which allows you to (dis)able some Wordpress features like widgets or comments.
In the `manifest.json` file you can easily (de-)activate these features with:
```json
{
  "theme-features": {
    "comments": false,
    "widget": false,
    "js-detection": true,
    "cleanup": true
  }
}
```

* `"js-detection": true`: add a script in `wp_footer()` to remove HTML element's `.no-js` class if JavaScript is available 
* `"comments": false`: remove the comments feature globally for this theme
* `"widget": false`: remove the widgets feature globally for this theme
* `"all-settings": true`: activate a new option page in the admin panel with all options from the `wp-options` table in the database.
* `"thumbnail-in-lists": true`: add a new column in admin posts or pages lists with a thumbnail for each item
* `"cleanup": true`: activate a serie of scripts to cleanup all _WordPress_ mess


### Navigations
With the **[Raccoon _WordPress_ plugin](https://github.com/hiwelo/raccoon-plugin)**, you can easily set up navigations with the manifest file.

Each navigation must have a location and a readable description like in the [_WordPress_ documentation](https://codex.wordpress.org/Function_Reference/register_nav_menu).

For example if you want to register two navigations (a primary navigation and a list of social networks), you have to update your manifest like:
```json
{
  "navigations": {
    "primary": "Main navigation",
    "social": "Social links"
  }
}
```