### Useful VIM Commands (^ means while holding CTRL key):

1. Download the distro: [dvt-eclipse](https://www.dvteclipse.com/download)

1. Setup you enviroment variables in /etc/bashrc:

    ```
    export DVT_HOME="/opt/eclipse/dvt_kit-19.1.50-e47-linux_64/dvt_eclipse"
    export DVT_LICENSE_FILE="FLEXLM"
    export DVTLMD_LICENSE_FILE="<port>@<server_hostname>"
    export LM_LICENSE_FILE="<port>@<server_hostname>"
    ```

1. Screen Manipulations:

    ```
    ^f	move forward one screen
    ^b	move backward one screen
    ^d	move down (forward) one half screen
    ^u	move up (back) one half screen
    ^l	redraws the screen
    ^r	redraws the screen, removing deleted lines
    ```