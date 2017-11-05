You can use [ClangFormat](https://clang.llvm.org/docs/ClangFormat.html) to format your C, C++, Java, JavaScript, Objective-C, and Protobuf code.

This configuration assumes that you have the binaries for ClangFormat on your `PATH` variable.  This varies between platforms, but macOS has a [BrewFormula](http://brewformulas.org/ClangFormat) that you can install with `brew install clang-format`.

Once you have ClangFormat installed, you should add a beautifier for it in your **brackets.json** Preferences File and tell the beautifier which formatter should be used by whichever language:

```json
{
    "bb.beautify.beautifiers": {
        "clang-format": {
            "command": "clang-format"
        }
    },
    "bb.beautify.languages": {
        "c": "clang-format",
        "cpp": "clang-format",
        "java": "clang-format"
    }
}
```

Additionally, if you would like to specify style rules for ClangFormat, you can add them to the `command` like this:

```json
{
    "bb.beautify.beautifiers": {
        "clang-format": {
            "command": "clang-format -style=\"{IndentWidth: 4, ColumnLimit: 0}\""
        }
    }
}
```

A full list of supported style options can be found here: [Clang-Format Style Options](https://clang.llvm.org/docs/ClangFormatStyleOptions.html).