**Q:** I increased *MAX_KB* in the config, but large uploaded files are still rejected.    
**A:** Increase the [upload-max-filesize](//php.net/manual/en/ini.core.php#ini.upload-max-filesize) and [post-max-size](//php.net/manual/en/ini.core.php#ini.post-max-size) Core Directives in your PHP configuration file or add the following to *.htaccess*:

````
php_value post_max_size 8M
php_value upload_max_filesize 6M
````

We will not help you do this.