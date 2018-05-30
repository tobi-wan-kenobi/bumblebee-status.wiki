## Collapsible Modules

* see [#264](https://github.com/tobi-wan-kenobi/bumblebee-status/issues/264)
* introduced in [290f95d](https://github.com/tobi-wan-kenobi/bumblebee-status/commit/290f95d6b4239068940e92fa7f88adeaa531d839)
* first released: not yet

Pressing the middle mouse button when hovering over a module will now remove all widgets and instead just show the module's icon (as defined in the theme) and an ellipsis. Clicking again will restore the module. If no module is defined in the theme, the prefix is used instead.

This behaviour can be disabled using the config switch `engine.collapsible`

## pywal Support

* see [#185](https://github.com/tobi-wan-kenobi/bumblebee-status/issues/185)
* introduced in [5d1d994](https://github.com/tobi-wan-kenobi/bumblebee-status/commit/5d1d994dce118e33e17ae1d9e801059927ccc458)
* first released in [v1.5.0](https://github.com/tobi-wan-kenobi/bumblebee-status/releases/tag/v1.5.0)

Automatically read colors defined by pywal (if available) within a theme (by using the `colors` setting in the theme). This creates a number of "symbolic" color names that can be used for other properties.

Here's an example how this would look like:
```
{
        "icons": [ "awesome-fonts" ],
        "colors": [ "wal" ],
        "defaults": {
                "critical": {
                        "fg": "cursor",
                        "bg": "color5"
                },
                "warning": {
                        "fg": "cursor",
                        "bg": "color6"
                }
        },
        ....
}
```
Of course, this only works if you have already invoked `wal` and the wal color definition file `~/.cache/wal/colors.json` exists.
