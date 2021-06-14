### nc (netcat)

### References:

###
- Port Scanning:
    - scan for open ports in the range 20-80
        - ```nc -z -v 10.10.8.8 20-80```
             - ```-z```: only scan for open ports
             - ```-v```: verbose.
             - ```-u```: udp (otherwise tcp)
        - ``` nc -z -v 10.10.8.8 20-80 2>&1 | grep succeeded```
        - ```for aport in {20..80}; do nc -z -v -u <YOUR IP ADDRESS> $aport 2>&1| grep succeeded ```
		
		
		
