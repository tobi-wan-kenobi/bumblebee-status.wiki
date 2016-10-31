Writing a new theme is relatively straight-forward:

* Place a new JSON-formatted file into `<i3bumblebee folder>/bumblebee/themes/` (the name of the file is the name of the theme)
* Fill the JSON file with your requirements

Depending on the complexity of the theme, the second part can be either easy or slightly tricky :)

The theme configuration is considered in the following order:
* If there is a configuration for the specific module and its state, use it
* Otherwise, fall back to the module-specific configuration
* If no module-specific configuration exists, fall back to the "defaults" configuration
* If no configuration if found in "defaults", fall back to the defaults set in the i3 configuration

The following attributes are currently supported:
* **prefix** is data that is printed before the data element (e.g. an icon if you use a font that supports it)
* **suffix** is data that is printed after the data element
* **fg** is the font color
* **bg** is the background color
* **fg-critical** is the font color for elements that are marked as being in "critical" state
* **bg-critical** is the background color for elements that are marked as being in "critical" state
* **fg-warning** is the font color for elements that are marked as being in "warning" state
* **bg-warning** is the background color for elements that are marked as being in "warning" state
* **cycle** is a list that can be used *instead of* plain *fg* and *bg* colors to make the modules cycle through a set of colors (e.g. to alternate between two sets). See the `solarized` theme for an example of this
* **default-separators** can be used in the *defaults* section to either enable (True) or disable (False) the default i3bar separators
* **separator** can be used in the **defaults** section to specify a custom separator, if the default separator is disabled

Furthermore, each module can have separate configurations and separate states. The states are determined by the modules themselves, and in the theme, it is possible to specify all of the items above also on a per-status level.

For a full example of a theme that uses all capabilities, please have a look at [solarized-powerline.json](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/bumblebee/themes/solarized-powerline.json).