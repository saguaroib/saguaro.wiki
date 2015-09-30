Saguaro provides the ability for the software administrators to allow additional functionality while posting by enabling the use of text processors. When enabled, users can input specially formatted syntax in their posts to stylize and use additional features.

**USE_BBCODE** in the [configuration file](//github.com/spootTheLousy/saguaro/blob/master/config.php) must be enabled before using text processors.

At the time of writing, Saguaro has two available text processors:
 - BBCode: [_core/general/text_process/bbcode.php](//github.com/spootTheLousy/saguaro/blob/master/_core/general/text_process/bbcode.php).
 - Markdown: [_core/general/text_process/markdown.php](//github.com/spootTheLousy/saguaro/blob/master/_core/general/text_process/markdown.php).

To see all available text processors, [click here.](//github.com/spootTheLousy/saguaro/blob/master/_core/general/text_process)

----

``[b]bold[/b]`` **Makes the surrounded text bold.**    
``[i]italicized[/i]`` *Italicizes the surrounded text.*    
``[u]underlined[/u]`` Underlines the surround text.    
``[spoiler]you can't see this until you hover![/spoiler]`` Hides the surrounded text until hovered over.    
``[size=1]resized (use 1-9)[/size]`` Resizes the surrounded text, on a scale of 1 to 9.    
``[quote]quote[/quote]`` Makes the surround text clearly noticeable.      
``[youtube]http://www.youtube.com/watch?v=fgtxb9yBggc[/youtube]`` Embeds a YouTube video into the post.    
``[s]strike[/s]`` ~~Strikes through the surrounded text.~~    
``[color=red]red text[/color]`` ``[color=#0000FF]blue text[/color]`` Modifies the color of the surrounded text.
