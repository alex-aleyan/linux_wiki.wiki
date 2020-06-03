### Installing Graphical Desktop
[link:](https://linuxconfig.org/how-to-install-gui-gnome-on-centos-7-linux-system)
  - ```yum groupinstall "Graphical Administration Tools" "GNOME Desktop"```
  - ```ln -sf /lib/systemd/system/runlevel5.target /etc/systemd/system/default.target``` or ```systemctl set-default graphical.target```