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
The odroid network cards are configured as follows:
- eth0: receives ip via DHCP
- wlan2: has a static ip. Makes connection on wpa wireless network provided by router
The network file (/etc/network/interfaces) looks as follows:

```
auto eth0
iface eth0 inet dhcp

auto wlan2
iface wlan2 inet static
   address 192.168.0.2
   netmask 255.255.255.0
   gateway 192.168.0.1
   wpa-ssid ourbot
   wpa-psk ourbotourbot
```

For ad-hoc wireless network (doesn't work that stable):

```
auto eth0
iface eth0 inet dhcp

auto wlan2
iface wlan2 inet static
   address 192.168.0.2
   netmask 255.255.255.0
   wireless-channel 1
   wireless-essid ourbot
   wireless-mode ad-hoc
```
If you want to provide the Odroid with a temporary internet connection (eg. in order to download software), connect the Odroid via ethernet cable to a PC. On the PC, configure the ethernet port to share its internet connection to devices connected to this port (in Ubuntu: go to network manager, and select 'Options' for Wired Connection. Go to tab 'IPv4 Settings' and select Method:'Shared to other computers'. Now, your PC will function as a NAT router with DHCP: the Odroid gets an IP address of the PC (+gateway = ethernet port of the PC) and can connect to the internet through the PC. Search the IP it retrieves via `nmap` and you can `ssh` into it and download the stuff you want.