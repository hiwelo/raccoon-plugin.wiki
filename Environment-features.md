The **[Raccoon _WordPress_ plugin](https://github.com/hiwelo/raccoon-plugin)** can use the environment status to perform some actions based on the environment.

### Environment status with _[Bedrock](https://roots.io/bedrock)_
_[Bedrock](https://roots.io/bedrock)_ is a _WordPress_ boilerplate which create a better projet structure mainly with a new `wp-content/` folder renamed `app/`.
_[Bedrock](https://roots.io/bedrock)_ use Composer and environments variables.

The **[Raccoon _WordPress_ plugin](https://github.com/hiwelo/raccoon-plugin)** can use environments variables from Bedrocks to know the environment status (development, production, staging) and manage which debug informations has to be returned by the theme.


### Manually setup environment status
If you don't use _[Bedrock](https://roots.io/bedrock/)_, you can manually set environment status in the manifest file like:
```json
{
  "environment-status": "development",
  "environment-status": "staging",
  "environment-status": "production"
}
```


### Remove some admin menu items in production
When your project is in production, you do not always want all admin menu items accessible to end users.
With this plugin, you can set items to remove from the production menu.

For example, to delete the item "Tools" and the subitem theme menu editor (parent item: `themes.php`), you have to add these lines in your manifest:
```json
{
  "production": {
    "admin-menu": {
      "remove": [
        "tools.php",
        {
          "themes.php": ["nav-menus.php"]
        }
      ]
    }
  }
}
```