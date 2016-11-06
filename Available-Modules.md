| Module Name        | Description           | Required Python modules  |
| ------------- |:-------------| -----|
| battery      | Displays battery charge (in percent) and whether it is charging or discharging. Accepts a battery name as argument (this defaults to *BAT0*). <br /> ![battery](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/battery.png) | none | 
| cpu  | Displays CPU utilization across all CPUs.<br />![cpu](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/cpu.png)  | psutil | 
| date | Displays the current date, using the optional format string as input for strftime.<br />![datetime](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/datetime.png) | none | 
| time | Displays the current time, using the optional format string as input for strftime.<br />![datetime](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/datetime.png) | none | 
| datetime | Displays the current date and time, using the optional format string as input for strftime.<br />![datetime](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/datetime.png) | none | 
| disk | Shows free diskspace, total diskspace and the percentage of free disk space. Accepts a path as argument (defaults to '/').<br />![disk](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/disk.png) | none | 
| dnf |Checks DNF for updated packages and displays the number of <security>/<bugfixes>/<enhancements>/<other> pending updates.<br />![dnf](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/dnf.png) | none | 
| memory | Shows available RAM, total amount of RAM and the percentage of available RAM.<br />![memory](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/memory.png) | psutil | 
| nic | Displays the names, IP addresses and status of each available interface.<br />![nic](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/nic.png) | netifaces | 
| pasink | Shows volume and mute status of the default PulseAudio Sink.<br />![pulseaudio](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/pulseaudio.png) | none | 
| ping | Shows RTT for a configurable IP address<br /> ![ping](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/ping.png) | none |
| pulseaudio | Alias for *pasink*<br />![pulseaudio](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/pulseaudio.png) | none | 
| pasource | Shows volume and mute status of the default PulseAudio Source.<br />![pulseaudio](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/pulseaudio.png) | none | 
| spacer | Draws a simple text field. The contents of the field can be configured.<br />![spacer](https://github.com/tobi-wan-kenobi/i3bumblebee/blob/master/screenshots/spacer.png) | none | 

