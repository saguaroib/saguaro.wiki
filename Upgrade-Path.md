This page is to give instructions when upgrading from older versions where legacy support may have changed or been removed.

It is your responsibility to upgrade correctly and efficiently (if wanting to maintain existing board data, such as posts).    
Notes are provided to help make these decisions.

All references to config options are based on their names and values at the time of writing.

A majority of SQL table changes that break legacy support can theoretically can be brought forward through specially crafted modify queries which have yet to be provided.

----

As of **[April 4th, 2016](https://github.com/spootTheLousy/saguaro/commit/06c492698bfe3be3e2dde8b4ab08cffc3116ebb2)**:

- All post tables from older versions of saguaro must be updated manually:   
- **Posts table**:
 - Rename `root` column to `modified`
 - Insert a INT column called `last` after `permasage` column and before `modified` column named
- **Ban table**
 - Rebuilt entirely
- `config.php` must be replaced entirely
- Language files must be replaced entirely
- Re-run test.php after ensuring you have made backups of your settings, resources and tables.

As of **[February 22nd, 2016](//github.com/spootTheLousy/saguaro/commit/c0b656811ea4c00b96e9fb417ee4c23af5488e7f)**:
 - One column was removed and two were added in the post table, breaking legacy support.
 - Manually removing the `root` column and adding the `last` and `modified` columns *should* bring new boards forward.
  - Please provide a SQL modify query to do this.
  - Columns: `last int, modified TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`
 - Without the above fixes, old boards will not work.

As of **[November 1st, 2015](//github.com/spootTheLousy/saguaro/commit/86689869bdef93f2974f601490a488973868f06c)**:
- Passwords are now hashed with salts before being stored in the database, and verified when logging in.
- ***test.php*** does not have legacy support to update old passwords automatically.
- Therefore, the logins table must be [dropped from the database manually](//www.google.com/search?q=how+to+drop+a+mysql+table) and ***test.php*** needs to be run again.
  - Modify `$accounts` in ***test.php*** accordingly before running.