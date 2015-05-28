Saguaro is easy to translate and already includes a few translations to start off with.

[View currently available languages.](//github.com/spootTheLousy/saguaro/tree/master/lang)

Changing the Language
----
As of commit [a13d8a...](//github.com/spootTheLousy/saguaro/commit/a13d8a83f37bb357e07c99c50686b700ca011ed1) language files are stored individually and do not need to be moved or renamed to utilize them.

To change the language used by the board, modify the board's configuration file. The string entered should be the file name of the desired language's [ISO 639‑1](//wikipedia.org/wiki/ISO_639-1) code.

For example, to use United States English the configuration file would have this:

```define(LANGUAGE, 'en-us');```

Providing a Translation
----
Please use the [latest version of the English template.](//github.com/spootTheLousy/saguaro/blob/master/lang/en-us.php)

To submit:

1. Fork the repository.
2. Translate to the desired language.
3. Place the translation in the **lang** folder at the root.
4. Rename it to be as accurate as possible according to [ISO 639‑1](//wikipedia.org/wiki/ISO_639-1).
5. Submit a [pull request](//github.com/spootTheLousy/saguaro/compare/).

**NOTE:** As of [89eebb...](//github.com/spootTheLousy/saguaro/commit/89eebb08119fb5e6e7028be9c76e2a9352fb27a0) the configured language is applied on top of *en-us* ensuring a complete translation.