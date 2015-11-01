If upgrading, refer to [Upgrade Path](https://github.com/spootTheLousy/saguaro/wiki/Upgrade-Path) first.

----

- Properly set up [config.php](//github.com/spootTheLousy/saguaro/blob/master/config.php), ensuring there are no undefined (*CHANGEME*) values.
 - If a value requires a double-quote (") escape it as `\"` or wrap the value in single-quotes: `'"potato"'`. Likewise for single-quote (').
- Access *test.php* from your web browser to begin installation which will:
 - Test your versions of PHP, GD, and MySQL.
 - Create the working MySQL database and tables for storing information.
 - Create additional working folders in the same directory and ensure they have proper permissions.
- If all went well, access *imgboard.php* to generate the board.