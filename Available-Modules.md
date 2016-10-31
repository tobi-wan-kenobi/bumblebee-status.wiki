| Module Name        | Description           | Required Python modules  |
| ------------- |:-------------| -----|
| battery      | Displays battery charge (in percent) and whether it is charging or discharging. Accepts a battery name as argument (this defaults to *BAT0*). | none |
| cpu  | Displays CPU utilization across all CPUs.  | psutil |
| date | Displays the current date, using the optional format string as input for strftime. | none |
| time | Displays the current time, using the optional format string as input for strftime. | none |
| datetime | Displays the current date and time, using the optional format string as input for strftime. | none |
| disk | Shows free diskspace, total diskspace and the percentage of free disk space. Accepts a path as argument (defaults to '/'). | none |
| dnf |Checks DNF for updated packages and displays the number of <security>/<bugfixes>/<enhancements>/<other> pending updates. | none |
| memory | Shows available RAM, total amount of RAM and the percentage of available RAM. | psutil |
| nic | Displays the names, IP addresses and status of each available interface. | pyroute2, netifaces |
| pasink | Shows volume and mute status of the default PulseAudio Sink. | none |
| pulseaudio | Alias for *pasink* | none |
| pasource | Shows volume and mute status of the default PulseAudio Source. | none |
| spacer | Draws an empty field. | none |

