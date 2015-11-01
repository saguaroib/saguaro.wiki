This page is to give instructions when upgrading from older versions where legacy support may have changed or been removed.

It is your responsibility to upgrade correctly and efficiently (if wanting to maintain existing board data, such as posts).    
Notes are provided to help make these decisions.

All references to config options are based on their names and values at the time of writing.

----

If upgrading from an installation before **[November 1st, 2015](//github.com/spootTheLousy/saguaro/commit/86689869bdef93f2974f601490a488973868f06c)**:
 - Passwords are now hashed with salts before being stored in the database, and verified when logging in.
 - ***test.php*** does not have legacy support to update old passwords automatically.
 - Therefore, the logins table must be [dropped from the database manually](//www.google.com/search?q=how+to+drop+a+mysql+table) and ***test.php*** needs to be run again.
  - Modify `$accounts` in ***test.php*** accordingly before running.