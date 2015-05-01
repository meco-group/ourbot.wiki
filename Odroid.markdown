## First boot
### Before booting
Make sure the eMMC module says 'click' when you attach it to the odroid board (this is not as easy as it sounds). 
### First boot
When connecting the power supply, the red power LED should light up and the blue LED should blink. Normally the fan starts rotating. It stops after a while (CPU temperature is ok).
### First connection
Odroid is configurated to receive an IP-address via DHCP. Connect your PC and the Odroid to a DHCP server (eg. simple router). Determine your PC's IP and corresponding network address: 'sudo ifconfig'. Fine IP of the Odroid in your network: 'nmap -sP 192.168.0.0/24' (replace with your network address).
Connect with the Odroid via ssh: 'ssh odroid@192.168.0.100' (replace with th Odroid's IP). The standard ssh password for Odroid is odroid.
### First configurations
Open Odroid utility: 'sudo odroid-utility.sh'