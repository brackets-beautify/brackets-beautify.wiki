1. Install [The Go Programming Language](https://golang.org/dl/)
2. Add the external formatter and configure the languages in the [Brackets preferences](https://github.com/adobe/brackets/wiki/How-to-Use-Brackets#preferences).

This configuration assumes that you have the binaries for Go on your `PATH` variable.  This varies between platforms, but you can find documentation for adding these binaries to your path in the [Test your installation section of the Getting Started](https://golang.org/doc/install#testing) documentation.

It should be noted that this configuration uses the [`gofmt`](https://golang.org/cmd/gofmt/) binary **not** the [`go fmt`](https://golang.org/cmd/go/#hdr-Run_gofmt_on_package_sources) command.  `gofmt` is intended to format singular files rather than packages.

```json
{
    "bb.beautify.beautifiers": {
        "gofmt": {
            "command": "gofmt"
        }
    },
    "bb.beautify.languages": {
        "go": "gofmt"
    }
}
```

***

If you want to apply different switches to the `gofmt` call, you would add them to the `bb.beautify.beautifiers.gofmt.command` string.  So if you wanted to use the `-s` (simplify) switch, you would be setting:

```js
bb.beautify.beautifiers.gofmt.command = "gofmt -s"
```