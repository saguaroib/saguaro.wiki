If you are unable to diagnose or find the cause of a problem:
 - Enable *DEBUG_MODE* in Saguaro's config file.
 - Check your web server logs, especially for errors. ([Apache](https://httpd.apache.org/docs/1.3/logs.html#errorlog), [Errors](https://httpd.apache.org/docs/1.3/logs.html#errorlog))
  - PHP errors will be logged here too.

----

**Q:** I increased *MAX_KB* in the config, but large uploaded files are still rejected.    
**A:** Increase the [upload-max-filesize](//php.net/manual/en/ini.core.php#ini.upload-max-filesize) and [post-max-size](//php.net/manual/en/ini.core.php#ini.post-max-size) Core Directives in your PHP configuration file or add the following to *.htaccess*:

````
php_value post_max_size 8M
php_value upload_max_filesize 6M
````

We will not help you do this.