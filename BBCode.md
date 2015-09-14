BBCode functionality is available from the included [_core/general/bbcode.php](//github.com/spootTheLousy/saguaro/blob/master/_core/general/bbcode.php).

**USE_BBCODE** in the [configuration file](//github.com/spootTheLousy/saguaro/blob/master/config.php) must be enabled before using.

----

``[b]bold[/b]``  
**Makes the surrounded text bold.**

``[i]italicized[/i]``  
*Italicizes the surrounded text.*

``[u]underlined[/u]``  
Underlines the surround text.

``[spoiler]you can't see this until you hover![/spoiler]``  
Hides the surrounded text until hovered over.

``[color=red]red text[/color]``    
``[color=#0000FF]blue text[/color]``  
Modifies the color of the surrounded text.

``[s]strike[/s]``  
~~Strikes through the surrounded text.~~

``[size=1]resized (use 1-9)[/size]``  
Resizes the surrounded text, on a scale of 1 to 9.

``[quote]quote[/quote]``  
Makes the surround text clearly noticeable.

``[youtube]http://www.youtube.com/watch?v=fgtxb9yBggc[/youtube]``  
Embeds a YouTube video into the post.

Some available processors may not be listed above.    
To see all available processors, see [_core/general/bbcode.php](//github.com/spootTheLousy/saguaro/blob/master/_core/general/bbcode.php).

Making your own BBCode processors
----
**Needed:**
 - A basic understanding of PHP to fix errors.
 - Understanding of regular expressions, substitutions, and PHP's `preg_replace`.
 - A text editor.

1. Open your [_core/general/bbcode.php](//github.com/spootTheLousy/saguaro/blob/master/_core/general/bbcode.php) in your favorite text editor.
2. Scroll to bottom of the `$processors` array, which contains pre-existing processors.
  - The index's key (left side) is the expression and the value (right) is the substitution.
3. Have fun.

Developers who would like to leverage the BBCode class do not need to modify the class. Simply load and initialize the class as normal and modify `$processors` during runtime.