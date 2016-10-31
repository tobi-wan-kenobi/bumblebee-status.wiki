**i3bumblebee** creates status lines for the [i3 window manager](https://i3wm.org/). It follows the [i3bar protocol](https://i3wm.org/docs/i3bar-protocol.html).

The main design goals are:
* **Ease of use**: No configuration files, etc. Simply clone and put into your i3 configuration and you are good to go (hopefully...)
* **Theming support**: What I was missing most in other solutions (although there are some excellent ones out there, such as [i3blocks](https://github.com/vivien/i3blocks)) was the possibility to easily change the look of the i3bar. For i3bumblebee, colors, icons, etc. are defined via a JSON-formatted theme file that is easy to extend and change.
* **Modularity**: Adding new modules (functionality) should be straight forward

# Installation
## General
```
$ git clone git://github.com/tobi-wan-kenobi/i3bumblebee
```
## Required Python Modules
Please have a look at [Available Modules](https://github.com/tobi-wan-kenobi/i3bumblebee/wiki/Available-Modules) to see which i3bumblebee modules require which Python modules. In general, if you do not use an i3bumblebee module, you don't need its dependencies.

## Required tools
Some of the modules rather uglish-ly parse the output of standard Linux commands to get their information. Those are:

* *dnf* for the DNF module
* *pactl* for the PulseAudio modules

The full list of required Python modules is (modules from the [Python Standard Library](https://docs.python.org/2/library/) have been excluded):
* psutil
* pyroute2
* netifaces

Next, open your i3wm configuration and modify the *status_command* for your i3bar like this:

```
bar {
	status_command = <path to i3bumblebee/i3bumblebee> -m <list of modules> -t <theme>
}
```

You can retrieve a list of modules and themes by entering:
```
$ cd i3bumblebee
$ ./i3bumblebee -l
```

As a simple example, this is what my i3 configuration looks like:

```
bar {
	font pango:Inconsolata 10
	position top
	tray_output none
	status_command ~/src/i3bumblebee/i3bumblebee -m disk disk::/home nic cpu memory battery date::"%a, %b %d %Y" spacer time::"%H:%M CW %V" pasink pasource dnf -t solarized-powerline
}

```


Restart i3wm and - that's it!
