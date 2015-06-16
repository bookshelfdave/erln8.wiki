* comments begin with the `#` character and may appear anywhere in the file
* all keys and values are **case sensitive**

####See also:

0. https://developer.gnome.org/glib/2.38/glib-Key-value-file-parser.html
1. http://freedesktop.org/wiki/Specifications/desktop-entry-spec/

### Disabling color and/or the erln8 startup banner

To disable the erln8 startup banner, change the appropriate config settings located in the `[Erln8]` section of `~/.erln8.d/config`. Boolean values are either `true` or `false`, and are case sensitive.

* **banner**
    * Show the version of Erlang that erln8 is running upon startup
    * `true` or `false`
    
* **color**
    * `true` or `false`

#### Example:

```
[Erln8]
banner=false
color=false
```
