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
- wlan2: receive ip via DHCP. This ip is fixed (based on the MAC of NIC)

The wpa supplicant config file (/etc/wpa_supplicant/wpa_supplicant.conf) looks as follows:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
ssid="ourbot"
psk="ourbotourbot"
id_str="ourbot"
}

network={
ssid="RoboNet_24"
psk="westmalle"
id_str="robonet"
}
```

The network file (/etc/network/interfaces) looks as follows:
```
# interfaces(5) file used by ifup(8) and ifdown(8)
# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp

auto wlan0
allow-hotplug wlan0
iface wlan0 inet manual
wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf

#iface wlan0 inet dhcp
#wpa-ssid RoboNet_24
#wpa-psk westmalle

iface wlan0 inet dhcp
wpa-ssid odroid
wpa-psk odroidodroid
```
The allocation of the ip's is as follows:
```
dave (7c:dd:90:73:6a:96): 192.168.10.248
ruben (c4:d9:87:21:17:77): 192.168.10.247
```

If you want to provide the Odroid with a temporary internet connection (eg. in order to download software), connect the Odroid via ethernet cable to a PC. On the PC, configure the ethernet port to share its internet connection to devices connected to this port (in Ubuntu: go to network manager, and select 'Options' for Wired Connection. Go to tab 'IPv4 Settings' and select Method:'Shared to other computers'. Now, your PC will function as a NAT router with DHCP: the Odroid gets an IP address of the PC (+gateway = ethernet port of the PC) and can connect to the internet through the PC. Search the IP it retrieves via `nmap` and you can `ssh` into it and download the stuff you want.