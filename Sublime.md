## Installing Sublime
### References:
- https://www.sublimetext.com/3
- https://www.sublimetext.com/docs/linux_repositories.html#yum
### Installation: 
- ```sudo rpm -v --import https://download.sublimetext.com/sublimehq-rpm-pub.gpg```
- ```sudo yum-config-manager --add-repo https://download.sublimetext.com/rpm/stable/x86_64/sublime-text.repo```
- ``` sudo yum install sublime-text```

## SystemVerilog Package
### References:
- https://sv-doc.readthedocs.io/en/latest/
- https://packagecontrol.io/installation
- https://singularitykchen.github.io/blog/2020/12/20/Tutorial-Configure_Sublime_Text_for_Verilog/
- https://packagecontrol.io/packages/VHDL
- https://packagecontrol.io/packages/SystemVerilog

### Installation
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