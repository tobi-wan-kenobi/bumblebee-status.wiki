# Anatomy of a module

## Basics
Modules provide callbacks that are used by the framework to retrieve information.

It's really straight-forward to create a new module:
* Create a new Python file in `<i3bumblebee folder>/bumblebee/modules/` (the name of the Python file is the name of your module).
* In the file, create a class called `Module` that derives from `bumblebee.engine.Module`.
* In the constructor, specify a list of widgets you want to display.
* Optionally, you can override `update(self, widgets)` (called every interval to refresh widgets) and `state(self, widget)` (to assign states to a widget).
* Widgets offer a simple store-like interface to maintain state information (e.g. with `widget.set(<key>, <value>)` and `widget.get(<key>, <default>)`, you can set and retrieve arbitrary information).
* The only mandatory parameter during widget-creation is the `full_text`, which can either be a string (that is displayed verbatim), or a callback to a method that receives a widget as parameter. This method should return a string (this is checked by unit tests!).

If you are importing modules that are *not* in the Python Standard Library, please guard the imports with a try/except (look into the cpu.py module for an example).

That's it!

To register default click event handlers, use `engine.input.register_callback()` in the constructor (see e.g. "disk" for an example).

## Advanced usage

### Dynamic widgets

A single module can create multiple "blocks" in the i3bar (called "widgets" in bumblebee parlance). This is used, for example, by `cmus` and `mpd` to display the song information in one widget, and controls (play/pause, next/previous) in different widgets.

An advanced usage of that is to make the widgets to draw dynamic. This can be done by *not* registering any widgets in the `super()` call of the module, and instead dynamically assembling a list of modules in the `__init__()` method. This list can then be registered using the `self.widgets(<list of widgets>)` call of the module.

Practical examples of this can be found in the `cmus` and the `mpd` module.

# Examples

## Simple example
Here is the implementation of the CPU utilization widget in its entirety:
```python
# pylint: disable=C0111,R0903

"""Displays CPU utilization across all CPUs.

Parameters:
    * cpu.warning : Warning threshold in % of CPU usage (defaults to 70%)
    * cpu.critical: Critical threshold in % of CPU usage (defaults to 80%)
"""

import psutil
import bumblebee.input
import bumblebee.output
import bumblebee.engine

class Module(bumblebee.engine.Module):
    def __init__(self, engine, config):
        super(Module, self).__init__(engine, config,
            bumblebee.output.Widget(full_text=self.utilization)
        )
        self._utilization = psutil.cpu_percent(percpu=False)
        engine.input.register_callback(self, button=bumblebee.input.LEFT_MOUSE,
            cmd="gnome-system-monitor")

    def utilization(self, widget):
        return "{:06.02f}%".format(self._utilization)

    def update(self, widgets):
        self._utilization = psutil.cpu_percent(percpu=False)

    def state(self, widget):
        return self.threshold_state(self._utilization, 70, 80)

# vim: tabstop=8 expandtab shiftwidth=4 softtabstop=4
```