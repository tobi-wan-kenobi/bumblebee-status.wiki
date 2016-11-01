# Anatomy of a module
Modules provide callbacks that are used by the framework to retrieve information.

It's really straight-forward, to create a new module:
* Create a new Python file in `<i3bumblebee folder>/bumblebee/modules/` (the name of the Python file is the name of your module).
* In the file, create a class called `Module` that derives from `bumblebee.module.Module`.
* Provide an implementation of the method def `data(self)` that returns a string (the data that should be displayed in the element)

That's it!

Optionally, there's a few more callbacks you can provide, namely:
* `def critical(self)`: Return `True` if the element should be displayed as being in critical state, > `False` otherwise
* `def warning(self)`: Return `True` if the element should be displayed as being in warning state, > `False` otherwise
* `def state(self)`: Return a string representing the current state of the element. This can then be used in a theme to determine how to draw the element. Look at the `battery` module for a sophisticated example of this.
* `def next(self)`: Return `True` if the module wants to add another element in this iteration, `False` otherwise. This can be used if a module generates multiple elements for the bar.
* `def instance(self)`: Return an instance name if your module runs multiple times (e.g. "disk" or "nic"). This instance is then available in the format string for any command that should be executed during a click

To register default click event handlers, use `output.add_callback()` in the constructor (see e.g. "disk" for an example).

If you want to be really nice, you can also provide module-level methods that will be used to produce helpful output if a user enters `i3bumblebee -l`:
* `def usage()`: Return a string with usage instructions.
* `def notes()`: Return a string with notes on using the module.
* `def description()`: Return a string that describes the module's purpose.

# Simple example
Here is the implementation of the CPU utilization widget in its entirety:
```python
import bumblebee.module
import psutil

def usage():
    return "cpu"

def notes():
    return "Warning is at 70%, Critical at 80%."

def description():
    return "Displays CPU utilization across all CPUs."

class Module(bumblebee.module.Module):
    def __init__(self, output, args):
        super(Module, self).__init__(args)
        self._perc = psutil.cpu_percent(percpu=False)

    def data(self):
        self._perc = psutil.cpu_percent(percpu=False)

        return "{:05.02f}%".format(self._perc)

    def warning(self):
        return self._perc > 70

    def critical(self):
        return self._perc > 80

# vim: tabstop=8 expandtab shiftwidth=4 softtabstop=4

```