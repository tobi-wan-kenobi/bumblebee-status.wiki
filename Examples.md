### Show / and /home disk usage
```
bar {
     status_command ~/.i3/bumblebee-status/bumblebee-status -m disk:root disk:home -p root.path=/ home.path=/home
}
```
### Show load and CPU usage and update every 10 seconds
```
bar {
     status_command ~/.i3/bumblebee-status/bumblebee-status -m load cpu -p interval=10
}
```

### Show network interface cards and use theme "solarized"
```
bar {
     status_command ~/.i3/bumblebee-status/bumblebee-status -m nic -t solarized
}
```