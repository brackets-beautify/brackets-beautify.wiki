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