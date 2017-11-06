On some platforms (at least macOS), if the formatter is found on your `$PATH` variable, the beautifier may not be able to be able to run the `command` that you specify in the beutifier unless you start Brackets from the command line.  

For example, if you follow the instructions to set up the [Go formatter](https://github.com/brackets-beautify/brackets-beautify/wiki/External-Formatter:-Go-Formatter-(gofmt)), you will have `gofmt` in your `$PATH` variable.  If you do not start Brackets from the command line, and you try to run the beautifier, you will probably see errors related to [#230](https://github.com/brackets-beautify/brackets-beautify/issues/230) like this in your Brackets developer tools:

```
Object {
    killed: false, 
    code: 127, 
    signal: null, 
    cmd: "gofmt /Users/USER_NAME/Documents/CODE_PATH/FILE.go"
}
```

Code **127** is the bash code for file not found meaning the external formatter that you are trying to use is not found.

On macOS, you can install the command line shortcut from the top menu by clicking `File -> Install Command Line Shortcut`:

![Brackets - Install Command Line Shortcut](https://user-images.githubusercontent.com/325543/32203770-6a244946-bdb3-11e7-80f5-09d57dcdd737.png)