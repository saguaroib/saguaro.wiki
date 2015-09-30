Saguaro provides the ability for the software administrators to allow additional functionality while posting by enabling the use of text processors. When enabled, users can input specially formatted syntax in their posts to stylize and use additional features.

**USE_BBCODE** in the [configuration file](//github.com/spootTheLousy/saguaro/blob/master/config.php) must be enabled before using text processors.

At the time of writing, Saguaro has two available text processors:
 - BBCode: [_core/general/text_process/bbcode.php](//github.com/spootTheLousy/saguaro/blob/master/_core/general/text_process/bbcode.php).
 - Markdown: [_core/general/text_process/markdown.php](//github.com/spootTheLousy/saguaro/blob/master/_core/general/text_process/markdown.php).

To see all available text processors, [click here.](//github.com/spootTheLousy/saguaro/blob/master/_core/general/text_process)

Making your own
----
 - Use BBCode or Markdown as a template.
 - Extend the **TextProcessor** class from the same folder.
 - Use valid [PCRE.](//php.net/manual/en/book.pcre.php)