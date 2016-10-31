**i3bumblebee** creates status lines for the [i3 window manager](https://i3wm.org/). It follows the [i3bar protocol](https://i3wm.org/docs/i3bar-protocol.html).

The main design goals are:
* **Ease of use**: No configuration files, etc. Simply clone and put into your i3 configuration and you are good to go (hopefully...)
* **Theming support**: What I was missing most in other solutions (although there are some excellent ones out there, such as [i3blocks](https://github.com/vivien/i3blocks)) was the possibility to easily change the look of the i3bar. For i3bumblebee, colors, icons, etc. are defined via a JSON-formatted theme file that is easy to extend and change.
* **Modularity**: Adding new modules (functionality) should be straight forward