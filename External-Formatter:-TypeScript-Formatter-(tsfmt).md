1. Install TypeScript globally as it is a dependency for the formatter.  
  `npm install -g typescript`
2. Install the TypeScript Formatter (tsfmt) globally itself.  
  `npm install -g typescript-formatter`
3. [Install](https://github.com/zaggino/brackets-typescript#how-to-install) Brackets TypeScript (or another TypeScript extension) to make Brackets aware of the language. This creates and assigns the Language Id, which is used in the configuration later.
4. [Update](https://github.com/brackets-beautify/brackets-beautify#installation) Brackets Beautify to the latest version or at least [2.2.0](https://github.com/brackets-beautify/brackets-beautify/releases/tag/v2.2.0) when the support for external formatters was added.
5. Add the external formatter and configure the language in the [Brackets preferences](https://github.com/adobe/brackets/wiki/How-to-Use-Brackets#preferences).  
  Note, that the list of languages has to contain the [original list](https://github.com/brackets-beautify/brackets-beautify#configure-languages).

  ```json
  {
      "bb.beautify.beautifiers": {
          "tsfmt": {
              "command": "tsfmt"
          }
      },
      "bb.beautify.languages": {
          "css": "css",
          "ejs": "html",
          "handlebars": "html",
          "html": "html",
          "javascript": "js",
          "json": "js",
          "less": "css",
          "php": "html",
          "scss": "css",
          "svg": "html",
          "vue": "html",
          "xml": "html",
          "typescript": "tsfmt"
      }
  }
  ```
6. Reload Brackets to use the updated preferences.

---

Note, on macOS there can be an [issue](https://github.com/brackets-beautify/brackets-beautify/issues/230#issuecomment-340576577) with the `tsfmt` command not being in your `$PATH` unless you launch Brackets from the command line. You can make that possible by using `File -> Install Command Line Shortcut`:

![Brackets - Install Command Line Shortcut](https://user-images.githubusercontent.com/325543/32203770-6a244946-bdb3-11e7-80f5-09d57dcdd737.png)