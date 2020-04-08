# What are the new changes in release 2.4.0

Media is now organized by WP-Stateless using the `Bucket Folder` setting. With this update, WP-Stateless will now organize the media in the server in addition to GCS. 

We will disable the WP option `Organize Media` in Settings >> Media page. If it was enabled `%date_year%/%date_month%` will be added on `Bucket Folder` setting.

`Bucket Folder` setting now allows wildcard. Example `%site_id%`, `%date_year%`, `%date_month%`, etc.

Third-party plugins that don't use the media library will ignore the `Bucket Folder` setting. They will upload to there own directory.
In multisite, they will upload inside specific site directory (ex. sites/1), regardless of the `Bucket Folder` setting.

# 
### Note: Existing media will not be affected by these changes.
### Note: Please review your `Bucket Folder` setting after the update.