### HPC on CENTOS 7

* Disable SELINUX at ```/etc/selinux/config```

```yum-config-manager --add-repo  http://mirror.centos.org/altarch/7.7.1908/os/aarch64```
```yum-config-manager --add-repo http://mirror.centos.org/centos-7/7.7.1908/os/x86_64/```

```yum-config-manager --add-repo  http://mirror.team-cymru.com/epel/7/aarch64```

```yum-config-manager --add-repo  http://build.openhpc.community/OpenHPC:/1.3/CentOS_7/aarch64```

```yum install http://build.openhpc.community/OpenHPC:/1.3/CentOS_7/aarch64/ohpc-release-1.3-1.el7.aarch64.rpm```