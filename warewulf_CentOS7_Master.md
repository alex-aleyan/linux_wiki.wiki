1. Disable IP Tables:
```
service iptables stop
service iptables status
chkconfig iptables off
chkconfig iptables --list
```
1. Disable SElinux Tables:
```
vim /etc/sysconfig/selinux
SELINUX=disabled
```
1. Install rpcbind from CD:
```
yum install nfs-utils rpcbind
chkconfig rpcbind on
service rpcbind start
```
