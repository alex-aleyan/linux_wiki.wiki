### Useful Directories:
  - In this directory, MIRRORS are listed within each file:

    ```/etc/yum.repos.d```

### Install/Delete package:

    # Install a Package with YUM
    yum install util_name
    yum -y install util_name
    # Install a Package from Specific Repository
    yum --disablerepo="*" --enablerepo="FullDisk" install wireshark
    # Removing a Package with YUM
    yum remove util_name #quiet
    yum -y remove util_name #quiet

    
### Update package:

    # check for available update:
    yum check-update
    # update particular utility:
    yum update util_name
    # update all:
    yum update

### Search for a package package:

    # List all available packages in the YUM Database:
    yum list
    # search for a particular package
    yum list util_name
    # Search for a Package when not know the exact name of the package:
    yum search util_name
    # list installed packages:
    yum list installed

### Get info about a package:

    # Get info about a package
    yum info util_name 
    # Determine which package the file belongs to:
    yum provides /path_to_file
    yum whatprovides /path_to_file
    yum deplist <utility_name>

### Work with the Groups:

    # List all available Group Packages:
    yum grouplist
    # Install a Group Packages
    yum groupinstall 'Group_Name'
    # Update a Group Packages
    yum groupupdate 'Group_Name'
    # Remove a Group Packages
    yum groupremove 'Group_Name'

### Yum Configuration:

    # List Enabled Yum Repositories
    yum repolist
    # List all Enabled and Disabled Yum Repositories
    yum repolist all
    # Interactive Yum Shell
    yum shell
    # Clean Yum Cache
    yum clean all
    # View History of Yum
    yum history

### Add Repo:
1. Create an actual repo first:

    ```
    createrepo /home99/RHEL6.9_Server
    ```
 
1. Let the yum know about the repo changes:<code>

    ```createrepo --update /home99/RHEL6.9_Server
    rm -rf /var/cache/yum/*
    yum clean all</code>
    ```
1. This step is optional and will update the whole system's utilities with the lates stuff found in repos:<code>

    ```
    yum update</code>
    ```

1. To turn on/off a repo:<code>

    ```
    yum repolist all
    yum --disablerepo=”*” --enablerepo=”reponame” list available
    yum-config-manager --add-repo repository_url
    yum-config-manager --enable <REPO NAME>
    yum-config-manager --disable <REPO NAME></code>
    ```