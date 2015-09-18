#Standards:

We currently use the [PSR-1](//www.php-fig.org/psr/psr-2/) style for formatting. Or try to.

- Avoid working on *imgboard.php*, except when needed (such as loading a class).
 - This was a huge change to improve clarity and modifications, we don't need to go back to a 3000 line file.
- Do most of your heavy lifting from a class, and use preexisting ones when possible.
 - If you need help with this feel free to ask.
- Intended usage of `' '` and `" "` for strings.
 - PHP treats single- and double-quotes differently.
 - Double-quotes evaluate variables in strings: `"'ello $name!"`.
 - Single-quotes do not and you don't have to escape double-quotes: `'That's what "she" said.'`
 - Use single-quotes as much as possible. A majority of the old code was escaped double-quotes wrapped in double-quotes without using variable evaluation.

That's literally it so far.

#Pull requests
Things that will get rejected:
- Excessive amount of modifications done to *imgboard.php*.
 - There may be a valid reason for it but it could probably also still work if relocated.
- Classes replicating functionality of others. Extend similar ones when possible.
 - For instance, **thread/thread.php** to generate entire threads and **thread/post.php** to generate posts.
- `include*` and `require*` statements that don't respect the config's directory settings.
 - This is to ease future multi-board installations.

#These contribution conditions are too difficult!
They're really not.

It may seem arbitrary at first but by abiding to these conditions it improves code readability and modifications for everyone, not just the person who made it.

While the current structure may not be the most optimized, over time it can only get better.

#Resources
- [PHP: Classes and Objects (OOP)](//php.net/manual/en/language.oop5.php)
- 