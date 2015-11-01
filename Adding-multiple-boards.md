There are three primary ways to do this:
- [[Each board is a single-board install.|Installing]]
 - Nothing new here and you don't need this page to do it.
 - Just follow the [[installation instructions|Installing]] for each board.
- [Single + Multi](#single--multi)
 - One board is a single-board install and the rest are multi-board installs that use its files.
- [Multi + Centralized](#multi--centralized)
 - All boards are multi-installs and use a centralized location

Single + Multi
----
1. Set up a normal [single-board installation](https://github.com/spootTheLousy/saguaro/wiki/Installing).
2. Set up each multi-board install you want to use:
 - Copy everything other than the **_core/** folder into the desired folder.
 - Modify *PREFIX* in that folder's *config.php* to something unique to not conflict with other installs.
 - Modify *CORE_DIR* in that folder's *config.php* to point to the single-board's **_core/** folder.
 - Other shared directories, ending in *_DIR*, not tested in *test.php* may have to be modified also.
 - Run *test.php* to see if it finds the **_core/** folder.
 - Run *imgboard.php*.
 - Repeat as needed.

Multi + Centralized
----
1. Place the **_core/** folder somewhere accessible, or not.
2. Set up each multi-board install you want to use:
 - Copy everything other than the **_core/** folder into the desired folder.
 - Modify *PREFIX* in that folder's *config.php* to something unique to not conflict with other installs.
 - Modify *CORE_DIR* in that folder's *config.php* to point to the single **_core/** folder.
 - Other shared directories, ending in *_DIR*, not tested in *test.php* may have to be modified also.
 - Run *test.php* to see if it finds the **_core/** folder.
 - Run *imgboard.php*.
 - Repeat as needed.