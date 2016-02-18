If you are unable to diagnose or find the cause of a problem:
 - Update to the [latest version!](https://github.com/spootTheLousy/saguaro/archive/master.zip)
  - Backup the old files if needed.
  - Partial updating (like just *_core*) is ***not recommended!*** Update everything!
 - Enable *DEBUG_MODE* in Saguaro's config file.
 - Check your web server logs, especially for errors. ([Apache](https://httpd.apache.org/docs/1.3/logs.html) / [Errors](https://httpd.apache.org/docs/1.3/logs.html#errorlog))
  - PHP errors may also be logged here.
  - These are useful when posting [new issues](https://github.com/spootTheLousy/saguaro/issues) not covered here.

We will **not** provide assistance for most solutions provided on this page, as they are outside the scope of the project or very simple fixes.

----

***P:*** When I go to *test.php* all I get is a blank page!   
***S:*** Delete the *.test_lockout* file in the same folder as it. The file may be hidden.

***P:*** I recently upgraded to a new version and some/everything is broken!    
***S:*** Refer to the [Upgrade Path](https://github.com/spootTheLousy/saguaro/wiki/Upgrade-Path) page.    
Also keep in mind, the imageboard is never 100% stable or bug free. We strive for it though.

***P:*** I increased *MAX_KB* in the config, but large uploaded files are still rejected.    
***S:*** Increase the [upload-max-filesize](//php.net/manual/en/ini.core.php#ini.upload-max-filesize) and [post-max-size](//php.net/manual/en/ini.core.php#ini.post-max-size) Core Directives in your PHP configuration file or add the following to *.htaccess*:

````
php_value post_max_size 8M
php_value upload_max_filesize 6M
````

***P:*** Catalog (`http://mysite.com/board/catalog`) doesn't work!   
***S:*** If using Apache, rename `.htaccess_sample` to `.htaccess` in the affected board's directory. [More info.](https://github.com/spootTheLousy/saguaro/pull/150)