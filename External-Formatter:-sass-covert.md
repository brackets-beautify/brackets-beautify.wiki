1. [Install Ruby](https://www.ruby-lang.org/en/documentation/installation/) as it is required for _Sass_ and its formatter _sass-convert_.
2. [Install](http://sass-lang.com/install) _Sass_ itself.  
  `gem install sass`
3. [Update](https://github.com/brackets-beautify/brackets-beautify#installation) Brackets Beautify to the latest version or at least [2.2.0](https://github.com/brackets-beautify/brackets-beautify/releases/tag/v2.2.0) when the support for external formatters was added.
4. Add the external formatter and configure the languages in the [Brackets preferences](https://github.com/adobe/brackets/wiki/How-to-Use-Brackets#preferences).  
  Note, that the list of languages has to contain the [original list](https://github.com/brackets-beautify/brackets-beautify#configure-languages).

    ```json
  {
      "bb.beautify.beautifiers": {
          "sass-convert-scss": {
              "command": "sass-convert -T scss "
          },
          "sass-convert-sass": {
              "command": "sass-convert "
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
          "sass": "sass-convert-sass",
          "scss": "sass-convert-scss",
          "svg": "html",
          "vue": "html",
          "xml": "html"
      }
  }
    ```
6. Reload Brackets to use the updated preferences.