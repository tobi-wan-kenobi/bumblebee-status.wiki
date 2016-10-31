| Module Name        | Description           | Required Python modules  | Example |
| ------------- |:-------------| -----| ------| 
| battery      | Displays battery charge (in percent) and whether it is charging or discharging. Accepts a battery name as argument (this defaults to *BAT0*). | none | ![battery](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/battery.png) |
| cpu  | Displays CPU utilization across all CPUs.  | psutil | ![cpu](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/cpu.png) |
| date | Displays the current date, using the optional format string as input for strftime. | none | ![datetime](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/datetime.png) |
| time | Displays the current time, using the optional format string as input for strftime. | none | ![datetime](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/datetime.png) |
| datetime | Displays the current date and time, using the optional format string as input for strftime. | none | ![datetime](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/datetime.png) |
| disk | Shows free diskspace, total diskspace and the percentage of free disk space. Accepts a path as argument (defaults to '/'). | none | ![disk](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/disk.png) |
| dnf |Checks DNF for updated packages and displays the number of <security>/<bugfixes>/<enhancements>/<other> pending updates. | none | ![dnf](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/dnf.png) |
| memory | Shows available RAM, total amount of RAM and the percentage of available RAM. | psutil | ![memory](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/memory.png) |
| nic | Displays the names, IP addresses and status of each available interface. | pyroute2, netifaces | ![nic](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/nic.png) |
| pasink | Shows volume and mute status of the default PulseAudio Sink. | none | ![pulseaudio](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/pulseaudio.png) |
| pulseaudio | Alias for *pasink* | none | ![pulseaudio](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/pulseaudio.png) |
| pasource | Shows volume and mute status of the default PulseAudio Source. | none | ![pulseaudio](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/pulseaudio.png) |
| spacer | Draws an empty field. | none | ![spacer](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/spacer.png) |

