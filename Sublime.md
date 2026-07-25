## Installing Sublime

### References:
- https://www.sublimetext.com/3
- https://www.sublimetext.com/docs/linux_repositories.html#yum

### Install SUBLIME manually from mirror: 
- ```sudo rpm -v --import https://download.sublimetext.com/sublimehq-rpm-pub.gpg```
- ```sudo yum install -y yum-utils```
- ```sudo yum-config-manager --add-repo https://download.sublimetext.com/rpm/stable/x86_64/sublime-text.repo```
- ``` sudo yum install sublime-text```

### Install SUBLIME from local RPM:
- Download the repo: ```sublime-text-4180-1.x86_64.rpm```
    - Go to https://www.sublimetext.com/download
	- Click on [Linux repos - direct downloads](https://www.sublimetext.com/download#direct-downloads)
- Copy ```sublime-text-4180-1.x86_64.rpm``` somewhere locally and run this command on the copied rpm:
    ```
    rpm -ivh sublime-text-4180-1.x86_64.rpm
    ```
- Congrats, the sublime is installed. Type ```subl``` to run

## Sublime Packages
### References:
- https://sv-doc.readthedocs.io/en/latest/
- https://packagecontrol.io/installation
- https://singularitykchen.github.io/blog/2020/12/20/Tutorial-Configure_Sublime_Text_for_Verilog/
- https://packagecontrol.io/packages/VHDL
- https://packagecontrol.io/packages/SystemVerilog
- Installing Packages Manually:
    - https://forum.sublimetext.com/t/install-package-manually/6737/5
    - https://github.com/yangsu/sublime-vhdl
    - https://github.com/TheClams/SystemVerilog

### Installing Packages manually from source:
- Go to ```~/.config/sublime-text/Packages```
- Clone your packages from git into the directory above:
    - ```git clone https://github.com/yangsu/sublime-vhdl.git```
    - ```git clone https://github.com/TheClams/SystemVerilog.git```
- Congrats, the sublime VHDL and SV packages are installed.

### Installing via Package Control
- Press CTRL+SHIFT+P and type "Install Package Control"
- Press CTRL+SHIFT+P and type "Package Control: Install Package"
  - Type "SystemVerilog
- Go to Preferences -> Package Settings -> SystemVerilog -> Settings
  - Copy from left (\~/.config/sublime-text/Packages/**SystemVerilog**/SystemVerilog) to right (\~/.config/sublime-text/Packages/**User**/SystemVerilog)
```
[admin@vbox]$ tree ~/.config/sublime-text
.
├── Installed Packages
│   ├── Package Control.sublime-package
│   └── SystemVerilog.sublime-package
├── Lib
│   ├── python33
│   │   └── package_control.py
│   └── python38
│       └── package_control.py
├── Local
│   ├── Auto Save Session.sublime_session
│   └── Session.sublime_session
├── Log
├── Packages
│   └── User
│       ├── Package Control.sublime-settings
│       ├── Package Control.user-ca-bundle
│       ├── Preferences.sublime-settings
│       └── SystemVerilog.sublime-settings
└── Trash

```