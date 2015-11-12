If you are unable to diagnose or find the cause of a problem:
 - Enable *DEBUG_MODE* in Saguaro's config file.
 - Check your web server logs, especially for errors. ([Apache](https://httpd.apache.org/docs/1.3/logs.html) / [Errors](https://httpd.apache.org/docs/1.3/logs.html#errorlog))
  - PHP errors may also be logged here.

We will **not** provide assistance for solutions provided on this page, as they are outside the scope of the project.

----

***P:*** I recently upgraded to a new version and some/everything is broken!    
***S:*** Refer to the [Upgrade Path](https://github.com/spootTheLousy/saguaro/wiki/Upgrade-Path) page.

***P:*** I increased *MAX_KB* in the config, but large uploaded files are still rejected.    
***S:*** Increase the [upload-max-filesize](//php.net/manual/en/ini.core.php#ini.upload-max-filesize) and [post-max-size](//php.net/manual/en/ini.core.php#ini.post-max-size) Core Directives in your PHP configuration file or add the following to *.htaccess*:

````
php_value post_max_size 8M
php_value upload_max_filesize 6M
````

----

***P:*** Whenever I visit `http://mysite.com/board/catalog`, it says my catalog can't be found!
***S:*** Make sure your `.htaccess_sample` in your board dir is updated and has been renamed to `.htaccess` for it to carry out the rewrite properly. [Read the comments here to get more information on this](https://github.com/spootTheLousy/saguaro/pull/150).

----