# SVN Server:
[source1](https://www.tecmint.com/install-apache-subversion-svn-tortoisesvn-centos-debian-ubuntu/) \
[source2 fixing Tortoise SVN on Windows to show the dir status icons](https://www.garethjmsaunders.co.uk/2015/03/22/managing-overlay-icons-for-dropbox-and-tortoisesvn-and-tortoisegit/)

### Install:
```yum update && yum install mod_dav_svn subversion httpd -y```

### Modify: **/etc/httpd/conf.modules.d/10-subversion.conf**
```
<Location /svn>
    DAV svn
    SVNParentPath /websrv/svn
    AuthType Basic
    AuthName "Welcome to SVN"
    AuthUserFile /etc/httpd/subversion-auth
    Require valid-user
</Location>
```

### Create svn parent directory (SVNParentPath directive indicates the directory where our repositories will be later created):
```mkdir -p /websrv/svn```

### Allowed accounts and bcrypt-encrypted passwords (-B) will be stored in /etc/httpd/subversion-auth in key-value pairs:
```htpasswd -cB /etc/httpd/subversion-auth tecmint```

### Set the right ownership and permissions to the authentication file
```
chgrp apache /etc/httpd/subversion-auth
chmod 660 /etc/httpd/subversion-auth
```

### Add Security and Create SVN Repository:
```
firewall-cmd --add-service=http --permanent
firewall-cmd --add-service=https --permanent
firewall-cmd --reload 
```

### Create an initial SVN repository called tecmint:
```svnadmin create /websrv/svn/tecmint```

### Change the owner and group owner to apache recursively:
```chown -R apache:apache /websrv/svn/tecmint```

### change the security context of /websrv/svn/tecmint (Note: The last two commands may not apply if you’re installing SVN on a VPS with SELinux disabled):
```
chcon -R -t httpd_sys_content_t /websrv/svn/tecmint/
chcon -R -t httpd_sys_rw_content_t /websrv/svn/tecmint/
```

Restart Apache and verify the repository is available:
```
systemctl enable httpd
systemctl restart httpd
```

### Launch your web browser and verify that the dir exists (see [link](https://github.com/alex-aleyan/linux_wiki/wiki/HTTPS---Enabling-httpd-https-on-Centos-Server) to enable http**s**):
```http://<YOU IP ADDRESS HERE>/svn/tecmint```

# SVN Subversion Client:
[source](https://linuxtechlab.com/simple-guide-to-install-svn-on-linux-apache-subversion/)