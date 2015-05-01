## First boot
### Before booting
Make sure the eMMC module says 'click' when you attach it to the odroid board (this is not as easy as it sounds). 
### First boot
When connecting the power supply, the red power LED should light up and the blue LED should blink. Normally the fan starts rotating. It stops after a while (CPU temperature is ok).
### First connection
Odroid is configurated to receive an IP-address via DHCP. Connect your PC and the Odroid to a DHCP server (eg. simple router). Determine your PC's IP and corresponding network address: `sudo ifconfig`. Find IP of the Odroid in your network: `nmap -sP 192.168.0.0/24` (replace with your network address).
Connect with the Odroid via ssh: `ssh odroid@192.168.0.100` (replace with Odroid's IP). The standard ssh password for Odroid is odroid.
### First configurations
Open Odroid utility: `sudo odroid-utility.sh`
- Extend the root partition: The root partition is only 4.9GB with 313MB available (run `df -h`). In order to extend it to our full 32GB, select 'Resize your root partition'. After this you should reboot the Odroid. 
- 'Change hostname': Changed it to 'dave'

## Network configuration
- Configure ethernet port for DHCP: `sudo nano /etc/network/interfaces.d/eth0`
Write in this file
```
auto eth0
allow-hotplug eth0
iface eth0 inet dhcp
```
- Configure wlan with static IP and automatic ad-hoc network creation/connection: `sudo nano /etc/network/interfaces.d/wlan2`
Write in this file
```
auto wlan2

allow-hotplug wlan2

iface wlan2 inet static

   address 192.168.1.100

   netmask 255.255.255.0

   wireless-mode ad-hoc

   wireless-essid ourbot

   wireless-key abc123
```