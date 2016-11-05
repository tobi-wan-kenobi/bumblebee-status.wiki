# Anatomy of a module
Modules provide callbacks that are used by the framework to retrieve information.

It's really straight-forward, to create a new module:
* Create a new Python file in `<i3bumblebee folder>/bumblebee/modules/` (the name of the Python file is the name of your module).
* In the file, create a class called `Module` that derives from `bumblebee.module.Module`.
* Provide an implementation of the method def `widgets(self)` that returns an object of type `bumblebee.output.Widget` (the data that should be displayed in the element). Alternatively, if you want to create multiple widgets (e.g. as the `nic` module does, which produces one widget per NIC), you can return a list of objects.

That's it!

Optionally, there's a few more callbacks you can provide, namely:
* `def critical(self, widget)`: Return `True` if the element should be displayed as being in critical state, > `False` otherwise
* `def warning(self, widget)`: Return `True` if the element should be displayed as being in warning state, > `False` otherwise
* `def state(self, widget)`: Return a string representing the current state of the element. This can then be used in a theme to determine how to draw the element. Look at the `battery` module for a sophisticated example of this.

To register default click event handlers, use `output.add_callback()` in the constructor (see e.g. "disk" for an example).

If you want to be really nice, you can also provide module-level methods that will be used to produce helpful output if a user enters `i3bumblebee -l`:
* `def description()`: Return a string that describes the module's purpose.
* `def parameters()`: Return an array of strings describing each parameter the module accepts.

For retrieving parameters, `self._config` can be used. Normally, you just need to call `self._config.parameter(<name>, <default value>)` and you are set.

# Simple example
Here is the implementation of the CPU utilization widget in its entirety:
```python
import bumblebee.module
import psutil

def description():
    return "Displays CPU utilization across all CPUs."

def parameters():
    return [
        "cpu.warning: Warning threshold in % of disk usage (defaults to 70%)",
        "cpu.critical: Critical threshold in % of disk usage (defaults to 80%)",
    ]

class Module(bumblebee.module.Module):
    def __init__(self, output, config, alias):
        super(Module, self).__init__(output, config, alias)
        self._perc = psutil.cpu_percent(percpu=False)

        output.add_callback(module=self.instance(), button=1, cmd="gnome-system-monitor")

    def widgets(self):
        self._perc = psutil.cpu_percent(percpu=False)
        return bumblebee.output.Widget(self, "{:05.02f}%".format(self._perc))

    def warning(self, widget):
        return self._perc > self._config.parameter("warning", 70)

    def critical(self, widget):
        return self._perc > self._config.parameter("critical", 80)

# vim: tabstop=8 expandtab shiftwidth=4 softtabstop=4
```